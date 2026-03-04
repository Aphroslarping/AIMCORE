-- ╔══════════════════════════════════════════════════════════════╗
-- ║          AIMCORE GUI v1  |  Purple × Pink Gradient       ║
-- ║       LocalScript — Place inside StarterPlayerScripts       ║
-- ║   Features: Drag (Mobile+PC) · Scroll · Toggle             ║
-- ╚══════════════════════════════════════════════════════════════╝

local Players           = game:GetService("Players")
local UserInputService  = game:GetService("UserInputService")
local TweenService      = game:GetService("TweenService")
local RunService        = game:GetService("RunService")

local LocalPlayer       = Players.LocalPlayer
local PlayerGui         = LocalPlayer:WaitForChild("PlayerGui")

-- ─────────────────────────────────────────────
--  THEME
-- ─────────────────────────────────────────────
local THEME = {
    BG_DARK        = Color3.fromRGB(13,  11,  20),
    BG_PANEL       = Color3.fromRGB(22,  18,  35),
    BG_SECTION     = Color3.fromRGB(30,  24,  48),
    BG_ITEM        = Color3.fromRGB(38,  30,  60),

    ACCENT_PURPLE  = Color3.fromRGB(138,  43, 226),
    ACCENT_PINK    = Color3.fromRGB(255,  60, 180),
    ACCENT_MID     = Color3.fromRGB(180,  50, 210),

    TITLE_TEXT     = Color3.fromRGB(240, 220, 255),
    BODY_TEXT      = Color3.fromRGB(200, 180, 230),
    MUTED_TEXT     = Color3.fromRGB(130, 110, 160),

    STROKE         = Color3.fromRGB(100,  50, 160),
    SHADOW         = Color3.fromRGB(8,    5,  15),
    SCROLLBAR      = Color3.fromRGB(120,  50, 180),
}

-- ─────────────────────────────────────────────
--  HELPERS
-- ─────────────────────────────────────────────
local function Corner(parent, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius or 8)
    c.Parent = parent
end

local function Stroke(parent, thickness, color)
    local s = Instance.new("UIStroke")
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Thickness       = thickness or 1.5
    s.Color           = color or THEME.STROKE
    s.Parent          = parent
end

local function MakeGradient(parent, rotation)
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0,   THEME.ACCENT_PURPLE),
        ColorSequenceKeypoint.new(0.5, THEME.ACCENT_MID),
        ColorSequenceKeypoint.new(1,   THEME.ACCENT_PINK),
    })
    g.Rotation = rotation or 90
    g.Parent   = parent
end

local function Label(parent, text, size, color, bold, xAlign)
    local lbl = Instance.new("TextLabel")
    lbl.BackgroundTransparency = 1
    lbl.Text           = text
    lbl.TextSize       = size or 14
    lbl.TextColor3     = color or THEME.BODY_TEXT
    lbl.Font           = bold and Enum.Font.GothamBold or Enum.Font.Gotham
    lbl.TextXAlignment = xAlign or Enum.TextXAlignment.Left
    lbl.Parent         = parent
    return lbl
end

local function Shadow(parent)
    local sh = Instance.new("Frame")
    sh.Name                   = "Shadow"
    sh.Size                   = UDim2.new(1, 14, 1, 14)
    sh.Position               = UDim2.new(0, -7, 0, -7)
    sh.BackgroundColor3       = THEME.SHADOW
    sh.BackgroundTransparency = 0.55
    sh.ZIndex                 = parent.ZIndex - 1
    sh.Parent                 = parent
    Corner(sh, 14)
end

-- ════════════════════════════════════════════
--  SCREEN GUI
-- ════════════════════════════════════════════
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name            = "AimCoreGUI"
ScreenGui.ResetOnSpawn    = false
ScreenGui.ZIndexBehavior  = Enum.ZIndexBehavior.Sibling
ScreenGui.IgnoreGuiInset  = true
ScreenGui.Parent          = PlayerGui

-- ════════════════════════════════════════════
--  TOGGLE BUTTON  (always visible, top-right)
-- ════════════════════════════════════════════
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Name             = "ToggleButton"
ToggleBtn.Size             = UDim2.new(0, 44, 0, 44)
ToggleBtn.Position         = UDim2.new(1, -58, 0, 58)
ToggleBtn.BackgroundColor3 = THEME.BG_PANEL
ToggleBtn.Text             = "✦"
ToggleBtn.TextColor3       = THEME.ACCENT_PINK
ToggleBtn.TextSize         = 20
ToggleBtn.Font             = Enum.Font.GothamBold
ToggleBtn.ZIndex           = 20
ToggleBtn.Parent           = ScreenGui
Corner(ToggleBtn, 8)
Stroke(ToggleBtn, 1.5, THEME.ACCENT_PURPLE)
Shadow(ToggleBtn)

-- ════════════════════════════════════════════
--  MAIN WINDOW
-- ════════════════════════════════════════════
local WIN_W, WIN_H = 340, 420

local Window = Instance.new("Frame")
Window.Name             = "Window"
Window.Size             = UDim2.new(0, WIN_W, 0, WIN_H)
Window.Position         = UDim2.new(0.5, -WIN_W/2, 0.5, -WIN_H/2)
Window.BackgroundColor3 = THEME.BG_DARK
Window.ClipsDescendants = true
Window.ZIndex           = 10
Window.Parent           = ScreenGui
Corner(Window, 12)
Stroke(Window, 1.5)
Shadow(Window)

local winGrad = Instance.new("UIGradient")
winGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(22, 16, 38)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(13, 10, 22)),
})
winGrad.Rotation = 120
winGrad.Parent   = Window

-- ─────────────────────────────────────────────
--  TITLE BAR
-- ─────────────────────────────────────────────
local TitleBar = Instance.new("Frame")
TitleBar.Name             = "TitleBar"
TitleBar.Size             = UDim2.new(1, 0, 0, 46)
TitleBar.BackgroundColor3 = THEME.BG_PANEL
TitleBar.ZIndex           = 11
TitleBar.Parent           = Window
Corner(TitleBar, 12)

-- flatten bottom corners
local tbFix = Instance.new("Frame")
tbFix.Size             = UDim2.new(1, 0, 0.5, 0)
tbFix.Position         = UDim2.new(0, 0, 0.5, 0)
tbFix.BackgroundColor3 = THEME.BG_PANEL
tbFix.BorderSizePixel  = 0
tbFix.ZIndex           = 11
tbFix.Parent           = TitleBar

-- gradient top line
local titleAccent = Instance.new("Frame")
titleAccent.Size             = UDim2.new(1, 0, 0, 3)
titleAccent.BackgroundColor3 = THEME.ACCENT_PURPLE
titleAccent.ZIndex           = 12
titleAccent.Parent           = TitleBar
Corner(titleAccent, 12)
MakeGradient(titleAccent, 90)

-- icon + title text
local titleIcon = Label(TitleBar, "⬡", 18, THEME.ACCENT_PINK, true)
titleIcon.Size     = UDim2.new(0, 28, 1, 0)
titleIcon.Position = UDim2.new(0, 12, 0, 0)
titleIcon.ZIndex   = 12

local titleText = Label(TitleBar, "Aim Core", 15, THEME.TITLE_TEXT, true)
titleText.Size     = UDim2.new(1, -100, 1, 0)
titleText.Position = UDim2.new(0, 42, 0, 0)
titleText.ZIndex   = 12

local verBadge = Instance.new("TextLabel")
verBadge.Size             = UDim2.new(0, 42, 0, 20)
verBadge.Position         = UDim2.new(1, -50, 0.5, -10)
verBadge.BackgroundColor3 = THEME.BG_ITEM
verBadge.Text             = "v2.1"
verBadge.TextSize         = 11
verBadge.Font             = Enum.Font.Gotham
verBadge.TextColor3       = THEME.MUTED_TEXT
verBadge.ZIndex           = 12
verBadge.Parent           = TitleBar
Corner(verBadge, 6)

-- ─────────────────────────────────────────────
--  SCROLL FRAME
-- ─────────────────────────────────────────────
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Name                   = "ScrollFrame"
ScrollFrame.Size                   = UDim2.new(1, -8, 1, -54)
ScrollFrame.Position               = UDim2.new(0, 4, 0, 50)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.ScrollBarThickness     = 4
ScrollFrame.ScrollBarImageColor3   = THEME.SCROLLBAR
ScrollFrame.ScrollingDirection     = Enum.ScrollingDirection.Y
ScrollFrame.AutomaticCanvasSize    = Enum.AutomaticSize.Y
ScrollFrame.CanvasSize             = UDim2.new(0, 0, 0, 0)
ScrollFrame.ElasticBehavior        = Enum.ElasticBehavior.Always
ScrollFrame.ZIndex                 = 11
ScrollFrame.Parent                 = Window

local listLayout = Instance.new("UIListLayout")
listLayout.Padding       = UDim.new(0, 6)
listLayout.FillDirection = Enum.FillDirection.Vertical
listLayout.SortOrder     = Enum.SortOrder.LayoutOrder
listLayout.Parent        = ScrollFrame

local contentPad = Instance.new("UIPadding")
contentPad.PaddingLeft   = UDim.new(0, 8)
contentPad.PaddingRight  = UDim.new(0, 8)
contentPad.PaddingTop    = UDim.new(0, 8)
contentPad.PaddingBottom = UDim.new(0, 10)
contentPad.Parent        = ScrollFrame

-- ════════════════════════════════════════════
--  SECTION HEADER FACTORY
-- ════════════════════════════════════════════
local function CreateSection(title)
    local sec = Instance.new("Frame")
    sec.Name             = "Section_"..title
    sec.Size             = UDim2.new(1, 0, 0, 30)
    sec.BackgroundColor3 = THEME.BG_SECTION
    sec.ZIndex           = 12
    sec.Parent           = ScrollFrame
    Corner(sec, 6)

    local bar = Instance.new("Frame")
    bar.Size             = UDim2.new(0, 3, 0.65, 0)
    bar.Position         = UDim2.new(0, 0, 0.17, 0)
    bar.BackgroundColor3 = THEME.ACCENT_PURPLE
    bar.ZIndex           = 13
    bar.Parent           = sec
    Corner(bar, 3)
    MakeGradient(bar, 90)

    local lbl = Label(sec, "  "..title:upper(), 11, THEME.MUTED_TEXT, true)
    lbl.Size     = UDim2.new(1, -8, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.ZIndex   = 13
end

-- ════════════════════════════════════════════
--  TOGGLE ROW FACTORY
-- ════════════════════════════════════════════
local function CreateToggleRow(labelText, startState, callback)
    local row = Instance.new("Frame")
    row.Name             = "Row_"..labelText
    row.Size             = UDim2.new(1, 0, 0, 46)
    row.BackgroundColor3 = THEME.BG_ITEM
    row.ZIndex           = 12
    row.Parent           = ScrollFrame
    Corner(row, 8)
    Stroke(row, 1, Color3.fromRGB(55, 40, 75))

    local hoverIn  = TweenService:Create(row, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(55, 40, 85)})
    local hoverOut = TweenService:Create(row, TweenInfo.new(0.15), {BackgroundColor3 = THEME.BG_ITEM})

    -- Label
    local lbl = Label(row, labelText, 13, THEME.BODY_TEXT, false)
    lbl.Size     = UDim2.new(1, -70, 1, 0)
    lbl.Position = UDim2.new(0, 14, 0, 0)
    lbl.ZIndex   = 13

    -- Toggle pill
    local pill = Instance.new("Frame")
    pill.Size             = UDim2.new(0, 44, 0, 24)
    pill.Position         = UDim2.new(1, -56, 0.5, -12)
    pill.BackgroundColor3 = startState and Color3.fromRGB(138, 43, 226) or Color3.fromRGB(60, 45, 80)
    pill.ZIndex           = 13
    pill.Parent           = row
    Corner(pill, 12)

    local knob = Instance.new("Frame")
    knob.Size             = UDim2.new(0, 18, 0, 18)
    knob.Position         = startState
        and UDim2.new(1, -21, 0.5, -9)
        or  UDim2.new(0,   3, 0.5, -9)
    knob.BackgroundColor3 = Color3.new(1, 1, 1)
    knob.ZIndex           = 14
    knob.Parent           = pill
    Corner(knob, 9)

    local state = startState or false

    -- Invisible full-row click area
    local pillBtn = Instance.new("TextButton")
    pillBtn.Size                   = UDim2.new(1, 0, 1, 0)
    pillBtn.BackgroundTransparency = 1
    pillBtn.Text                   = ""
    pillBtn.ZIndex                 = 15
    pillBtn.Parent                 = row

    pillBtn.MouseButton1Click:Connect(function()
        state = not state
        TweenService:Create(pill, TweenInfo.new(0.2, Enum.EasingStyle.Quad),
            {BackgroundColor3 = state and Color3.fromRGB(138, 43, 226) or Color3.fromRGB(60, 45, 80)}):Play()
        TweenService:Create(knob, TweenInfo.new(0.2, Enum.EasingStyle.Quad),
            {Position = state and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)}):Play()
        if callback then callback(state) end
    end)

    pillBtn.MouseEnter:Connect(function() hoverIn:Play()  end)
    pillBtn.MouseLeave:Connect(function() hoverOut:Play() end)

    return row
end

-- ════════════════════════════════════════════
--  CONTENT  —  Combat
-- ════════════════════════════════════════════

CreateSection("⚔  Combat")

-- ─────────────────────────────────────────────
--  HVH ORBIT — continuous random teleport
-- ─────────────────────────────────────────────
do
    local HVH_MIN_DISTANCE  = 500
    local HVH_MAX_DISTANCE  = 5000
    local HVH_TELEPORT_DELAY = 0.1

    local hvhActive      = false
    local hvhLoop        = nil
    local hvhCharacter   = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    local hvhRootPart    = hvhCharacter:WaitForChild("HumanoidRootPart")

    -- Keep references fresh on respawn
    LocalPlayer.CharacterAdded:Connect(function(newChar)
        hvhCharacter = newChar
        hvhRootPart  = newChar:WaitForChild("HumanoidRootPart")
        -- Stop orbit if running when we die
        if hvhActive and hvhLoop then
            hvhLoop:Disconnect()
            hvhLoop   = nil
            hvhActive = false
        end
    end)

    local function hvhTeleportOnce()
        if not hvhCharacter or not hvhRootPart then return end
        local pos   = hvhRootPart.Position
        local angle = math.random() * math.pi * 2
        local dist  = math.random(HVH_MIN_DISTANCE, HVH_MAX_DISTANCE)
        hvhRootPart.CFrame = CFrame.new(
            pos.X + math.cos(angle) * dist,
            pos.Y + 100,
            pos.Z + math.sin(angle) * dist
        )
    end

    local lastTp = 0
    local function startHVH()
        hvhActive = true
        hvhLoop = RunService.Heartbeat:Connect(function()
            local now = tick()
            if now - lastTp >= HVH_TELEPORT_DELAY then
                lastTp = now
                hvhTeleportOnce()
            end
        end)
    end

    local function stopHVH()
        hvhActive = false
        if hvhLoop then
            hvhLoop:Disconnect()
            hvhLoop = nil
        end
    end

    CreateToggleRow("HVH Orbit", false, function(state)
        if state then
            startHVH()
        else
            stopHVH()
        end
    end)
end

-- ════════════════════════════════════════════
--  MISC CATEGORY
-- ════════════════════════════════════════════

CreateSection("⚙  Misc")

-- ─────────────────────────────────────────────
--  AUTO AMMO AND HEALTH — auto-collect nearby drops
-- ─────────────────────────────────────────────
do
    local autoCollectActive = false
    local autoCollectLoop   = nil

    local collectHealth = true
    local collectAmmo   = true

    local function startAutoCollect()
        autoCollectActive = true
        autoCollectLoop = RunService.RenderStepped:Connect(function()
            local character = LocalPlayer.Character
            if not character then return end
            local hrp = character:FindFirstChild("HumanoidRootPart")
            if not hrp then return end
            local humanoid   = character:FindFirstChild("Humanoid")
            local needsHealth = humanoid and humanoid.Health < humanoid.MaxHealth
            for _, obj in workspace:GetChildren() do
                if obj.Name == "_drop" and obj:IsA("BasePart") then
                    if (collectHealth and obj:FindFirstChild("Health") and needsHealth)
                    or (collectAmmo   and obj:FindFirstChild("Ammo")) then
                        firetouchinterest(hrp, obj, 0)
                        firetouchinterest(hrp, obj, 1)
                    end
                end
            end
        end)
    end

    local function stopAutoCollect()
        autoCollectActive = false
        if autoCollectLoop then
            autoCollectLoop:Disconnect()
            autoCollectLoop = nil
        end
    end

    CreateToggleRow("Auto Ammo & Health", false, function(state)
        if state then
            startAutoCollect()
        else
            stopAutoCollect()
        end
    end)
end

-- ─────────────────────────────────────────────
--  ANTI-AFK — prevents idle kick + camera drift
-- ─────────────────────────────────────────────
do
    local camera             = workspace.CurrentCamera
    local antiAfkConnection  = nil
    local antiAfkRender      = nil
    local tickTime           = 0

    local function enableAntiAFK()
        -- Prevent Roblox idle kick
        antiAfkConnection = LocalPlayer.Idled:Connect(function()
            pcall(function()
                UserInputService:TouchTap({Vector2.new(10, 10)}, camera.CFrame)
            end)
        end)

        -- Subtle camera micro-movement to bypass detection
        antiAfkRender = RunService.RenderStepped:Connect(function(dt)
            tickTime += dt
            if camera then
                camera.CFrame = camera.CFrame * CFrame.Angles(0, math.sin(tickTime) * 0.0003, 0)
            end
        end)
    end

    local function disableAntiAFK()
        if antiAfkConnection then
            antiAfkConnection:Disconnect()
            antiAfkConnection = nil
        end
        if antiAfkRender then
            antiAfkRender:Disconnect()
            antiAfkRender = nil
        end
        tickTime = 0
    end

    CreateToggleRow("Anti-AFK", false, function(state)
        if state then
            enableAntiAFK()
        else
            disableAntiAFK()
        end
    end)
end

-- ─────────────────────────────────────────────
--  AUTO-RESPAWN — fires respawn remote on death
-- ─────────────────────────────────────────────
do
    local ReplicatedStorage   = game:GetService("ReplicatedStorage")
    local autoRespawnEnabled  = false
    local respawnConnection   = nil

    local function setupRespawn(char)
        if not autoRespawnEnabled then return end

        -- Disconnect any previous connection first
        if respawnConnection then
            respawnConnection:Disconnect()
            respawnConnection = nil
        end

        local humanoid = char:WaitForChild("Humanoid")
        respawnConnection = humanoid.Died:Connect(function()
            if not autoRespawnEnabled then return end
            task.wait()
            pcall(function()
                local remotes = ReplicatedStorage:FindFirstChild("Remotes")
                if remotes then
                    local duels = remotes:FindFirstChild("Duels")
                    if duels then
                        local respawnRemote = duels:FindFirstChild("RespawnNow")
                        if respawnRemote then
                            respawnRemote:FireServer()
                        end
                    end
                end
            end)
        end)
    end

    -- Re-hook on every respawn
    LocalPlayer.CharacterAdded:Connect(function(newChar)
        if autoRespawnEnabled then
            setupRespawn(newChar)
        end
    end)

    CreateToggleRow("Auto-Respawn", false, function(state)
        autoRespawnEnabled = state
        if state then
            local char = LocalPlayer.Character
            if char then setupRespawn(char) end
        else
            if respawnConnection then
                respawnConnection:Disconnect()
                respawnConnection = nil
            end
        end
    end)
end

-- ─────────────────────────────────────────────
--  AUTO-BEGGAR WRAP — repeatedly fires beg dialog
-- ─────────────────────────────────────────────
do
    local beggarActive = false
    local beggarThread = nil

    local function startBeggar()
        beggarActive = true
        beggarThread = task.spawn(function()
            while beggarActive do
                pcall(function()
                    game:GetService("ReplicatedStorage")
                        :WaitForChild("Remotes")
                        :WaitForChild("Misc")
                        :WaitForChild("DialogAction")
                        :FireServer("beg")
                end)
                task.wait(0.5)
            end
        end)
    end

    local function stopBeggar()
        beggarActive = false
        beggarThread = nil
    end

    CreateToggleRow("Auto-Beggar Wrap", false, function(state)
        if state then
            startBeggar()
        else
            stopBeggar()
        end
    end)
end

-- ════════════════════════════════════════════
--  FOOTER
-- ════════════════════════════════════════════
local footer = Instance.new("Frame")
footer.Size             = UDim2.new(1, 0, 0, 26)
footer.Position         = UDim2.new(0, 0, 1, -26)
footer.BackgroundColor3 = THEME.BG_PANEL
footer.ZIndex           = 11
footer.Parent           = Window
Corner(footer, 12)

local footFix = Instance.new("Frame")
footFix.Size             = UDim2.new(1, 0, 0.5, 0)
footFix.BackgroundColor3 = THEME.BG_PANEL
footFix.BorderSizePixel  = 0
footFix.ZIndex           = 11
footFix.Parent           = footer

local footAccent = Instance.new("Frame")
footAccent.Size             = UDim2.new(1, 0, 0, 2)
footAccent.BackgroundColor3 = THEME.ACCENT_PURPLE
footAccent.ZIndex           = 12
footAccent.Parent           = footer
MakeGradient(footAccent, 90)

local footLbl = Label(footer, "Aim Core  ·  Made with ♥", 10,
    THEME.MUTED_TEXT, false, Enum.TextXAlignment.Center)
footLbl.Size   = UDim2.new(1, 0, 1, 0)
footLbl.ZIndex = 12

-- ════════════════════════════════════════════
--  DRAG  —  FIXED FOR MOBILE + PC
--
--  Strategy: attach InputBegan to the TitleBar
--  Frame itself (not a child TextButton) so that
--  Roblox routes Touch events here before the
--  ScrollingFrame can swallow them. Track the
--  exact Input object so multi-touch is correct.
-- ════════════════════════════════════════════
local dragActive     = false
local dragInput      = nil          -- the specific Input object being tracked
local dragStartPos   = Vector2.new()
local winStartPos    = Vector2.new()

-- Transparent button on title bar — PC mouse events
local DragHitbox = Instance.new("TextButton")
DragHitbox.Name                   = "DragHitbox"
DragHitbox.Size                   = UDim2.new(1, 0, 1, 0)
DragHitbox.BackgroundTransparency = 1
DragHitbox.Text                   = ""
DragHitbox.ZIndex                 = 30   -- above all title bar children
DragHitbox.Parent                 = TitleBar

local function beginDrag(inputPos, inputObj)
    dragActive   = true
    dragInput    = inputObj or nil
    dragStartPos = inputPos
    winStartPos  = Vector2.new(Window.Position.X.Offset, Window.Position.Y.Offset)
end

local function applyDrag(currentPos)
    local delta  = currentPos - dragStartPos
    local screen = workspace.CurrentCamera.ViewportSize
    local newX   = math.clamp(winStartPos.X + delta.X, 0, screen.X - Window.AbsoluteSize.X)
    local newY   = math.clamp(winStartPos.Y + delta.Y, 0, screen.Y - Window.AbsoluteSize.Y)
    Window.Position = UDim2.new(0, newX, 0, newY)
end

-- ── PC Mouse ─────────────────────────────
DragHitbox.MouseButton1Down:Connect(function()
    local mp = UserInputService:GetMouseLocation()
    beginDrag(Vector2.new(mp.X, mp.Y), nil)
end)

-- ── Mobile Touch  ─────────────────────────
--  InputBegan on the Frame (not the button) fires reliably for Touch
TitleBar.InputBegan:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.Touch then
        beginDrag(Vector2.new(inp.Position.X, inp.Position.Y), inp)
    end
end)

DragHitbox.InputBegan:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.Touch then
        beginDrag(Vector2.new(inp.Position.X, inp.Position.Y), inp)
    end
end)

-- ── Global move ───────────────────────────
UserInputService.InputChanged:Connect(function(inp)
    if not dragActive then return end

    if inp.UserInputType == Enum.UserInputType.MouseMovement then
        local mp = UserInputService:GetMouseLocation()
        applyDrag(Vector2.new(mp.X, mp.Y))

    elseif inp.UserInputType == Enum.UserInputType.Touch then
        -- Only move for the finger that started the drag
        if dragInput == nil or inp == dragInput then
            applyDrag(Vector2.new(inp.Position.X, inp.Position.Y))
        end
    end
end)

-- ── Release ───────────────────────────────
UserInputService.InputEnded:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.MouseButton1 then
        dragActive = false
        dragInput  = nil
    elseif inp.UserInputType == Enum.UserInputType.Touch then
        if dragInput == nil or inp == dragInput then
            dragActive = false
            dragInput  = nil
        end
    end
end)

-- ════════════════════════════════════════════
--  TOGGLE VISIBILITY
-- ════════════════════════════════════════════
local guiVisible = true

local function toggleGui()
    guiVisible = not guiVisible

    if guiVisible then
        Window.Visible = true
        Window.Size    = UDim2.new(0, WIN_W, 0, 0)
        TweenService:Create(Window,
            TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
            { Size = UDim2.new(0, WIN_W, 0, WIN_H) }
        ):Play()
    else
        local tw = TweenService:Create(Window,
            TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
            { Size = UDim2.new(0, WIN_W, 0, 0) }
        )
        tw:Play()
        tw.Completed:Connect(function()
            if not guiVisible then Window.Visible = false end
        end)
    end

    ToggleBtn.Text       = guiVisible and "✦" or "☰"
    ToggleBtn.TextColor3 = guiVisible and THEME.ACCENT_PINK or THEME.MUTED_TEXT
end

ToggleBtn.MouseButton1Click:Connect(toggleGui)

-- Toggle hover glow
ToggleBtn.MouseEnter:Connect(function()
    TweenService:Create(ToggleBtn, TweenInfo.new(0.15),
        { BackgroundColor3 = THEME.ACCENT_MID }):Play()
end)
ToggleBtn.MouseLeave:Connect(function()
    TweenService:Create(ToggleBtn, TweenInfo.new(0.15),
        { BackgroundColor3 = THEME.BG_PANEL }):Play()
end)

-- Keyboard shortcut
UserInputService.InputBegan:Connect(function(inp, gp)
    if gp then return end
    if inp.KeyCode == Enum.KeyCode.RightShift then toggleGui() end
end)

-- ─────────────────────────────────────────────
--  OPEN ANIMATION
-- ─────────────────────────────────────────────
Window.Size    = UDim2.new(0, WIN_W, 0, 0)
Window.Visible = true
task.defer(function()
    TweenService:Create(Window,
        TweenInfo.new(0.45, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
        { Size = UDim2.new(0, WIN_W, 0, WIN_H) }
    ):Play()
end)

print("[AimCoreGUI] ✓ Loaded — Press RightShift or tap ✦ to toggle")
