
--[[
    Artxby Hub V1
    Roblox Luau LocalScript
    MM2-inspired custom interface
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- Remove previous interface
local Existing = PlayerGui:FindFirstChild("ArtxbyHub")
if Existing then
    Existing:Destroy()
end

local Purple = Color3.fromRGB(145, 75, 255)
local Background = Color3.fromRGB(17, 15, 23)
local Panel = Color3.fromRGB(28, 24, 36)
local White = Color3.fromRGB(245, 240, 255)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ArtxbyHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(570, 390)
Main.Position = UDim2.new(0.5, -285, 0.5, -195)
Main.BackgroundColor3 = Background
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = Main

local Stroke = Instance.new("UIStroke")
Stroke.Color = Purple
Stroke.Thickness = 1.5
Stroke.Parent = Main

-- Header
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 55)
Header.BackgroundColor3 = Panel
Header.BorderSizePixel = 0
Header.Parent = Main

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 12)
HeaderCorner.Parent = Header

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.Position = UDim2.fromOffset(18, 0)
Title.BackgroundTransparency = 1
Title.Text = "ARTXBY HUB"
Title.TextColor3 = White
Title.TextSize = 21
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local Version = Instance.new("TextLabel")
Version.Size = UDim2.fromOffset(65, 25)
Version.Position = UDim2.new(1, -80, 0, 15)
Version.BackgroundColor3 = Purple
Version.Text = "V1"
Version.TextColor3 = White
Version.Font = Enum.Font.GothamBold
Version.TextSize = 13
Version.Parent = Header

Instance.new("UICorner", Version).CornerRadius =
    UDim.new(0, 6)

-- Dragging
local Dragging = false
local DragStart
local StartPosition

Header.InputBegan:Connect(function(Input)
    if Input.UserInputType == Enum.UserInputType.MouseButton1
        or Input.UserInputType == Enum.UserInputType.Touch then

        Dragging = true
        DragStart = Input.Position
        StartPosition = Main.Position
    end
end)

UserInputService.InputChanged:Connect(function(Input)
    if Dragging and (
        Input.UserInputType == Enum.UserInputType.MouseMovement
        or Input.UserInputType == Enum.UserInputType.Touch
    ) then
        local Delta = Input.Position - DragStart

        Main.Position = UDim2.new(
            StartPosition.X.Scale,
            StartPosition.X.Offset + Delta.X,
            StartPosition.Y.Scale,
            StartPosition.Y.Offset + Delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(Input)
    if Input.UserInputType == Enum.UserInputType.MouseButton1
        or Input.UserInputType == Enum.UserInputType.Touch then
        Dragging = false
    end
end)

-- Sidebar
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 145, 1, -65)
Sidebar.Position = UDim2.fromOffset(8, 62)
Sidebar.BackgroundColor3 = Panel
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

Instance.new("UICorner", Sidebar).CornerRadius =
    UDim.new(0, 9)

local SideLayout = Instance.new("UIListLayout")
SideLayout.Padding = UDim.new(0, 7)
SideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
SideLayout.Parent = Sidebar

local SidePadding = Instance.new("UIPadding")
SidePadding.PaddingTop = UDim.new(0, 12)
SidePadding.Parent = Sidebar

-- Content
local Content = Instance.new("ScrollingFrame")
Content.Size = UDim2.new(1, -175, 1, -75)
Content.Position = UDim2.fromOffset(162, 65)
Content.BackgroundTransparency = 1
Content.BorderSizePixel = 0
Content.ScrollBarThickness = 3
Content.ScrollBarImageColor3 = Purple
Content.CanvasSize = UDim2.new(0, 0, 0, 0)
Content.Parent = Main

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 9)
Layout.Parent = Content

Layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    Content.CanvasSize = UDim2.fromOffset(
        0,
        Layout.AbsoluteContentSize.Y + 15
    )
end)

local Toggles = {}

local function CreateToggle(Name, Callback)
    local Enabled = false

    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -8, 0, 43)
    Button.BackgroundColor3 = Panel
    Button.Text = ""
    Button.AutoButtonColor = false
    Button.Parent = Content

    Instance.new("UICorner", Button).CornerRadius =
        UDim.new(0, 8)

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -65, 1, 0)
    Label.Position = UDim2.fromOffset(12, 0)
    Label.BackgroundTransparency = 1
    Label.Text = Name
    Label.TextColor3 = White
    Label.TextSize = 13
    Label.Font = Enum.Font.GothamMedium
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Button

    local Switch = Instance.new("Frame")
    Switch.Size = UDim2.fromOffset(37, 20)
    Switch.Position = UDim2.new(1, -49, 0.5, -10)
    Switch.BackgroundColor3 = Color3.fromRGB(65, 60, 72)
    Switch.Parent = Button

    Instance.new("UICorner", Switch).CornerRadius =
        UDim.new(1, 0)

    local Circle = Instance.new("Frame")
    Circle.Size = UDim2.fromOffset(14, 14)
    Circle.Position = UDim2.fromOffset(3, 3)
    Circle.BackgroundColor3 = White
    Circle.Parent = Switch

    Instance.new("UICorner", Circle).CornerRadius =
        UDim.new(1, 0)

    local function Update(Value)
        Enabled = Value

        TweenService:Create(
            Switch,
            TweenInfo.new(0.18),
            {
                BackgroundColor3 = Enabled
                    and Purple
                    or Color3.fromRGB(65, 60, 72)
            }
        ):Play()

        TweenService:Create(
            Circle,
            TweenInfo.new(0.18),
            {
                Position = Enabled
                    and UDim2.fromOffset(20, 3)
                    or UDim2.fromOffset(3, 3)
            }
        ):Play()

        if Callback then
            Callback(Enabled)
        end
    end

    Button.MouseButton1Click:Connect(function()
        Update(not Enabled)
    end)

    Toggles[Name] = {
        Set = Update,
        Get = function()
            return Enabled
        end
    }
end

-- Tabs
local Tabs = {}

local function CreateTab(Name)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -12, 0, 38)
    Button.BackgroundColor3 = Background
    Button.Text = Name
    Button.TextColor3 = White
    Button.TextSize = 12
    Button.Font = Enum.Font.GothamBold
    Button.Parent = Sidebar

    Instance.new("UICorner", Button).CornerRadius =
        UDim.new(0, 7)

    Button.MouseButton1Click:Connect(function()
        for _, Tab in pairs(Tabs) do
            Tab.Button.BackgroundColor3 = Background
        end

        Button.BackgroundColor3 = Purple

        for _, Item in ipairs(Content:GetChildren()) do
            if Item:IsA("GuiObject") then
                Item:Destroy()
            end
        end

        for _, Feature in ipairs(Name == "Visuals" and {
            "Player ESP",
            "Murderer ESP",
            "Sheriff ESP",
            "Role Highlights",
            "Name Tags",
            "Distance Display"
        } or Name == "Settings" and {
            "Sound Notifications",
            "Performance Monitor",
            "Low Graphics Mode",
            "UI Animations"
        } or {
            "Round Information",
            "Player Information",
            "Map Information"
        }) do
            CreateToggle(Feature)
        end
    end)

    Tabs[Name] = {
        Button = Button
    }

    return Button
end

CreateTab("Visuals")
CreateTab("Settings")
CreateTab("Information")

-- Close and minimize controls
local Minimize = Instance.new("TextButton")
Minimize.Size = UDim2.fromOffset(32, 30)
Minimize.Position = UDim2.new(1, -75, 0, 13)
Minimize.BackgroundColor3 = Panel
Minimize.Text = "-"
Minimize.TextColor3 = White
Minimize.TextSize = 20
Minimize.Parent = Header

Instance.new("UICorner", Minimize)

local Close = Instance.new("TextButton")
Close.Size = UDim2.fromOffset(32, 30)
Close.Position = UDim2.new(1, -38, 0, 13)
Close.BackgroundColor3 = Color3.fromRGB(170, 45, 75)
Close.Text = "X"
Close.TextColor3 = White
Close.Font = Enum.Font.GothamBold
Close.Parent = Header

Instance.new("UICorner", Close)

local Minimized = false

Minimize.MouseButton1Click:Connect(function()
    Minimized = not Minimized
    Sidebar.Visible = not Minimized
    Content.Visible = not Minimized

    Main.Size = Minimized
        and UDim2.fromOffset(570, 55)
        or UDim2.fromOffset(570, 390)
end)

Close.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- Open Visuals by default
Tabs.Visuals.Button.BackgroundColor3 = Purple

for _, Feature in ipairs({
    "Player ESP",
    "Murderer ESP",
    "Sheriff ESP",
    "Role Highlights",
    "Name Tags",
    "Distance Display"
}) do
    CreateToggle(Feature)
end

print("Artxby Hub V1 loaded successfully!")
