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
    FlySpeed = 50,
    HideDepth = 12,          -- studs below your real position that others receive, untuned
    DodgeRadius = 25,        -- studs, invincibility triggers inside this, untuned
    ShotExposeTime = 0.3,    -- seconds un-hidden around a shot, untuned
    FlingSeconds = 3,
    WallbangDistance = 8,    -- studs behind the murderer for the wallbang hop, untuned
    ReplicateDelay = 0.25,   -- seconds for the server to see a teleport, untuned
    KillTimePerTarget = 1.5,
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
local realCFrame = nil      -- set while the server is being sent a hidden position
local exposedUntil = 0
local flinging = false
local busy = false          -- a teleport action owns the character
local flyParts = nil
local restoreCollisionNow
local expose                -- assigned in the hide section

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
    realCFrame = nil -- otherwise the unhide step would undo the teleport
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
    if realCFrame or State.Invisible then
        expose(0.6)
    end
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

---------------------------------------------------------------- hide, fly, fling

local function unhide()
    if not realCFrame then return end
    local _, _, root = characterOf(localPlayer)
    if root then root.CFrame = realCFrame end
    realCFrame = nil
end

function expose(seconds)
    exposedUntil = math.max(exposedUntil, os.clock() + seconds)
    unhide()
end

local function shouldHide()
    if flinging or busy or os.clock() < exposedUntil then return false end
    if State.Invisible then return true end
    if not State.Invincible or roleOf(localPlayer) == "Murderer" then return false end
    local murderer = playerWithRole("Murderer")
    local _, _, mine = characterOf(localPlayer)
    if not murderer or not mine then return false end
    local _, _, theirs = characterOf(murderer)
    return theirs ~= nil and (theirs.Position - mine.Position).Magnitude <= Config.DodgeRadius
end

local function stopFly()
    if not flyParts then return end
    flyParts.velocity:Destroy()
    flyParts.attachment:Destroy()
    if flyParts.humanoid.Parent then flyParts.humanoid.PlatformStand = false end
    flyParts = nil
end

local function updateFly()
    local _, humanoid, root = characterOf(localPlayer)
    if not State.Fly or flinging or not root then return stopFly() end
    if flyParts and flyParts.root ~= root then stopFly() end
    if not flyParts then
        local attachment = Instance.new("Attachment")
        attachment.Parent = root
        local velocity = Instance.new("LinearVelocity")
        velocity.Attachment0 = attachment
        velocity.RelativeTo = Enum.ActuatorRelativeTo.World
        velocity.MaxForce = math.huge
        velocity.Parent = root
        flyParts = { root = root, humanoid = humanoid, attachment = attachment, velocity = velocity }
    end
    humanoid.PlatformStand = true

    local direction = Vector3.zero
    if not UserInputService:GetFocusedTextBox() then
        local look = Workspace.CurrentCamera.CFrame
        local function down(key) return UserInputService:IsKeyDown(key) end
        if down(Enum.KeyCode.W) then direction = direction + look.LookVector end
        if down(Enum.KeyCode.S) then direction = direction - look.LookVector end
        if down(Enum.KeyCode.D) then direction = direction + look.RightVector end
        if down(Enum.KeyCode.A) then direction = direction - look.RightVector end
        if down(Enum.KeyCode.Space) then direction = direction + Vector3.yAxis end
        if down(Enum.KeyCode.LeftControl) then direction = direction - Vector3.yAxis end
    end
    if direction.Magnitude > 0 then direction = direction.Unit end
    flyParts.velocity.VectorVelocity = direction * Config.FlySpeed
end

local function fling(role)
    if flinging or busy then return end
    local target = playerWithRole(role)
    local _, _, root = characterOf(localPlayer)
    if not target or not root then return end
    unhide()
    flinging = true
    stopFly()
    restoreCollisionNow()
    local back = root.CFrame
    task.spawn(function()
        local started, spin = os.clock(), 0
        while alive and os.clock() - started < Config.FlingSeconds do
            local _, _, theirs = characterOf(target)
            if not theirs or not root.Parent or theirs.AssemblyLinearVelocity.Magnitude > 200 then break end
            spin = spin + 1
            local jitter = Vector3.new(math.cos(spin), 0, math.sin(spin)) * 1.2
            root.CFrame = CFrame.new(theirs.Position + jitter) * CFrame.Angles(0, spin, 0)
            root.AssemblyLinearVelocity = Vector3.new(9000, 9000, 9000)
            root.AssemblyAngularVelocity = Vector3.new(0, 90000, 0)
            RunService.Heartbeat:Wait()
        end
        -- Hold still for a few frames so the spin does not carry over.
        for _ = 1, 10 do
            if not root.Parent then break end
            root.AssemblyLinearVelocity = Vector3.zero
            root.AssemblyAngularVelocity = Vector3.zero
            root.CFrame = back
            RunService.Heartbeat:Wait()
        end
        flinging = false
    end)
end

---------------------------------------------------------------- shot capture

local capturing = false

local function positionOf(value)
    if typeof(value) == "Vector3" then return value end
    if typeof(value) == "CFrame" then return value.Position end
    return nil
end

local function recordCall(remote, method, args)
    if not capturing then return end
    local gun = findTool(localPlayer, Config.Names.Gun)
    local _, _, root = characterOf(localPlayer)
    if not gun or not root then return end

    local vectors, described = {}, {}
    for i = 1, args.n do
        described[i] = typeof(args[i]) .. " " .. tostring(args[i])
        local position = positionOf(args[i])
        if position then
            table.insert(vectors, { index = i, distance = (position - root.Position).Magnitude })
        end
    end
    print("[capture]", method, remote:GetFullName(), table.concat(described, " | "))

    -- Only a remote inside the gun is trusted as the shot.
    if #vectors == 0 or not remote:IsDescendantOf(gun) then return end

    table.sort(vectors, function(a, b) return a.distance < b.distance end)
    local targetIndex = vectors[#vectors].index
    local originIndex = nil
    if #vectors > 1 and vectors[1].distance < 10 then originIndex = vectors[1].index end

    local path, node = {}, remote
    while node ~= gun do
        table.insert(path, 1, node.Name)
        node = node.Parent
    end

    Config.FireShot = function(currentGun, origin, target)
        local current = currentGun
        for _, name in ipairs(path) do
            current = current and current:FindFirstChild(name)
        end
        if not current then
            warn("[auto shoot] captured remote not found on this gun")
            return
        end
        local call = table.pack(table.unpack(args, 1, args.n))
        if typeof(call[targetIndex]) == "CFrame" then
            call[targetIndex] = CFrame.new(target)
        else
            call[targetIndex] = target
        end
        if originIndex then
            if typeof(call[originIndex]) == "CFrame" then
                call[originIndex] = CFrame.lookAt(origin, target)
            else
                call[originIndex] = origin
            end
        end
        task.spawn(function()
            if method == "InvokeServer" then
                current:InvokeServer(table.unpack(call, 1, call.n))
            else
                current:FireServer(table.unpack(call, 1, call.n))
            end
        end)
    end
    Config.CanWallbang = originIndex ~= nil
    capturing = false
    State.ShootStatus = "shot captured" .. (originIndex and "" or " (no origin argument: no wallbang)")
    print("[capture]", State.ShootStatus)
end

local function startCapture()
    if not (hookmetamethod and getnamecallmethod) then
        return "executor lacks hookmetamethod"
    end
    if not shared_env.MM2HubHooked then
        local original
        local function handler(self, ...)
            local sink = shared_env.MM2HubSink
            if sink and not (checkcaller and checkcaller()) then
                -- Read the method before anything else can overwrite it.
                local method = getnamecallmethod()
                if (method == "FireServer" or method == "InvokeServer") and typeof(self) == "Instance" then
                    task.defer(sink, self, method, table.pack(...))
                end
            end
            return original(self, ...)
        end
        original = hookmetamethod(game, "__namecall", newcclosure and newcclosure(handler) or handler)
        shared_env.MM2HubHooked = true
    end
    shared_env.MM2HubSink = recordCall
    capturing = true
    return "now shoot once by hand"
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

-- Hop next to the murderer, shoot, hop back. Walls do not matter from there.
local function wallbangShot(gun)
    busy = true
    unhide()
    local character, _, root = characterOf(localPlayer)
    if not root then busy = false return end
    local back = root.CFrame
    local wasVisible = State.Window.Visible
    State.Window.Visible = false
    task.spawn(function()
        local ok, err = pcall(function()
            local _, position, targetRoot = murdererAim()
            if not position then return end
            teleport(targetRoot.CFrame * CFrame.new(0, 0, Config.WallbangDistance))
            task.wait(Config.ReplicateDelay)
            _, position = murdererAim()
            if not alive or not position or gun.Parent ~= character then return end
            if Config.FireShot then
                local head = character:FindFirstChild("Head")
                if head then Config.FireShot(gun, head.Position, position) end
                setShootStatus("wallbang: sent captured shot")
            else
                setShootStatus("wallbang clicked: " .. clickAt(gun, position))
            end
            task.wait(Config.ReplicateDelay)
        end)
        if not ok then warn("[wallbang]", err) end
        if alive and root.Parent then teleport(back) end
        if alive then State.Window.Visible = wasVisible end
        busy = false
    end)
end

local function autoShoot()
    if busy or flinging then return end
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

    if shouldHide() or realCFrame then
        -- Show the server our real position briefly, then shoot on a later tick.
        expose(Config.ShotExposeTime)
        lastShot = os.clock() - Config.ShotCooldown + 0.15
        return setShootStatus("un-hiding to shoot")
    end

    local visible, blocker = hasLineOfSight(targetCharacter, position)
    if not visible then
        if State.Wallbang then
            lastShot = os.clock()
            return wallbangShot(gun)
        end
        return setShootStatus("blocked by " .. blocker)
    end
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

---------------------------------------------------------------- murderer

local function killAllPass()
    local character, humanoid, root = characterOf(localPlayer)
    local knife = findTool(localPlayer, Config.Names.Knife)
    if not character or not knife then return end
    busy = true
    unhide()
    local back = root.CFrame
    local wasVisible = State.Window.Visible
    State.Window.Visible = false

    local ok, err = pcall(function()
        for _, player in ipairs(Players:GetPlayers()) do
            local started = os.clock()
            while alive and State.KillAll and player ~= localPlayer
                and os.clock() - started < Config.KillTimePerTarget do
                local _, _, targetRoot = characterOf(player)
                if not targetRoot or not root.Parent or humanoid.Health <= 0 then break end
                if knife.Parent ~= character then humanoid:EquipTool(knife) end
                teleport(targetRoot.CFrame * CFrame.new(0, 0, 2))
                task.wait(Config.ReplicateDelay)
                if not targetRoot.Parent then break end
                clickAt(knife, targetRoot.Position)
                local handle = knife:FindFirstChild("Handle")
                if handle and firetouchinterest then
                    firetouchinterest(handle, targetRoot, 0)
                    firetouchinterest(handle, targetRoot, 1)
                end
                task.wait(0.15)
            end
        end
    end)
    if not ok then warn("[kill all]", err) end
    if alive and root.Parent then teleport(back) end
    if alive then State.Window.Visible = wasVisible end
    busy = false
end

task.spawn(function()
    while alive do
        if State.KillAll and not busy and not flinging then killAllPass() end
        task.wait(1)
    end
end)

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
restoreCollisionNow = restoreCollision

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
            button.Text = text .. ": capture a shot first"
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
addToggle(aim, "Wallbang (auto shoot)", "Wallbang")
addToggle(aim, "Kill all (when murderer)", "KillAll")
local captureButton
captureButton = addButton(aim, "Capture shot (then shoot once)", function()
    captureButton.Text = "Capture: " .. startCapture()
end)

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
addToggle(general, "Fly (WASD, Space, LCtrl)", "Fly", function(on)
    if not on then stopFly() end
end)
addToggle(general, "Invisible", "Invisible", function(on)
    if not on then unhide() end
end)
addToggle(general, "Invincibility (hide near murderer)", "Invincible", function(on)
    if not on then unhide() end
end)

addButton(misc, "Fling murderer", function() fling("Murderer") end)
addButton(misc, "Fling sheriff / hero", function() fling("Sheriff") end)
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
    RunService:UnbindFromRenderStep("MM2HubUnhide")
    capturing = false
    shared_env.MM2HubSink = nil
    unhide()
    stopFly()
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

connect(RunService.Heartbeat, function()
    updateFly()
    if not shouldHide() then return unhide() end
    local _, _, root = characterOf(localPlayer)
    if not root then
        realCFrame = nil
        return
    end
    realCFrame = realCFrame or root.CFrame
    root.CFrame = realCFrame - Vector3.new(0, Config.HideDepth, 0)
end)

-- Put the character back before physics and camera run on this client.
RunService:BindToRenderStep("MM2HubUnhide", Enum.RenderPriority.First.Value, function()
    local _, _, root = characterOf(localPlayer)
    if realCFrame and root then root.CFrame = realCFrame end
    realCFrame = nil
end)

connect(RunService.Stepped, function()
    if not State.Noclip or flinging then return end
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
