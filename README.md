--[[ ================================================================
     KING LEGACY - AUTO FARM + LOADING
     Executado via loadstring. Conta alt apenas.
     ================================================================ ]]

local Players      = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService   = game:GetService("RunService")
local Workspace    = game:GetService("Workspace")
local VIM          = game:GetService("VirtualInputManager")

local P = Players.LocalPlayer
local playerGui = P:WaitForChild("PlayerGui")

-- ================================================================
-- 1) LOADING SCREEN
-- ================================================================
local loadGui = Instance.new("ScreenGui")
loadGui.Name = "KL_Loading"
loadGui.ResetOnSpawn = false
loadGui.IgnoreGuiInset = true
loadGui.DisplayOrder = 999
loadGui.Parent = playerGui

local bg = Instance.new("Frame", loadGui)
bg.Size = UDim2.fromScale(1, 1)
bg.BackgroundColor3 = Color3.fromRGB(4, 0, 0)
bg.BorderSizePixel = 0

local title = Instance.new("TextLabel", bg)
title.Size = UDim2.new(1, 0, 0, 60)
title.Position = UDim2.new(0, 0, 0.32, 0)
title.BackgroundTransparency = 1
title.Text = "⚔️ KING LEGACY"
title.TextColor3 = Color3.fromRGB(255, 40, 40)
title.Font = Enum.Font.GothamBlack
title.TextSize = 34
title.TextStrokeTransparency = 0.5

local sub = Instance.new("TextLabel", bg)
sub.Size = UDim2.new(1, 0, 0, 25)
sub.Position = UDim2.new(0, 0, 0.40, 0)
sub.BackgroundTransparency = 1
sub.Text = "AUTO FARM"
sub.TextColor3 = Color3.fromRGB(200, 0, 0)
sub.Font = Enum.Font.GothamBold
sub.TextSize = 16
sub.TextTransparency = 0.3

local barBg = Instance.new("Frame", bg)
barBg.Size = UDim2.new(0, 320, 0, 10)
barBg.Position = UDim2.new(0.5, -160, 0.55, 0)
barBg.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
barBg.BorderSizePixel = 0
Instance.new("UICorner", barBg).CornerRadius = UDim.new(1, 0)

local barFill = Instance.new("Frame", barBg)
barFill.Size = UDim2.new(0, 0, 1, 0)
barFill.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
barFill.BorderSizePixel = 0
Instance.new("UICorner", barFill).CornerRadius = UDim.new(1, 0)

local status = Instance.new("TextLabel", bg)
status.Size = UDim2.new(1, 0, 0, 20)
status.Position = UDim2.new(0, 0, 0.61, 0)
status.BackgroundTransparency = 1
status.Text = "Iniciando..."
status.TextColor3 = Color3.fromRGB(180, 180, 180)
status.Font = Enum.Font.Gotham
status.TextSize = 12

local percent = Instance.new("TextLabel", bg)
percent.Size = UDim2.new(1, 0, 0, 20)
percent.Position = UDim2.new(0, 0, 0.585, 0)
percent.BackgroundTransparency = 1
percent.Text = "0%"
percent.TextColor3 = Color3.fromRGB(255, 80, 80)
percent.Font = Enum.Font.GothamBold
percent.TextSize = 11

local mensagens = {
    "Carregando módulos...",
    "Verificando integridade...",
    "Preparando ESP...",
    "Ativando auto farm...",
    "Quase pronto...",
}

local totalTime = 3.5
local steps = 20
local stepTime = totalTime / steps

for i = 1, steps do
    local progresso = i / steps
    local pct = math.floor(progresso * 100)
    TweenService:Create(
        barFill,
        TweenInfo.new(stepTime, Enum.EasingStyle.Linear),
        { Size = UDim2.new(progresso, 0, 1, 0) }
    ):Play()
    percent.Text = pct .. "%"
    local msgIndex = math.min(math.floor(progresso * #mensagens) + 1, #mensagens)
    status.Text = mensagens[msgIndex]
    task.wait(stepTime)
end

status.Text = "✅ Carregado!"
status.TextColor3 = Color3.fromRGB(0, 255, 100)
task.wait(0.5)

local fade = TweenService:Create(
    bg,
    TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
    { BackgroundTransparency = 1 }
)
fade:Play()

for _, obj in ipairs(bg:GetDescendants()) do
    if obj:IsA("TextLabel") or obj:IsA("Frame") then
        pcall(function()
            TweenService:Create(obj, TweenInfo.new(0.5), {
                BackgroundTransparency = 1,
                TextTransparency = 1
            }):Play()
        end)
    end
end

fade.Completed:Wait()
loadGui:Destroy()

-- ================================================================
-- 2) CONFIG
-- ================================================================
local CONFIG = {
    AutoFarm      = false,
    AutoQuest     = false,
    AutoCollect   = false,
    FruitESP      = false,
    MobESP        = false,
    AttackRange   = 20,
    SearchRadius  = 200,
    WalkSpeed     = 25,
}

-- ================================================================
-- 3) UTILS
-- ================================================================
local function getChar()
    local c = P.Character
    if not c then return nil end
    local hum = c:FindFirstChildOfClass("Humanoid")
    local hrp = c:FindFirstChild("HumanoidRootPart")
    if hum and hrp and hum.Health > 0 then return c, hum, hrp end
    return nil
end

local function dist(a, b) return (a - b).Magnitude end

-- ================================================================
-- 4) ESP
-- ================================================================
local espHL = setmetatable({}, {__mode = "k"})

local function addESP(obj, color)
    if espHL[obj] then return end
    local hl = Instance.new("Highlight", obj)
    hl.FillColor = color
    hl.OutlineColor = Color3.new(1, 1, 1)
    hl.FillTransparency = 0.55
    espHL[obj] = hl
end

local function clearESP()
    for obj, hl in pairs(espHL) do
        pcall(function() hl:Destroy() end)
    end
    espHL = setmetatable({}, {__mode = "k"})
end

local function isFruit(obj)
    local n = string.lower(obj.Name)
    return string.find(n, "fruit") or string.find(n, "devil")
end

local function isMob(model)
    if not model:IsA("Model") then return false end
    if model == P.Character then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    if Players:GetPlayerFromCharacter(model) then return false end
    return true
end

-- ================================================================
-- 5) PROMPTS
-- ================================================================
local function firePrompt(prompt)
    if not prompt or not prompt.Enabled then return end
    pcall(function()
        prompt:InputHoldBegin()
        task.wait(math.max(prompt.HoldDuration, 0.1) + 0.05)
        prompt:InputHoldEnd()
    end)
end

local function autoInteractNearbyPrompts()
    local _, _, hrp = getChar()
    if not hrp then return end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and obj.Enabled then
            local parent = obj.Parent
            if parent and parent:IsA("BasePart") then
                if dist(parent.Position, hrp.Position) <= obj.MaxActivationDistance + 2 then
                    firePrompt(obj)
                end
            end
        end
    end
end

-- ================================================================
-- 6) ATAQUE
-- ================================================================
local lastAttack = 0
local function attackOnce()
    local now = tick()
    if now - lastAttack < 0.15 then return end
    lastAttack = now
    pcall(function()
        VIM:SendMouseButtonEvent(0, 0, 0, true, game, 0)
        task.wait(0.03)
        VIM:SendMouseButtonEvent(0, 0, 0, false, game, 0)
    end)
end

-- ================================================================
-- 7) FARM
-- ================================================================
local function findNearestMob()
    local _, _, hrp = getChar()
    if not hrp then return nil end
    local best, bestD = nil, CONFIG.SearchRadius
    for _, model in ipairs(Workspace:GetDescendants()) do
        if isMob(model) then
            local eHrp = model:FindFirstChild("HumanoidRootPart") or model:FindFirstChild("Head")
            if eHrp then
                local d = dist(eHrp.Position, hrp.Position)
                if d < bestD then best, bestD = model, d end
            end
        end
    end
    return best, bestD
end

local function farmStep()
    local _, hum, hrp = getChar()
    if not hrp then return end

    if CONFIG.AutoQuest or CONFIG.AutoCollect then
        autoInteractNearbyPrompts()
    end

    local mob, d = findNearestMob()
    if not mob then return end

    local eHrp = mob:FindFirstChild("HumanoidRootPart") or mob:FindFirstChild("Head")
    if not eHrp then return end

    if d > CONFIG.AttackRange then
        hum:MoveTo(eHrp.Position)
    else
        hum:MoveTo(hrp.Position)
        local look = Vector3.new(eHrp.Position.X, hrp.Position.Y, eHrp.Position.Z)
        hrp.CFrame = CFrame.new(hrp.Position, look)
        attackOnce()
    end
end

-- ================================================================
-- 8) COLETA
-- ================================================================
local function findNearestFruit()
    local _, _, hrp = getChar()
    if not hrp then return nil end
    local best, bestD = nil, CONFIG.SearchRadius
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if (obj:IsA("BasePart") or obj:IsA("Model")) and isFruit(obj) then
            local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
            if part then
                local d = dist(part.Position, hrp.Position)
                if d < bestD then best, bestD = obj, d end
            end
        end
    end
    return best
end

local function collectStep()
    local _, hum, hrp = getChar()
    if not hrp then return end
    local fruit = findNearestFruit()
    if not fruit then return end
    local part = fruit:IsA("BasePart") and fruit or fruit:FindFirstChildWhichIsA("BasePart")
    if not part then return end
    if dist(part.Position, hrp.Position) > 6 then
        hum:MoveTo(part.Position)
    else
        hum:MoveTo(hrp.Position)
        for _, obj in ipairs(fruit:GetDescendants()) do
            if obj:IsA("ProximityPrompt") then firePrompt(obj) end
        end
        autoInteractNearbyPrompts()
    end
end

-- ================================================================
-- 9) LOOPS
-- ================================================================
RunService.Heartbeat:Connect(function()
    if CONFIG.AutoFarm or CONFIG.AutoCollect then
        local _, hum = getChar()
        if hum and hum.WalkSpeed < CONFIG.WalkSpeed then
            hum.WalkSpeed = CONFIG.WalkSpeed
        end
    end
end)

task.spawn(function()
    while true do
        task.wait(0.15)
        pcall(function()
            if CONFIG.AutoFarm then farmStep()
            elseif CONFIG.AutoCollect then collectStep() end
        end)
    end
end)

task.spawn(function()
    while true do
        task.wait(1)
        if CONFIG.FruitESP or CONFIG.MobESP then
            for _, obj in ipairs(Workspace:GetDescendants()) do
                if CONFIG.FruitESP and (obj:IsA("BasePart") or obj:IsA("Model")) and isFruit(obj) then
                    addESP(obj, Color3.fromRGB(255, 130, 0))
                elseif CONFIG.MobESP and isMob(obj) then
                    addESP(obj, Color3.fromRGB(255, 0, 0))
                end
            end
        else
            clearESP()
        end
    end
end)

-- ================================================================
-- 10) GUI
-- ================================================================
local gui = Instance.new("ScreenGui")
gui.Name = "KL_AutoFarm"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local pan = Instance.new("Frame", gui)
pan.Size = UDim2.new(0, 210, 0, 300)
pan.Position = UDim2.new(1, -230, 0, 20)
pan.BackgroundColor3 = Color3.fromRGB(12, 12, 22)
pan.BorderSizePixel = 0
Instance.new("UICorner", pan).CornerRadius = UDim.new(0, 10)

local title2 = Instance.new("TextLabel", pan)
title2.Size = UDim2.new(1, 0, 0, 30)
title2.BackgroundTransparency = 1
title2.Text = "⚔️ AUTO FARM"
title2.TextColor3 = Color3.fromRGB(255, 180, 40)
title2.Font = Enum.Font.GothamBlack
title2.TextSize = 15

local close = Instance.new("TextButton", pan)
close.Size = UDim2.new(0, 22, 0, 22)
close.Position = UDim2.new(1, -28, 0, 4)
close.Text = "X"
close.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
close.TextColor3 = Color3.new(1, 1, 1)
close.Font = Enum.Font.GothamBold
close.TextSize = 12
Instance.new("UICorner", close).CornerRadius = UDim.new(0, 4)
close.MouseButton1Click:Connect(function()
    CONFIG.AutoFarm = false
    CONFIG.AutoCollect = false
    clearESP()
    gui:Destroy()
end)

local minBtn = Instance.new("TextButton", pan)
minBtn.Size = UDim2.new(0, 22, 0, 22)
minBtn.Position = UDim2.new(1, -54, 0, 4)
minBtn.Text = "-"
minBtn.BackgroundColor3 = Color3.fromRGB(40, 0, 0)
minBtn.TextColor3 = Color3.fromRGB(255, 0, 0)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 14
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 4)

local sc = Instance.new("ScrollingFrame", pan)
sc.Size = UDim2.new(1, -10, 1, -40)
sc.Position = UDim2.new(0, 5, 0, 35)
sc.BackgroundTransparency = 1
sc.CanvasSize = UDim2.new()
sc.AutomaticCanvasSize = Enum.AutomaticSize.Y
sc.ScrollBarThickness = 3
sc.ScrollBarImageColor3 = Color3.fromRGB(255, 100, 0)

local lay = Instance.new("UIListLayout", sc)
lay.Padding = UDim.new(0, 5)
lay.HorizontalAlignment = Enum.HorizontalAlignment.Center

local function mkBtn(txt, key, color)
    color = color or Color3.fromRGB(150, 30, 30)
    local b = Instance.new("TextButton", sc)
    b.Size = UDim2.new(0.95, 0, 0, 32)
    b.Text = txt
    b.BackgroundColor3 = Color3.fromRGB(30, 30, 45)
    b.TextColor3 = Color3.fromRGB(200, 200, 200)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 11
    b.LayoutOrder = #sc:GetChildren()
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
    b.MouseButton1Click:Connect(function()
        CONFIG[key] = not CONFIG[key]
        local on = CONFIG[key]
        b.BackgroundColor3 = on and color or Color3.fromRGB(30, 30, 45)
        b.TextColor3 = on and Color3.new(1, 1, 1) or Color3.fromRGB(200, 200, 200)
    end)
end

mkBtn("⚔️ AUTO FARM (MATAR)", "AutoFarm")
mkBtn("📜 AUTO QUEST (NPC)", "AutoQuest")
mkBtn("🍎 AUTO COLETAR", "AutoCollect")
mkBtn("👁️ ESP FRUTAS", "FruitESP", Color3.fromRGB(255, 130, 0))
mkBtn("💀 ESP MOBS", "MobESP", Color3.fromRGB(180, 0, 0))

local bol = Instance.new("TextButton", gui)
bol.Size = UDim2.new(0, 50, 0, 50)
bol.Position = UDim2.new(0, 15, 0, 15)
bol.Text = "⚔️"
bol.TextSize = 24
bol.Font = Enum.Font.GothamBlack
bol.TextColor3 = Color3.new(1, 1, 1)
bol.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
bol.Visible = false
Instance.new("UICorner", bol).CornerRadius = UDim.new(1, 0)

minBtn.MouseButton1Click:Connect(function()
    pan.Visible = false
    bol.Visible = true
end)
bol.MouseButton1Click:Connect(function()
    pan.Visible = true
    bol.Visible = false
end)

print("[KL AutoFarm] ✅ Carregado!")
