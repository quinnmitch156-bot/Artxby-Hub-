
--[[
    ARTXYB HUB
    MM2 ADMIN EDITION
    LocalScript - StarterPlayerScripts
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- SETTINGS

local Settings = {
    PlayerESP = false,
    NameESP = false,
    DistanceESP = false,
    AutoShootMurderer = false,
    Wallbang = false,
    FOV = false,
    AutoPickupGun = false,
    GunNotifications = true
}

local RoleColors = {
    Sheriff = Color3.fromRGB(0, 110, 255),
    Murderer = Color3.fromRGB(255, 0, 0),
    Innocent = Color3.fromRGB(0, 255, 60)
}

local PURPLE = Color3.fromRGB(145, 85, 255)
local DARK = Color3.fromRGB(17, 16, 23)
local PANEL = Color3.fromRGB(27, 25, 36)
local BUTTON = Color3.fromRGB(42, 37, 54)
local WHITE = Color3.fromRGB(245, 240, 255)

-- GUI

local Old = PlayerGui:FindFirstChild("ArtxybHub")
if Old then
    Old:Destroy()
end

local GUI = Instance.new("ScreenGui")
GUI.Name = "ArtxybHub"
GUI.ResetOnSpawn = false
GUI.IgnoreGuiInset = true
GUI.DisplayOrder = 100
GUI.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(520, 370)
Main.Position = UDim2.new(0.5, -260, 0.5, -185)
Main.BackgroundColor3 = DARK
Main.BorderSizePixel = 0
Main.Parent = GUI

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 13)

local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Color = PURPLE
MainStroke.Thickness = 1.5

-- HEADER

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 55)
Header.BackgroundColor3 = PANEL
Header.BorderSizePixel = 0
Header.Parent = Main

Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(1, -70, 1, 0)
Logo.Position = UDim2.fromOffset(15, 0)
Logo.BackgroundTransparency = 1
Logo.Text = "ARTXYB HUB"
Logo.TextColor3 = PURPLE
Logo.TextSize = 20
Logo.Font = Enum.Font.GothamBold
Logo.TextXAlignment = Enum.TextXAlignment.Left
Logo.Parent = Header

local Close = Instance.new("TextButton")
Close.Size = UDim2.fromOffset(35, 35)
Close.Position = UDim2.new(1, -45, 0, 10)
Close.BackgroundColor3 = Color3.fromRGB(75, 35, 65)
Close.Text = "X"
Close.TextColor3 = WHITE
Close.Font = Enum.Font.GothamBold
Close.TextSize = 15
Close.Parent = Header

Instance.new("UICorner", Close).CornerRadius = UDim.new(0, 8)

-- FLOATING ICON

local Floating = Instance.new("TextButton")
Floating.Name = "ReopenHub"
Floating.Size = UDim2.fromOffset(55, 55)
Floating.Position = UDim2.new(0, 20, 0.5, -25)
Floating.BackgroundColor3 = Color3.fromRGB(48, 30, 75)
Floating.Text = "A"
Floating.TextColor3 = WHITE
Floating.TextSize = 25
Floating.Font = Enum.Font.GothamBold
Floating.Visible = false
Floating.Parent = GUI

Instance.new("UICorner", Floating).CornerRadius = UDim.new(0, 13)

local FloatingStroke = Instance.new("UIStroke", Floating)
FloatingStroke.Color = PURPLE
FloatingStroke.Thickness = 2

-- DRAGGING

local function MakeDraggable(object, handle)
    local dragging = false
    local dragStart
    local startPosition
    local activeInput

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            dragStart = input.Position
            startPosition = object.Position
            activeInput = input
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then

            local delta = input.Position - dragStart

            object.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input == activeInput
        or input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

            dragging = false
            activeInput = nil
        end
    end)
end

MakeDraggable(Main, Header)
MakeDraggable(Floating, Floating)

Close.MouseButton1Click:Connect(function()
    Main.Visible = false
    Floating.Visible = true
end)

Floating.MouseButton1Click:Connect(function()
    Main.Visible = true
    Floating.Visible = false
end)

-- SIDEBAR

local Sidebar = Instance.new("Frame")
Sidebar.Position = UDim2.fromOffset(10, 65)
Sidebar.Size = UDim2.fromOffset(125, 295)
Sidebar.BackgroundColor3 = PANEL
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 9)

local SideLayout = Instance.new("UIListLayout")
SideLayout.Padding = UDim.new(0, 9)
SideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
SideLayout.Parent = Sidebar

local SidePadding = Instance.new("UIPadding")
SidePadding.PaddingTop = UDim.new(0, 12)
SidePadding.Parent = Sidebar

-- CONTENT

local Content = Instance.new("ScrollingFrame")
Content.Position = UDim2.fromOffset(145, 65)
Content.Size = UDim2.fromOffset(365, 295)
Content.BackgroundTransparency = 1
Content.BorderSizePixel = 0
Content.ScrollBarThickness = 3
Content.AutomaticCanvasSize = Enum.AutomaticSize.Y
Content.CanvasSize = UDim2.new()
Content.Parent = Main

local ContentLayout = Instance.new("UIListLayout")
ContentLayout.Padding = UDim.new(0, 9)
ContentLayout.Parent = Content

local ContentPadding = Instance.new("UIPadding")
ContentPadding.PaddingTop = UDim.new(0, 5)
ContentPadding.PaddingLeft = UDim.new(0, 5)
ContentPadding.PaddingRight = UDim.new(0, 5)
ContentPadding.Parent = Content

local function ClearContent()
    for _, child in ipairs(Content:GetChildren()) do
        if child:IsA("GuiObject")
        and child ~= ContentLayout
        and child ~= ContentPadding then
            child:Destroy()
        end
    end
end

local function CreateLabel(text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 32)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = PURPLE
    label.TextSize = 13
    label.Font = Enum.Font.GothamBold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = Content
    return label
end

local function CreateInfo(text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 38)
    label.BackgroundColor3 = PANEL
    label.Text = text
    label.TextColor3 = WHITE
    label.TextSize = 11
    label.Font = Enum.Font.Gotham
    label.Parent = Content

    Instance.new("UICorner", label).CornerRadius = UDim.new(0, 7)
end

-- ESP SYSTEM

local Highlights = {}
local RoleLabels = {}

local function GetRole(target)
    local role = target:GetAttribute("Role")

    if not role then
        local stats = target:FindFirstChild("leaderstats")
        local roleValue = stats and stats:FindFirstChild("Role")

        if roleValue then
            role = roleValue.Value
        end
    end

    if not role and target.Character then
        role = target.Character:GetAttribute("Role")
    end

    if typeof(role) ~= "string" then
        return "Innocent"
    end

    role = role:lower()

    if role == "sheriff" then
        return "Sheriff"
    elseif role == "murderer" then
        return "Murderer"
    end

    return "Innocent"
end

local function RemoveESP(target)
    if Highlights[target] then
        Highlights[target]:Destroy()
        Highlights[target] = nil
    end

    if RoleLabels[target] then
        RoleLabels[target]:Destroy()
        RoleLabels[target] = nil
    end
end

local function ApplyESP(target)
    if target == Player then return end

    RemoveESP(target)

    if not Settings.PlayerESP then return end

    local character = target.Character
    if not character then return end

    local role = GetRole(target)
    local color = RoleColors[role]

    if not color then return end

    local highlight = Instance.new("Highlight")
    highlight.Name = "ArtxybRoleESP"
    highlight.Adornee = character
    highlight.FillColor = color
    highlight.OutlineColor = color
    highlight.FillTransparency = 0
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = character

    Highlights[target] = highlight

    if Settings.NameESP or Settings.DistanceESP then
        local head = character:FindFirstChild("Head")

        if head then
            local billboard = Instance.new("BillboardGui")
            billboard.Name = "ArtxybRoleLabel"
            billboard.Adornee = head
            billboard.Size = UDim2.fromOffset(180, 35)
            billboard.StudsOffset = Vector3.new(0, 2.5, 0)
            billboard.AlwaysOnTop = true
            billboard.Parent = character

            local text = Instance.new("TextLabel")
            text.Size = UDim2.fromScale(1, 1)
            text.BackgroundTransparency = 1
            text.TextColor3 = color
            text.TextStrokeTransparency = 0
            text.Font = Enum.Font.GothamBold
            text.TextSize = 13
            text.Parent = billboard

            local distance = ""

            if Settings.DistanceESP then
                local myCharacter = Player.Character
                local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")
                local theirRoot = character:FindFirstChild("HumanoidRootPart")

                if myRoot and theirRoot then
                    distance = " | " .. math.floor(
                        (myRoot.Position - theirRoot.Position).Magnitude
                    ) .. " studs"
                end
            end

            local playerName = Settings.NameESP and target.Name or role

            text.Text = playerName .. distance

            RoleLabels[target] = billboard
        end
    end
end

local function UpdateESP()
    for _, target in ipairs(Players:GetPlayers()) do
        ApplyESP(target)
    end
end

local function SetPlayerESP(enabled)
    Settings.PlayerESP = enabled

    if enabled then
        UpdateESP()
    else
        for target in pairs(Highlights) do
            RemoveESP(target)
        end
    end
end

Players.PlayerAdded:Connect(function(target)
    target.CharacterAdded:Connect(function()
        task.wait(0.5)
        ApplyESP(target)
    end)
end)

Players.PlayerRemoving:Connect(RemoveESP)

for _, target in ipairs(Players:GetPlayers()) do
    target.CharacterAdded:Connect(function()
        task.wait(0.5)
        ApplyESP(target)
    end)
end

-- ROLE REFRESH

task.spawn(function()
    while GUI.Parent do
        if Settings.PlayerESP then
            UpdateESP()
        end

        task.wait(1)
    end
end)

-- TOGGLE CREATION

local function CreateToggle(name, setting, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 40)
    button.BackgroundColor3 = BUTTON
    button.TextColor3 = WHITE
    button.TextSize = 13
    button.Font = Enum.Font.GothamMedium
    button.Parent = Content

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    local function Refresh()
        button.Text = name .. "     " ..
            (Settings[setting] and "[ ON ]" or "[ OFF ]")

        button.BackgroundColor3 = Settings[setting]
            and Color3.fromRGB(75, 43, 115)
            or BUTTON
    end

    button.MouseButton1Click:Connect(function()
        Settings[setting] = not Settings[setting]

        Refresh()

        if callback then
            callback(Settings[setting])
        end
    end)

    Refresh()
    return button
end

-- PLAYER TAB

local function ShowPlayer()
    ClearContent()
    CreateLabel("PLAYER SETTINGS")

    CreateToggle("Player ESP", "PlayerESP", SetPlayerESP)

    CreateToggle("Name ESP", "NameESP", function()
        UpdateESP()
    end)

    CreateToggle("Distance ESP", "DistanceESP", function()
        UpdateESP()
    end)

    CreateInfo("BLUE = SHERIFF")
    CreateInfo("RED = MURDERER")
    CreateInfo("GREEN = INNOCENT")
end

-- COMBAT TAB

local function ShowCombat()
    ClearContent()
    CreateLabel("COMBAT SETTINGS")

    CreateToggle("Auto Shoot Murderer", "AutoShootMurderer")
    CreateToggle("Wallbang", "Wallbang")
    CreateToggle("FOV Circle", "FOV")

    CreateInfo("Combat switches are UI controls.")
    CreateInfo("Connect them to your own game's authorised combat system.")
end

-- GUN TAB

local function ShowGun()
    ClearContent()
    CreateLabel("GUN SETTINGS")

    CreateToggle("Auto Pickup Gun", "AutoPickupGun")
    CreateToggle("Gun Notifications", "GunNotifications")

    CreateInfo("Gun pickup integration requires your game's pickup system.")
end

-- SETTINGS TAB

local function ShowSettings()
    ClearContent()
    CreateLabel("HUB SETTINGS")

    CreateInfo("ARTXYB HUB | MM2 ADMIN EDITION")
    CreateInfo("RightShift: Hide / Show")
    CreateInfo("X: Minimise")
    CreateInfo("A: Reopen")

    local reset = Instance.new("TextButton")
    reset.Size = UDim2.new(1, -10, 0, 40)
    reset.BackgroundColor3 = Color3.fromRGB(80, 40, 55)
    reset.Text = "RESET ALL TOGGLES"
    reset.TextColor3 = WHITE
    reset.Font = Enum.Font.GothamBold
    reset.TextSize = 12
    reset.Parent = Content

    Instance.new("UICorner", reset).CornerRadius = UDim.new(0, 7)

    reset.MouseButton1Click:Connect(function()
        for key in pairs(Settings) do
            Settings[key] = false
        end

        UpdateESP()
        ShowSettings()
    end)
end

-- TABS

local function CreateTab(name, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(110, 39)
    button.BackgroundColor3 = BUTTON
    button.Text = name
    button.TextColor3 = WHITE
    button.TextSize = 12
    button.Font = Enum.Font.GothamBold
    button.Parent = Sidebar

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        for _, item in ipairs(Sidebar:GetChildren()) do
            if item:IsA("TextButton") then
                item.BackgroundColor3 = BUTTON
            end
        end

        button.BackgroundColor3 = Color3.fromRGB(85, 48, 135)
        callback()
    end)

    return button
end

local PlayerTab = CreateTab("PLAYER", ShowPlayer)
CreateTab("COMBAT", ShowCombat)
CreateTab("GUN", ShowGun)
CreateTab("SETTINGS", ShowSettings)

PlayerTab.BackgroundColor3 = Color3.fromRGB(85, 48, 135)

ShowPlayer()

-- KEYBOARD SHORTCUT

UIS.InputBegan:Connect(function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.RightShift then
        Main.Visible = not Main.Visible
        Floating.Visible = not Main.Visible
    end
end)

print("ARTXYB HUB LOADED")
