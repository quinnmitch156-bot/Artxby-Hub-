--[[
    MM2 hub. Run as one client script.
    Object names in Config.Names are UNCONFIRMED. Check them with Settings > Dump names.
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
    DodgeRadius = 25,        -- studs, evade triggers inside this, untuned
    PickupRadius = 8,        -- studs from the dropped gun where hiding and evading pause
    ShotExposeTime = 0.3,    -- seconds un-hidden around a shot, untuned
    FlingSeconds = 4,
    FlingPower = 100000,     -- velocity sent to others during a fling, untuned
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
local evadePausedUntil = 0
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
    evadePausedUntil = os.clock() + 1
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

local function nearDrop()
    local part = dropPart()
    local _, _, root = characterOf(localPlayer)
    if not part or not root then return false end
    local position = realCFrame and realCFrame.Position or root.Position
    return (part.Position - position).Magnitude <= Config.PickupRadius
end

local function shouldHide()
    if flinging or busy or os.clock() < exposedUntil then return false end
    return State.Invisible == true and not nearDrop()
end

-- Real movement, so the server agrees: jump to whoever is farthest from the murderer.
local function evade()
    if flinging or busy or os.clock() < evadePausedUntil or nearDrop() then return end
    if roleOf(localPlayer) == "Murderer" then return end
    local murderer = playerWithRole("Murderer")
    local _, _, mine = characterOf(localPlayer)
    if not murderer or not mine then return end
    local _, _, theirs = characterOf(murderer)
    if not theirs or (theirs.Position - mine.Position).Magnitude > Config.DodgeRadius then return end

    local best, bestDistance = nil, Config.DodgeRadius
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer and player ~= murderer then
            local _, _, root = characterOf(player)
            local distance = root and (root.Position - theirs.Position).Magnitude
            if distance and distance > bestDistance then
                best, bestDistance = root, distance
            end
        end
    end
    if best then
        teleport(best.CFrame * CFrame.new(0, 0, 3))
    else
        teleport(mine.CFrame + Vector3.new(0, 40, 0))
    end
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

local function collisionNote(mine, theirs)
    local ok, collide = pcall(function()
        return game:GetService("PhysicsService"):CollisionGroupsAreCollidable(mine.CollisionGroup, theirs.CollisionGroup)
    end)
    if ok and not collide then return "player collision is OFF (" .. mine.CollisionGroup .. "), fling cannot work" end
    if not theirs.CanCollide then return "target root has CanCollide off" end
    return nil
end

local function fling(who)
    if flinging or busy then return end
    local target = who
    if type(who) == "string" then target = playerWithRole(who) end
    local character, humanoid, root = characterOf(localPlayer)
    if not target or not root or not characterOf(target) then
        State.FlingStatus = type(who) == "string" and ("no " .. who .. " found") or "that player is not alive"
        return
    end
    unhide()
    flinging = true
    stopFly()
    restoreCollisionNow()
    local back = root.CFrame
    task.spawn(function()
        local peak, startPosition, moved, note = 0, nil, 0, nil
        local oldProperties = root.CustomPhysicalProperties
        local ok, err = pcall(function()
            root.CustomPhysicalProperties = PhysicalProperties.new(100, 0.3, 0.5)
            humanoid:ChangeState(Enum.HumanoidStateType.Physics)
            local started, spin = os.clock(), 0
            while alive and os.clock() - started < Config.FlingSeconds do
                local _, _, theirs = characterOf(target)
                if not theirs or not root.Parent or humanoid.Health <= 0 then break end
                startPosition = startPosition or theirs.Position
                note = note or collisionNote(root, theirs)
                moved = (theirs.Position - startPosition).Magnitude
                peak = math.max(peak, theirs.AssemblyLinearVelocity.Magnitude)
                if moved > 500 then break end

                -- After physics: this state is what gets sent to other clients.
                spin = spin + 1
                local offset = Vector3.new(math.cos(spin * 2), 0, math.sin(spin * 2)) * 0.5
                local lead = theirs.AssemblyLinearVelocity * Config.ShotLead
                root.CFrame = CFrame.new(theirs.Position + lead + offset) * CFrame.Angles(0, spin, 0)
                root.AssemblyLinearVelocity = Vector3.new(-offset.X, 1, -offset.Z).Unit * Config.FlingPower
                root.AssemblyAngularVelocity = Vector3.new(0, Config.FlingPower, 0)

                -- Before our next physics step: remove it so we do not launch ourselves.
                RunService.RenderStepped:Wait()
                if root.Parent then
                    root.AssemblyLinearVelocity = Vector3.zero
                end
                RunService.Heartbeat:Wait()
            end
        end)
        if not ok then warn("[fling]", err) end

        if root.Parent then
            root.CustomPhysicalProperties = oldProperties
            for _ = 1, 15 do
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
                character:PivotTo(back)
                RunService.Heartbeat:Wait()
            end
            humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
        State.FlingStatus = note or string.format("%s moved %d studs, peak speed %d", target.Name, moved, peak)
        print("[fling]", State.FlingStatus)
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
        return setShootStatus("click your gun to hold it")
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
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = localPlayer:WaitForChild("PlayerGui")

local function make(class, props, parent)
    local object = Instance.new(class)
    for key, value in pairs(props) do object[key] = value end
    object.Parent = parent
    return object
end

local TweenService = game:GetService("TweenService")
local function tween(object, props)
    TweenService:Create(object, TweenInfo.new(0.18, Enum.EasingStyle.Quad), props):Play()
end
local function round(object, radius)
    make("UICorner", { CornerRadius = UDim.new(0, radius) }, object)
end
local function outline(object, color, thickness)
    return make("UIStroke", { Color = color, Thickness = thickness, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, object)
end

local dark = Color3.fromRGB(14, 14, 20)
local card = Color3.fromRGB(28, 28, 40)
local white = Color3.new(1, 1, 1)
local grey = Color3.fromRGB(150, 150, 170)
local red = Color3.fromRGB(255, 65, 85)
local blue = Color3.fromRGB(65, 145, 255)
local purple = Color3.fromRGB(150, 100, 255)
local teal = Color3.fromRGB(40, 200, 170)
local gold = Color3.fromRGB(240, 180, 50)

local window = make("Frame", { Size = UDim2.fromOffset(500, 360), Position = UDim2.new(0.5, -250, 0.5, -180),
    BackgroundColor3 = dark, BorderSizePixel = 0, Active = true }, gui)
round(window, 14)
local border = outline(window, white, 2)
local borderGradient = make("UIGradient", { Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, red), ColorSequenceKeypoint.new(0.5, purple), ColorSequenceKeypoint.new(1, blue) }) }, border)
State.Window = window

local header = make("Frame", { Size = UDim2.new(1, 0, 0, 44), BackgroundTransparency = 1, Active = true }, window)
make("TextLabel", { Size = UDim2.new(1, -60, 1, 0), Position = UDim2.fromOffset(16, 0), BackgroundTransparency = 1,
    Text = "MURDER MYSTERY HUB", TextColor3 = white, Font = Enum.Font.GothamBlack, TextSize = 17,
    TextXAlignment = Enum.TextXAlignment.Left }, header)
local closeButton = make("TextButton", { Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -38, 0, 8),
    BackgroundColor3 = card, Text = "X", TextColor3 = white, Font = Enum.Font.GothamBold, TextSize = 13 }, header)
round(closeButton, 8)
connect(closeButton.Activated, function() window.Visible = false end)

local tabBar = make("Frame", { Size = UDim2.new(0, 122, 1, -54), Position = UDim2.fromOffset(10, 46),
    BackgroundTransparency = 1 }, window)
make("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, tabBar)

-- Dragging for mouse and touch. A press that barely moves counts as a click.
local function makeDraggable(handle, target, onClick)
    local active, startInput, startPosition, moved = nil, nil, nil, false
    connect(handle.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            active, startInput, startPosition, moved = input, input.Position, target.Position, false
        end
    end)
    connect(UserInputService.InputChanged, function(input)
        if not active then return end
        local matches = input == active
            or (active.UserInputType == Enum.UserInputType.MouseButton1 and input.UserInputType == Enum.UserInputType.MouseMovement)
        if not matches then return end
        local delta = input.Position - startInput
        if delta.Magnitude > 6 then moved = true end
        if moved then
            target.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X,
                startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
        end
    end)
    connect(UserInputService.InputEnded, function(input)
        if not active then return end
        if input == active or input.UserInputType == Enum.UserInputType.MouseButton1 then
            active = nil
            if not moved and onClick then onClick() end
        end
    end)
end

local openButton = make("TextButton", { Size = UDim2.fromOffset(54, 54), Position = UDim2.new(0, 12, 0.5, -27),
    BackgroundColor3 = white, Text = "", AutoButtonColor = false, Active = true }, gui)
-- Separate label: a UIGradient on the button would tint its own text.
make("TextLabel", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "MM2", TextColor3 = white,
    Font = Enum.Font.GothamBlack, TextSize = 15, TextStrokeTransparency = 0.4 }, openButton)
round(openButton, 14)
outline(openButton, white, 2)
make("UIGradient", { Color = ColorSequence.new(red, blue), Rotation = 45 }, openButton)

makeDraggable(header, window)
makeDraggable(openButton, openButton, function() window.Visible = not window.Visible end)

local pages = {}
local function selectTab(selected)
    for _, entry in ipairs(pages) do
        local on = entry == selected
        entry.page.Visible = on
        tween(entry.button, { BackgroundColor3 = on and entry.color or card })
    end
end

local function addTab(name, color)
    local page = make("ScrollingFrame", { Size = UDim2.new(1, -150, 1, -56), Position = UDim2.fromOffset(142, 46),
        BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ScrollBarThickness = 3,
        ScrollBarImageColor3 = color, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y }, window)
    make("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, page)
    local button = make("TextButton", { Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = card, BorderSizePixel = 0,
        Text = name, TextColor3 = white, Font = Enum.Font.GothamBold, TextSize = 13, AutoButtonColor = false,
        LayoutOrder = #pages + 1 }, tabBar)
    round(button, 9)
    local entry = { page = page, button = button, color = color }
    table.insert(pages, entry)
    connect(button.Activated, function() selectTab(entry) end)
    return { frame = page, color = color }
end

local function row(tab, class, text, height)
    local object = make(class, { Size = UDim2.new(1, -8, 0, height or 34), BackgroundColor3 = card, BorderSizePixel = 0,
        Text = text, TextColor3 = white, Font = Enum.Font.GothamMedium, TextSize = 13, TextWrapped = true,
        LayoutOrder = #tab.frame:GetChildren() }, tab.frame)
    round(object, 9)
    return object
end

local function addButton(tab, text, fn)
    local button = row(tab, "TextButton", text)
    outline(button, tab.color, 1)
    connect(button.Activated, fn)
    return button
end

local function addToggle(tab, text, key, onChange)
    local button = row(tab, "TextButton", text)
    button.TextXAlignment = Enum.TextXAlignment.Left
    make("UIPadding", { PaddingLeft = UDim.new(0, 12) }, button)
    local track = make("Frame", { Size = UDim2.fromOffset(36, 18), Position = UDim2.new(1, -46, 0.5, -9),
        BackgroundColor3 = dark, BorderSizePixel = 0 }, button)
    round(track, 9)
    local knob = make("Frame", { Size = UDim2.fromOffset(14, 14), Position = UDim2.fromOffset(2, 2),
        BackgroundColor3 = grey, BorderSizePixel = 0 }, track)
    round(knob, 7)
    connect(button.Activated, function()
        State[key] = not State[key]
        local on = State[key]
        tween(track, { BackgroundColor3 = on and tab.color or dark })
        tween(knob, { Position = UDim2.fromOffset(on and 20 or 2, 2), BackgroundColor3 = on and white or grey })
        if onChange then onChange(on) end
    end)
end

local home = addTab("Home", purple)
local murdererTab = addTab("Murderer", red)
local sheriffTab = addTab("Sheriff / Hero", blue)
local esp = addTab("ESP", teal)
local movement = addTab("Movement", gold)
local settings = addTab("Settings", grey)

local flingTab = addTab("Fling Player", Color3.fromRGB(255, 130, 60))
local playerButtons = {}
local function addPlayerButton(player)
    if player == localPlayer or playerButtons[player] then return end
    local button = row(flingTab, "TextButton", player.DisplayName .. "  (@" .. player.Name .. ")")
    outline(button, flingTab.color, 1)
    playerButtons[player] = button
    connect(button.Activated, function() fling(player) end)
end
for _, player in ipairs(Players:GetPlayers()) do addPlayerButton(player) end
connect(Players.PlayerAdded, addPlayerButton)
connect(Players.PlayerRemoving, function(player)
    if playerButtons[player] then
        playerButtons[player]:Destroy()
        playerButtons[player] = nil
    end
end)

local murdererLabel = row(home, "TextLabel", "Murderer: ?")
murdererLabel.TextColor3 = red
local sheriffLabel = row(home, "TextLabel", "Sheriff: ?")
sheriffLabel.TextColor3 = blue
local dropLabel = row(home, "TextLabel", "Gun drop: none")
local shootLabel = row(home, "TextLabel", "Auto shoot: off", 46)
local flingLabel = row(home, "TextLabel", "Fling: not used yet", 46)

addToggle(murdererTab, "Kill all", "KillAll")
addButton(murdererTab, "Fling sheriff / hero", function() fling("Sheriff") end)
addButton(murdererTab, "Teleport to sheriff / hero", function() teleportToRole("Sheriff") end)

addToggle(sheriffTab, "Auto shoot murderer", "AutoShoot")
addToggle(sheriffTab, "Wallbang", "Wallbang")
addToggle(sheriffTab, "Aim at murderer (hold RMB)", "AimAssist")
addToggle(sheriffTab, "Auto pickup gun", "AutoPickup")
local captureButton
captureButton = addButton(sheriffTab, "Capture shot (then shoot once)", function()
    captureButton.Text = "Capture: " .. startCapture()
end)
addButton(sheriffTab, "Fling murderer", function() fling("Murderer") end)
addButton(sheriffTab, "Teleport to murderer", function() teleportToRole("Murderer") end)
addButton(sheriffTab, "Teleport to dropped gun", function()
    local part = dropPart()
    if part then teleport(part.CFrame) end
end)

addToggle(esp, "Role ESP", "RoleEsp")
addToggle(esp, "Dropped gun ESP", "GunEsp")

addToggle(movement, "Walk speed " .. Config.WalkSpeed, "Speed", function(on)
    if not on then restoreSpeed() end
end)
addToggle(movement, "Jump power " .. Config.JumpPower, "Jump", function(on)
    if not on then restoreJump() end
end)
addToggle(movement, "Noclip", "Noclip", function(on)
    if not on then restoreCollision() end
end)
addToggle(movement, "Fly (WASD, Space, LCtrl)", "Fly", function(on)
    if not on then stopFly() end
end)
addToggle(movement, "Invisible", "Invisible", function(on)
    if not on then unhide() end
end)
addToggle(movement, "Anti-kill (auto evade)", "Invincible")
addButton(movement, "Save position", function()
    local _, _, root = characterOf(localPlayer)
    if root then savedCFrame = root.CFrame end
end)
addButton(movement, "Return to saved position", function()
    if savedCFrame then teleport(savedCFrame) end
end)

addButton(settings, "Dump names to console (F9)", function()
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
selectTab(pages[1])

connect(RunService.RenderStepped, function(dt)
    borderGradient.Rotation = (borderGradient.Rotation + dt * 60) % 360
end)
connect(UserInputService.InputBegan, function(input, processed)
    if not processed and input.KeyCode == Config.MenuKey then window.Visible = not window.Visible end
end)

---------------------------------------------------------------- trade guard (read-only)
-- Finds the trade window by the text visible in it, so no internal object names are needed.

local tradeTab = addTab("Trade Guard", Color3.fromRGB(90, 200, 90))
addToggle(tradeTab, "Trade Guard", "TradeGuard")
local tradeStatus = row(tradeTab, "TextLabel", "No trade open", 40)
local tradeNow = row(tradeTab, "TextLabel", "Their offer: -", 90)
local tradeLog = row(tradeTab, "TextLabel", "Log: empty", 150)
tradeLog.TextYAlignment = Enum.TextYAlignment.Top

local warning = make("TextLabel", { Size = UDim2.new(0, 460, 0, 60), Position = UDim2.new(0.5, -230, 0, 10),
    BackgroundColor3 = red, TextColor3 = white, Font = Enum.Font.GothamBlack, TextSize = 14,
    TextWrapped = true, Visible = false, ZIndex = 20 }, gui)
round(warning, 10)

local logLines = {}
local function addLog(text)
    table.insert(logLines, 1, os.date("%H:%M:%S") .. "  " .. text)
    if #logLines > 8 then table.remove(logLines) end
    tradeLog.Text = table.concat(logLines, "\n")
    print("[trade guard]", text)
end

local function cleanText(object)
    return (object.Text:gsub("<[^>]->", ""):gsub("^%s+", ""):gsub("%s+$", ""))
end

local function isShown(object)
    local node = object
    while node do
        if node:IsA("GuiObject") and not node.Visible then return false end
        if node:IsA("LayerCollector") then return node.Enabled end
        node = node.Parent
    end
    return false
end

local anchors = nil

local function anchorsValid()
    if not anchors then return false end
    for _, key in ipairs({ "yours", "theirs", "accept" }) do
        local object = anchors[key]
        if not object:IsDescendantOf(anchors.screen) or not isShown(object) then return false end
    end
    return true
end

local function findAnchors()
    for _, screen in ipairs(localPlayer.PlayerGui:GetChildren()) do
        if screen:IsA("ScreenGui") and screen ~= gui and screen.Enabled then
            local found = { screen = screen }
            for _, object in ipairs(screen:GetDescendants()) do
                if (object:IsA("TextLabel") or object:IsA("TextButton")) and isShown(object) then
                    local text = string.upper(cleanText(object))
                    if text == "YOUR OFFER" then found.yours = object
                    elseif text == "THEIR OFFER" then found.theirs = object
                    elseif text == "ACCEPT" then found.accept = object end
                end
            end
            if found.yours and found.theirs and found.accept then return found end
        end
    end
    return nil
end

-- Reads four slots between two heights. Returns one description per slot.
local function readRow(top, bottom, left, width)
    local slots = { {}, {}, {}, {} }
    for _, object in ipairs(anchors.screen:GetDescendants()) do
        local isText = object:IsA("TextLabel") or object:IsA("TextButton")
        local isImage = object:IsA("ImageLabel") or object:IsA("ImageButton")
        if (isText or isImage) and isShown(object) then
            local center = object.AbsolutePosition + object.AbsoluteSize / 2
            -- Anything wider than a slot is a banner or background, not an item.
            if center.Y > top and center.Y < bottom and center.X >= left and center.X < left + width
                and object.AbsoluteSize.X <= width / 4 * 1.15 then
                local value = nil
                if isText then
                    local text = cleanText(object)
                    if text ~= "" and not string.find(string.upper(text), "ACCEPT") then value = text end
                elseif object.Image ~= "" and object.ImageTransparency < 1 then
                    value = "img:" .. object.Image
                end
                if value then
                    local index = math.floor((center.X - left) / (width / 4)) + 1
                    table.insert(slots[index], value)
                end
            end
        end
    end
    local result = {}
    for i = 1, 4 do
        table.sort(slots[i])
        local names, images, count = {}, {}, ""
        for _, value in ipairs(slots[i]) do
            if string.sub(value, 1, 4) == "img:" then
                table.insert(images, value)
            elseif string.match(value, "^[xX]%d+$") then
                count = " " .. value
            else
                table.insert(names, value)
            end
        end
        local shown = #names > 0 and (table.concat(names, " ") .. (count ~= "" and count or " x1")) or "empty"
        result[i] = { text = shown, key = shown .. "|" .. table.concat(images, ",") }
    end
    return result
end

local function describe(offer)
    local parts = {}
    for i = 1, 4 do
        if offer[i].text ~= "empty" then table.insert(parts, offer[i].text) end
    end
    return #parts > 0 and table.concat(parts, ", ") or "nothing"
end

task.spawn(function()
    local previous, pending, changes = nil, nil, 0
    while alive do
        task.wait(0.2)
        local open = false
        if State.TradeGuard then
            if not anchorsValid() then anchors = findAnchors() end
            open = anchors ~= nil
        end

        if not open then
            if previous then addLog("trade closed, last seen: " .. describe(previous)) end
            previous, pending, changes = nil, nil, 0
            warning.Visible = false
            tradeStatus.Text = State.TradeGuard and "No trade open" or "Off"
            tradeNow.Text = "Their offer: -"
        else
            local yours, theirs, accept = anchors.yours, anchors.theirs, anchors.accept
            local left = theirs.AbsolutePosition.X - 6
            local width = 2 * (accept.AbsolutePosition.X + accept.AbsoluteSize.X / 2 - left)
            local top = theirs.AbsolutePosition.Y + theirs.AbsoluteSize.Y
            local offer = readRow(top, accept.AbsolutePosition.Y, left, width)
            local key = offer[1].key .. offer[2].key .. offer[3].key .. offer[4].key

            -- Require two identical reads so a half-drawn update is not reported.
            if pending == key then
                if not previous then
                    addLog("trade opened, their offer: " .. describe(offer))
                    previous = offer
                else
                    local differences = {}
                    for i = 1, 4 do
                        if previous[i].key ~= offer[i].key then
                            local after = offer[i].text
                            if after == previous[i].text then after = after .. " (picture changed)" end
                            table.insert(differences, "slot " .. i .. ": " .. previous[i].text .. " -> " .. after)
                        end
                    end
                    if #differences > 0 then
                        changes = changes + 1
                        local summary = table.concat(differences, "; ")
                        addLog("CHANGED " .. summary)
                        warning.Text = "THEIR OFFER CHANGED\n" .. summary
                        warning.Visible = true
                        previous = offer
                    end
                end
            end
            pending = key
            tradeStatus.Text = string.format("Trade open, their offer changed %d time(s)", changes)
            tradeStatus.TextColor3 = changes > 0 and red or white
            tradeNow.Text = "Their offer: " .. describe(offer)
        end
    end
end)

---------------------------------------------------------------- skin changer (visual, this client only)

local skinTab = addTab("Skins", Color3.fromRGB(230, 90, 200))
local styles = {
    { name = "Default" },
    { name = "Gold", color = Color3.fromRGB(255, 200, 40), material = Enum.Material.Metal },
    { name = "Neon red", color = red, material = Enum.Material.Neon },
    { name = "Ice", color = Color3.fromRGB(150, 220, 255), material = Enum.Material.Glass },
    { name = "Chroma", material = Enum.Material.Neon, chroma = true },
}
local skins = { Knife = { list = {}, index = 1 }, Gun = { list = {}, index = 1 } }
for _, entry in pairs(skins) do
    for _, style in ipairs(styles) do table.insert(entry.list, style) end
end
local worn = {} -- [tool] = { choice, model, hidden = { [part] = transparency } }

local function removeSkin(tool)
    local record = worn[tool]
    if not record then return end
    if record.model then record.model:Destroy() end
    for part, transparency in pairs(record.hidden) do
        if part.Parent then part.Transparency = transparency end
    end
    worn[tool] = nil
end

local function removeAllSkins()
    for tool in pairs(worn) do removeSkin(tool) end
end

-- A copy of a handle that can only be looked at.
local function cosmeticCopy(handle)
    local wasArchivable = handle.Archivable
    handle.Archivable = true
    local copy = handle:Clone()
    handle.Archivable = wasArchivable
    if not copy then return nil end
    for _, object in ipairs(copy:GetDescendants()) do
        if not (object:IsA("BasePart") or object:IsA("DataModelMesh") or object:IsA("SurfaceAppearance")
            or object:IsA("Decal") or object:IsA("WeldConstraint") or object:IsA("Weld")) then
            object:Destroy()
        end
    end
    local parts = { copy }
    for _, object in ipairs(copy:GetDescendants()) do
        if object:IsA("BasePart") then table.insert(parts, object) end
    end
    for _, part in ipairs(parts) do
        part.Anchored = false
        part.CanCollide = false
        part.CanTouch = false
        part.CanQuery = false
        part.Massless = true
    end
    return copy, parts
end

local function paint(parts, choice)
    if not choice.material then return end
    for _, part in ipairs(parts) do
        part.Material = choice.material
        if choice.color then part.Color = choice.color end
        if part:IsA("MeshPart") then part.TextureID = "" end
        for _, child in ipairs(part:GetChildren()) do
            if child:IsA("SpecialMesh") then child.TextureId = "" end
            if child:IsA("SurfaceAppearance") then child:Destroy() end
        end
    end
end

local function applySkin(tool, choice)
    if worn[tool] and worn[tool].choice == choice then return end
    removeSkin(tool)
    if choice.name == "Default" then return end
    local handle = tool:FindFirstChild("Handle")
    if not handle or not handle:IsA("BasePart") then return end
    local copy, parts = cosmeticCopy(choice.template or handle)
    if not copy then return end

    local hidden = {}
    for _, object in ipairs(tool:GetDescendants()) do
        if object:IsA("BasePart") then
            hidden[object] = object.Transparency
            object.Transparency = 1
        end
    end
    paint(parts, choice)
    copy.Name = "SkinCopy"
    copy.CFrame = handle.CFrame
    local weld = Instance.new("WeldConstraint")
    weld.Part0 = handle
    weld.Part1 = copy
    weld.Parent = copy
    copy.Parent = tool
    worn[tool] = { choice = choice, model = copy, hidden = hidden }
end

local skinStatus = row(skinTab, "TextLabel", "Skins change what you see. Others see your real weapon.", 46)
addToggle(skinTab, "Skin changer", "Skins", function(on)
    if not on then removeAllSkins() end
end)

local function addCycle(kind)
    local button
    button = addButton(skinTab, kind .. " skin: Default", function()
        local entry = skins[kind]
        entry.index = entry.index % #entry.list + 1
        button.Text = kind .. " skin: " .. entry.list[entry.index].name
    end)
end
addCycle("Knife")
addCycle("Gun")

-- Copies the look of weapons other players currently have.
addButton(skinTab, "Copy players' weapon skins", function()
    local added = 0
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer then
            for kind, entry in pairs(skins) do
                local tool = findTool(player, Config.Names[kind])
                local handle = tool and tool:FindFirstChild("Handle")
                if handle and handle:IsA("BasePart") then
                    local name = "from " .. player.Name
                    local known = false
                    for _, choice in ipairs(entry.list) do
                        if choice.name == name then known = true end
                    end
                    local template = not known and cosmeticCopy(handle)
                    if template then
                        table.insert(entry.list, { name = name, template = template })
                        added = added + 1
                    end
                end
            end
        end
    end
    skinStatus.Text = "Copied " .. added .. " new skin(s). Tap Knife or Gun skin to pick."
end)

task.spawn(function()
    while alive do
        if State.Skins then
            for tool in pairs(worn) do
                if not tool.Parent then removeSkin(tool) end
            end
            for kind, entry in pairs(skins) do
                local tool = findTool(localPlayer, Config.Names[kind])
                if tool then applySkin(tool, entry.list[entry.index]) end
            end
        end
        task.wait(0.3)
    end
    removeAllSkins()
end)

connect(RunService.Heartbeat, function()
    for _, record in pairs(worn) do
        if record.choice.chroma and record.model then
            local color = Color3.fromHSV(os.clock() * 0.25 % 1, 0.9, 1)
            record.model.Color = color
            for _, object in ipairs(record.model:GetDescendants()) do
                if object:IsA("BasePart") then object.Color = color end
            end
        end
    end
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
    flingLabel.Text = "Fling: " .. (flinging and "running" or State.FlingStatus or "not used yet")
    updateEsp()
    if State.Invincible then evade() end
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
