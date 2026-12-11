# TTM-HUB
Script Lua de muscle legends
--==================================================
-- TTM HUB - DEMON EDITION (BY JEAN)
-- Muscle Legends
--==================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CollectionService = game:GetService("CollectionService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local VirtualUser = game:GetService("VirtualUser")
local UserInputService = game:GetService("UserInputService")
local Stats = game:GetService("Stats")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local MUSCLE_LEGENDS_PLACE_ID = 3623096087
local Whitelist = { UserIds = { 11564446057 }, Names = {} }

if game.PlaceId ~= MUSCLE_LEGENDS_PLACE_ID then
    warn("[TTM HUB] Solo funciona en Muscle Legends.")
    return
end

local function IsWhitelisted()
    for _, id in ipairs(Whitelist.UserIds) do
        if LocalPlayer.UserId == id then return true end
    end
    for _, name in ipairs(Whitelist.Names) do
        if LocalPlayer.Name == name then return true end
    end
    return false
end

if not IsWhitelisted() then
    warn("[TTM HUB] No autorizado.")
    return
end

--==================================================
-- ESTADO
--==================================================

local State = {
    AutoRepFarm = false,
    AutoSell = { Enabled = false, Conn = nil, Sold = 0, Status = "Idle", SelectedPets = {}, KeepOnePerType = false },
    AutoEvo  = { Enabled = false, Conn = nil, Evolved = 0, Status = "Idle", SelectedPets = {}, KeepOneBase = false },
    AutoFarmBoss = false,
    CurrentBoss = "None",
    BossSelection = { Boss1 = true, Boss2 = true, Boss3 = true, Boss4 = true, Boss5 = true, RainbowBoss = true },
    AutoFarmingRebirth = false,
    AutoFarmingNormal = false,
    AutoJoinBrawl = false,
    AutoBrawlKill = false,
    AutoKill = false,
    AutoKillWhitelist = {},
    AutoKillTargets = {},
    SpectateTarget = nil,
    AutoBuyPet = false,
    AutoBuyAura = false,
    SelectedPet = "",
    SelectedAura = "",
    AutoOpenCrystal = false,
    SelectedCrystal = "",
    AutoSpinWheel = false,
    AntiAFK = false,
    LockPosition = false,
    ShowHealthBars = true,
    AutoEquipWeight = false,
    FastTools = false,
    SelectedTools = {},
    UI_Open = true,
    UI_Key = Enum.KeyCode.RightShift,
    ZeroDegreesPos = nil,
}

--==================================================
-- UI BASE
--==================================================

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "TTM_Demon_Edition"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.DisplayOrder = 999
ScreenGui.Parent = PlayerGui

local FloatingBtn = Instance.new("TextButton")
FloatingBtn.Size = UDim2.new(0, 55, 0, 55)
FloatingBtn.Position = UDim2.new(0, 20, 0, 80)
FloatingBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
FloatingBtn.Text = "TTM"
FloatingBtn.TextColor3 = Color3.new(1, 1, 1)
FloatingBtn.TextSize = 16
FloatingBtn.Font = Enum.Font.GothamBold
FloatingBtn.BorderSizePixel = 0
FloatingBtn.Active = true
FloatingBtn.Draggable = true
FloatingBtn.Parent = ScreenGui
Instance.new("UICorner", FloatingBtn).CornerRadius = UDim.new(1, 0)
local FloatStroke = Instance.new("UIStroke", FloatingBtn)
FloatStroke.Color = Color3.fromRGB(255, 50, 50)
FloatStroke.Thickness = 2

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 620, 0, 420)
Main.Position = UDim2.new(0.5, -310, 0.5, -210)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 10)
local Stroke = Instance.new("UIStroke", Main)
Stroke.Color = Color3.fromRGB(180, 0, 0)
Stroke.Thickness = 2

local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, -100, 0, 40)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "TTM HUB - DEMON EDITION"
Title.TextColor3 = Color3.fromRGB(220, 0, 0)
Title.TextSize = 19
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left

local Close = Instance.new("TextButton", Main)
Close.Size = UDim2.new(0, 35, 0, 30)
Close.Position = UDim2.new(1, -80, 0, 5)
Close.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
Close.Text = "X"; Close.TextColor3 = Color3.new(1, 1, 1)
Close.Font = Enum.Font.GothamBold; Close.TextSize = 16
Instance.new("UICorner", Close).CornerRadius = UDim.new(0, 5)

local Minimize = Instance.new("TextButton", Main)
Minimize.Size = UDim2.new(0, 35, 0, 30)
Minimize.Position = UDim2.new(1, -40, 0, 5)
Minimize.BackgroundColor3 = Color3.fromRGB(90, 90, 90)
Minimize.Text = "-"; Minimize.TextColor3 = Color3.new(1, 1, 1)
Minimize.Font = Enum.Font.GothamBold; Minimize.TextSize = 20
Instance.new("UICorner", Minimize).CornerRadius = UDim.new(0, 5)

local function SetUIVisible(v)
    State.UI_Open = v
    Main.Visible = v
    FloatingBtn.BackgroundColor3 = v and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(60, 60, 60)
    FloatingBtn.Text = v and "TTM" or ">"
end
Close.MouseButton1Click:Connect(function() SetUIVisible(false) end)
Minimize.MouseButton1Click:Connect(function() SetUIVisible(false) end)
FloatingBtn.MouseButton1Click:Connect(function() SetUIVisible(not State.UI_Open) end)
UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == State.UI_Key then SetUIVisible(not State.UI_Open) end
end)

local Tabs = Instance.new("ScrollingFrame", Main)
Tabs.Size = UDim2.new(0, 130, 1, -50)
Tabs.Position = UDim2.new(0, 5, 0, 45)
Tabs.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Tabs.BorderSizePixel = 0; Tabs.ScrollBarThickness = 3
Tabs.CanvasSize = UDim2.new(0, 0, 0, 0)
Tabs.AutomaticCanvasSize = Enum.AutomaticSize.Y
Instance.new("UICorner", Tabs).CornerRadius = UDim.new(0, 8)
local TabLayout = Instance.new("UIListLayout", Tabs)
TabLayout.Padding = UDim.new(0, 5)

local Content = Instance.new("Frame", Main)
Content.Size = UDim2.new(1, -150, 1, -55)
Content.Position = UDim2.new(0, 145, 0, 50)
Content.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
Content.BorderSizePixel = 0
Instance.new("UICorner", Content).CornerRadius = UDim.new(0, 8)

local CurrentPage
local Pages = {}

local function CreatePage(name)
    local P = Instance.new("ScrollingFrame")
    P.Size = UDim2.new(1, -10, 1, -10)
    P.Position = UDim2.new(0, 5, 0, 5)
    P.BackgroundTransparency = 1; P.BorderSizePixel = 0
    P.ScrollBarThickness = 4; P.Visible = false
    P.CanvasSize = UDim2.new(0, 0, 0, 0)
    P.AutomaticCanvasSize = Enum.AutomaticSize.Y
    P.Parent = Content
    local L = Instance.new("UIListLayout", P); L.Padding = UDim.new(0, 6)
    Pages[name] = P
    return P
end

local function CreateLabel(parent, title, desc)
    local L = Instance.new("TextLabel", parent)
    L.Size = UDim2.new(1, -8, 0, 48)
    L.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    L.TextColor3 = Color3.new(1, 1, 1); L.TextSize = 12
    L.Font = Enum.Font.Gotham; L.TextWrapped = true
    L.TextXAlignment = Enum.TextXAlignment.Left
    L.Text = "  " .. title .. "\n  " .. desc
    Instance.new("UICorner", L).CornerRadius = UDim.new(0, 6)
    return L
end

local function CreateButton(parent, title, cb)
    local B = Instance.new("TextButton", parent)
    B.Size = UDim2.new(1, -8, 0, 34)
    B.BackgroundColor3 = Color3.fromRGB(45, 15, 15)
    B.Text = "  " .. title; B.TextColor3 = Color3.new(1, 1, 1)
    B.TextSize = 12; B.Font = Enum.Font.GothamBold
    B.TextXAlignment = Enum.TextXAlignment.Left
    Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
    B.MouseButton1Click:Connect(cb)
    return B
end

local function CreateToggle(parent, title, default, cb)
    local B = Instance.new("TextButton", parent)
    B.Size = UDim2.new(1, -8, 0, 34)
    B.BackgroundColor3 = default and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(45, 15, 15)
    B.Text = "  " .. title .. ": " .. (default and "ON" or "OFF")
    B.TextColor3 = Color3.new(1, 1, 1); B.TextSize = 12
    B.Font = Enum.Font.GothamBold
    B.TextXAlignment = Enum.TextXAlignment.Left
    Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
    local on = default
    B.MouseButton1Click:Connect(function()
        on = not on
        B.Text = "  " .. title .. ": " .. (on and "ON" or "OFF")
        B.BackgroundColor3 = on and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(45, 15, 15)
        cb(on)
    end)
    return B
end

local function CreateTab(name, page)
    local B = Instance.new("TextButton", Tabs)
    B.Size = UDim2.new(1, -8, 0, 32)
    B.BackgroundColor3 = Color3.fromRGB(45, 15, 15)
    B.Text = name; B.TextColor3 = Color3.new(1, 1, 1)
    B.TextSize = 12; B.Font = Enum.Font.GothamBold
    Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
    B.MouseButton1Click:Connect(function()
        if CurrentPage then CurrentPage.Visible = false end
        CurrentPage = page; page.Visible = true
    end)
end

--==================================================
-- UTILIDADES
--==================================================

local function GetCharacter() return LocalPlayer.Character end
local function GetHRP()
    local c = GetCharacter(); return c and c:FindFirstChild("HumanoidRootPart")
end

local function GetStats()
    local ls = LocalPlayer:FindFirstChild("leaderstats")
    local s = ls and ls:FindFirstChild("Strength")
    local r = ls and ls:FindFirstChild("Rebirths")
    local d = ls and ls:FindFirstChild("Durability")
    return { Str = s and tonumber(s.Value) or 0, Dur = d and tonumber(d.Value) or 0, Reb = r and tonumber(r.Value) or 0 }
end

local function GetRequiredStrength() return math.floor(5000 + 2500 * GetStats().Reb) end

local function FirePunch()
    local ev = LocalPlayer:FindFirstChild("muscleEvent")
    if ev then pcall(function()
        ev:FireServer("punch", "leftHand"); ev:FireServer("punch", "rightHand")
    end) end
end

local function FireRep(n)
    local ev = LocalPlayer:FindFirstChild("muscleEvent")
    if ev then for _ = 1, n or 1 do pcall(function() ev:FireServer("rep") end) end end
end

local function StartAutoRep()
    task.spawn(function()
        local lag = false
        while State.AutoRepFarm do
            local ok, ping = pcall(function() return Stats.Network.ServerStatsItem["Data Ping"]:GetValue() end)
            ping = (ok and ping) or 999
            if ping > 5000 then lag = true elseif ping <= 300 then lag = false end
            if not lag then FireRep(55) end
            task.wait(0.05)
        end
    end)
end

--==================================================
-- PETS
--==================================================

local function GetAllPets()
    local out = {}
    local f = LocalPlayer:FindFirstChild("petsFolder")
    if not f then return out end
    for _, s in ipairs(f:GetChildren()) do
        if s:IsA("Folder") and not string.find(string.lower(s.Name), "aura") then
            for _, p in ipairs(s:GetChildren()) do table.insert(out, p) end
        elseif not string.find(string.lower(s.Name), "aura") then
            table.insert(out, s)
        end
    end
    return out
end

local function IsPetEquipped(pet)
    local eq = LocalPlayer:FindFirstChild("equippedPets")
    if not eq then return false end
    for _, h in ipairs(eq:GetChildren()) do
        if h == pet then return true end
        for _, d in ipairs(h:GetDescendants()) do
            if d:IsA("ObjectValue") and d.Value == pet then return true end
        end
    end
    return false
end

local function FindSellRemote()
    local r = ReplicatedStorage:FindFirstChild("rEvents")
    if not r then return nil end
    for _, n in ipairs({"sellPetEvent","sellPetRemote","sellPet","sellPetsEvent","sellPetFunction"}) do
        local o = r:FindFirstChild(n)
        if o and (o:IsA("RemoteEvent") or o:IsA("RemoteFunction")) then return o end
    end
end

local function SellPet(remote, pet)
    if not remote or not pet or not pet.Parent then return false end
    return pcall(function()
        if remote:IsA("RemoteFunction") then remote:InvokeServer("sellPet", pet)
        else remote:FireServer("sellPet", pet) end
    end)
end

local function StartAutoSell()
    if State.AutoSell.Enabled then return end
    State.AutoSell.Enabled = true; State.AutoSell.Sold = 0
    State.AutoSell.Conn = task.spawn(function()
        local remote = FindSellRemote()
        if not remote then State.AutoSell.Status = "No sell remote"; State.AutoSell.Enabled = false; return end
        State.AutoSell.Status = "Running"
        while State.AutoSell.Enabled do
            local groups = {}
            for _, p in ipairs(GetAllPets()) do
                if State.AutoSell.SelectedPets[p.Name] and not IsPetEquipped(p) then
                    groups[p.Name] = groups[p.Name] or {}
                    table.insert(groups[p.Name], p)
                end
            end
            for _, list in pairs(groups) do
                local limit = State.AutoSell.KeepOnePerType and (#list - 1) or #list
                for i = 1, math.max(0, limit) do
                    if not State.AutoSell.Enabled then break end
                    if SellPet(remote, list[i]) then State.AutoSell.Sold = State.AutoSell.Sold + 1 end
                    task.wait(0.03)
                end
            end
            State.AutoSell.Status = "Sold: " .. State.AutoSell.Sold
            task.wait(0.3)
        end
    end)
end

local function StopAutoSell()
    State.AutoSell.Enabled = false
    if State.AutoSell.Conn then task.cancel(State.AutoSell.Conn); State.AutoSell.Conn = nil end
    State.AutoSell.Status = "Idle"
end

local function FindEvoRemote()
    local r = ReplicatedStorage:FindFirstChild("rEvents")
    if not r then return nil end
    for _, n in ipairs({"evolvePetEvent","evolvePetRemote","evoPetEvent","evoPetRemote","petEvolutionEvent"}) do
        local o = r:FindFirstChild(n)
        if o and (o:IsA("RemoteEvent") or o:IsA("RemoteFunction")) then return o end
    end
end

local function StartAutoEvo()
    if State.AutoEvo.Enabled then return end
    State.AutoEvo.Enabled = true; State.AutoEvo.Evolved = 0
    State.AutoEvo.Conn = task.spawn(function()
        local remote = FindEvoRemote()
        if not remote then State.AutoEvo.Status = "No evo remote"; State.AutoEvo.Enabled = false; return end
        State.AutoEvo.Status = "Running"
        while State.AutoEvo.Enabled do
            local groups = {}
            for _, p in ipairs(GetAllPets()) do
                if State.AutoEvo.SelectedPets[p.Name] then
                    groups[p.Name] = groups[p.Name] or {}
                    table.insert(groups[p.Name], p)
                end
            end
            for _, list in pairs(groups) do
                local keep = State.AutoEvo.KeepOneBase and 1 or 0
                for i = 1, #list - keep do
                    if not State.AutoEvo.Enabled then break end
                    pcall(function()
                        if remote:IsA("RemoteFunction") then remote:InvokeServer("evolvePet", list[i])
                        else remote:FireServer("evolvePet", list[i]) end
                    end)
                    State.AutoEvo.Evolved = State.AutoEvo.Evolved + 1
                    task.wait(0.08)
                end
            end
            State.AutoEvo.Status = "Evolved: " .. State.AutoEvo.Evolved
            task.wait(0.5)
        end
    end)
end

local function StopAutoEvo()
    State.AutoEvo.Enabled = false
    if State.AutoEvo.Conn then task.cancel(State.AutoEvo.Conn); State.AutoEvo.Conn = nil end
    State.AutoEvo.Status = "Idle"
end

--==================================================
-- BOSS + CHEST
--==================================================

local BOSS_DISPLAY = {
    Boss1 = "Common Boss", Boss2 = "Rare Boss", Boss3 = "Epic Boss",
    Boss4 = "Legendary Boss", Boss5 = "Mythical Boss", RainbowBoss = "Rainbow Boss",
}
local ChestSeen = setmetatable({}, { __mode = "k" })

local function MakeHitbox(boss)
    if not boss then return nil end
    local e = boss:FindFirstChild("Hitbox")
    if e and e:IsA("BasePart") then return e end
    local base = boss:FindFirstChild("BossDamageHitbox", true)
        or boss:FindFirstChild("HumanoidRootPart") or boss.PrimaryPart
        or boss:FindFirstChildWhichIsA("BasePart")
    if not base then return nil end
    local hb = Instance.new("Part")
    hb.Name = "Hitbox"; hb.Size = Vector3.new(12,12,12)
    hb.Transparency = 1; hb.CanCollide = false; hb.CanTouch = true
    hb.Massless = true; hb.Anchored = false; hb.CFrame = base.CFrame
    local w = Instance.new("WeldConstraint"); w.Part0 = base; w.Part1 = hb; w.Parent = hb
    hb.Parent = boss
    return hb
end

local function GetBossList()
    local list = {}
    local ev = Workspace:FindFirstChild("Events")
    local arena = ev and ev:FindFirstChild("BossArena")
    if arena then
        for _, c in ipairs(arena:GetChildren()) do
            if c:IsA("Model") and State.BossSelection[c.Name] then table.insert(list, c) end
        end
    end
    for _, c in ipairs(CollectionService:GetTagged("BossEventBoss")) do
        if State.BossSelection[c.Name] then table.insert(list, c) end
    end
    return list
end

local function GetBossHealth(boss)
    local s = boss:FindFirstChild("stats")
    local hp = s and s:FindFirstChild("Health")
    if hp and hp:IsA("ValueBase") and type(hp.Value) == "number" then return hp.Value end
    local hum = boss:FindFirstChildOfClass("Humanoid")
    if hum then return hum.Health end
end

local function AttackTarget(target, hitbox)
    local char = GetCharacter()
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum or hum.Health <= 0 then return end
    local bp = LocalPlayer:FindFirstChild("Backpack")
    local punch = char:FindFirstChild("Punch") or (bp and bp:FindFirstChild("Punch"))
    if punch and punch.Parent == bp then hum:EquipTool(punch) end
    local head = target:FindFirstChild("Head", true)
    local pos = head and head.Position or (hitbox.Position + Vector3.new(0, hitbox.Size.Y * 0.35, 0))
    hrp.CFrame = CFrame.lookAt(pos + Vector3.new(0, 8, 0), pos)
    hrp.AssemblyLinearVelocity = Vector3.zero
    hrp.AssemblyAngularVelocity = Vector3.zero
    local lh, rh = char:FindFirstChild("LeftHand"), char:FindFirstChild("RightHand")
    if lh and rh then
        pcall(function()
            firetouchinterest(hitbox, rh, 0); firetouchinterest(hitbox, rh, 1)
            firetouchinterest(hitbox, lh, 0); firetouchinterest(hitbox, lh, 1)
        end)
    end
    FirePunch()
    if punch and punch.Parent == char then pcall(function() punch:Activate() end) end
end

local function ClaimChest(boss, prompt, part)
    ChestSeen[boss] = true
    task.wait(0.3)
    local hrp = GetHRP()
    if hrp and part.Parent then
        pcall(function()
            hrp.CFrame = CFrame.lookAt(part.Position + Vector3.new(0,3,4), part.Position)
            hrp.AssemblyLinearVelocity = Vector3.zero
        end)
    end
    task.wait(0.2)
    for _ = 1, 6 do
        if not State.AutoFarmBoss or not boss.Parent then break end
        local ok = false
        if prompt and prompt.Parent and type(fireproximityprompt) == "function" then
            ok = pcall(fireproximityprompt, prompt)
        end
        if not ok then
            pcall(function()
                VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.E, false, game)
                task.wait(0.1)
                VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.E, false, game)
            end)
        end
        task.wait(0.5)
    end
end

local function FindChest()
    for _, c in ipairs(CollectionService:GetTagged("BossEventChest")) do
        if c:IsDescendantOf(Workspace) and not ChestSeen[c] then
            local p = c:FindF
