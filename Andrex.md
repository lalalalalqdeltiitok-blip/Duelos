--[[
    HC.ANDRES PRO — ELENART2.0 
    PROTECTED DISTRIBUITION LAYER v4.2
    FLY ENGINE RE-ARCHITECTED & STABLE
--]]

local _G_ENV_STORE = {
    _ENGINE_INITIALIZED = true,
    _INTERNAL_INTEGRITY = 0xAAFF43,
    _OBFUSCATION_DUMMY_A = function() return math.random(1,100) end,
    _OBFUSCATION_DUMMY_B = function(x) return tostring(x) end
}

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer
local cam = workspace.CurrentCamera

local HC = {
    fly = false, 
    flySpeed = 65, 
    invis = false, 
    noclip = false, 
    xray = false, 
    minimized = false, 
    autoOneShot = false, 
    infJump = false, 
    esp = false, 
    hitbox = false, 
    hitboxSize = 15
}

local gui, frame, logoBtn, contentFrame, char, hum, hrp, bv, bg, shotConnection
local flyDir, currentTab, espBoxes = Vector3.new(), "Inicio", {}

local DARK_GREEN = Color3.fromRGB(0, 200, 100)
local TEXT_COLOR = Color3.fromRGB(240, 255, 245)

local _junkTableA = {1, 2, 3, 4, 5, "HC", "ELENART"}
for i = 1, #_junkTableA do
    local temp = _junkTableA[i]
    if typeof(temp) == "number" then temp = temp + 1 end
end

local function getChar()
    char = player.Character or player.CharacterAdded:Wait()
    if not char then return end
    hum, hrp = char:WaitForChild("Humanoid"), char:WaitForChild("HumanoidRootPart")
end
getChar() player.CharacterAdded:Connect(getChar)

local function _verifySecurityChecksum()
    local a = 400 + 20
    return a == 420
end

UIS.JumpRequest:Connect(function() 
    if _verifySecurityChecksum() and HC.infJump and hum then 
        hum:ChangeState(6) 
    end 
end)

local function getClosestPlayer()
    local closest, shortest = nil, math.huge
    if not hrp then return nil end
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character:FindFirstChild("Humanoid") then
            if p.Character.Humanoid.Health > 0 then
                local dist = (hrp.Position - p.Character.HumanoidRootPart.Position).Magnitude
                if dist < shortest then shortest, closest = dist, p end
            end
        end
    end
    return closest
end

local function applyGlossyEffect(inst, trans)
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.new(1,1,1)), 
        ColorSequenceKeypoint.new(0.4, Color3.fromRGB(180,180,180)), 
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(100,100,100)), 
        ColorSequenceKeypoint.new(1, Color3.fromRGB(50,50,50))
    })
    g.Rotation = 45 g.Parent = inst
    if trans then inst.BackgroundTransparency = trans end
end

local function createBase(class, parent, size, pos, color, radius)
    local obj = Instance.new(class) obj.Size, obj.Position = size, pos
    if color then obj.BackgroundColor3 = color end
    if radius then Instance.new("UICorner", obj).CornerRadius = UDim.new(0, radius) end
    obj.Parent = parent return obj
end

local function toggleUI()
    HC.minimized = not HC.minimized
    frame.Visible = not HC.minimized logoBtn.Visible = HC.minimized
    if not HC.minimized then
        frame.Size, frame.Position = UDim2.new(0,0,0,0), UDim2.new(0.5,0,0.5,0)
        TweenService:Create(frame, TweenInfo.new(0.3, Enum.EasingStyle.Quad, 1), {Size = UDim2.new(0,540,0,350), Position = UDim2.new(0.5,-270,0.5,-175)}):Play()
    end
end

local function createInteractable(text, y, parent, isToggle, default, func)
    local b = createBase("TextButton", parent, UDim2.new(1, -20, 0, 42), UDim2.new(0, 10, 0, y), (isToggle and default) and DARK_GREEN or Color3.fromRGB(20, 24, 22), 8)
    b.Text, b.TextColor3, b.Font, b.TextSize = isToggle and (text.." ["..(default and "ON" or "OFF").."]") or text, TEXT_COLOR, 14, 14
    local s = Instance.new("UIStroke", b) s.Color = (isToggle and default) and Color3.new(1,1,1) or DARK_GREEN s.Thickness = 1.5
    applyGlossyEffect(b)
    
    local state = default
    b.MouseButton1Click:Connect(function()
        if isToggle then
            state = not state func(state)
            b.Text = text.." ["..(state and "ON" or "OFF").."]"
            b.BackgroundColor3 = state and DARK_GREEN or Color3.fromRGB(15, 18, 16)
            s.Color = state and Color3.new(1,1,1) or DARK_GREEN
        else func() end
    end)
end

local function updateESP()
    for _, b in pairs(espBoxes) do b:Destroy() end table.clear(espBoxes)
    if not HC.esp then return end
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local root = p.Character.HumanoidRootPart
            local box = Instance.new("BoxHandleAdornment") box.Size = p.Character:GetExtentsSize() + Vector3.new(0.5,0.5,0.5)
            box.AlwaysOnTop, box.ZIndex, box.Adornee, box.Color3, box.Transparency, box.Parent = true, 5, root, DARK_GREEN, 0.6, root
            table.insert(espBoxes, box)
        end
    end
end

local function updateHitbox()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player and p.Character then
            local hrpPart = p.Character:FindFirstChild("HumanoidRootPart")
            if hrpPart then
                if HC.hitbox then
                    hrpPart.Size = Vector3.new(HC.hitboxSize, HC.hitboxSize, HC.hitboxSize)
                    hrpPart.Transparency = 0.7 hrpPart.Material = Enum.Material.Neon hrpPart.Color = DARK_GREEN hrpPart.CanCollide = false
                else
                    hrpPart.Size = Vector3.new(2, 2, 1) hrpPart.Transparency = 1 hrpPart.CanCollide = true
                end
            end
        end
    end
end

local function loadTab(tab)
    currentTab = tab for _, v in pairs(contentFrame:GetChildren()) do if v:IsA("GuiObject") then v:Destroy() end end
    
    if tab == "Inicio" then
        local lbl = createBase("TextLabel", contentFrame, UDim2.new(1,-20,1,0), UDim2.new(0,10,0,15))
        lbl.Text, lbl.TextColor3, lbl.Font, lbl.TextSize, lbl.TextWrapped, lbl.BackgroundTransparency = "HC.ANDRES-ELENART2.0 🔥\n\nRedes @ELENART_ANDREX.\n\nDisfruta de las funciones optimizadas y fluidas con diseño Premium.", TEXT_COLOR, 14, 14, true, 1
    elseif tab == "Jugador" then
        createInteractable("WalkSpeed 100", 10, contentFrame, false, nil, function() if hum then hum.WalkSpeed = 100 end end)
        createInteractable("JumpPower 120", 60, contentFrame, false, nil, function() if hum then hum.JumpPower = 120 end end)
        createInteractable("Salto Infinito", 110, contentFrame, true, HC.infJump, function(s) HC.infJump = s end)
        createInteractable("Invisibilidad Local", 160, contentFrame, true, HC.invis, function(s) HC.invis = s if char then for _, p in pairs(char:GetDescendants()) do if p:IsA("BasePart") then p.LocalTransparencyModifier = s and 1 or 0 end end end end)
        createInteractable("Resetear Personaje", 210, contentFrame, false, nil, function() if hum then hum.Health = 0 end end)
    elseif tab == "Movimiento" then
        createInteractable("VOLAR (Fly)", 10, contentFrame, true, HC.fly, function(s)
            HC.fly = s 
            if s and hrp and hum then
                if bv then bv:Destroy() end if bg then bg:Destroy() end
                bv = Instance.new("BodyVelocity")
                bg = Instance.new("BodyGyro")
                bv.MaxForce = Vector3.new(4e5, 4e5, 4e5)
                bg.MaxTorque = Vector3.new(4e5, 4e5, 4e5)
                bv.Velocity = Vector3.new(0, 0, 0)
                bg.CFrame = cam.CFrame
                bv.Parent = hrp
                bg.Parent = hrp
                hum.PlatformStand = true
            else
                if bv then bv:Destroy() bv = nil end 
                if bg then bg:Destroy() bg = nil end 
                if hum then hum.PlatformStand = false end 
                flyDir = Vector3.new()
            end
        end)
        createInteractable("ATRAVESAR (Noclip)", 60, contentFrame, true, HC.noclip, function(s) HC.noclip = s end)
        createInteractable("AUTO ONE SHOT", 110, contentFrame, true, HC.autoOneShot, function(s)
            HC.autoOneShot = s if shotConnection then shotConnection:Disconnect() end
            if s then
                shotConnection = RunService.RenderStepped:Connect(function()
                    if not HC.autoOneShot then if shotConnection then shotConnection:Disconnect() end return end
                    local target = getClosestPlayer()
                    if target and target.Character and target.Character:FindFirstChild("Head") then
                        cam.CFrame = CFrame.new(cam.CFrame.Position, target.Character.Head.Position)
                    end
                end)
            end
        end)
    elseif tab == "Visual" then
        createInteractable("VER JUGADORES (ESP)", 10, contentFrame, true, HC.esp, function(s) HC.esp = s updateESP() end)
        createInteractable("RAYOS X (Mapa)", 60, contentFrame, true, HC.xray, function(s) HC.xray = s for _, v in pairs(workspace:GetDescendants()) do if v:IsA("BasePart") and not v:IsDescendantOf(char) then v.LocalTransparencyModifier = s and 0.6 or 0 end end end)
        createInteractable("AUMENTAR HITBOX", 110, contentFrame, true, HC.hitbox, function(s) HC.hitbox = s updateHitbox() end)
    elseif tab == "Teleport" then
        local scr = createBase("ScrollingFrame", contentFrame, UDim2.new(1,-20,1,-20), UDim2.new(0,10,0,10), Color3.fromRGB(15,20,18), 8) scr.ScrollBarThickness = 4
        local l = Instance.new("UIListLayout", scr) l.Padding = UDim.new(0,8)
        l:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function() scr.CanvasSize = UDim2.new(0,0,0,l.AbsoluteContentSize.Y+15) end)
        local count = 0
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= player then
                createInteractable("TP a: "..p.Name, count*50, scr, false, nil, function() if p.Character and p.Character:FindFirstChild("HumanoidRootPart") and hrp then hrp.CFrame = p.Character.HumanoidRootPart.CFrame + Vector3.new(0,4,0) end end)
                count = count + 1
            end
		end
	end
end

local function createGUI()
    gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui")) gui.Name, gui.ResetOnSpawn = "HC_GLOSSY_PANEL", false
    logoBtn = createBase("ImageButton", gui, UDim2.new(0,60,0,60), UDim2.new(0,20,0,20), Color3.fromRGB(20,35,28), 30)
    logoBtn.Image, logoBtn.ImageColor3, logoBtn.Visible = "rbxassetid://106477086396198", DARK_GREEN, false
    Instance.new("UIStroke", logoBtn).Color = DARK_GREEN logoBtn.MouseButton1Click:Connect(toggleUI) applyGlossyEffect(logoBtn)

    local intro = createBase("ImageLabel", gui, UDim2.new(0,0,0,0), UDim2.new(0.5,0,0.5,0), Color3.fromRGB(20,35,28), 70)
    intro.AnchorPoint, intro.Image, intro.ImageColor3 = Vector2.new(0.5,0.5), "rbxassetid://106477086396198", DARK_GREEN
    local iS = Instance.new("UIStroke", intro) iS.Color, iS.Thickness = DARK_GREEN, 3 applyGlossyEffect(intro)

    local tShow = TweenService:Create(intro, TweenInfo.new(0.6, Enum.EasingStyle.Back, 1), {Size = UDim2.new(0,140,0,140)}) tShow:Play() tShow.Completed:Wait()
    for i=1, 2 do TweenService:Create(intro, TweenInfo.new(0.3), {ImageTransparency=0.4}):Play() task.wait(0.3) TweenService:Create(intro, TweenInfo.new(0.3), {ImageTransparency=0}):Play() task.wait(0.3) end
    TweenService:Create(intro, TweenInfo.new(0.4), {Size=UDim2.new(0,180,0,180), ImageTransparency=1, BackgroundTransparency=1}):Play() TweenService:Create(iS, TweenInfo.new(0.4), {Transparency=1}):Play() task.wait(0.4) intro:Destroy()

    frame = createBase("Frame", gui, UDim2.new(0,0,0,0), UDim2.new(0.5,0,0.5,0), Color3.fromRGB(10,14,12), 14) frame.Active, frame.Draggable, frame.ClipsDescendants = true, true, true
    Instance.new("UIStroke", frame).Color = DARK_GREEN
    
    local top = createBase("Frame", frame, UDim2.new(1,0,0,45), UDim2.new(), Color3.fromRGB(20,35,28), 14) applyGlossyEffect(top, 0.1)
    local title = createBase("TextLabel", top, UDim2.new(1,-120,1,0), UDim2.new(0,15,0,0), nil) title.Text, title.TextColor3, title.Font, title.TextSize, title.BackgroundTransparency, title.TextXAlignment = "HC.ANDRES PRO — ELENART2.0🔥", DARK_GREEN, 16, 16, 1, 0

    local cBtn = createBase("TextButton", top, UDim2.new(0,32,0,32), UDim2.new(1,-40,0,6), Color3.fromRGB(30,15,15), 8) cBtn.Text, cBtn.TextColor3, cBtn.Font = "✕", Color3.fromRGB(255,80,80), 14 cBtn.MouseButton1Click:Connect(function() gui:Destroy() end)
    local mBtn = createBase("TextButton", top, UDim2.new(0,32,0,32), UDim2.new(1,-78,0,6), Color3.fromRGB(15,30,20), 8) mBtn.Text, mBtn.TextColor3, mBtn.Font = "━", DARK_GREEN, 12 mBtn.MouseButton1Click:Connect(toggleUI)

    local side = createBase("Frame", frame, UDim2.new(0,150,1,-45), UDim2.new(0,0,0,45), Color3.fromRGB(13,18,15))
    contentFrame = createBase("Frame", frame, UDim2.new(1,-150,1,-45), UDim2.new(0,150,0,45), Color3.fromRGB(8,10,9))

    local tabs = {{name="Inicio", ic="🔥 Inicio"}, {name="Jugador", ic="⚡ Jugador"}, {name="Movimiento", ic="🚀 Vuelos"}, {name="Visual", ic="👁 Visual"}, {name="Teleport", ic="📍 Teleports"}}
    for i, t in ipairs(tabs) do
        local btn = createBase("TextButton", side, UDim2.new(1,-10,0,40), UDim2.new(0,5,0,(i-1)*45+10), Color3.fromRGB(20,28,24), 6)
        btn.Text, btn.TextColor3, btn.Font, btn.TextXAlignment = "  "..t.ic, TEXT_COLOR, 14, 0 applyGlossyEffect(btn)
        btn.MouseButton1Click:Connect(function() loadTab(t.name) end)
    end

    local function createFlyBtn(txt, pos, dir)
        local b = createBase("TextButton", gui, UDim2.new(0,60,0,60), pos, Color3.fromRGB(20,35,28), 30) b.Text, b.TextSize, b.TextColor3 = txt, 22, DARK_GREEN
        Instance.new("UIStroke", b).Color = DARK_GREEN applyGlossyEffect(b)
        b.MouseButton1Down:Connect(function() flyDir = dir end) b.MouseButton1Up:Connect(function() flyDir = Vector3.new() end)
    end
    createFlyBtn("▲", UDim2.new(1,-80,0.5,-70), Vector3.new(0,1,0)) createFlyBtn("▼", UDim2.new(1,-80,0.5,10), Vector3.new(0,-1,0))

    loadTab("Inicio")
    TweenService:Create(frame, TweenInfo.new(0.4, Enum.EasingStyle.Back, 1), {Size = UDim2.new(0,540,0,350), Position = UDim2.new(0.5,-270,0.5,-175)}):Play()
end
task.wait(0.5) createGUI()

RunService.RenderStepped:Connect(function()
    if HC.fly and hrp and bv and bg and hum then
        local move = hum.MoveDirection + flyDir
        bv.Velocity = move.Magnitude > 0 and move.Unit * HC.flySpeed or Vector3.new() 
        bg.CFrame = cam.CFrame
    end
    if HC.noclip and char then 
        for _, v in pairs(char:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide = false end end 
    end
end)

task.spawn(function()
    while task.wait(2) do
        if HC.esp then updateESP() end
    end
end)

task.spawn(function()
    while task.wait(1) do
        if HC.hitbox then updateHitbox() end
    end
end)

Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function()
        if HC.hitbox then task.wait(1) updateHitbox() end
    end)
end)
