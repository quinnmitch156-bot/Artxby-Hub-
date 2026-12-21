
-- ARTXYB HUB | MM2 ADMIN EDITION
-- LocalScript
-- Place inside StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local SETTINGS_KEY = "ArtxybHub_Settings"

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

-- UI state is retained while the LocalScript runs.
-- Persistent local storage is not available to ordinary Roblox LocalScripts.

local GUI = Instance.new("ScreenGui")
GUI.Name = "ArtxybHub"
GUI.ResetOnSpawn = false
GUI.IgnoreGuiInset = true
GUI.DisplayOrder = 100
GUI.Parent = PlayerGui

local Purple = Color3.fromRGB(145, 85, 255)
local Dark = Color3.fromRGB(17, 16, 23)
local Panel = Color3.fromRGB(27, 25, 36)
local ButtonColor = Color3.fromRGB(42, 37, 54)
local White = Color3.fromRGB(245, 240, 255)

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(520, 370)
Main.Position = UDim2.new(0.5, -260, 0.5, -185)
Main.BackgroundColor3 = Dark
Main.BorderSizePixel = 0
Main.Parent = GUI

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 13)

local Border = Instance.new("UIStroke", Main)
Border.Color = Purple
Border.Thickness = 1.5

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 55)
Header.BackgroundColor3 = Panel
Header.BorderSizePixel = 0
Header.Parent = Main

Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(1, -75, 1, 0)
Logo.Position = UDim2.fromOffset(15, 0)
Logo.BackgroundTransparency = 1
Logo.Text = "ARTXYB HUB"
Logo.TextColor3 = Purple
Logo.TextSize = 20
Logo.Font = Enum.Font.GothamBold
Logo.TextXAlignment = Enum.TextXAlignment.Left
Logo.Parent = Header

local Close = Instance.new("TextButton")
Close.Size = UDim2.fromOffset(35, 35)
Close.Position = UDim2.new(1, -45, 0, 10)
Close.BackgroundColor3 = Color3.fromRGB(65, 35, 75)
Close.Text = "X"
Close.TextColor3 = White
Close.Font = Enum.Font.GothamBold
Close.TextSize = 15
Close.Parent = Header

Instance.new("UICorner", Close).CornerRadius = UDim.new(0, 8)

-- Floating reopen icon

local Floating = Instance.new("TextButton")
Floating.Name = "ReopenHub"
Floating.Size = UDim2.fromOffset(55, 55)
Floating.Position = UDim2.new(0, 20, 0.5, -25)
Floating.BackgroundColor3 = Color3.fromRGB(48, 30, 75)
Floating.Text = "A"
Floating.TextColor3 = White
Floating.TextSize = 25
Floating.Font = Enum.Font.GothamBold
Floating.Visible = false
Floating.Parent = GUI

Instance.new("UICorner", Floating).CornerRadius = UDim.new(0, 13)

local FloatingStroke = Instance.new("UIStroke", Floating)
FloatingStroke.Color = Purple
FloatingStroke.Thickness = 2

-- Drag functionality

local function makeDraggable(object, handle)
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

makeDraggable(Main, Header)
makeDraggable(Floating, Floating)

Close.MouseButton1Click:Connect(function()
    Main.Visible = false
    Floating.Visible = true
end)

Floating.MouseButton1Click:Connect(function()
    Main.Visible = true
    Floating.Visible = false
end)

-- Sidebar

local Sidebar = Instance.new("Frame")
Sidebar.Position = UDim2.fromOffset(10, 65)
Sidebar.Size = UDim2.fromOffset(125, 295)
Sidebar.BackgroundColor3 = Panel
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

-- Content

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

local function clearContent()
    for _, child in ipairs(Content:GetChildren()) do
        if child:IsA("GuiObject")
        and child ~= ContentLayout
        and child ~= ContentPadding then
            child:Destroy()
        end
    end
end

local function createLabel(text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 32)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Purple
    label.TextSize = 13
    label.Font = Enum.Font.GothamBold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = Content
    return label
end

local function createToggle(name, setting, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 40)
    button.BackgroundColor3 = ButtonColor
    button.TextColor3 = White
    button.TextSize = 13
    button.Font = Enum.Font.GothamMedium
    button.Parent = Content

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    local function refresh()
        button.Text = name .. "     " ..
            (Settings[setting] and "[ ON ]" or "[ OFF ]")

        button.BackgroundColor3 = Settings[setting]
            and Color3.fromRGB(75, 43, 115)
            or ButtonColor
    end

    button.MouseButton1Click:Connect(function()
        Settings[setting] = not Settings[setting]
        refresh()

        if callback then
            callback(Settings[setting])
        end
    end)

    refresh()
    return button
end

local function createInfo(text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 38)
    label.BackgroundColor3 = Panel
    label.Text = text
    label.TextColor3 = White
    label.TextSize = 11
    label.Font = Enum.Font.Gotham
    label.Parent = Content

    Instance.new("UICorner", label).CornerRadius = UDim.new(0, 7)
end

-- Category pages

local function showPlayer()
    clearContent()
    createLabel("PLAYER SETTINGS")

    createToggle("Player ESP", "PlayerESP")
    createToggle("Name ESP", "NameESP")
    createToggle("Distance ESP", "DistanceESP")

    createInfo("Player debugging settings")
end

local function showCombat()
    clearContent()
    createLabel("COMBAT SETTINGS")

    createToggle("Auto Shoot Murderer", "AutoShootMurderer")
    createToggle("Wallbang", "Wallbang")
    createToggle("FOV Circle", "FOV")

    createInfo("Combat controls require your game's authorised systems.")
end

local function showGun()
    clearContent()
    createLabel("GUN SETTINGS")

    createToggle("Auto Pickup Gun", "AutoPickupGun")
    createToggle("Gun Notifications", "GunNotifications")

    createInfo("Gun pickup status: Ready")
end

local function showSettings()
    clearContent()
    createLabel("HUB SETTINGS")

    createInfo("ARTXYB HUB | MM2 ADMIN EDITION")
    createInfo("Settings stay active while the hub runs.")
    createInfo("Use the X button to minimise the interface.")
    createInfo("Use the floating A button to reopen it.")

    local reset = Instance.new("TextButton")
    reset.Size = UDim2.new(1, -10, 0, 40)
    reset.BackgroundColor3 = Color3.fromRGB(80, 40, 55)
    reset.Text = "RESET ALL TOGGLES"
    reset.TextColor3 = White
    reset.Font = Enum.Font.GothamBold
    reset.TextSize = 12
    reset.Parent = Content

    Instance.new("UICorner", reset).CornerRadius = UDim.new(0, 7)

    reset.MouseButton1Click:Connect(function()
        for key, value in pairs(Settings) do
            if typeof(value) == "boolean" then
                Settings[key] = false
            end
        end

        showSettings()
    end)
end

-- Tabs

local function createTab(name, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(110, 39)
    button.BackgroundColor3 = ButtonColor
    button.Text = name
    button.TextColor3 = White
    button.TextSize = 12
    button.Font = Enum.Font.GothamBold
    button.Parent = Sidebar

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        for _, item in ipairs(Sidebar:GetChildren()) do
            if item:IsA("TextButton") then
                item.BackgroundColor3 = ButtonColor
            end
        end

        button.BackgroundColor3 = Color3.fromRGB(85, 48, 135)
        callback()
    end)

    return button
end

local playerTab = createTab("PLAYER", showPlayer)
createTab("COMBAT", showCombat)
createTab("GUN", showGun)
createTab("SETTINGS", showSettings)

playerTab.BackgroundColor3 = Color3.fromRGB(85, 48, 135)

showPlayer()

-- Reopen shortcut

UIS.InputBegan:Connect(function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.RightShift then
        if Main.Visible then
            Main.Visible = false
            Floating.Visible = true
        else
            Main.Visible = true
            Floating.Visible = false
        end
    end
end)

print("ARTXYB HUB loaded successfully!")
