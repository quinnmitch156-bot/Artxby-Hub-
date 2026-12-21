
--[[
    ARTXYB HUB
    Roblox Studio - LocalScript
    Place in StarterPlayer > StarterPlayerScripts

    Features:
    - MM2-inspired interface
    - Automatic player detection
    - Sheriff / Murderer / Innocent ESP
    - Character respawn detection
    - Draggable window
    - Minimize and floating reopen button
    - RightShift shortcut
    - Session toggle preferences
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local Theme = {
    Background = Color3.fromRGB(16, 12, 25),
    Panel = Color3.fromRGB(28, 20, 43),
    Section = Color3.fromRGB(40, 29, 58),
    Purple = Color3.fromRGB(150, 80, 230),
    White = Color3.fromRGB(245, 240, 255),
    Grey = Color3.fromRGB(155, 145, 170),
    Sheriff = Color3.fromRGB(50, 130, 255),
    Murderer = Color3.fromRGB(255, 65, 75),
    Innocent = Color3.fromRGB(50, 220, 110)
}

local Settings = {
    PlayerESP = true,
    RoleESP = true,
    NameESP = true,
    DistanceESP = false
}

local RoleColors = {
    sheriff = Theme.Sheriff,
    murderer = Theme.Murderer,
    innocent = Theme.Innocent
}

local function Create(class, properties, parent)
    local object = Instance.new(class)

    for property, value in pairs(properties) do
        object[property] = value
    end

    object.Parent = parent
    return object
end

local ScreenGui = Create("ScreenGui", {
    Name = "ArtxybHub",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, PlayerGui)

local Main = Create("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(550, 370),
    Position = UDim2.new(0.5, -275, 0.5, -185),
    BackgroundColor3 = Theme.Background,
    BorderSizePixel = 0
}, ScreenGui)

Create("UICorner", {
    CornerRadius = UDim.new(0, 12)
}, Main)

Create("UIStroke", {
    Color = Theme.Purple,
    Thickness = 1.5
}, Main)

local Top = Create("Frame", {
    Size = UDim2.new(1, 0, 0, 48),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0
}, Main)

Create("UICorner", {
    CornerRadius = UDim.new(0, 12)
}, Top)

Create("TextLabel", {
    Size = UDim2.new(1, -100, 1, 0),
    Position = UDim2.fromOffset(15, 0),
    BackgroundTransparency = 1,
    Text = "ARTXYB HUB",
    TextColor3 = Theme.White,
    Font = Enum.Font.GothamBold,
    TextSize = 19,
    TextXAlignment = Enum.TextXAlignment.Left
}, Top)

local Close = Create("TextButton", {
    Size = UDim2.fromOffset(35, 32),
    Position = UDim2.new(1, -43, 0, 8),
    BackgroundColor3 = Theme.Section,
    Text = "×",
    TextColor3 = Theme.White,
    Font = Enum.Font.GothamBold,
    TextSize = 22
}, Top)

Create("UICorner", {
    CornerRadius = UDim.new(0, 7)
}, Close)

local Floating = Create("TextButton", {
    Size = UDim2.fromOffset(48, 48),
    Position = UDim2.new(0, 20, 0.5, -24),
    BackgroundColor3 = Theme.Panel,
    Text = "A",
    TextColor3 = Theme.White,
    Font = Enum.Font.GothamBold,
    TextSize = 22,
    Visible = false
}, ScreenGui)

Create("UICorner", {
    CornerRadius = UDim.new(1, 0)
}, Floating)

Create("UIStroke", {
    Color = Theme.Purple,
    Thickness = 2
}, Floating)

local Sidebar = Create("Frame", {
    Size = UDim2.new(0, 135, 1, -60),
    Position = UDim2.fromOffset(8, 53),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0
}, Main)

Create("UICorner", {
    CornerRadius = UDim.new(0, 9)
}, Sidebar)

local Content = Create("ScrollingFrame", {
    Size = UDim2.new(1, -155, 1, -65),
    Position = UDim2.fromOffset(145, 55),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0,
    ScrollBarThickness = 4,
    ScrollBarImageColor3 = Theme.Purple,
    CanvasSize = UDim2.new()
}, Main)

Create("UICorner", {
    CornerRadius = UDim.new(0, 9)
}, Content)

local ContentLayout = Create("UIListLayout", {
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Content)

Create("UIPadding", {
    PaddingTop = UDim.new(0, 12),
    PaddingLeft = UDim.new(0, 10),
    PaddingRight = UDim.new(0, 10)
}, Content)

local function MakeDraggable(object, handle)
    local dragging = false
    local dragStart
    local startPosition

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            dragStart = input.Position
            startPosition = object.Position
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
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

MakeDraggable(Main, Top)
MakeDraggable(Floating, Floating)

local function Minimize()
    Main.Visible = false
    Floating.Visible = true
end

local function Reopen()
    Main.Visible = true
    Floating.Visible = false
end

Close.MouseButton1Click:Connect(Minimize)
Floating.MouseButton1Click:Connect(Reopen)

UIS.InputBegan:Connect(function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.RightShift then
        if Main.Visible then
            Minimize()
        else
            Reopen()
        end
    end
end)

local function ClearContent()
    for _, child in ipairs(Content:GetChildren()) do
        if child:IsA("GuiObject")
            and child ~= ContentLayout
            and child.Name ~= "UIPadding" then
            child:Destroy()
        end
    end
end

local function UpdateCanvas()
    task.defer(function()
        Content.CanvasSize = UDim2.fromOffset(
            0,
            ContentLayout.AbsoluteContentSize.Y + 25
        )
    end)
end

local function Section(text)
    Create("TextLabel", {
        Size = UDim2.new(1, -4, 0, 30),
        BackgroundColor3 = Theme.Section,
        Text = "  " .. text,
        TextColor3 = Theme.Purple,
        Font = Enum.Font.GothamBold,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left
    }, Content)
end

local function Toggle(name, setting)
    local Button = Create("TextButton", {
        Size = UDim2.new(1, -4, 0, 43),
        BackgroundColor3 = Theme.Section,
        Text = "",
        AutoButtonColor = false
    }, Content)

    Create("UICorner", {
        CornerRadius = UDim.new(0, 7)
    }, Button)

    Create("TextLabel", {
        Size = UDim2.new(1, -75, 1, 0),
        Position = UDim2.fromOffset(10, 0),
        BackgroundTransparency = 1,
        Text = name,
        TextColor3 = Theme.White,
        Font = Enum.Font.GothamSemibold,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left
    }, Button)

    local State = Create("TextLabel", {
        Size = UDim2.fromOffset(48, 23),
        Position = UDim2.new(1, -58, 0.5, -11),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamBold,
        TextSize = 11
    }, Button)

    local function Refresh()
        State.Text = Settings[setting] and "ON" or "OFF"
        State.TextColor3 = Settings[setting]
            and Theme.Innocent
            or Theme.Grey
    end

    Refresh()

    Button.MouseButton1Click:Connect(function()
        Settings[setting] = not Settings[setting]
        Refresh()
    end)
end

local TabButtons = {}

local function BuildTab(tab)
    ClearContent()

    if tab == "Player" then
        Section("PLAYER VISUALS")
        Toggle("Player ESP", "PlayerESP")
        Toggle("Role ESP", "RoleESP")
        Toggle("Name ESP", "NameESP")
        Toggle("Distance ESP", "DistanceESP")

    elseif tab == "Combat" then
        Section("COMBAT")
        Create("TextLabel", {
            Size = UDim2.new(1, -4, 0, 65),
            BackgroundTransparency = 1,
            Text = "Developer-authorized combat controls can be connected to your game's own mechanics.",
            TextColor3 = Theme.Grey,
            TextWrapped = true,
            Font = Enum.Font.Gotham,
            TextSize = 12
        }, Content)

    elseif tab == "Gun" then
        Section("GUN SETTINGS")
        Create("TextLabel", {
            Size = UDim2.new(1, -4, 0, 65),
            BackgroundTransparency = 1,
            Text = "Gun pickup and firing controls require your game's own weapon implementation.",
            TextColor3 = Theme.Grey,
            TextWrapped = true,
            Font = Enum.Font.Gotham,
            TextSize = 12
        }, Content)

    elseif tab == "Settings" then
        Section("HUB SETTINGS")
        Create("TextLabel", {
            Size = UDim2.new(1, -4, 0, 65),
            BackgroundTransparency = 1,
            Text = "RightShift: Hide / Reopen\nDrag the top bar to move the hub.",
            TextColor3 = Theme.Grey,
            TextWrapped = true,
            Font = Enum.Font.Gotham,
            TextSize = 12
        }, Content)
    end

    for name, button in pairs(TabButtons) do
        button.BackgroundColor3 =
            name == tab and Theme.Purple or Theme.Section
    end

    UpdateCanvas()
end

local tabs = {"Player", "Combat", "Gun", "Settings"}

for index, tab in ipairs(tabs) do
    local Button = Create("TextButton", {
        Size = UDim2.new(1, -12, 0, 39),
        Position = UDim2.fromOffset(6, 10 + (index - 1) * 47),
        BackgroundColor3 = Theme.Section,
        Text = tab,
        TextColor3 = Theme.White,
        Font = Enum.Font.GothamSemibold,
        TextSize = 12
    }, Sidebar)

    Create("UICorner", {
        CornerRadius = UDim.new(0, 7)
    }, Button)

    TabButtons[tab] = Button

    Button.MouseButton1Click:Connect(function()
        BuildTab(tab)
    end)
end

-- ROLE DETECTION
local function GetRole(player)
    local role = player:GetAttribute("Role")

    if not role then
        local leaderstats = player:FindFirstChild("leaderstats")
        local value = leaderstats and leaderstats:FindFirstChild("Role")

        if value and value:IsA("StringValue") then
            role = value.Value
        end
    end

    if not role and player.Character then
        role = player.Character:GetAttribute("Role")
    end

    if typeof(role) ~= "string" then
        return nil
    end

    return string.lower(role)
end

local function UpdatePlayerESP(player)
    if player == LocalPlayer then return end

    local character = player.Character
    if not character then return end

    local highlight = character:FindFirstChild("ArtxybHighlight")
    local billboard = character:FindFirstChild("ArtxybBillboard")

    if not Settings.PlayerESP and not Settings.RoleESP then
        if highlight then highlight:Destroy() end
        if billboard then billboard:Destroy() end
        return
    end

    local role = GetRole(player)
    local color = RoleColors[role] or Theme.Grey

    if not highlight then
        highlight = Instance.new("Highlight")
        highlight.Name = "ArtxybHighlight"
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Parent = character
    end

    highlight.FillColor = color
    highlight.OutlineColor = color
    highlight.FillTransparency = 0
    highlight.OutlineTransparency = 0

    if Settings.NameESP or Settings.DistanceESP or Settings.RoleESP then
        if not billboard then
            billboard = Instance.new("BillboardGui")
            billboard.Name = "ArtxybBillboard"
            billboard.Size = UDim2.fromOffset(210, 35)
            billboard.StudsOffset = Vector3.new(0, 3, 0)
            billboard.AlwaysOnTop = true
            billboard.Parent = character

            Create("TextLabel", {
                Name = "Label",
                Size = UDim2.fromScale(1, 1),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamBold,
                TextSize = 12,
                TextStrokeTransparency = 0.4
            }, billboard)
        end

        local parts = {}

        if Settings.NameESP then
            table.insert(parts, player.Name)
        end

        if Settings.RoleESP and role then
            table.insert(parts, string.upper(role))
        end

        if Settings.DistanceESP then
            local myRoot = LocalPlayer.Character
                and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            local theirRoot = character:FindFirstChild("HumanoidRootPart")

            if myRoot and theirRoot then
                local distance = math.floor(
                    (myRoot.Position - theirRoot.Position).Magnitude
                )

                table.insert(parts, distance .. " studs")
            end
        end

        local label = billboard:FindFirstChild("Label")
        label.Text = table.concat(parts, " | ")
        label.TextColor3 = color
    elseif billboard then
        billboard:Destroy()
    end
end

local function RefreshPlayers()
    for _, player in ipairs(Players:GetPlayers()) do
        UpdatePlayerESP(player)
    end
end

local function ConnectPlayer(player)
    player.CharacterAdded:Connect(function()
        task.wait(0.5)
        UpdatePlayerESP(player)
    end)

    player:GetAttributeChangedSignal("Role"):Connect(function()
        UpdatePlayerESP(player)
    end)

    if player.Character then
        UpdatePlayerESP(player)
    end
end

Players.PlayerAdded:Connect(ConnectPlayer)

Players.PlayerRemoving:Connect(function(player)
    if player.Character then
        local highlight = player.Character:FindFirstChild("ArtxybHighlight")
        local billboard = player.Character:FindFirstChild("ArtxybBillboard")

        if highlight then highlight:Destroy() end
        if billboard then billboard:Destroy() end
    end
end)

for _, player in ipairs(Players:GetPlayers()) do
    ConnectPlayer(player)
end

RunService.Heartbeat:Connect(function()
    RefreshPlayers()
end)

BuildTab("Player")

print("[Artxyb Hub] Loaded successfully.")
