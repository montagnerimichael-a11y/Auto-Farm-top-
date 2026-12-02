--[[ ================================================================
     KING LEGACY - AUTO FARM AUTOMÁTICO v1
     Usa apenas mecânicas universais do Roblox:
       • Humanoid:MoveTo  → anda até alvos (igual jogador)
       • ProximityPrompt  → interage com quests/frutas/NPCs sozinho
       • VirtualUser      → M1 automático
     NÃO precisa de RemoteEvent nem nomes de NPCs.
     
     ⚠️ USE APENAS EM CONTA ALT. RISCO DE BAN EXISTE.
     ================================================================ ]]

local Players  = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace  = game:GetService("Workspace")
local VIM        = game:GetService("VirtualInputManager")

local P = Players.LocalPlayer
local playerGui = P:WaitForChild("PlayerGui")

-- ================================================================
-- CONFIG
-- ================================================================
local CONFIG = {
    AutoFarm      = false,   -- anda até mobs e ataca
    AutoQuest     = false,   -- interage com ProximityPrompts de NPCs de quest
    AutoCollect   = false,   -- pega frutas/itens com ProximityPrompt
    FruitESP      = false,   -- destaca frutas no mapa
    MobESP        = false,   -- destaca mobs
    AttackRange   = 20,      -- alcance do ataque (studs)
    SearchRadius  = 200,     -- raio de busca de alvos
    WalkSpeed     = 25,      -- um pouco acima do normal, mas não absurdo
}

-- ================================================================
-- UTILITÁRIOS
-- ================================================================
local function getChar()
    local c = P.Character
    if not c then return nil end
    local hum = c:FindFirstChildOfClass("Humanoid")
    local hrp = c:FindFirstChild("HumanoidRootPart")
    if hum and hrp and hum.Health > 0 then return c, hum, hrp end
    return nil
end

local function isAlive(model)
    local hum = model:FindFirstChildOfClass("Humanoid")
    return hum and hum.Health > 0
end

local function dist(a, b) return (a - b).Magnitude end

-- ================================================================
-- ESP (frutas + mobs) — usando Highlight (padrão universal)
-- ================================================================
local espHL = setmetatable({}, {__mode = "k"})

local function addESP(obj, color)
    if espHL[obj] then return end
    local hl = Instance.new("Highlight", obj)
    hl.FillColor = color
    hl.OutlineColor = Color3.new(1,1,1)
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
    -- Heurística ampla: qualquer coisa com "fruit" ou "devil" no nome
    local n = string.lower(obj.Name)
    return string.find(n, "fruit") or string.find(n, "devil")
end

local function isMob(model)
    if not model:IsA("Model") then return false end
    if model == P.Character then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    -- Ignora jogadores (queremos só NPCs)
    if Players:GetPlayerFromCharacter(model) then return false end
    return true
end

-- ================================================================
-- INTERAÇÃO AUTOMÁTICA COM ProximityPrompts
-- ================================================================
local function firePrompt(prompt)
    if not prompt or not prompt.Enabled then return end
    pcall(function()
        prompt:InputHoldBegin()
        task.wait(math.max(prompt.HoldDuration, 0.1) + 0.05)
        prompt:InputHoldEnd()
    end)
end

-- Procura prompts perto do jogador e ativa (quests, coletas, etc.)
local function autoInteractNearbyPrompts()
    local char, hum, hrp = getChar()
    if not hrp then return end

    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and obj.Enabled then
            local parent = obj.Parent
            if parent and parent:IsA("BasePart") then
                local d = dist(parent.Position, hrp.Position)
                if d <= obj.MaxActivationDistance + 2 then
                    firePrompt(obj)
                end
            end
        end
    end
end

-- ================================================================
-- ATAQUE (M1 via VirtualUser + tentativa de skill)
-- ================================================================
local lastAttack = 0
local function attackOnce()
    local now = tick()
    if now - lastAttack < 0.15 then return end
    lastAttack = now

    -- M1 universal
    pcall(function()
        VIM:SendMouseButtonEvent(0, 0, 0, true, game, 0)
        task.wait(0.03)
        VIM:SendMouseButtonEvent(0, 0, 0, false, game, 0)
    end)
end

-- ================================================================
-- LOOP: encontrar alvo e ANDAR até ele (sem teleporte = menos suspeito)
-- ================================================================
local currentTarget = nil

local function findNearestMob()
    local char, hum, hrp = getChar()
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
    local char, hum, hrp = getChar()
    if not hrp then return end

    -- 1) Se estiver perto de algum ProximityPrompt útil, ativa
    if CONFIG.AutoQuest or CONFIG.AutoCollect then
        autoInteractNearbyPrompts()
    end

    -- 2) Acha mob e vai atrás
    local mob, d = findNearestMob()
    if not mob then return end

    local eHrp = mob:FindFirstChild("HumanoidRootPart") or mob:FindFirstChild("Head")
    if not eHrp then return end

    -- Se está fora do alcance, anda até ele (MoveTo, não teleporte!)
    if d > CONFIG.AttackRange then
        hum:MoveTo(eHrp.Position)
    else
        -- Dentro do alcance: para, vira e ataca
        hum:MoveTo(hrp.Position) -- para o movimento
        -- Vira para o mob
        local look = Vector3.new(eHrp.Position.X, hrp.Position.Y, eHrp.Position.Z)
        hrp.CFrame = CFrame.new(hrp.Position, look)
        attackOnce()
    end
end

-- ================================================================
-- LOOP: coleta de fruta (anda até ela, ativa prompt)
-- ================================================================
local function findNearestFruit()
    local char, hum, hrp = getChar()
    if not hrp then return end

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
    local char, hum, hrp = getChar()
    if not hrp then return end

    local fruit = findNearestFruit()
    if not fruit then return end

    local part = fruit:IsA("BasePart") and fruit or fruit:FindFirstChildWhichIsA("BasePart")
    if not part then return end

    local d = dist(part.Position, hrp.Position)
    if d > 6 then
        hum:MoveTo(part.Position)   -- anda até a fruta
    else
        hum:MoveTo(hrp.Position)
        -- Tenta todos os prompts da fruta
        for _, obj in ipairs(fruit:GetDescendants()) do
            if obj:IsA("ProximityPrompt") then firePrompt(obj) end
        end
        -- E também tenta os prompts ao redor
        autoInteractNearbyPrompts()
    end
end

-- ================================================================
-- WALKSPEED (leve, sem exagero)
-- ================================================================
RunService.Heartbeat:Connect(function()
    if CONFIG.AutoFarm or CONFIG.AutoCollect then
        local _, hum = getChar()
        if hum and hum.WalkSpeed < CONFIG.WalkSpeed then
            hum.WalkSpeed = CONFIG.WalkSpeed
        end
    end
end)

-- ================================================================
-- LOOP PRINCIPAL
-- ================================================================
task.spawn(function()
    while true do
        task.wait(0.15)
        local ok, err = pcall(function()
            if CONFIG.AutoFarm then
                farmStep()
            elseif CONFIG.AutoCollect then
                collectStep()
            end
        end)
        if not ok then warn("[AutoFarm]", err) end
    end
end)

-- ================================================================
-- LOOP DE ESP
-- ================================================================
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
-- INTERFACE
-- ================================================================
local gui = Instance.new("ScreenGui")
gui.Name = "KL_AutoFarm"; gui.ResetOnSpawn = false
gui.Parent = playerGui

local pan = Instance.new("Frame", gui)
pan.Size = UDim2.new(0, 210, 0, 300)
pan.Position = UDim2.new(1, -230, 0, 20)
pan.BackgroundColor3 = Color3.fromRGB(12, 12, 22)
pan.BorderSizePixel = 0
Instance.new("UICorner", pan).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel", pan)
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundTransparency = 1
title.Text = "⚔️ AUTO FARM"
title.TextColor3 = Color3.fromRGB(255, 180, 40)
title.Font = Enum.Font.GothamBlack
title.TextSize = 15

local close = Instance.new("TextButton", pan)
close.Size = UDim2.new(0, 22, 0, 22)
close.Position = UDim2.new(1, -28, 0, 4)
close.Text = "X"
close.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
close.TextColor3 = Color3.new(1,1,1)
close.Font = Enum.Font.GothamBold
close.TextSize = 12
Instance.new("UICorner", close).CornerRadius = UDim.new(0, 4)
close.MouseButton1Click:Connect(function()
    CONFIG.AutoFarm = false
    CONFIG.AutoCollect = false
    clearESP()
    gui:Destroy()
end)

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
        b.TextColor3 = on and Color3.new(1,1,1) or Color3.fromRGB(200,200,200)
    end)
    return b
end

mkBtn("⚔️ AUTO FARM (MATAR)", "AutoFarm")
mkBtn("📜 AUTO QUEST (NPC)", "AutoQuest")
mkBtn("🍎 AUTO COLETAR", "AutoCollect")
mkBtn("👁️ ESP FRUTAS", "FruitESP", Color3.fromRGB(255, 130, 0))
mkBtn("💀 ESP MOBS", "MobESP", Color3.fromRGB(180, 0, 0))

-- Botão para minimizar
local bol = Instance.new("TextButton", gui)
bol.Size = UDim2.new(0, 50, 0, 50)
bol.Position = UDim2.new(0, 15, 0, 15)
bol.Text = "⚔️"
bol.TextSize = 24
bol.Font = Enum.Font.GothamBlack
bol.TextColor3 = Color3.new(1,1,1)
bol.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
bol.Visible = false
Instance.new("UICorner", bol).CornerRadius = UDim.new(1, 0)
bol.MouseButton1Click:Connect(function()
    pan.Visible = true
    bol.Visible = false
end)

print("[KL AutoFarm] Carregado. Ative os botões para começar.")
