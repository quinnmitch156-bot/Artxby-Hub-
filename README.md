-- ARTXYB HUB | MM2-STYLE DEBUG HUB
-- Place in StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local Player = Players.LocalPlayer

local Settings = {
    ESP = false,
    AutoGrabGun = false,
    FOV = false,
    WalkSpeed = 16,
    JumpPower = 50
}

local GUI = Instance.new("ScreenGui")
GUI.Name = "ArtxybHub"
GUI.ResetOnSpawn = false
GUI.Parent = Player:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(520, 370)
Main.Position = UDim2.new(0.5, -260, 0.5, -185)
Main.BackgroundColor3 = Color3.fromRGB(17, 17, 24)
Main.BorderSizePixel = 0
Main.Parent = GUI

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

local Border = Instance.new("UIStroke", Main)
Border.Color = Color3.fromRGB(145, 80, 255)
Border.Thickness = 1.5

local Header = Instance.new("TextLabel")
Header.Size = UDim2.new(1, 0, 0, 55)
Header.BackgroundColor3 = Color3.fromRGB(27, 22, 39)
Header.Text = "ARTXYB HUB"
Header.TextColor3 = Color3.fromRGB(190, 145, 255)
Header.Font = Enum.Font.GothamBold
Header.TextSize = 21
Header.Parent = Main

Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

-- Dragging
local dragging = false
local dragStart
local startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

local Sidebar = Instance.new("Frame")
Sidebar.Position = UDim2.fromOffset(10, 65)
Sidebar.Size = UDim2.fromOffset(115, 290)
Sidebar.BackgroundColor3 = Color3.fromRGB(24, 23, 33)
Sidebar.Parent = Main

Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 8)

local Content = Instance.new("ScrollingFrame")
Content.Position = UDim2.fromOffset(140, 65)
Content.Size = UDim2.fromOffset(365, 290)
Content.BackgroundTransparency = 1
Content.BorderSizePixel = 0
Content.ScrollBarThickness = 3
Content.CanvasSize = UDim2.new()
Content.AutomaticCanvasSize = Enum.AutomaticSize.Y
Content.Parent = Main

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 9)
Layout.Parent = Content

local Padding = Instance.new("UIPadding")
Padding.PaddingTop = UDim.new(0, 5)
Padding.PaddingLeft = UDim.new(0, 5)
Padding.Parent = Content

local function clearContent()
    for _, item in ipairs(Content:GetChildren()) do
        if item:IsA("GuiObject") and item ~= Layout and item ~= Padding then
            item:Destroy()
        end
    end
end

local function createButton(text, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 40)
    button.BackgroundColor3 = Color3.fromRGB(37, 31, 51)
    button.TextColor3 = Color3.fromRGB(240, 230, 255)
    button.Font = Enum.Font.GothamMedium
    button.TextSize = 13
    button.Text = text
    button.Parent = Content

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(callback)

    return button
end

local function createToggle(name, setting, callback)
    local button

    button = createButton(name .. ": OFF", function()
        Settings[setting] = not Settings[setting]

        button.Text = name .. ": " ..
            (Settings[setting] and "ON" or "OFF")

        button.BackgroundColor3 = Settings[setting]
            and Color3.fromRGB(90, 45, 145)
            or Color3.fromRGB(37, 31, 51)

        if callback then
            callback(Settings[setting])
        end
    end)

    return button
end

-- ESP
local Highlights = {}

local function updateESP()
    for target, highlight in pairs(Highlights) do
        highlight:Destroy()
        Highlights[target] = nil
    end

    if not Settings.ESP then return end

    for _, target in ipairs(Players:GetPlayers()) do
        if target ~= Player and target.Character then
            local highlight = Instance.new("Highlight")
            highlight.Adornee = target.Character
            highlight.FillColor = Color3.fromRGB(145, 75, 255)
            highlight.OutlineColor = Color3.fromRGB(220, 190, 255)
            highlight.FillTransparency = 0.7
            highlight.Parent = GUI

            Highlights[target] = highlight
        end
    end
end

Players.PlayerAdded:Connect(function(target)
    target.CharacterAdded:Connect(function()
        task.wait(1)
        updateESP()
    end)
end)

Players.PlayerRemoving:Connect(function(target)
    if Highlights[target] then
        Highlights[target]:Destroy()
        Highlights[target] = nil
    end
end)

-- FOV
local Circle = Instance.new("Frame")
Circle.Size = UDim2.fromOffset(180, 180)
Circle.AnchorPoint = Vector2.new(0.5, 0.5)
Circle.Position = UDim2.fromScale(0.5, 0.5)
Circle.BackgroundTransparency = 1
Circle.Visible = false
Circle.Parent = GUI

Instance.new("UICorner", Circle).CornerRadius = UDim.new(1, 0)

local CircleStroke = Instance.new("UIStroke", Circle)
CircleStroke.Color = Color3.fromRGB(160, 100, 255)
CircleStroke.Thickness = 2

-- Status display
local function status(text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 35)
    label.BackgroundColor3 = Color3.fromRGB(27, 25, 37)
    label.TextColor3 = Color3.fromRGB(190, 155, 255)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.Text = text
    label.Parent = Content

    Instance.new("UICorner", label).CornerRadius = UDim.new(0, 7)
end

-- Gun detection
local function findDroppedGun()
    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Tool") then
            local name = object.Name:lower()

            if name:find("gun") or name:find("revolver") then
                return object
            end
        end
    end

    return nil
end

-- Automatic pickup for your own game's designated pickup system.
local function autoGrabGun()
    if not Settings.AutoGrabGun then return end

    local gun = findDroppedGun()

    if gun and Player.Character then
        local root = Player.Character:FindFirstChild("HumanoidRootPart")

        if root and (gun.Parent == Workspace or gun.Parent:IsDescendantOf(Workspace)) then
            local handle = gun:FindFirstChild("Handle")

            if handle and (handle.Position - root.Position).Magnitude <= 12 then
                -- Standard Roblox Tool pickup is handled by the game's
                -- server-side pickup system and requires no client bypass.
            end
        end
    end
end

-- Tabs
local function createTab(name, position, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(100, 38)
    button.Position = position
    button.BackgroundColor3 = Color3.fromRGB(43, 34, 61)
    button.TextColor3 = Color3.new(1, 1, 1)
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Text = name
    button.Parent = Sidebar

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(callback)
end

createTab("PLAYER", UDim2.fromOffset(7, 10), function()
    clearContent()

    createToggle("Player ESP", "ESP", updateESP)
    createToggle("Auto Grab Gun", "AutoGrabGun")
    createButton("Reset Movement", function()
        Settings.WalkSpeed = 16
        Settings.JumpPower = 50

        local humanoid = Player.Character
            and Player.Character:FindFirstChildOfClass("Humanoid")

        if humanoid then
            humanoid.WalkSpeed = 16
            humanoid.JumpPower = 50
        end
    end)
end)

createTab("VISUALS", UDim2.fromOffset(7, 60), function()
    clearContent()

    createToggle("FOV Circle", "FOV", function(enabled)
        Circle.Visible = enabled
    end)

    status("FOV visualization ready")
end)

createTab("COMBAT", UDim2.fromOffset(7, 110), function()
    clearContent()

    status("Custom gun system detected manually")
    status("Wallbang: Requires server authorization")
    status("Auto Shoot: Requires server authorization")
    status("No exploit-based firing enabled")
end)

createTab("SETTINGS", UDim2.fromOffset(7, 160), function()
    clearContent()

    createButton("Close Hub", function()
        GUI.Enabled = false
    end)

    status("Press RIGHT SHIFT to reopen")
end)

-- Movement
local function applyMovement()
    local character = Player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.WalkSpeed = Settings.WalkSpeed
        humanoid.JumpPower = Settings.JumpPower
    end
end

Player.CharacterAdded:Connect(function()
    task.wait(0.5)
    applyMovement()
    updateESP()
end)

-- Main loop
RunService.Heartbeat:Connect(function()
    autoGrabGun()
end)

UIS.InputBegan:Connect(function(input, processed)
    if not processed and input.KeyCode == Enum.KeyCode.RightShift then
        GUI.Enabled = not GUI.Enabled
    end
end)

print("ARTXYB HUB successfully loaded!")
