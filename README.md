--[[
    MM2 hub. Run as one client script.
    Object names in Config.Names are UNCONFIRMED. Check them with Misc > Dump names.
    Config.FireShot is UNSET: the MM2 shot remote and its arguments are unknown.
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local Config = {
    -- UNCONFIRMED candidates, not verified against any MM2 build.
    Names = { Knife = "Knife", Gun = "Gun", GunDrop = "GunDrop" },

    -- Set to function(gun, originPosition, targetPosition) once you have captured
    -- the real shot call. nil = unset.
    FireShot = nil,

    MenuKey = Enum.KeyCode.RightShift,
    ShotCooldown = 1.0,      -- seconds, untuned
    ShotLead = 0.1,          -- seconds of target velocity to add, untuned
    WallbangStandoff = 3,    -- studs from the target to the spoofed origin, untuned
    PickupCooldown = 1.5,
    WalkSpeed = 24,
    JumpPower = 65,
    AimSmoothing = 18,
}

local shared_env = (getgenv and getgenv()) or _G
if shared_env.MM2HubUnload then
    shared_env.MM2HubUnload()
end

local localPlayer = Players.LocalPlayer
local State = {}
local connections = {}
local espEntries = {}
local collisionRestore = {}
local originalSpeed, originalJump, originalUseJumpPower = nil, nil, nil
local gunDrop = nil
local savedCFrame = nil
local lastShot, lastPickup, lastScan = 0, 0, 0
local alive = true

local function connect(signal, fn)
    local c = signal:Connect(fn)
    table.insert(connections, c)
    return c
end

---------------------------------------------------------------- game queries

local function characterOf(player)
    local character = player.Character
    if not character or not character:IsDescendantOf(Workspace) then return nil end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")
    if not humanoid or humanoid.Health <= 0 or not root then return nil end
    return character, humanoid, root
end

local function findTool(player, name)
    local character = player.Character
    local tool = character and character:FindFirstChild(name)
    if tool and tool:IsA("Tool") then return tool end
    local backpack = player:FindFirstChildOfClass("Backpack")
    tool = backpack and backpack:FindFirstChild(name)
    if tool and tool:IsA("Tool") then return tool end
    return nil
end

local function roleOf(player)
    if findTool(player, Config.Names.Knife) then return "Murderer" end
    if findTool(player, Config.Names.Gun) then return "Sheriff" end
    return "Innocent"
end

local function playerWithRole(role)
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer and characterOf(player) and roleOf(player) == role then
            return player
        end
    end
    return nil
end

local function dropPart()
    if not gunDrop or not gunDrop:IsDescendantOf(Workspace) then return nil end
    if gunDrop:IsA("BasePart") then return gunDrop end
    return gunDrop:FindFirstChildWhichIsA("BasePart", true)
end

local function teleport(cframe)
    local character = characterOf(localPlayer)
    if not character then return false end
    character:PivotTo(cframe)
    return true
end

local function teleportToRole(role)
    local target = playerWithRole(role)
    if not target then return end
    local _, _, root = characterOf(target)
    if root then teleport(root.CFrame * CFrame.new(0, 0, 4)) end
end

local function pickupGun()
    local part = dropPart()
    local _, _, root = characterOf(localPlayer)
    if not part or not root or roleOf(localPlayer) ~= "Innocent" then return end
    if firetouchinterest then
        firetouchinterest(root, part, 0)
        firetouchinterest(root, part, 1)
        return
    end
    local back = root.CFrame
    teleport(part.CFrame)
    task.delay(0.25, function()
        if alive and root.Parent then teleport(back) end
    end)
end

---------------------------------------------------------------- shooting

local function hasLineOfSight(targetCharacter, position)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { localPlayer.Character }
    local origin = Workspace.CurrentCamera.CFrame.Position
    -- Bounded: skip up to 8 near-invisible parts.
    for _ = 1, 8 do
        local hit = Workspace:Raycast(origin, position - origin, params)
        if not hit or hit.Instance:IsDescendantOf(targetCharacter) then return true end
        if hit.Instance.Transparency < 0.9 then return false, hit.Instance:GetFullName() end
        params:AddToFilter(hit.Instance)
    end
    return false, "too many invisible parts"
end

local function murdererAim()
    local target = playerWithRole("Murderer")
    if not target then return nil end
    local character, _, root = characterOf(target)
    if not character then return nil end
    local part = character:FindFirstChild("Head") or root
    local position = part.Position + root.AssemblyLinearVelocity * Config.ShotLead
    return character, position, root
end

local function setShootStatus(text)
    if State.ShootStatus ~= text then
        State.ShootStatus = text
        print("[auto shoot]", text)
    end
end

-- Sends a real left click at the target's screen position. Returns the method used.
local function clickAt(gun, position)
    local camera = Workspace.CurrentCamera
    camera.CFrame = CFrame.lookAt(camera.CFrame.Position, position)
    local ok, input = pcall(game.GetService, game, "VirtualInputManager")
    local point, onScreen = camera:WorldToViewportPoint(position)
    if ok and input and onScreen then
        local sent = pcall(function()
            input:SendMouseMoveEvent(point.X, point.Y, game)
            input:SendMouseButtonEvent(point.X, point.Y, 0, true, game, 0)
        end)
        if sent then
            task.delay(0.05, function()
                pcall(function()
                    input:SendMouseButtonEvent(point.X, point.Y, 0, false, game, 0)
                end)
            end)
            return string.format("VirtualInputManager at %d,%d", point.X, point.Y)
        end
    end
    if mouse1click then
        mouse1click() -- clicks where the mouse already is: needs shift lock
        return "mouse1click (use shift lock)"
    end
    gun:Activate()
    return "Tool:Activate only (no click function available)"
end

local function autoShoot()
    if os.clock() - lastShot < Config.ShotCooldown then return end
    local character, humanoid = characterOf(localPlayer)
    if not character then return setShootStatus("you are not alive") end
    local gun = findTool(localPlayer, Config.Names.Gun)
    if not gun then return setShootStatus("no tool named " .. Config.Names.Gun) end
    local targetCharacter, position, targetRoot = murdererAim()
    if not targetCharacter then return setShootStatus("murderer not found") end

    if gun.Parent ~= character then
        humanoid:EquipTool(gun)
        lastShot = os.clock() - Config.ShotCooldown + 0.3 -- let the equip finish
        return setShootStatus("equipping gun")
    end

    if State.Wallbang and Config.FireShot then
        local origin = position + targetRoot.CFrame.LookVector * Config.WallbangStandoff
        lastShot = os.clock()
        Config.FireShot(gun, origin, position)
        return setShootStatus("sent FireShot (wallbang)")
    end

    local visible, blocker = hasLineOfSight(targetCharacter, position)
    if not visible then return setShootStatus("blocked by " .. blocker) end
    lastShot = os.clock()
    if Config.FireShot then
        local head = character:FindFirstChild("Head")
        if head then Config.FireShot(gun, head.Position, position) end
        return setShootStatus("sent FireShot")
    end

    -- Hide the menu so the click cannot land on it.
    local wasVisible = State.Window.Visible
    State.Window.Visible = false
    task.delay(0.15, function()
        if alive then State.Window.Visible = wasVisible end
    end)
    task.defer(function()
        if alive and gun.Parent == character then
            setShootStatus("clicked: " .. clickAt(gun, position))
        end
    end)
end

---------------------------------------------------------------- ESP

local espFolder = Instance.new("Folder")
espFolder.Name = "MM2HubEsp"
espFolder.Parent = Workspace

local roleColors = {
    Murderer = Color3.fromRGB(255, 60, 60),
    Sheriff = Color3.fromRGB(70, 140, 255),
    Innocent = Color3.fromRGB(80, 220, 100),
    Gun = Color3.fromRGB(255, 220, 40),
}

local function newEsp()
    local highlight = Instance.new("Highlight")
    highlight.FillTransparency = 0.65
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = espFolder

    local board = Instance.new("BillboardGui")
    board.AlwaysOnTop = true
    board.Size = UDim2.fromOffset(200, 34)
    board.StudsOffset = Vector3.new(0, 3, 0)
    board.Parent = espFolder

    local label = Instance.new("TextLabel")
    label.Size = UDim2.fromScale(1, 1)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.TextStrokeTransparency = 0.3
    label.Parent = board

    return { highlight = highlight, board = board, label = label }
end

local function removeEsp(key)
    local entry = espEntries[key]
    if entry then
        entry.highlight:Destroy()
        entry.board:Destroy()
        espEntries[key] = nil
    end
end

local function showEsp(key, model, part, text, color)
    local entry = espEntries[key] or newEsp()
    espEntries[key] = entry
    entry.highlight.Adornee = model
    entry.highlight.FillColor = color
    entry.highlight.OutlineColor = color
    entry.board.Adornee = part
    local _, _, root = characterOf(localPlayer)
    if root then
        text = string.format("%s [%d]", text, math.floor((part.Position - root.Position).Magnitude))
    end
    entry.label.Text = text
    entry.label.TextColor3 = color
end

local function updateEsp()
    local used = {}
    if State.RoleEsp then
        for _, player in ipairs(Players:GetPlayers()) do
            local character, _, root = characterOf(player)
            if player ~= localPlayer and character then
                local role = roleOf(player)
                showEsp(player, character, root, player.Name .. " - " .. role, roleColors[role])
                used[player] = true
            end
        end
    end
    local part = dropPart()
    if State.GunEsp and part then
        showEsp("gun", gunDrop, part, "DROPPED GUN", roleColors.Gun)
        used.gun = true
    end
    for key in pairs(espEntries) do
        if not used[key] then removeEsp(key) end
    end
end

---------------------------------------------------------------- movement

local function restoreSpeed()
    local _, humanoid = characterOf(localPlayer)
    if humanoid and originalSpeed then humanoid.WalkSpeed = originalSpeed end
    originalSpeed = nil
end

local function restoreJump()
    local _, humanoid = characterOf(localPlayer)
    if humanoid and originalJump then
        humanoid.JumpPower = originalJump
        humanoid.UseJumpPower = originalUseJumpPower
    end
    originalJump = nil
end

local function restoreCollision()
    for part in pairs(collisionRestore) do
        if part.Parent then part.CanCollide = true end
    end
    collisionRestore = {}
end

---------------------------------------------------------------- menu

local gui = Instance.new("ScreenGui")
gui.Name = "MM2Hub"
gui.ResetOnSpawn = false
gui.Parent = localPlayer:WaitForChild("PlayerGui")

local function make(class, props, parent)
    local object = Instance.new(class)
    for key, value in pairs(props) do object[key] = value end
    object.Parent = parent
    return object
end

local dark = Color3.fromRGB(24, 24, 28)
local mid = Color3.fromRGB(40, 40, 48)
local accent = Color3.fromRGB(90, 110, 255)
local white = Color3.new(1, 1, 1)

local window = make("Frame", { Size = UDim2.fromOffset(440, 290), Position = UDim2.new(0.5, -220, 0.5, -145),
    BackgroundColor3 = dark, BorderSizePixel = 0 }, gui)
State.Window = window
local title = make("TextLabel", { Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = accent, BorderSizePixel = 0,
    Text = "MM2 Hub  (RightShift hides)", TextColor3 = white, Font = Enum.Font.GothamBold, TextSize = 14 }, window)
local tabBar = make("Frame", { Size = UDim2.new(0, 100, 1, -30), Position = UDim2.fromOffset(0, 30),
    BackgroundColor3 = mid, BorderSizePixel = 0 }, window)
make("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }, tabBar)

local openButton = make("TextButton", { Size = UDim2.fromOffset(40, 40), Position = UDim2.new(0, 8, 0.5, -20),
    BackgroundColor3 = accent, Text = "MM2", TextColor3 = white, Font = Enum.Font.GothamBold, TextSize = 12 }, gui)
connect(openButton.Activated, function() window.Visible = not window.Visible end)

local pages = {}
local function addTab(name)
    local page = make("ScrollingFrame", { Size = UDim2.new(1, -108, 1, -38), Position = UDim2.fromOffset(104, 34),
        BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ScrollBarThickness = 4,
        CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y }, window)
    make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, page)
    local button = make("TextButton", { Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = mid, BorderSizePixel = 0,
        Text = name, TextColor3 = white, Font = Enum.Font.Gotham, TextSize = 13, LayoutOrder = #pages + 1 }, tabBar)
    table.insert(pages, { page = page, button = button })
    connect(button.Activated, function()
        for _, entry in ipairs(pages) do
            entry.page.Visible = entry.page == page
            entry.button.BackgroundColor3 = entry.page == page and accent or mid
        end
    end)
    return page
end

local function row(page, class, text)
    return make(class, { Size = UDim2.new(1, -6, 0, 30), BackgroundColor3 = mid, BorderSizePixel = 0,
        Text = text, TextColor3 = white, Font = Enum.Font.Gotham, TextSize = 13,
        LayoutOrder = #page:GetChildren() }, page)
end

local function addButton(page, text, fn)
    local button = row(page, "TextButton", text)
    connect(button.Activated, fn)
    return button
end

local function addToggle(page, text, key, onChange, canEnable)
    local button = row(page, "TextButton", text .. ": OFF")
    connect(button.Activated, function()
        if not State[key] and canEnable and not canEnable() then
            button.Text = text .. ": needs Config.FireShot"
            return
        end
        State[key] = not State[key]
        button.Text = text .. (State[key] and ": ON" or ": OFF")
        button.BackgroundColor3 = State[key] and accent or mid
        if onChange then onChange(State[key]) end
    end)
end

local main, esp, aim = addTab("Main"), addTab("ESP"), addTab("Aim")
local tp, settings, misc, general = addTab("Teleport"), addTab("Settings"), addTab("Misc"), addTab("General")

local murdererLabel = row(main, "TextLabel", "Murderer: ?")
local sheriffLabel = row(main, "TextLabel", "Sheriff: ?")
local dropLabel = row(main, "TextLabel", "Gun drop: none")
local shootLabel = row(main, "TextLabel", "Auto shoot: off")
shootLabel.TextWrapped = true
shootLabel.Size = UDim2.new(1, -6, 0, 44)
addToggle(main, "Auto pickup gun", "AutoPickup")

addToggle(esp, "Role ESP", "RoleEsp")
addToggle(esp, "Dropped gun ESP", "GunEsp")

addToggle(aim, "Auto shoot murderer", "AutoShoot")
addToggle(aim, "Aim at murderer (hold RMB)", "AimAssist")
addToggle(aim, "Wallbang (auto shoot)", "Wallbang", nil, function() return Config.FireShot ~= nil end)

addButton(tp, "To dropped gun", function()
    local part = dropPart()
    if part then teleport(part.CFrame) end
end)
addButton(tp, "To murderer", function() teleportToRole("Murderer") end)
addButton(tp, "To sheriff", function() teleportToRole("Sheriff") end)
addButton(tp, "Save position", function()
    local _, _, root = characterOf(localPlayer)
    if root then savedCFrame = root.CFrame end
end)
addButton(tp, "Return to saved position", function()
    if savedCFrame then teleport(savedCFrame) end
end)

addToggle(general, "Walk speed " .. Config.WalkSpeed, "Speed", function(on)
    if not on then restoreSpeed() end
end)
addToggle(general, "Jump power " .. Config.JumpPower, "Jump", function(on)
    if not on then restoreJump() end
end)
addToggle(general, "Noclip", "Noclip", function(on)
    if not on then restoreCollision() end
end)

addButton(misc, "Dump names to console (F9)", function()
    for _, player in ipairs(Players:GetPlayers()) do
        local holders = {}
        if player.Character then table.insert(holders, player.Character) end
        local backpack = player:FindFirstChildOfClass("Backpack")
        if backpack then table.insert(holders, backpack) end
        for _, holder in ipairs(holders) do
            for _, child in ipairs(holder:GetChildren()) do
                if child:IsA("Tool") then print("[tool]", player.Name, child:GetFullName()) end
            end
        end
    end
    for _, object in ipairs(Workspace:GetDescendants()) do
        if string.find(string.lower(object.Name), "gun") then
            print("[gun object]", object.ClassName, object:GetFullName())
        end
    end
end)

local function unload()
    if not alive then return end
    alive = false
    RunService:UnbindFromRenderStep("MM2HubAim")
    for _, c in ipairs(connections) do c:Disconnect() end
    restoreSpeed()
    restoreJump()
    restoreCollision()
    for key in pairs(espEntries) do removeEsp(key) end
    espFolder:Destroy()
    gui:Destroy()
    shared_env.MM2HubUnload = nil
end
shared_env.MM2HubUnload = unload

addButton(settings, "Unload script", unload)

pages[1].page.Visible = true
pages[1].button.BackgroundColor3 = accent

local dragStart, startPosition = nil, nil
connect(title.InputBegan, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragStart, startPosition = input.Position, window.Position
    end
end)
connect(UserInputService.InputChanged, function(input)
    if dragStart and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        window.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X,
            startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
    end
end)
connect(UserInputService.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragStart = nil
    end
end)
connect(UserInputService.InputBegan, function(input, processed)
    if not processed and input.KeyCode == Config.MenuKey then window.Visible = not window.Visible end
end)

---------------------------------------------------------------- loops

connect(Workspace.DescendantAdded, function(object)
    if object.Name == Config.Names.GunDrop then gunDrop = object end
end)
gunDrop = Workspace:FindFirstChild(Config.Names.GunDrop, true)

connect(RunService.Heartbeat, function()
    local _, humanoid = characterOf(localPlayer)
    if humanoid then
        if State.Speed then
            originalSpeed = originalSpeed or humanoid.WalkSpeed
            humanoid.WalkSpeed = Config.WalkSpeed
        end
        if State.Jump then
            if not originalJump then
                originalJump, originalUseJumpPower = humanoid.JumpPower, humanoid.UseJumpPower
            end
            humanoid.UseJumpPower = true
            humanoid.JumpPower = Config.JumpPower
        end
    else
        originalSpeed, originalJump = nil, nil
    end

    if os.clock() - lastScan < 0.1 then return end
    lastScan = os.clock()

    local murderer, sheriff = playerWithRole("Murderer"), playerWithRole("Sheriff")
    murdererLabel.Text = "Murderer: " .. (murderer and murderer.Name or "unknown")
    sheriffLabel.Text = "Sheriff: " .. (sheriff and sheriff.Name or "unknown")
    dropLabel.Text = "Gun drop: " .. (dropPart() and "ON THE FLOOR" or "none")

    shootLabel.Text = "Auto shoot: " .. (State.AutoShoot and (State.ShootStatus or "waiting") or "off")
    updateEsp()
    if State.AutoPickup and dropPart() and os.clock() - lastPickup >= Config.PickupCooldown then
        lastPickup = os.clock()
        pickupGun()
    end
    if State.AutoShoot then autoShoot() end
end)

connect(RunService.Stepped, function()
    if not State.Noclip then return end
    local character = localPlayer.Character
    if not character then return end
    for _, part in ipairs(character:GetDescendants()) do
        if part:IsA("BasePart") and part.CanCollide then
            collisionRestore[part] = true
            part.CanCollide = false
        end
    end
end)

RunService:BindToRenderStep("MM2HubAim", Enum.RenderPriority.Camera.Value + 1, function(dt)
    if not State.AimAssist or UserInputService:GetFocusedTextBox()
        or not UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
        or not findTool(localPlayer, Config.Names.Gun) then
        return
    end
    local character, position = murdererAim()
    if not character or not hasLineOfSight(character, position) then return end
    local camera = Workspace.CurrentCamera
    local goal = CFrame.lookAt(camera.CFrame.Position, position)
    camera.CFrame = camera.CFrame:Lerp(goal, 1 - math.exp(-Config.AimSmoothing * dt))
end)
