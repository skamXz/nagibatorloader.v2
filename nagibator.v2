--!nocheck
--!nolint
--[[
    nagibator.v2  (бывший skeet.hub)  v3.3
    Вкладки: Aim | Swap | ESP | Visuals | Players | Misc | Config (+ Whitelist у владельца в сборке с вайт-листом)
    Меню: RightShift (меняется в CONFIG). Размер меню меняется за правый нижний угол.
    Panic key (по умолчанию End): мгновенно прячет меню и всё, что рисуется на экране; повторное нажатие возвращает.

    AIM      Aimbot, Silent Aim, Triggerbot, Repeat fire, Shoot back (стреляет в ответ, когда стреляет выбранный игрок)
    ESP      боксы, имена, HP, оружие, скелет, трейсеры, chams, прицел
    VISUALS  свечение, аура, нимб, шлейф, звёздное небо, bloom, тонировка
    PLAYERS  список игроков: Friend (скрипт игнорирует) / Target, авто-френд новых
    MISC     скорость, прыжок, Fly, Noclip, FOV камеры, список биндов
    CONFIG   конфиги, клавиша меню, выгрузка

    Шестерёнка у бинда (или правый клик по нему) открывает список режимов: hold / toggle / always.
    CONFIG: цвета всего меню, шрифт, масштаб, фото в меню, свой курсор.

    Требования к эксплойту (чего нет - то просто отключается):
      Drawing API -> ESP и FOV-круги | hookmetamethod -> Silent Aim
      writefile/readfile -> конфиги  | mouse1click или VirtualInputManager -> клики
]]

local env = (type(getgenv) == "function" and getgenv()) or _G
if env.SkeetHubUnload then pcall(env.SkeetHubUnload) end
if env.UniversalHubUnload then pcall(env.UniversalHubUnload) end

----------------------------------------------------------------------
-- Сервисы и возможности эксплойта
----------------------------------------------------------------------
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")
local TeleportService = game:GetService("TeleportService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

local hasDrawingOk, drawingNew = pcall(function() return Drawing.new end)
local hasDrawing = hasDrawingOk and drawingNew ~= nil
local hasHook = type(hookmetamethod) == "function"
    and type(getnamecallmethod) == "function"
    and type(checkcaller) == "function"
local hasFS = type(writefile) == "function" and type(readfile) == "function"
    and type(isfolder) == "function" and type(makefolder) == "function"
    and type(listfiles) == "function" and type(isfile) == "function"
local ncc = (type(newcclosure) == "function") and newcclosure or function(f) return f end

local VIM = nil
pcall(function() VIM = game:GetService("VirtualInputManager") end)
local hasClick = type(mouse1click) == "function"
    or (type(mouse1press) == "function" and type(mouse1release) == "function")
    or VIM ~= nil

local Unloaded = false
-- Panic: пока on = true, меню, оверлеи и всё на Drawing скрыто (см. newDrawing и UI.setPanic)
local Panic = { on = false, off = setmetatable({}, { __index = function() return false end }) } -- off: "всё выключено"
local connections = {}
local function track(conn)
    connections[#connections + 1] = conn
    return conn
end

track(Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
    Camera = Workspace.CurrentCamera
end))

----------------------------------------------------------------------
-- Настройки (всё, что сохраняется в конфиг)
----------------------------------------------------------------------
local Settings = {
    Aimbot = {
        Enabled = false, Key = "MouseButton2", Mode = "Hold",
        Smooth = 4, FOV = 150, ShowFOV = true, FOVColor = "White",
        TargetPart = "Head", Priority = "Cursor", Prediction = 0,
        TeamCheck = true, WallCheck = true, MaxDistance = 1000,
        Shake = false, ShakeAmount = 40, -- Aim shake: камера целится в разные точки на теле цели
    },
    Silent = {
        Enabled = false, Key = "None", Mode = "Toggle",
        HitChance = 100, FOV = 200, ShowFOV = true, FOVColor = "Purple",
        WeaponFOV = false, RevFOV = 180, DBFOV = 220, ShotgunFOV = 220,
        TargetPart = "Head", Priority = "Cursor", Prediction = 0,
        Shake = true, ShakeAmount = 50, -- Aim shake: каждый выстрел в чуть другую точку на теле цели
        TeamCheck = true, WallCheck = true,
        CameraRays = false, ShootPayload = true, MaxDistance = 1000,
        OnlyOnShot = true, -- подмена только пока ты стреляешь (ЛКМ зажата или стреляет скрипт)
        -- дальность цели по типу оружия: дальний игрок не перехватывает цель у ближнего
        WeaponDist = true, RevDist = 250, DBDist = 100, ShotgunDist = 100, OtherDist = 500,
        ShootPayloadShotguns = true,
        -- DB и шотганы: пока идёт стрельба, лучи камеры и Mouse.UnitRay тоже смотрят на цель,
        -- а перед выстрелом серверу уходит позиция мыши на цели (иначе первый выстрел идёт по старой)
        CameraRaysShotguns = true, MouseSync = true,
        LockOnShot = true, -- во время выстрела цель не меняется на другого игрока
        -- разброс DB и шотганов: пеллеты сохраняют свой разброс вокруг цели (SpreadScale = % от обычного)
        KeepSpread = true, SpreadScale = 100,
        Debug = false,
    },
    -- Aim viewer: линия, куда целятся другие игроки
    AimView = {
        Enabled = false, Color = "Orange", Thickness = 1,
        Length = 120, MaxDistance = 500,
        OnlyArmed = true, ShowFriends = false, WarnAtMe = true,
        AutoOnSpectate = true, -- при входе в спектейт сам включается (и выключается при выходе)
    },
    Trigger = {
        Enabled = false, Key = "None", Mode = "Hold",
        Delay = 0, Interval = 100, Tolerance = 0,
        HeadOnly = false, NeedTool = true, KnifeCheck = true, UseSilent = false,
        TeamCheck = true, MaxDistance = 500,
        WeaponDist = false, RevDist = 175, DBDist = 150, ShotgunDist = 150, OtherDist = 250,
    },
    RepeatFire = {
        Enabled = false, Key = "MouseButton1", Mode = "Hold",
        Interval = 60, GunsOnly = true,
    },
    -- Shoot back: когда выбранный игрок стреляет (падает Ammo его оружия), скрипт стреляет в ответ.
    -- Picks: UserId выбранных игроков через запятую (в таком виде список хранится в конфиге).
    -- AimAtShooter: на время выстрела Silent aim наводится на стрелка (только если он в прямой видимости).
    ShootBack = {
        Enabled = false, Key = "None", Mode = "Toggle",
        Range = 250, NeedVisible = true, AimAtShooter = true, OnlyAtMe = false,
        Cooldown = 30, Sounds = true, Picks = "",
    },
    -- Weapon swap: у каждого оружия своё правило. To / Then - куда переключиться после
    -- выстрела (Off = никуда), Delay - через сколько мс после выстрела переключаться.
    Swap = {
        Enabled = false, Key = "None", Mode = "Toggle",
        Fire = true, EquipDelay = 30, Return = true, Debug = false,
        OnManual = true, OnAuto = true, -- свапать после своих выстрелов / после выстрелов Triggerbot
        -- EmptyKey: клавиша слота, которую нажать, когда у этого оружия кончились патроны
        -- Shots: сколько выстрелов этим оружием сделать, прежде чем запускать свап (DB: оба патрона)
        DB = { To = "Shotgun", Then = "Revolver", Delay = 120, EmptyKey = "None", Shots = 2 }, -- сервер должен успеть увидеть DB в руках
        Revolver = { To = "Off", Then = "Off", Delay = 0, EmptyKey = "None", Shots = 1 },
        Shotgun = { To = "Off", Then = "Off", Delay = 0, EmptyKey = "None", Shots = 1 },
        Tactical = { To = "Off", Then = "Off", Delay = 0, EmptyKey = "None", Shots = 1 },
    },
    Checks = {
        Knock = true, Grabbed = true, ForceField = true, MinHP = 0,
        IgnoreTransparent = true, RobloxFriends = false,
        EffectsFolder = "BodyEffects", KOName = "K.O", DeadName = "Dead",
    },
    -- RevengeTarget: кто тебя убил, тот сразу становится Target
    Roster = { AutoFriend = true, QuickKey = "None", GroupFriend = false, GroupIds = "", RevengeTarget = true },
    ESP = {
        Enabled = false, Box = true, Name = true, Health = true, Distance = true,
        Weapon = true, KOTag = true, Skeleton = false, Tracer = false, Chams = false,
        ShowFriends = true, TargetLine = false, -- TargetLine: жёлтая точка и линия от центра экрана к цели (выкл. по умолчанию)
        TeamCheck = true, TeamColor = false,
        Color = "Red", FriendColor = "Green", MaxDistance = 2000,
    },
    Visuals = {
        Crosshair = false, CrossSize = 8, CrossGap = 4, CrossColor = "White",
        SelfGlow = false, SelfGlowColor = "Cyan",
        Aura = false, AuraColor = "Purple",
        Halo = false, HaloColor = "Cyan",
        Trail = false, TrailColor = "Purple",
    },
    World = {
        Fullbright = false, NoFog = false,
        TimeOn = false, Time = 0,
        Stars = false,
        Bloom = false, BloomIntensity = 1,
        Tint = false, TintColor = "Purple", Saturation = 0.2,
    },
    Move = { SpeedOn = false, Speed = 24, JumpOn = false, Jump = 50, InfJump = false },
    Fly = { Enabled = false, Key = "None", Mode = "Toggle", Speed = 50 },
    Noclip = { Enabled = false, Key = "None", Mode = "Toggle" },
    Misc = {
        AntiAFK = true, ShowBinds = true, FireMethod = "Auto",
        FOVOn = false, FOV = 90, MenuKey = "RightShift", PanicKey = "End",
        TextLift = 1,
    },
    -- Внешний вид меню: все цвета в hex, меняются в CONFIG
    Theme = {
        Accent = "#F26A13", Bg = "#121212", Strip = "#191919", Element = "#252525",
        Border = "#2D2D2D", Text = "#E8E8E8", Dim = "#8C8C8C", Warn = "#F2B33D", Bad = "#E5534B",
        Hover = "#303030", IconOn = "#FF9D5C",
        Font = "Gotham", Scale = 100, TopLine = "Off", PanelAlpha = 0,
        WinW = 700, WinH = 480, OpenButton = false,
        Cursor = true, CursorColor = "#3DFF6B",
        PhotoMode = "Off", PhotoSource = "",
    },
    -- Картинки поверх экрана (угол экрана); Img1..Img4: путь к файлу в папке executor-а или ссылка
    Overlay = {
        Enabled = false, Slot = "1", Corner = "Bottom left", Size = 300, Alpha = 0,
        Img1 = "", Img2 = "", Img3 = "", Img4 = "",
    },
    Keys = { Enabled = false, Scale = 100, X = 24, Y = 24 }, -- кнопки WASD на экране (отступ от левого нижнего угла)
    HitFx = { Enabled = false, Numbers = true, Marker = true, Sparks = true, Color = "#FF5FD2", Size = 26 },
    TargetFx = { Circle = false, Color = "#FF8A2B", Radius = 4, Speed = 2, Arc = 220 },
    Armor = { Enabled = false, Threshold = 40, BuyKey = "None", Depth = 7, Cooldown = 10, Item = "armor" },
    AutoEquip = {
        Enabled = false, Range = 120, First = "DB", Second = "Revolver", Third = "Shotgun",
        NeedVisible = true, CtrlBlock = true, Cooldown = 0.8,
    },
}

-- На телефоне нет кнопок мыши, поэтому такие бинды работают постоянно
if UserInputService.TouchEnabled and not UserInputService.MouseEnabled then
    Settings.Aimbot.Key = "None"
    Settings.RepeatFire.Key = "None"
end

local function deepCopy(t)
    local r = {}
    for k, v in pairs(t) do
        r[k] = type(v) == "table" and deepCopy(v) or v
    end
    return r
end
local Defaults = deepCopy(Settings)

local function merge(dst, src)
    for k, v in pairs(src) do
        if type(dst[k]) == type(v) then
            if type(v) == "table" then
                merge(dst[k], v)
            else
                dst[k] = v
            end
        end
    end
end

local ColorPresets = {
    Red = Color3.fromRGB(255, 60, 60),
    Green = Color3.fromRGB(110, 255, 110),
    Blue = Color3.fromRGB(70, 140, 255),
    Yellow = Color3.fromRGB(255, 230, 70),
    Purple = Color3.fromRGB(170, 100, 255),
    Cyan = Color3.fromRGB(70, 255, 240),
    Orange = Color3.fromRGB(255, 150, 50),
    Pink = Color3.fromRGB(255, 110, 200),
    White = Color3.fromRGB(255, 255, 255),
}
local ColorNames = { "Red", "Green", "Blue", "Yellow", "Purple", "Cyan", "Orange", "Pink", "White" }
-- Цвет задаётся именем из списка выше или hex-строкой "#RRGGBB" (из выбора цвета)
local function colorOf(v)
    if type(v) == "string" and #v == 7 and string.sub(v, 1, 1) == "#" then
        local r = tonumber(string.sub(v, 2, 3), 16)
        local g = tonumber(string.sub(v, 4, 5), 16)
        local b = tonumber(string.sub(v, 6, 7), 16)
        if r and g and b then return Color3.fromRGB(r, g, b) end
    end
    return ColorPresets[v] or ColorPresets.White
end
local function toHex(c)
    return string.format("#%02X%02X%02X",
        math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
end

local PartNames = { "Head", "Torso", "HumanoidRootPart", "Closest" }
local PriorityNames = { "Cursor", "Distance" }
local BindModes = { "Hold", "Toggle", "Always" }
local BindModeInfo = {
    Hold = "Hold: works while the key is held",
    Toggle = "Toggle: the key switches it on / off",
    Always = "Always: always on, the key is not needed",
}
local FireMethods = { "Auto", "Activate", "Click" }

local KnockedColor = Color3.fromRGB(150, 150, 150)

-- Все функции с биндами (для списка биндов и переключателей)
local BindList = {
    { "Aimbot", "Aimbot" },
    { "Silent aim", "Silent" },
    { "Triggerbot", "Trigger" },
    { "Repeat fire", "RepeatFire" },
    { "Shoot back", "ShootBack" },
    { "Weapon swap", "Swap" },
    { "Fly", "Fly" },
    { "Noclip", "Noclip" },
}
local ToggleState = {}
for _, b in ipairs(BindList) do ToggleState[b[2]] = false end
local listeningBind = false -- true, пока пользователь выбирает клавишу в меню

----------------------------------------------------------------------
-- Список игроков: Friend (игнор) / Target
----------------------------------------------------------------------
local Relations = {} -- [UserId] = "Friend" | "Target"
local RobloxFriends = {} -- [UserId] = true

local function relationOf(plr)
    return Relations[plr.UserId] or "Target"
end

local function checkRobloxFriend(plr)
    task.spawn(function()
        local ok, res = pcall(function() return LocalPlayer:IsFriendsWith(plr.UserId) end)
        if ok and res then RobloxFriends[plr.UserId] = true end
    end)
end

-- Игроки, которые уже были на сервере: Target. Новые определяются ниже (AutoFriend).
for _, plr in ipairs(Players:GetPlayers()) do
    if plr ~= LocalPlayer then
        Relations[plr.UserId] = "Target"
        checkRobloxFriend(plr)
    end
end

local onRosterChanged = function() end -- заменяется, когда построен интерфейс

-- Вайтлист по группам Roblox (например, группа крю): участники становятся Friend
local function friendByGroup(plr)
    if plr == LocalPlayer then return end
    local ids = {}
    for token in string.gmatch(tostring(Settings.Roster.GroupIds), "%d+") do
        ids[#ids + 1] = tonumber(token)
    end
    if #ids == 0 then return end
    task.spawn(function()
        for _, id in ipairs(ids) do
            local ok, inGroup = pcall(function() return plr:IsInGroup(id) end)
            if ok and inGroup then
                Relations[plr.UserId] = "Friend"
                onRosterChanged()
                return
            end
        end
    end)
end

track(Players.PlayerAdded:Connect(function(plr)
    if not Relations[plr.UserId] then
        Relations[plr.UserId] = Settings.Roster.AutoFriend and "Friend" or "Target"
    end
    checkRobloxFriend(plr)
    if Settings.Roster.GroupFriend then friendByGroup(plr) end
    onRosterChanged()
end))
track(Players.PlayerRemoving:Connect(function()
    onRosterChanged()
end))

----------------------------------------------------------------------
-- Вспомогательные функции игры
----------------------------------------------------------------------
local function getChar(plr)
    local char = plr.Character
    if not char then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return nil end
    return char, hum
end

local function sameTeam(plr)
    return plr.Team ~= nil and plr.Team == LocalPlayer.Team
end

local function getPart(char, name)
    if name == "Torso" then
        return char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
            or char:FindFirstChild("HumanoidRootPart")
    end
    return char:FindFirstChild(name) or char:FindFirstChild("HumanoidRootPart")
end

local ClosestNames = { "Head", "UpperTorso", "LowerTorso", "Torso", "HumanoidRootPart" }

local function candidateParts(char, name)
    local list = {}
    if name == "Closest" then
        for _, n in ipairs(ClosestNames) do
            local p = char:FindFirstChild(n)
            if p and p:IsA("BasePart") then list[#list + 1] = p end
        end
    else
        local p = getPart(char, name)
        if p then list[1] = p end
    end
    return list
end

local function predictedPos(part, prediction)
    if prediction and prediction > 0 then
        return part.Position + part.AssemblyLinearVelocity * prediction
    end
    return part.Position
end

-- "Тряска" точки прицеливания: случайная точка внутри самой части тела (pct = % от её полуразмера).
-- Точка не выходит за габариты части, поэтому цель остаётся той же, просто выстрелы не ложатся в одно место.
local function shakePoint(part, pos, pct)
    local k = 0.5 * math.clamp(pct or 0, 0, 100) / 100
    local s = part.Size
    local off = Vector3.new(
        (math.random() * 2 - 1) * s.X * k,
        (math.random() * 2 - 1) * s.Y * k,
        (math.random() * 2 - 1) * s.Z * k
    )
    return pos + part.CFrame:VectorToWorldSpace(off)
end

-- Нокаут / смерть / захват (флаги как в Da Hood и Boom Hood)
local function isKnocked(char)
    local C = Settings.Checks
    local fx = char:FindFirstChild(C.EffectsFolder)
    if fx then
        local ko = fx:FindFirstChild(C.KOName)
        if ko and ko:IsA("BoolValue") and ko.Value then return true end
        local dead = fx:FindFirstChild(C.DeadName)
        if dead and dead:IsA("BoolValue") and dead.Value then return true end
    end
    if C.Grabbed and char:FindFirstChild("GRABBING_CONSTRAINT") then return true end
    return false
end

-- Можно ли целиться в игрока: Friend пропускается, затем проверки команды, HP, нокаута
local function validTarget(plr, cfg)
    if plr == LocalPlayer then return nil end
    if relationOf(plr) == "Friend" then return nil end
    local C = Settings.Checks
    if C.RobloxFriends and RobloxFriends[plr.UserId] then return nil end
    if cfg.TeamCheck and sameTeam(plr) then return nil end
    local char, hum = getChar(plr)
    if not char then return nil end
    if hum.Health <= C.MinHP then return nil end
    if C.Knock and isKnocked(char) then return nil end
    if C.ForceField and char:FindFirstChildOfClass("ForceField") then return nil end
    return char, hum
end

-- Оружие в руках
local function currentTool()
    local char = LocalPlayer.Character
    return char and char:FindFirstChildOfClass("Tool") or nil
end

local function weaponCategory(tool)
    if not tool then return "None" end
    local n = string.lower(tool.Name)
    if string.find(n, "double") or string.find(n, "barrel") or string.find(n, "db") then
        return "DB"
    end
    if string.find(n, "shotgun") or string.find(n, "tactical") then return "Shotgun" end
    if string.find(n, "revolver") then return "Revolver" end
    return "Other"
end

local function isGun(tool)
    return tool ~= nil and tool:FindFirstChild("Ammo") ~= nil
end

-- Нож и другое ближнее оружие: в названии "knife" либо инструмент без Ammo,
-- который не похож ни на один известный ствол (револьвер, DB, шотган)
local function isKnife(tool)
    if not tool then return false end
    if string.find(string.lower(tool.Name), "knife") then return true end
    return not isGun(tool) and weaponCategory(tool) == "Other"
end

-- FOV с учётом типа оружия (если включено)
local function fovFor(cfg)
    if cfg.WeaponFOV then
        local cat = weaponCategory(currentTool())
        if cat == "Revolver" then return cfg.RevFOV end
        if cat == "DB" then return cfg.DBFOV end
        if cat == "Shotgun" then return cfg.ShotgunFOV end
    end
    return cfg.FOV
end

-- Максимальная дистанция до цели: по типу оружия (если включено) или общая
local function rangeFor(cfg)
    local limit = cfg.MaxDistance
    local tool = currentTool()
    if cfg.WeaponDist then
        local cat = weaponCategory(tool)
        if cat == "Revolver" then
            limit = cfg.RevDist
        elseif cat == "DB" then
            limit = cfg.DBDist
        elseif cat == "Shotgun" then
            limit = cfg.ShotgunDist
        else
            limit = cfg.OtherDist
        end
    end
    -- Silent aim и Triggerbot: дальше собственной дальности оружия (значение Range в
    -- инструменте) выстрел сервер не засчитает, такие цели не берём
    if cfg.WeaponDist ~= nil then
        local r = tool and tool:FindFirstChild("Range")
        if r and r:IsA("ValueBase") and type(r.Value) == "number" and r.Value > 0 then
            limit = math.min(limit, r.Value)
        end
    end
    return limit
end

-- Модель персонажа игрока, которой принадлежит часть (и сам игрок)
local function ownerModel(inst)
    local m = inst
    while m and m ~= Workspace do
        if m:IsA("Model") then
            local plr = Players:GetPlayerFromCharacter(m)
            if plr then return m, plr end
        end
        m = m.Parent
    end
    return nil
end

local wallParams = RaycastParams.new()
wallParams.FilterType = Enum.RaycastFilterType.Exclude

-- Первое "твёрдое" препятствие на луче. Прозрачные и некалидирующие части пропускаются
-- (настраивается в PLAYERS), части персонажей игроков не пропускаются никогда.
local function rayFirstSolid(origin, direction)
    local ignore = { Camera }
    local myChar = LocalPlayer.Character
    if myChar then ignore[2] = myChar end
    local res
    for _ = 1, 8 do
        wallParams.FilterDescendantsInstances = ignore
        res = Workspace:Raycast(origin, direction, wallParams)
        if not res then return nil end
        local inst = res.Instance
        if ownerModel(inst) then return res end
        local seeThrough = Settings.Checks.IgnoreTransparent
            and ((not inst.CanCollide) or inst.Transparency >= 0.9)
        if not seeThrough then return res end
        ignore[#ignore + 1] = inst
    end
    return res
end

-- Wall check: видна ли часть тела из камеры
local function isVisible(part, char)
    local origin = Camera.CFrame.Position
    local res = rayFirstSolid(origin, part.Position - origin)
    return res == nil or res.Instance:IsDescendantOf(char)
end

local function isKeyHeld(name)
    if name == nil or name == "None" then return true end
    if string.sub(name, 1, 5) == "Mouse" then
        local ok, ut = pcall(function() return Enum.UserInputType[name] end)
        return ok and UserInputService:IsMouseButtonPressed(ut)
    end
    local ok, kc = pcall(function() return Enum.KeyCode[name] end)
    return ok and UserInputService:IsKeyDown(kc)
end

local function inputMatches(input, name)
    if name == nil or name == "None" then return false end
    if input.UserInputType == Enum.UserInputType.Keyboard then
        return input.KeyCode.Name == name
    end
    return input.UserInputType.Name == name
end

-- Активна ли функция сейчас с учётом бинда (name = ключ в Settings: "Aimbot", "Silent" ...)
local function bindActive(name)
    local cfg = Settings[name]
    if cfg.Mode == "Always" or cfg.Key == "None" then return true end
    if cfg.Mode == "Toggle" then return ToggleState[name] end
    return isKeyHeld(cfg.Key)
end

-- Откуда меряем FOV: курсор (ПК) или центр экрана (телефон)
local function getAimOrigin()
    if UserInputService.TouchEnabled and not UserInputService.MouseEnabled then
        return Camera.ViewportSize / 2
    end
    return UserInputService:GetMouseLocation()
end

-- Лучшая цель внутри FOV. Возвращает часть тела и точку прицеливания.
local function getTarget(cfg, origin)
    local bestPart, bestPos, bestScore = nil, nil, math.huge
    local camPos = Camera.CFrame.Position
    local fov = fovFor(cfg)
    local maxDist = rangeFor(cfg)
    for _, plr in ipairs(Players:GetPlayers()) do
        local char = validTarget(plr, cfg)
        if char then
            for _, part in ipairs(candidateParts(char, cfg.TargetPart)) do
                local dist3 = (part.Position - camPos).Magnitude
                if dist3 <= maxDist then
                    local pos = predictedPos(part, cfg.Prediction)
                    local p, onScreen = Camera:WorldToViewportPoint(pos)
                    if onScreen then
                        local d = (Vector2.new(p.X, p.Y) - origin).Magnitude
                        if d <= fov then
                            local score = (cfg.Priority == "Distance") and dist3 or d
                            if score < bestScore and (not cfg.WallCheck or isVisible(part, char)) then
                                bestPart, bestPos, bestScore = part, pos, score
                            end
                        end
                    end
                end
            end
        end
    end
    return bestPart, bestPos
end

-- Объявлены заранее, заполняются при построении интерфейса
local screenGui, window, bindFrame, bindText
local notify = function(_) end -- заменяется, когда построен интерфейс (всплывающее уведомление)

----------------------------------------------------------------------
-- Drawing: FOV-круги, прицел, индикатор цели
----------------------------------------------------------------------
-- Все Drawing-объекты скрипта проходят через обёртку: при Panic свойство Visible = true игнорируется.
Panic.raw = setmetatable({}, { __mode = "k" }) -- обёртка -> настоящий Drawing

local function killDrawing(d)
    Panic.raw[d] = nil
    local ok = pcall(function() d:Remove() end)
    if not ok then pcall(function() d:Destroy() end) end
end

local function newDrawing(class, props)
    local raw = Drawing.new(class)
    for k, v in pairs(props) do raw[k] = v end
    local proxy = setmetatable({}, {
        __index = function(_, k)
            local v = raw[k]
            if type(v) == "function" then
                return function(_, ...) return v(raw, ...) end
            end
            return v
        end,
        __newindex = function(_, k, v)
            if k == "Visible" and Panic.on then v = false end
            raw[k] = v
        end,
    })
    Panic.raw[proxy] = raw
    return proxy
end

-- Мгновенно скрывает всё нарисованное (вызывается при включении Panic)
function Panic.hideDrawings()
    for _, raw in pairs(Panic.raw) do pcall(function() raw.Visible = false end) end
end

local fovAim, fovSilent, targetLine, targetDot
local crossLines = {}
if hasDrawing then
    fovAim = newDrawing("Circle", { NumSides = 64, Thickness = 1, Filled = false, Visible = false })
    fovSilent = newDrawing("Circle", { NumSides = 64, Thickness = 1, Filled = false, Visible = false })
    targetLine = newDrawing("Line", { Thickness = 1, Color = Color3.fromRGB(255, 255, 80), Visible = false })
    targetDot = newDrawing("Circle", { NumSides = 16, Radius = 4, Thickness = 1, Filled = true, Color = Color3.fromRGB(255, 255, 80), Visible = false })
    for i = 1, 4 do
        crossLines[i] = newDrawing("Line", { Thickness = 1, Visible = false })
    end
end

local function updateCrosshair()
    if #crossLines == 0 then return end
    local V = Settings.Visuals
    if not V.Crosshair then
        for _, l in ipairs(crossLines) do l.Visible = false end
        return
    end
    local c = Camera.ViewportSize / 2
    local g, s = V.CrossGap, V.CrossSize
    local col = colorOf(V.CrossColor)
    local segs = {
        { Vector2.new(c.X - g - s, c.Y), Vector2.new(c.X - g, c.Y) },
        { Vector2.new(c.X + g, c.Y), Vector2.new(c.X + g + s, c.Y) },
        { Vector2.new(c.X, c.Y - g - s), Vector2.new(c.X, c.Y - g) },
        { Vector2.new(c.X, c.Y + g), Vector2.new(c.X, c.Y + g + s) },
    }
    for i, l in ipairs(crossLines) do
        l.From = segs[i][1]
        l.To = segs[i][2]
        l.Color = col
        l.Visible = true
    end
end

----------------------------------------------------------------------
-- ESP (боксы, имена, HP, оружие, скелет, трейсеры, chams)
----------------------------------------------------------------------
local ESPObjects = {}
local Highlights = {}

local R15Bones = {
    { "Head", "UpperTorso" }, { "UpperTorso", "LowerTorso" },
    { "UpperTorso", "LeftUpperArm" }, { "LeftUpperArm", "LeftLowerArm" }, { "LeftLowerArm", "LeftHand" },
    { "UpperTorso", "RightUpperArm" }, { "RightUpperArm", "RightLowerArm" }, { "RightLowerArm", "RightHand" },
    { "LowerTorso", "LeftUpperLeg" }, { "LeftUpperLeg", "LeftLowerLeg" }, { "LeftLowerLeg", "LeftFoot" },
    { "LowerTorso", "RightUpperLeg" }, { "RightUpperLeg", "RightLowerLeg" }, { "RightLowerLeg", "RightFoot" },
}
local R6Bones = {
    { "Head", "Torso" }, { "Torso", "Left Arm" }, { "Torso", "Right Arm" },
    { "Torso", "Left Leg" }, { "Torso", "Right Leg" },
}

local function createESP(plr)
    if plr == LocalPlayer or ESPObjects[plr] then return end
    local o = {}
    if hasDrawing then
        o.BoxOutline = newDrawing("Square", { Thickness = 3, Filled = false, Color = Color3.new(0, 0, 0), Visible = false })
        o.Box = newDrawing("Square", { Thickness = 1, Filled = false, Visible = false })
        o.NameText = newDrawing("Text", { Size = 13, Center = true, Outline = true, Color = Color3.new(1, 1, 1), Visible = false })
        o.DistText = newDrawing("Text", { Size = 12, Center = true, Outline = true, Color = Color3.new(1, 1, 1), Visible = false })
        o.ToolText = newDrawing("Text", { Size = 12, Center = true, Outline = true, Color = Color3.fromRGB(210, 210, 235), Visible = false })
        o.HealthBack = newDrawing("Line", { Thickness = 4, Color = Color3.new(0, 0, 0), Visible = false })
        o.Health = newDrawing("Line", { Thickness = 2, Visible = false })
        o.Tracer = newDrawing("Line", { Thickness = 1, Visible = false })
        for i = 1, #R15Bones do
            o["Bone" .. i] = newDrawing("Line", { Thickness = 1, Visible = false })
        end
    end
    ESPObjects[plr] = o
end

local function removeESP(plr)
    local o = ESPObjects[plr]
    if o then
        for _, d in pairs(o) do killDrawing(d) end
        ESPObjects[plr] = nil
    end
    local h = Highlights[plr]
    if h then
        h:Destroy()
        Highlights[plr] = nil
    end
end

local function hideESP(o)
    for _, d in pairs(o) do d.Visible = false end
end

local function drawSkeleton(o, char, color)
    local bones = char:FindFirstChild("UpperTorso") and R15Bones or R6Bones
    for i = 1, #R15Bones do
        local line = o["Bone" .. i]
        local pair = bones[i]
        local shown = false
        if pair then
            local a, b = char:FindFirstChild(pair[1]), char:FindFirstChild(pair[2])
            if a and b then
                local pa = Camera:WorldToViewportPoint(a.Position)
                local pb = Camera:WorldToViewportPoint(b.Position)
                if pa.Z > 0 and pb.Z > 0 then
                    line.From = Vector2.new(pa.X, pa.Y)
                    line.To = Vector2.new(pb.X, pb.Y)
                    line.Color = color
                    line.Visible = true
                    shown = true
                end
            end
        end
        if not shown then line.Visible = false end
    end
end

local function hideSkeleton(o)
    for i = 1, #R15Bones do
        local l = o["Bone" .. i]
        if l then l.Visible = false end
    end
end

local function updatePlayerESP(plr, o)
    local cfg = Settings.ESP
    local char, hum = getChar(plr)
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local rel = relationOf(plr)
    local active = cfg.Enabled and root ~= nil and not (cfg.TeamCheck and sameTeam(plr))
    if rel == "Friend" and not cfg.ShowFriends then active = false end
    local dist = 0
    if active then
        dist = (root.Position - Camera.CFrame.Position).Magnitude
        if dist > cfg.MaxDistance then active = false end
    end

    local knocked = active and isKnocked(char) or false
    local color = colorOf(cfg.Color)
    if cfg.TeamColor and plr.Team then color = plr.TeamColor.Color end
    if rel == "Friend" then color = colorOf(cfg.FriendColor) end
    if knocked then color = KnockedColor end

    -- Chams (Highlight)
    local h = Highlights[plr]
    if active and cfg.Chams and not Panic.on then
        if not h or not h.Parent then
            h = Instance.new("Highlight")
            h.Parent = screenGui
            Highlights[plr] = h
        end
        h.Adornee = char
        h.FillColor = color
        h.OutlineColor = Color3.new(1, 1, 1)
        h.FillTransparency = 0.55
        h.OutlineTransparency = 0
        h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        h.Enabled = true
    elseif h then
        h.Enabled = false
        h.Adornee = nil
    end

    if not hasDrawing then return end
    if not active then
        hideESP(o)
        return
    end

    local top = Camera:WorldToViewportPoint(root.Position + Vector3.new(0, 3, 0))
    local bottom = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3.5, 0))
    if top.Z <= 0 or bottom.Z <= 0 then
        hideESP(o)
        return
    end

    local height = math.abs(bottom.Y - top.Y)
    local width = height / 1.8
    local x = top.X - width / 2
    local y = top.Y

    if cfg.Box then
        o.BoxOutline.Size = Vector2.new(width, height)
        o.BoxOutline.Position = Vector2.new(x, y)
        o.BoxOutline.Visible = true
        o.Box.Size = Vector2.new(width, height)
        o.Box.Position = Vector2.new(x, y)
        o.Box.Color = color
        o.Box.Visible = true
    else
        o.Box.Visible = false
        o.BoxOutline.Visible = false
    end

    if cfg.Name then
        local label = plr.DisplayName
        if knocked and cfg.KOTag then label = label .. " [KO]" end
        o.NameText.Text = label
        o.NameText.Position = Vector2.new(top.X, y - 16)
        o.NameText.Visible = true
    else
        o.NameText.Visible = false
    end

    local textY = y + height + 2
    if cfg.Distance then
        o.DistText.Text = string.format("[%d]", math.floor(dist))
        o.DistText.Position = Vector2.new(top.X, textY)
        o.DistText.Visible = true
        textY = textY + 13
    else
        o.DistText.Visible = false
    end

    local tool = cfg.Weapon and char:FindFirstChildOfClass("Tool") or nil
    if tool then
        o.ToolText.Text = tool.Name
        o.ToolText.Position = Vector2.new(top.X, textY)
        o.ToolText.Visible = true
    else
        o.ToolText.Visible = false
    end

    if cfg.Health and hum then
        local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
        local bx = x - 5
        o.HealthBack.From = Vector2.new(bx, y + height + 1)
        o.HealthBack.To = Vector2.new(bx, y - 1)
        o.HealthBack.Visible = true
        o.Health.From = Vector2.new(bx, y + height)
        o.Health.To = Vector2.new(bx, y + height - height * pct)
        o.Health.Color = Color3.fromRGB(255, 0, 0):Lerp(Color3.fromRGB(0, 255, 0), pct)
        o.Health.Visible = true
    else
        o.HealthBack.Visible = false
        o.Health.Visible = false
    end

    if cfg.Tracer then
        local vp = Camera.ViewportSize
        o.Tracer.From = Vector2.new(vp.X / 2, vp.Y)
        o.Tracer.To = Vector2.new(top.X, y + height)
        o.Tracer.Color = color
        o.Tracer.Visible = true
    else
        o.Tracer.Visible = false
    end

    if cfg.Skeleton then
        drawSkeleton(o, char, color)
    else
        hideSkeleton(o)
    end
end

for _, plr in ipairs(Players:GetPlayers()) do createESP(plr) end
track(Players.PlayerAdded:Connect(createESP))
track(Players.PlayerRemoving:Connect(removeESP))

----------------------------------------------------------------------
-- Silent Aim (написан с нуля; настройки те же, Settings.Silent)
--
-- Камера и прицел на экране НЕ двигаются. В момент выстрела (ЛКМ или выстрел самого скрипта:
-- Triggerbot / Repeat fire / Weapon swap) игра спрашивает, куда целиться: Mouse.Hit,
-- Mouse.UnitRay, лучи камеры, Raycast, ремоут с позицией мыши. На эти вопросы мы отвечаем
-- позицией цели, и игра сама считает попадание. Запись выстрела, которую игра уже собрала
-- (ShootGun), только перенацеливается 1:1: ничего не добавляется и не придумывается.
--
--   SilentAim.part / pos   цель этого кадра и точка прицеливания
--   SilentAim.roll         выпал ли Hit chance
--   SilentAim.seen         цель видна без стен (запись выстрела трогаем только тогда)
--   SilentAim.update()     выбор цели раз в кадр (FOV, дальность по оружию, K.O / dead,
--                          Friend / Target, Wall check, Lock target while shooting)
--   SilentAim.markShot()   отметить выстрел скрипта (зовёт fireShot)
--   SilentAim.forceTarget(plr, sec)   на sec секунд целиться в этого игрока (Shoot back)
----------------------------------------------------------------------
local SilentAim = { part = nil, pos = nil, roll = false, seen = false }

do
    local P = SilentAim
    local lastShot, lastLmb = 0, 0
    -- какие вызовы игры мы подменили с прошлого выстрела (для Debug)
    local dbg = { rays = 0, spread = 0, cam = 0, idx = 0, mouse = 0, sync = 0, remote = "not seen yet" }

    ------------------------------------------------------------------
    -- Идёт ли стрельба (Only while shooting)
    ------------------------------------------------------------------
    local function stamp(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then lastLmb = os.clock() end
    end
    track(UserInputService.InputBegan:Connect(stamp))
    track(UserInputService.InputEnded:Connect(stamp))

    -- ЛКМ зажата (или была зажата долю секунды назад), либо только что стрелял сам скрипт.
    -- Кэша нет: состояние читается при каждом вызове, иначе первый выстрел после клика мог
    -- получить устаревший ответ "не стреляет". IsMouseButtonPressed вызывается через точку
    -- (не через двоеточие), чтобы не портить имя метода, которое хук __namecall отдаёт оригиналу.
    -- Реально ли идёт выстрел (без учёта настройки Only while shooting)
    local function shooting()
        local now = os.clock()
        if now - lastShot < 0.5 or now - lastLmb < 0.3 then return true end
        local ok, down = pcall(UserInputService.IsMouseButtonPressed, UserInputService,
            Enum.UserInputType.MouseButton1)
        return ok and down == true
    end

    P.shooting = shooting

    function P.gate()
        if not Settings.Silent.OnlyOnShot then return true end
        if UserInputService.TouchEnabled and not UserInputService.MouseEnabled then
            return true -- на телефоне кнопки мыши нет: подмена действует всегда
        end
        return shooting()
    end

    function P.markShot()
        lastShot = os.clock()
        P.shotAt = lastShot -- Keystrokes подсвечивает ЛКМ по этой метке
    end

    function P.clear()
        P.part, P.pos, P.roll, P.seen = nil, nil, false, false
    end

    ------------------------------------------------------------------
    -- Выбор цели
    ------------------------------------------------------------------
    local function pick(origin)
        local S = Settings.Silent
        local camPos = Camera.CFrame.Position
        local fov, maxDist = fovFor(S), rangeFor(S)
        local bestPart, bestPos, bestScore = nil, nil, math.huge
        for _, plr in ipairs(Players:GetPlayers()) do
            -- validTarget: не Friend, жив, не K.O / Dead, без forcefield, команда, HP
            local char = validTarget(plr, S)
            if char then
                for _, part in ipairs(candidateParts(char, S.TargetPart)) do
                    local dist = (part.Position - camPos).Magnitude
                    if dist <= maxDist then
                        local pos = predictedPos(part, S.Prediction)
                        local p, onScreen = Camera:WorldToViewportPoint(pos)
                        if onScreen then
                            local d = (Vector2.new(p.X, p.Y) - origin).Magnitude
                            if d <= fov then
                                local score = (S.Priority == "Distance") and dist or d
                                -- Wall check дорогой (луч), поэтому только для лучших кандидатов
                                if score < bestScore and (not S.WallCheck or isVisible(part, char)) then
                                    bestPart, bestPos, bestScore = part, pos, score
                                end
                            end
                        end
                    end
                end
            end
        end
        return bestPart, bestPos
    end

    -- Цель с прошлого кадра всё ещё годится (нужно для Lock target while shooting)
    local function stillGood(part)
        local S = Settings.Silent
        local char = part.Parent
        if not char or not part:IsDescendantOf(Workspace) then return false end
        local plr = Players:GetPlayerFromCharacter(char)
        if not plr or not validTarget(plr, S) then return false end
        if (part.Position - Camera.CFrame.Position).Magnitude > rangeFor(S) then return false end
        if S.WallCheck and not isVisible(part, char) then return false end
        return true
    end

    ------------------------------------------------------------------
    -- Принудительная цель (Shoot back): игрок, который только что выстрелил. Действует короткое
    -- окно времени, даже если Silent aim выключен или игрок в Friend. Берётся только часть тела
    -- в прямой видимости: через стену цель не подменяется.
    ------------------------------------------------------------------
    function P.forceTarget(plr, seconds)
        P.force = { plr = plr, untilT = os.clock() + (seconds or 0.35) }
    end

    local function forcedPick(F)
        local S = Settings.Silent
        local char, hum = getChar(F.plr)
        if not char then return nil end
        local C = Settings.Checks
        if hum.Health <= C.MinHP then return nil end
        if C.Knock and isKnocked(char) then return nil end
        if C.ForceField and char:FindFirstChildOfClass("ForceField") then return nil end
        for _, part in ipairs(candidateParts(char, S.TargetPart)) do
            if isVisible(part, char) then
                return part, predictedPos(part, S.Prediction)
            end
        end
        return nil
    end

    -- paused = true: Silent aim отключён на время (например, пока ты спектишь игрока)
    function P.update(origin, paused)
        local S = Settings.Silent
        if paused or not hasHook then
            P.clear()
            return
        end
        local F = P.force
        if F then
            if os.clock() > F.untilT then
                P.force = nil
            else
                local fp, fpos = forcedPick(F)
                if fp then
                    if S.Shake then fpos = shakePoint(fp, fpos, S.ShakeAmount) end
                    P.part, P.pos, P.roll, P.seen = fp, fpos, true, true
                    return
                end
            end
        end
        if not S.Enabled or not bindActive("Silent") then
            P.clear()
            return
        end
        local part, pos
        if S.LockOnShot and P.part and shooting() and stillGood(P.part) then
            -- идёт выстрел: остаёмся на той же цели, чтобы пеллеты и серия выстрелов не прыгали
            part, pos = P.part, predictedPos(P.part, S.Prediction)
        else
            part, pos = pick(origin)
        end
        -- Aim shake: точка меняется каждый кадр, поэтому серия выстрелов не ложится в одно место
        if part and S.Shake then pos = shakePoint(part, pos, S.ShakeAmount) end
        P.part, P.pos = part, pos
        P.roll = part ~= nil and math.random(1, 100) <= S.HitChance
        -- при включённом Wall check цель уже проверена на видимость
        P.seen = part ~= nil and (S.WallCheck or isVisible(part, part.Parent))
    end

    local function installHooks()
        ------------------------------------------------------------------
        -- Помощники хука
        ------------------------------------------------------------------
        local function shotgunNow()
            local cat = weaponCategory(currentTool())
            return cat == "DB" or cat == "Shotgun"
        end

        -- Для DB и шотганов подмену записи выстрела можно выключить отдельно
        local function payloadAllowed()
            if shotgunNow() then return Settings.Silent.ShootPayloadShotguns end
            return true
        end

        local function cameraRaysWanted()
            local S = Settings.Silent
            return S.CameraRays or (S.CameraRaysShotguns and shotgunNow())
        end

        -- Перенаправляет запись выстрела игры на цель. Число попаданий не меняется: заменяются
        -- только цель и точка в записях, которые игра сама сформировала.
        -- Раскладка ShootGun: [4] позиции, [5] части, [13] точка прицеливания.
        local function retarget(args)
            local newPositions = table.clone(args[4])
            local newParts = table.clone(args[5])
            for i = 1, #newParts do
                -- попадание, которое игра уже посчитала по выбранной части цели, оставляем как есть
                if newParts[i] ~= P.part then
                    newParts[i] = P.part
                    if typeof(newPositions[i]) == "Vector3" then
                        newPositions[i] = P.pos
                    end
                end
            end
            args[4] = newPositions
            args[5] = newParts
            if typeof(args[13]) == "Vector3" then
                args[13] = P.pos
            end
        end

        -- Debug: что игра прислала в выстреле и через какие вызовы считала прицел
        local function dbgShot(args)
            local tool = currentTool()
            local nPos = type(args[4]) == "table" and #args[4] or -1
            local nParts = type(args[5]) == "table" and #args[5] or -1
            local first = "-"
            if nParts > 0 and typeof(args[5][1]) == "Instance" then first = args[5][1].Name end
            local state = "no target"
            if P.part then
                state = string.format("target=%s dist=%.0f roll=%s seen=%s",
                    P.part.Parent and P.part.Parent.Name or "?",
                    (P.part.Position - Camera.CFrame.Position).Magnitude,
                    tostring(P.roll), tostring(P.seen))
            end
            local rangeObj = tool and tool:FindFirstChild("Range")
            print(string.format(
                "[nagibator.v2] ShootGun | tool=%s (%s) range=%s | game hits: pos=%d parts=%d first=%s | silent: %s | since last shot: raycasts=%d (kept spread=%d) camera rays=%d mouse reads=%d mouse remote=%d synced=%d | mouse remote: %s | retarget=%s",
                tool and tool.Name or "?", weaponCategory(tool),
                rangeObj and tostring(rangeObj.Value) or "none", nPos, nParts, first, state,
                dbg.rays, dbg.spread, dbg.cam, dbg.idx, dbg.mouse, dbg.sync, dbg.remote,
                tostring(Settings.Silent.ShootPayload and payloadAllowed())
            ))
            dbg.rays, dbg.spread, dbg.cam, dbg.idx, dbg.mouse, dbg.sync = 0, 0, 0, 0, 0, 0
        end

        ------------------------------------------------------------------
        -- Хуки
        ------------------------------------------------------------------
        local oldNamecall, oldIndex
        local setNC = (type(setnamecallmethod) == "function") and setnamecallmethod or function() end
        local KnownMouseKeys = {
            UpdateMousePos = true, UpdateMousePosI = true, UpdateMousePosI2 = true, MousePos = true,
        }
        -- последний ремоут «позиция мыши», который игра отправляла сама, и его аргументы
        local mouseRemote, mouseTpl, mouseIdx = nil, nil, 2

        -- Номер аргумента с позицией мыши, если это вызов такого ремоута (иначе nil)
        local function mouseArgIndex(remote, a1, a2)
            if type(a1) == "string" and typeof(a2) == "Vector3" then
                if KnownMouseKeys[a1] or string.find(string.lower(a1), "mouse", 1, true) then
                    return 2
                end
            elseif typeof(a1) == "Vector3" and typeof(remote) == "Instance" then
                local ok, n = pcall(function() return remote.Name end)
                if ok and type(n) == "string" and string.find(string.lower(n), "mouse", 1, true) then
                    return 1
                end
            end
            return nil
        end

        -- Перед подменённым выстрелом повторяем ТОТ ЖЕ вызов, который игра сама шлёт про мышь,
        -- но с позицией цели: сервер не использует устаревшую позицию (из-за неё первый выстрел
        -- вплотную мог не засчитаться, а второй - да).
        local function syncMouse(method)
            local rem, tpl = mouseRemote, mouseTpl
            if not rem or not tpl or not Settings.Silent.MouseSync then return end
            local a = table.clone(tpl)
            a[mouseIdx] = P.pos
            local ok = pcall(function()
                if method then setNC(method) end
                oldNamecall(rem, table.unpack(a, 1, a.n))
            end)
            if ok then dbg.sync = dbg.sync + 1 end
        end

        ----------------------------------------------------------------------
        -- Разброс дробовика. Если все пеллеты летят в одну точку, сервер не засчитывает урон
        -- вплотную (у игры разброс есть, у «идеального» выстрела его нет). Поэтому лучи DB и
        -- шотганов не заменяются на точное направление, а ПОВОРАЧИВАЮТСЯ: свой разброс у
        -- каждого пеллета остаётся, меняется только центр - он переезжает на цель.
        ----------------------------------------------------------------------
        local NEAR = math.cos(math.rad(15)) -- луч в пределах 15° от центра считаем «лучом прицела»
        local burst = { t = -1, dir = nil }  -- первый луч серии, если центра по мыши нет
        local aimRays, aimRaysT = 0, 0       -- сколько лучей прицела игра получила в этом выстреле

        local function keepSpread()
            return Settings.Silent.KeepSpread and shotgunNow()
        end

        local function exactDir(origin, direction)
            local to = P.pos - origin
            if to.Magnitude < 0.01 or direction.Magnitude <= 0 then return direction end
            return to.Unit * direction.Magnitude
        end

        local function spreadDirection(origin, direction)
            local to = P.pos - origin
            if to.Magnitude < 0.01 or direction.Magnitude <= 0 then return direction end
            local t, d = to.Unit, direction.Unit
            dbg.spread = dbg.spread + 1
            local nearTarget = d:Dot(t) -- косинус угла между лучом и направлением на цель

            -- центр прицела игры: куда смотрела бы мышь без Silent aim (если луч около него)
            local c, nearMouse
            local ok, hit = pcall(oldIndex, Mouse, "Hit")
            if ok and typeof(hit) == "CFrame" then
                local v = hit.Position - origin
                if v.Magnitude > 0.5 then
                    local cu = v.Unit
                    nearMouse = d:Dot(cu)
                    if nearMouse >= NEAR then c = cu end
                end
            end

            if c then
                aimRays, aimRaysT = aimRays + 1, os.clock()
                -- луч ближе к цели, чем к мыши: игра уже целится в цель (Mouse.Hit или лучи
                -- камеры подменены), разброс её же - ничего не трогаем
                if nearTarget > nearMouse then return direction end
            elseif nearTarget >= NEAR then
                aimRays, aimRaysT = aimRays + 1, os.clock()
                return direction
            else
                -- центра по мыши нет: первый луч серии считаем центром (он идёт точно в цель)
                local now = os.clock()
                if burst.dir and now - burst.t < 0.05 and d:Dot(burst.dir) >= NEAR then
                    c = burst.dir
                else
                    burst.t, burst.dir = now, d
                    return t * direction.Magnitude
                end
            end
            -- поворот, который переводит центр c в направление на цель t
            local rot = CFrame.lookAt(Vector3.zero, t) * CFrame.lookAt(Vector3.zero, c):Inverse()
            local r = rot:VectorToWorldSpace(d)
            local k = math.clamp(Settings.Silent.SpreadScale / 100, 0, 1)
            if k < 1 then r = (t + (r - t) * k).Unit end -- Shotgun spread < 100%: пеллеты ближе к центру
            return r * direction.Magnitude
        end

        oldNamecall = hookmetamethod(game, "__namecall", ncc(function(self, ...)
            if Unloaded then return oldNamecall(self, ...) end
            local method = getnamecallmethod()
            local active = P.part and P.pos and P.roll
            -- почти все вызовы игры уходят отсюда сразу, без лишней работы
            if method ~= "FireServer" and not active then return oldNamecall(self, ...) end
            local fromGame = not checkcaller()

            if method == "FireServer" and fromGame then
                local a1, a2 = ...
                -- запоминаем ремоут позиции мыши, пока игра шлёт его сама
                local idx = mouseArgIndex(self, a1, a2)
                if idx then
                    local pack = table.pack(...)
                    if mouseRemote ~= self then
                        local ok, n = pcall(function() return self.Name end)
                        dbg.remote = tostring(ok and n or "?") .. " / " .. tostring(a1)
                    end
                    mouseRemote, mouseTpl, mouseIdx = self, pack, idx
                    if active and P.gate() then
                        dbg.mouse = dbg.mouse + 1
                        local out = table.clone(pack)
                        out[idx] = P.pos
                        if method then setNC(method) end
                        return oldNamecall(self, table.unpack(out, 1, out.n))
                    end
                end
                -- отладка: показываем каждый выстрел игры, даже если цели нет
                if Settings.Silent.Debug and a1 == "ShootGun" then
                    pcall(dbgShot, table.pack(...))
                end
            end

            if active and fromGame then
                if self == Workspace then
                    if method == "Raycast" then
                        local args = table.pack(...)
                        local origin, direction = args[1], args[2]
                        if typeof(origin) == "Vector3" and typeof(direction) == "Vector3" and P.gate() then
                            dbg.rays = dbg.rays + 1
                            if keepSpread() then
                                args[2] = spreadDirection(origin, direction)
                            else
                                args[2] = exactDir(origin, direction)
                            end
                            if method then setNC(method) end
                            return oldNamecall(self, table.unpack(args, 1, args.n))
                        end
                    elseif method == "FindPartOnRay" or method == "FindPartOnRayWithIgnoreList"
                        or method == "FindPartOnRayWithWhitelist" then
                        local args = table.pack(...)
                        local ray = args[1]
                        if typeof(ray) == "Ray" and P.gate() then
                            dbg.rays = dbg.rays + 1
                            if keepSpread() then
                                args[1] = Ray.new(ray.Origin, spreadDirection(ray.Origin, ray.Direction))
                            else
                                args[1] = Ray.new(ray.Origin, exactDir(ray.Origin, ray.Direction))
                            end
                            if method then setNC(method) end
                            return oldNamecall(self, table.unpack(args, 1, args.n))
                        end
                    end
                elseif method == "FireServer" then
                    local args = table.pack(...)
                    -- запись выстрела трогаем только если цель видна: через стену она не
                    -- работает, даже когда Wall check выключен
                    if args[1] == "ShootGun" and P.seen then
                        -- лучи пеллетов уже шли через прицел игры с её же разбросом: запись выстрела
                        -- честная, её не трогаем (иначе все пеллеты снова окажутся в одной точке)
                        local viaRays = aimRays > 0 and os.clock() - aimRaysT < 0.3
                        aimRays = 0
                        syncMouse(method) -- мышь на цель до самого выстрела
                        if Settings.Silent.ShootPayload
                            and type(args[4]) == "table" and type(args[5]) == "table"
                            and #args[5] > 0 and payloadAllowed()
                            and not (viaRays and keepSpread()) then
                            retarget(args)
                            if method then setNC(method) end
                            return oldNamecall(self, table.unpack(args, 1, args.n))
                        end
                    end
                elseif self == Camera
                    and (method == "ViewportPointToRay" or method == "ScreenPointToRay")
                    and cameraRaysWanted() and P.gate() then
                    dbg.cam = dbg.cam + 1
                    if method then setNC(method) end
                    local ray = oldNamecall(self, ...)
                    return Ray.new(ray.Origin, (P.pos - ray.Origin).Unit)
                end
            end
            if method then setNC(method) end
            return oldNamecall(self, ...)
        end))

        oldIndex = hookmetamethod(game, "__index", ncc(function(self, key)
            if P.part and P.pos and P.roll and not Unloaded and self == Mouse and not checkcaller() then
                if (key == "Hit" or key == "Target" or key == "UnitRay") and P.gate() then
                    dbg.idx = dbg.idx + 1
                    if key == "Hit" then
                        return CFrame.new(P.pos)
                    elseif key == "Target" then
                        return P.part
                    end
                    -- UnitRay: луч из камеры к цели (так считают прицел некоторые скрипты оружия)
                    local cam = oldIndex(Camera, "CFrame").Position
                    return Ray.new(cam, (P.pos - cam).Unit)
                end
            end
            return oldIndex(self, key)
        end))
    end
    if hasHook then installHooks() end
end

----------------------------------------------------------------------
-- Спектейт: смотреть за игроком (глаз в списке игроков, вкладка PLAYERS)
----------------------------------------------------------------------
local Spectate = { target = nil, onChange = function() end }

do
    local function humanoidOf(plr)
        local char = plr.Character
        return char and char:FindFirstChildOfClass("Humanoid")
    end

    function Spectate.stop()
        if not Spectate.target then return end
        Spectate.target = nil
        if Spectate.autoAim then -- AimView включили мы сами при входе в спектейт: возвращаем как было
            Settings.AimView.Enabled = false
            Spectate.autoAim = nil
        end
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then Camera.CameraSubject = hum end
        Spectate.onChange()
    end

    function Spectate.start(plr)
        if not plr or plr == LocalPlayer then return end
        local hum = humanoidOf(plr)
        if not hum then
            notify(plr.DisplayName .. " has no character yet")
            return
        end
        Spectate.target = plr
        Camera.CameraSubject = hum
        if Settings.AimView.AutoOnSpectate and not Settings.AimView.Enabled then
            Settings.AimView.Enabled = true
            Spectate.autoAim = true
        end
        notify("Spectating " .. plr.DisplayName)
        Spectate.onChange()
    end

    function Spectate.toggle(plr)
        if Spectate.target == plr then
            Spectate.stop()
        else
            Spectate.start(plr)
        end
    end

    -- Каждый кадр: держим камеру на цели (после её смерти персонаж новый; игрок мог выйти)
    function Spectate.step()
        local plr = Spectate.target
        if not plr then return end
        if plr.Parent ~= Players then
            Spectate.stop()
            notify("The spectated player left")
            return
        end
        local hum = humanoidOf(plr)
        if hum and Camera.CameraSubject ~= hum then
            Camera.CameraSubject = hum
        end
    end
end

----------------------------------------------------------------------
-- Aim viewer: куда целятся другие игроки (линия от ствола до точки прицела)
-- Источник направления: BodyEffects.MousePos (есть в Da Hood и клонах), иначе куда смотрит голова.
----------------------------------------------------------------------
local AimView = {}

do
    local objs = {} -- [plr] = { line, dot, tag }
    local WARN = Color3.fromRGB(255, 60, 60)
    local rp = RaycastParams.new()
    rp.FilterType = Enum.RaycastFilterType.Exclude
    pcall(function() rp.RespectCanCollide = true end)

    local function ensure(plr)
        local o = objs[plr]
        if not o then
            o = {
                line = newDrawing("Line", { Thickness = 1, Visible = false }),
                dot = newDrawing("Circle", { NumSides = 16, Radius = 3, Filled = true, Visible = false }),
                tag = newDrawing("Text", { Size = 13, Center = true, Outline = true, Visible = false }),
            }
            objs[plr] = o
        end
        return o
    end

    local function hide(o)
        o.line.Visible = false
        o.dot.Visible = false
        o.tag.Visible = false
    end

    function AimView.hideAll()
        for _, o in pairs(objs) do hide(o) end
    end

    function AimView.remove(plr)
        local o = objs[plr]
        if o then
            killDrawing(o.line)
            killDrawing(o.dot)
            killDrawing(o.tag)
            objs[plr] = nil
        end
    end

    function AimView.clear()
        for plr in pairs(objs) do AimView.remove(plr) end
    end

    -- Откуда и в каком направлении целится игрок
    local function aimOf(char, head)
        local tool = char:FindFirstChildOfClass("Tool")
        local handle = tool and tool:FindFirstChild("Handle")
        local fx = char:FindFirstChild(Settings.Checks.EffectsFolder)
        local mp = fx and fx:FindFirstChild("MousePos")
        if mp and mp:IsA("ValueBase") and typeof(mp.Value) == "Vector3" then
            local origin = (handle and handle:IsA("BasePart")) and handle.Position or head.Position
            local d = mp.Value - origin
            if d.Magnitude > 0.5 then return origin, d.Unit end
        end
        return head.Position, head.CFrame.LookVector
    end

    -- Отрезок в экранные координаты; часть позади камеры обрезается
    local function project(a, b)
        local cf = Camera.CFrame
        local da = -cf:PointToObjectSpace(a).Z
        local db = -cf:PointToObjectSpace(b).Z
        local near = 0.2
        if da < near and db < near then return nil end
        if da < near then
            a = a:Lerp(b, (near - da) / (db - da))
        elseif db < near then
            b = b:Lerp(a, (near - db) / (da - db))
        end
        local pa = Camera:WorldToViewportPoint(a)
        local pb = Camera:WorldToViewportPoint(b)
        return Vector2.new(pa.X, pa.Y), Vector2.new(pb.X, pb.Y)
    end

    function AimView.update()
        if not hasDrawing then return end
        local V = Settings.AimView
        if not V.Enabled then
            AimView.hideAll()
            return
        end
        local camPos = Camera.CFrame.Position
        local col = colorOf(V.Color)
        local spec = Spectate.target
        -- Кого считаем "собой": пока смотришь за игроком, предупреждение "целится в тебя"
        -- работает для него (твой персонаж может быть где угодно)
        local selfChar = spec and getChar(spec) or LocalPlayer.Character
        local myBody = selfChar and (selfChar:FindFirstChild("HumanoidRootPart") or selfChar:FindFirstChild("Head"))

        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local o = ensure(plr)
                local drawn = false
                local isSpec = plr == spec
                local char = getChar(plr)
                local head = char and char:FindFirstChild("Head")
                -- спектируемый игрок рисуется всегда, без фильтров друзей / оружия / дистанции
                local pass = head and not isKnocked(char)
                if pass and not isSpec then
                    pass = (V.ShowFriends or relationOf(plr) ~= "Friend")
                        and (head.Position - camPos).Magnitude <= V.MaxDistance
                end
                if pass then
                    local tool = char:FindFirstChildOfClass("Tool")
                    if isSpec or not V.OnlyArmed or (tool and not isKnife(tool)) then
                        local origin, dir = aimOf(char, head)
                        rp.FilterDescendantsInstances = { char, Camera }
                        local res = Workspace:Raycast(origin, dir * V.Length, rp)
                        local tip = res and res.Position or (origin + dir * V.Length)

                        -- смотрит ли ствол на тебя (или на спектируемого): рядом с линией и стена не мешает
                        local atMe = false
                        if V.WarnAtMe and myBody and not isSpec then
                            local rel = myBody.Position - origin
                            local along = rel:Dot(dir)
                            if along > 0 and along <= (tip - origin).Magnitude + 3 then
                                atMe = (rel - dir * along).Magnitude < 4
                            end
                        end

                        local a, b = project(origin, tip)
                        if a then
                            local c = atMe and WARN or col
                            o.line.From = a
                            o.line.To = b
                            o.line.Color = c
                            o.line.Thickness = isSpec and (V.Thickness + 1) or V.Thickness
                            o.line.Visible = true
                            o.dot.Position = b
                            o.dot.Color = c
                            o.dot.Radius = isSpec and 4 or 3
                            o.dot.Visible = true
                            if atMe then
                                o.tag.Text = plr.DisplayName .. (spec and " > " .. spec.DisplayName or " > YOU")
                                o.tag.Position = a + Vector2.new(0, -16)
                                o.tag.Color = WARN
                                o.tag.Visible = true
                            elseif isSpec then
                                o.tag.Text = "SPEC: " .. plr.DisplayName
                                o.tag.Position = b + Vector2.new(0, -18)
                                o.tag.Color = c
                                o.tag.Visible = true
                            else
                                o.tag.Visible = false
                            end
                            drawn = true
                        end
                    end
                end
                if not drawn then hide(o) end
            end
        end
    end

    track(Players.PlayerRemoving:Connect(AimView.remove))
end

----------------------------------------------------------------------
-- Выстрелы: Triggerbot и Repeat fire
----------------------------------------------------------------------
local function fireClick()
    if type(mouse1click) == "function" then
        mouse1click()
    elseif type(mouse1press) == "function" and type(mouse1release) == "function" then
        mouse1press()
        task.wait(0.02)
        mouse1release()
    elseif VIM then
        local p = UserInputService:GetMouseLocation()
        VIM:SendMouseButtonEvent(p.X, p.Y, 0, true, game, 0)
        task.wait(0.02)
        VIM:SendMouseButtonEvent(p.X, p.Y, 0, false, game, 0)
    end
end

local swapBusy = false -- true, пока идёт цепочка Weapon swap (триггер и репит не мешают)
local lastFire = 0      -- когда скрипт сам стрелял в последний раз (любой выстрел скрипта)
local lastAuto = 0      -- то же, но без выстрелов самого Weapon swap (Triggerbot / Repeat fire)

-- Один выстрел. Скорострельность всё равно ограничивает сама игра.

local function fireShot()
    lastFire = os.clock()
    SilentAim.markShot()
    if not swapBusy then lastAuto = lastFire end
    local method = Settings.Misc.FireMethod
    local tool = currentTool()
    if tool and method ~= "Click" then
        pcall(function() tool:Activate() end)
        return
    end
    if method ~= "Activate" then
        fireClick()
    end
end

-- Можно ли сейчас стрелять (меню закрыто, не пишем в чат, оружие в руках)
local function canFire(cfg)
    if swapBusy then return false end
    if window and window.Visible then return false end
    if UserInputService:GetFocusedTextBox() then return false end
    local tool = currentTool()
    if cfg.NeedTool and not tool then return false end
    if cfg.KnifeCheck and isKnife(tool) then return false end
    if cfg.GunsOnly and not isGun(tool) then return false end
    return true
end

local function triggerRange(cfg)
    return rangeFor(cfg)
end

-- Есть ли враг под прицелом (луч из камеры через прицел, стены блокируют)
local function triggerHasTarget(cfg, origin)
    local offsets = { Vector2.new(0, 0) }
    local r = cfg.Tolerance
    if r > 0 then
        offsets[2] = Vector2.new(r, 0)
        offsets[3] = Vector2.new(-r, 0)
        offsets[4] = Vector2.new(0, r)
        offsets[5] = Vector2.new(0, -r)
    end
    local range = triggerRange(cfg)
    for _, off in ipairs(offsets) do
        local pt = origin + off
        local ray = Camera:ViewportPointToRay(pt.X, pt.Y)
        local res = rayFirstSolid(ray.Origin, ray.Direction * range)
        if res then
            local _, plr = ownerModel(res.Instance)
            if plr and validTarget(plr, cfg) and (not cfg.HeadOnly or res.Instance.Name == "Head") then
                return true
            end
        end
    end
    return false
end

local trigSince, lastShot, lastRepeat = nil, 0, 0

----------------------------------------------------------------------
-- Aimbot
----------------------------------------------------------------------
local saved = {}
local aimPart = nil

local function applyCameraFOV()
    local M = Settings.Misc
    if M.FOVOn then
        if saved.CamFOV == nil then saved.CamFOV = Camera.FieldOfView end
        Camera.FieldOfView = M.FOV
    elseif saved.CamFOV ~= nil then
        Camera.FieldOfView = saved.CamFOV
        saved.CamFOV = nil
    end
end

local AIM_BIND = "SkeetHub_Aim"
RunService:BindToRenderStep(AIM_BIND, Enum.RenderPriority.Camera.Value + 1, function(dt)
    if Unloaded then return end
    applyCameraFOV()
    aimPart = nil
    local cfg = Settings.Aimbot
    if cfg.Enabled and bindActive("Aimbot") and not Spectate.target then
        local part, pos = getTarget(cfg, getAimOrigin())
        if part then
            aimPart = part
            if cfg.Shake then pos = shakePoint(part, pos, cfg.ShakeAmount) end
            local goal = CFrame.new(Camera.CFrame.Position, pos)
            local alpha = 1 - (1 - 1 / math.max(cfg.Smooth, 1)) ^ (dt * 60)
            Camera.CFrame = Camera.CFrame:Lerp(goal, alpha)
        end
    end
end)

----------------------------------------------------------------------
-- Движение: скорость, прыжок, Fly, Noclip
----------------------------------------------------------------------
local savedMove = {}
local flyGyro, flyVel

local function stopFly()
    if flyGyro then flyGyro:Destroy() flyGyro = nil end
    if flyVel then flyVel:Destroy() flyVel = nil end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = false end
end

local function updateFly()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if Settings.Fly.Enabled and bindActive("Fly") and hum and root then
        hum.PlatformStand = true
        if not flyGyro or not flyGyro.Parent then
            flyGyro = Instance.new("BodyGyro")
            flyGyro.P = 90000
            flyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
            flyGyro.Parent = root
        end
        if not flyVel or not flyVel.Parent then
            flyVel = Instance.new("BodyVelocity")
            flyVel.MaxForce = Vector3.new(9e9, 9e9, 9e9)
            flyVel.Velocity = Vector3.new(0, 0, 0)
            flyVel.Parent = root
        end
        flyGyro.CFrame = Camera.CFrame
        local cf = Camera.CFrame
        local dir = Vector3.new(0, 0, 0)
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + cf.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - cf.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + cf.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - cf.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0, 1, 0) end
        if dir.Magnitude > 0 then dir = dir.Unit end
        flyVel.Velocity = dir * Settings.Fly.Speed
    elseif flyGyro or flyVel then
        stopFly()
    end
end

local function updateMove()
    local M = Settings.Move
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then
        if M.SpeedOn then
            if savedMove.Speed == nil then savedMove.Speed = hum.WalkSpeed end
            hum.WalkSpeed = M.Speed
        elseif savedMove.Speed ~= nil then
            hum.WalkSpeed = savedMove.Speed
            savedMove.Speed = nil
        end
        if M.JumpOn then
            if savedMove.Jump == nil then
                savedMove.Jump = hum.JumpPower
                savedMove.UseJP = hum.UseJumpPower
            end
            hum.UseJumpPower = true
            hum.JumpPower = M.Jump
        elseif savedMove.Jump ~= nil then
            hum.JumpPower = savedMove.Jump
            hum.UseJumpPower = savedMove.UseJP
            savedMove.Jump = nil
        end
    end
    updateFly()
end

track(RunService.Stepped:Connect(function()
    if Unloaded then return end
    if Settings.Noclip.Enabled and bindActive("Noclip") then
        local char = LocalPlayer.Character
        if char then
            for _, p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
            end
        end
    end
end))

track(UserInputService.JumpRequest:Connect(function()
    if Settings.Move.InfJump and not Unloaded then
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end))

track(LocalPlayer.Idled:Connect(function()
    if Settings.Misc.AntiAFK and not Unloaded then
        local vu = game:GetService("VirtualUser")
        vu:CaptureController()
        vu:ClickButton2(Vector2.new())
    end
end))

----------------------------------------------------------------------
-- Визуалы персонажа: свечение, аура, нимб, шлейф
----------------------------------------------------------------------
local selfObjs = {}
local haloParts = {}
local HALO_N = 18

local function destroySelf(key)
    local o = selfObjs[key]
    if o then
        pcall(function() o:Destroy() end)
        selfObjs[key] = nil
    end
    if key == "halo" then haloParts = {} end
end

local function updateSelfVisuals(t)
    local V = Panic.on and Panic.off or Settings.Visuals
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local head = char and char:FindFirstChild("Head")

    -- Свечение
    if V.SelfGlow and char then
        local h = selfObjs.glow
        if not h or not h.Parent then
            h = Instance.new("Highlight")
            h.Parent = screenGui
            selfObjs.glow = h
        end
        h.Adornee = char
        h.FillColor = colorOf(V.SelfGlowColor)
        h.OutlineColor = Color3.new(1, 1, 1)
        h.FillTransparency = 0.6
        h.OutlineTransparency = 0
        h.DepthMode = Enum.HighlightDepthMode.Occluded
        h.Enabled = true
    else
        destroySelf("glow")
    end

    -- Аура (частицы)
    if V.Aura and root then
        local e = selfObjs.aura
        if not e or e.Parent ~= root then
            destroySelf("aura")
            e = Instance.new("ParticleEmitter")
            e.Texture = "rbxasset://textures/particles/sparkles_main.dds"
            e.Rate = 30
            e.Lifetime = NumberRange.new(0.8, 1.5)
            e.Speed = NumberRange.new(1, 3)
            e.SpreadAngle = Vector2.new(180, 180)
            e.Acceleration = Vector3.new(0, 2, 0)
            e.Drag = 1
            e.LightEmission = 1
            e.Size = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.3),
                NumberSequenceKeypoint.new(0.5, 0.7),
                NumberSequenceKeypoint.new(1, 0),
            })
            e.Transparency = NumberSequence.new(0.2, 1)
            e.Parent = root
            selfObjs.aura = e
        end
        e.Color = ColorSequence.new(colorOf(V.AuraColor))
    else
        destroySelf("aura")
    end

    -- Шлейф
    if V.Trail and root then
        local tr = selfObjs.trail
        if not tr or not tr.Parent then
            destroySelf("trail")
            destroySelf("trailA0")
            destroySelf("trailA1")
            local a0 = Instance.new("Attachment")
            a0.Position = Vector3.new(0, 1.2, 0)
            a0.Parent = root
            local a1 = Instance.new("Attachment")
            a1.Position = Vector3.new(0, -1.5, 0)
            a1.Parent = root
            tr = Instance.new("Trail")
            tr.Attachment0 = a0
            tr.Attachment1 = a1
            tr.Lifetime = 0.6
            tr.LightEmission = 1
            tr.Transparency = NumberSequence.new(0.2, 1)
            tr.Parent = root
            selfObjs.trail, selfObjs.trailA0, selfObjs.trailA1 = tr, a0, a1
        end
        tr.Color = ColorSequence.new(colorOf(V.TrailColor))
    else
        destroySelf("trail")
        destroySelf("trailA0")
        destroySelf("trailA1")
    end

    -- Нимб над головой
    if V.Halo and head then
        local folder = selfObjs.halo
        if not folder or not folder.Parent then
            destroySelf("halo")
            folder = Instance.new("Folder")
            folder.Name = HttpService:GenerateGUID(false)
            for i = 1, HALO_N do
                local p = Instance.new("Part")
                p.Anchored = true
                p.CanCollide = false
                p.CanQuery = false
                p.CanTouch = false
                p.CastShadow = false
                p.Material = Enum.Material.Neon
                p.Size = Vector3.new(0.22, 0.22, 0.5)
                p.Parent = folder
                haloParts[i] = p
            end
            folder.Parent = Workspace
            selfObjs.halo = folder
        end
        local center = head.Position + Vector3.new(0, 1.5, 0)
        local col = colorOf(V.HaloColor)
        for i, p in ipairs(haloParts) do
            local ang = t * 2 + (i / HALO_N) * math.pi * 2
            p.CFrame = CFrame.new(center + Vector3.new(math.cos(ang) * 0.9, 0, math.sin(ang) * 0.9))
                * CFrame.Angles(0, -ang, 0)
            p.Color = col
        end
    else
        destroySelf("halo")
    end
end

----------------------------------------------------------------------
-- Мир: fullbright, туман, время, звёзды, bloom, тонировка
----------------------------------------------------------------------
local savedWorld = {}

local function ensureEffect(class, name)
    local e = Lighting:FindFirstChild(name)
    if e then return e end
    e = Instance.new(class)
    e.Name = name
    e.Parent = Lighting
    return e
end

local function removeEffect(name)
    local e = Lighting:FindFirstChild(name)
    if e then e:Destroy() end
end

local function updateWorld()
    local W = Panic.on and Panic.off or Settings.World

    if W.Fullbright then
        if not savedWorld.Light then
            savedWorld.Light = {
                Brightness = Lighting.Brightness, GlobalShadows = Lighting.GlobalShadows,
                Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient,
            }
        end
        Lighting.Brightness = 2
        Lighting.GlobalShadows = false
        Lighting.Ambient = Color3.fromRGB(178, 178, 178)
        Lighting.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
    elseif savedWorld.Light then
        for k, v in pairs(savedWorld.Light) do Lighting[k] = v end
        savedWorld.Light = nil
    end

    local atm = Lighting:FindFirstChildOfClass("Atmosphere")
    if W.NoFog then
        if not savedWorld.Fog then
            savedWorld.Fog = { FogEnd = Lighting.FogEnd, Density = atm and atm.Density }
        end
        Lighting.FogEnd = 1e6
        if atm then atm.Density = 0 end
    elseif savedWorld.Fog then
        Lighting.FogEnd = savedWorld.Fog.FogEnd
        if atm and savedWorld.Fog.Density then atm.Density = savedWorld.Fog.Density end
        savedWorld.Fog = nil
    end

    if W.TimeOn then
        if savedWorld.Clock == nil then savedWorld.Clock = Lighting.ClockTime end
        Lighting.ClockTime = W.Time
    elseif savedWorld.Clock ~= nil then
        Lighting.ClockTime = savedWorld.Clock
        savedWorld.Clock = nil
    end

    if W.Stars then
        if not savedWorld.Sky then
            local sky = Lighting:FindFirstChildOfClass("Sky")
            if sky then
                savedWorld.Sky = { obj = sky, StarCount = sky.StarCount, Bodies = sky.CelestialBodiesShown, created = false }
            else
                sky = Instance.new("Sky")
                sky.Name = "SkeetSky"
                sky.Parent = Lighting
                savedWorld.Sky = { obj = sky, created = true }
            end
        end
        local s = savedWorld.Sky.obj
        if s and s.Parent then
            s.StarCount = 6000
            s.CelestialBodiesShown = true
        end
    elseif savedWorld.Sky then
        local s = savedWorld.Sky
        if s.obj and s.obj.Parent then
            if s.created then
                s.obj:Destroy()
            else
                s.obj.StarCount = s.StarCount
                s.obj.CelestialBodiesShown = s.Bodies
            end
        end
        savedWorld.Sky = nil
    end

    if W.Bloom then
        local b = ensureEffect("BloomEffect", "SkeetBloom")
        b.Intensity = W.BloomIntensity
        b.Size = 24
        b.Threshold = 0.8
    else
        removeEffect("SkeetBloom")
    end

    if W.Tint then
        local c = ensureEffect("ColorCorrectionEffect", "SkeetTint")
        c.TintColor = colorOf(W.TintColor):Lerp(Color3.new(1, 1, 1), 0.55)
        c.Saturation = W.Saturation
        c.Contrast = 0.1
    else
        removeEffect("SkeetTint")
    end
end

----------------------------------------------------------------------
-- Weapon swap: после выстрела переключается на другое оружие по правилу этого оружия
-- (вкладка SWAP). Выстрел определяется по падению Ammo, поэтому не важно, чей он:
-- твой клик, Triggerbot или Repeat fire. Каждое оружие стреляет само, по своим правилам
-- игры: у него свой кулдаун и свои патроны.
-- Оружие узнаётся по смыслу названия (double / barrel / revolver / shotgun / tactical),
-- точное имя инструмента не нужно.
-- Если у оружия задана клавиша "If empty, press key" и патроны кончились, скрипт нажимает
-- эту клавишу (например 4), и хотбар игры сам берёт оружие из этого слота.
----------------------------------------------------------------------
local updateSwap = function() end
local swapReport = function() end
local SwapApi = {} -- findTool / ammoOf / ruleKeyOf для авто-экипировки
do
    -- пункт выпадающего списка -> ключ правила (Off здесь нет)
    local Labels = {
        ["Double-Barrel"] = "DB",
        ["Revolver"] = "Revolver",
        ["Shotgun"] = "Shotgun",
        ["Tactical Shotgun"] = "Tactical",
    }
    local lastAmmo = setmetatable({}, { __mode = "k" })
    local warned = setmetatable({}, { __mode = "k" })
    local shotCount = setmetatable({}, { __mode = "k" }) -- сколько выстрелов уже сделано до свапа

    -- сообщение в консоль и на экран, если включена отладка Swap
    local function say(text)
        if Settings.Swap.Debug then
            print("[nagibator.v2] swap: " .. text)
            notify("Swap: " .. text)
        end
    end

    -- какое правило относится к инструменту
    local function ruleKeyOf(tool)
        local n = string.lower(tool.Name)
        if string.find(n, "tactical") then return "Tactical" end
        local cat = weaponCategory(tool)
        if cat == "DB" or cat == "Revolver" or cat == "Shotgun" then return cat end
        return nil
    end

    local function ammoOf(tool)
        local a = tool and tool:FindFirstChild("Ammo")
        if a and a:IsA("ValueBase") and type(a.Value) == "number" then return a end
        return nil
    end

    -- все инструменты игрока: в рюкзаке и в руках
    local function allTools()
        local list = {}
        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
        local char = LocalPlayer.Character
        for _, holder in ipairs({ backpack, char }) do
            if holder then
                for _, child in ipairs(holder:GetChildren()) do
                    if child:IsA("Tool") then list[#list + 1] = child end
                end
            end
        end
        return list
    end

    local function findTool(key)
        local fallback
        for _, tool in ipairs(allTools()) do
            local k = ruleKeyOf(tool)
            if k == key then return tool end
            -- если обычного шотгана нет, подойдёт тактический
            if key == "Shotgun" and k == "Tactical" then fallback = fallback or tool end
        end
        return fallback
    end

    SwapApi.findTool, SwapApi.ammoOf, SwapApi.ruleKeyOf = findTool, ammoOf, ruleKeyOf

    -- патроны изменились из-за самой цепочки: запоминаем заново, чтобы она не повторялась
    local function rememberAmmo()
        for _, t in ipairs(allTools()) do
            local a = ammoOf(t)
            if a then lastAmmo[t] = a.Value end
        end
    end

    -- Нажатие клавиши как у игрока: хотбар игры сам возьмёт оружие из слота
    local function pressKey(name)
        if not VIM then return false end
        local ok, code = pcall(function() return Enum.KeyCode[name] end)
        if not ok or typeof(code) ~= "EnumItem" then return false end
        return (pcall(function()
            VIM:SendKeyEvent(true, code, false, game)
            task.wait(0.03)
            VIM:SendKeyEvent(false, code, false, game)
        end))
    end

    local function runChain(S, hum, held, rule)
        local lastKey
        for _, label in ipairs({ rule.To, rule.Then }) do
            if Unloaded then return end
            local key = Labels[label]
            if key and key ~= lastKey then
                task.wait(math.max(rule.Delay, 0) / 1000)
                local other = findTool(key)
                local oa = ammoOf(other)
                if not other then
                    say("no " .. label .. " in your backpack")
                elseif other == held then
                    -- это же оружие уже в руках
                elseif oa and oa.Value <= 0 then
                    say(other.Name .. " has no ammo")
                elseif hum.Parent and hum.Health > 0 then
                    if other.Parent ~= hum.Parent then hum:EquipTool(other) end
                    lastKey = key
                    if S.Fire then
                        task.wait(math.max(S.EquipDelay, 0) / 1000)
                        fireShot()
                        task.wait(0.03)
                    end
                end
            end
        end
        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
        if S.Return and not Unloaded and hum.Parent and hum.Health > 0
            and backpack and held.Parent == backpack then
            hum:EquipTool(held)
        end
    end

    updateSwap = function()
        local S = Settings.Swap
        if swapBusy then return end
        if not S.Enabled or not bindActive("Swap") then
            -- при включении запоминаем патроны заново, чтобы старый выстрел не запустил цепочку
            if next(lastAmmo) then table.clear(lastAmmo) end
            if next(shotCount) then table.clear(shotCount) end
            return
        end
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local tool = currentTool()
        if not hum or hum.Health <= 0 or not tool then return end

        local ammo = ammoOf(tool)
        if not ammo then
            if not warned[tool] then
                warned[tool] = true
                say(tool.Name .. " has no Ammo value, shots are not visible")
            end
            return
        end

        local cur = ammo.Value
        local prev = lastAmmo[tool]
        lastAmmo[tool] = cur
        if prev == nil or cur >= prev then
            if prev and cur > prev then shotCount[tool] = nil end -- перезарядка: считаем выстрелы заново
            return
        end

        -- выстрел произошёл. Свой он или от Triggerbot / Repeat fire?
        local auto = os.clock() - lastAuto < 0.6
        if auto and not S.OnAuto then
            say("shot from triggerbot, skipped (switch is off)")
            return
        end
        if not auto and not S.OnManual then
            say("your own shot, skipped (switch is off)")
            return
        end

        local ruleKey = ruleKeyOf(tool)
        if not ruleKey then
            say("shot with " .. tool.Name .. ", no rule for this weapon")
            return
        end
        local rule = S[ruleKey]
        if type(rule) ~= "table" then return end
        if window and window.Visible then
            say("menu is open, close it")
            return
        end

        -- свап после N выстрелов (DB: оба патрона). Если патроны кончились раньше, свапаем сразу
        local need = math.max(1, math.floor(tonumber(rule.Shots) or 1))
        local made = (shotCount[tool] or 0) + 1
        if made < need and cur > 0 then
            shotCount[tool] = made
            say(string.format("%s: shot %d of %d", tool.Name, made, need))
            return
        end
        shotCount[tool] = nil

        -- патроны кончились и задана клавиша слота: нажимаем её вместо обычной цепочки
        if cur <= 0 and rule.EmptyKey and rule.EmptyKey ~= "None" then
            say(tool.Name .. " is empty -> key " .. tostring(rule.EmptyKey))
            swapBusy = true
            task.spawn(function()
                task.wait(math.max(rule.Delay, 0) / 1000)
                if not pressKey(rule.EmptyKey) then
                    say("cannot press " .. tostring(rule.EmptyKey) .. " (no VirtualInputManager or not a keyboard key)")
                end
                task.wait(0.15)
                rememberAmmo()
                swapBusy = false
            end)
            return
        end

        if Labels[rule.To] == nil and Labels[rule.Then] == nil then
            say("rule after " .. tool.Name .. " is Off")
            return
        end

        say(tool.Name .. " -> " .. tostring(rule.To) .. ((rule.Then ~= "Off") and (", " .. tostring(rule.Then)) or ""))
        swapBusy = true
        task.spawn(function()
            pcall(runChain, S, hum, tool, rule)
            rememberAmmo()
            swapBusy = false
        end)
    end

    -- Кнопка "Show my weapons": что скрипт видит у тебя в руках и в рюкзаке
    swapReport = function()
        local parts = {}
        for _, tool in ipairs(allTools()) do
            local a = ammoOf(tool)
            parts[#parts + 1] = string.format(
                "%s [%s, ammo %s]", tool.Name, tostring(ruleKeyOf(tool)), a and tostring(a.Value) or "none"
            )
        end
        local text = #parts > 0 and table.concat(parts, " | ") or "no tools found"
        print("[nagibator.v2] weapons: " .. text)
        notify(#text > 110 and (string.sub(text, 1, 107) .. "...") or text)
    end
end

track(RunService.Heartbeat:Connect(function()
    if Unloaded then return end
    updateMove()
    updateWorld()
    updateSwap()
end))

----------------------------------------------------------------------
-- Главный цикл отрисовки
----------------------------------------------------------------------
local updateBindList = function() end -- заменяется, когда построен интерфейс
local bindTimer = 0

track(RunService.RenderStepped:Connect(function(dt)
    if Unloaded then return end
    local origin = getAimOrigin()
    local t = os.clock()

    if fovAim then
        local A = Settings.Aimbot
        fovAim.Visible = A.Enabled and A.ShowFOV
        fovAim.Position = origin
        fovAim.Radius = fovFor(A)
        fovAim.Color = colorOf(A.FOVColor)
    end
    if fovSilent then
        local S = Settings.Silent
        fovSilent.Visible = S.Enabled and S.ShowFOV
        fovSilent.Position = origin
        fovSilent.Radius = fovFor(S)
        fovSilent.Color = colorOf(S.FOVColor)
    end

    -- Пока ты смотришь за другим игроком (глаз в PLAYERS), аим-функции отключены:
    -- камера стоит на нём, а не на тебе
    local spectating = Spectate.target ~= nil

    -- Silent Aim: цель выбирается каждый кадр, хуки подменяют данные только во время выстрела
    SilentAim.update(origin, spectating)

    -- Triggerbot
    local T = Settings.Trigger
    if T.Enabled and bindActive("Trigger") and not spectating and canFire(T) then
        local has = (T.UseSilent and SilentAim.part ~= nil and SilentAim.roll) or triggerHasTarget(T, origin)
        if has then
            trigSince = trigSince or t
            if t - trigSince >= T.Delay / 1000 and t - lastShot >= T.Interval / 1000 then
                lastShot = t
                task.spawn(fireShot)
            end
        else
            trigSince = nil
        end
    else
        trigSince = nil
    end

    -- Repeat fire
    local RF = Settings.RepeatFire
    if RF.Enabled and bindActive("RepeatFire") and not spectating and canFire(RF) then
        if t - lastRepeat >= RF.Interval / 1000 then
            lastRepeat = t
            task.spawn(fireShot)
        end
    end

    updateCrosshair()

    -- Индикатор цели
    if targetLine then
        local part = SilentAim.part or aimPart
        local shown = false
        if Settings.ESP.TargetLine and not Settings.TargetFx.Circle and part then
            local p, onScreen = Camera:WorldToViewportPoint(part.Position)
            if onScreen then
                local to = Vector2.new(p.X, p.Y)
                targetLine.From = origin
                targetLine.To = to
                targetLine.Visible = true
                targetDot.Position = to
                targetDot.Visible = true
                shown = true
            end
        end
        if not shown then
            targetLine.Visible = false
            targetDot.Visible = false
        end
    end

    updateSelfVisuals(t)

    bindTimer = bindTimer + dt
    if bindTimer >= 0.1 then
        bindTimer = 0
        updateBindList()
    end

    for plr, o in pairs(ESPObjects) do
        updatePlayerESP(plr, o)
    end

    -- pcall: сбой в этих двух не должен ломать остальной кадр
    pcall(Spectate.step)
    pcall(AimView.update)
end))

----------------------------------------------------------------------
-- Авто-армор, авто-экипировка при появлении врага, revenge-таргет
-- (Armor / AutoEquip / Revenge: настройки в Settings.Armor, Settings.AutoEquip, Settings.Roster)
----------------------------------------------------------------------
local Extras = {}

----------------------------------------------------------------------
-- Авто-армор (вкладка MISC)
-- Магазин с бронёй ищется по имени (Settings.Armor.Item, по умолчанию "armor") среди объектов
-- с ClickDetector. Покупка: персонаж на долю секунды переносится под магазин (на Depth стадов
-- под предмет, под землёй), нажимает на предмет и возвращается на прежнее место.
-- Работает с играми, где покупка идёт через ClickDetector и проверка идёт по расстоянию.
-- Значение брони читается из <папка эффектов>.Armor (в Da Hood это BodyEffects.Armor).
----------------------------------------------------------------------
do
    local candidates = {}
    local scanning = false
    local busy = false
    local lastBuy = -1e9

    local function partOf(cd)
        local p = cd.Parent
        if p and p:IsA("BasePart") then return p end
        local m = cd:FindFirstAncestorOfClass("Model")
        if m then return m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart", true) end
        return nil
    end

    local function armorValue()
        local char = LocalPlayer.Character
        local fx = char and char:FindFirstChild(Settings.Checks.EffectsFolder)
        local a = fx and fx:FindFirstChild("Armor")
        if a and a:IsA("ValueBase") and type(a.Value) == "number" then return a.Value end
        return nil
    end
    Extras.armorValue = armorValue

    -- Ищет предметы магазина: ClickDetector, у которого (или у его предков) имя содержит Item
    function Extras.scanArmor(report)
        if scanning then return end
        scanning = true
        task.spawn(function()
            local found = {}
            local filter = string.lower(tostring(Settings.Armor.Item))
            local n = 0
            if filter ~= "" then
                for _, d in ipairs(Workspace:GetDescendants()) do
                    n = n + 1
                    if n % 4000 == 0 then task.wait() end
                    if d:IsA("ClickDetector") then
                        local mdl = d:FindFirstAncestorOfClass("Model")
                        local isPlayer = mdl and mdl:FindFirstChildOfClass("Humanoid") ~= nil
                        if not isPlayer then
                            local hit
                            local cur = d.Parent
                            for _ = 1, 4 do
                                if not cur or cur == Workspace then break end
                                if string.find(string.lower(cur.Name), filter, 1, true) then
                                    hit = cur
                                    break
                                end
                                cur = cur.Parent
                            end
                            local part = hit and partOf(d)
                            if part then found[#found + 1] = { cd = d, part = part, name = hit.Name } end
                        end
                    end
                end
            end
            candidates = found
            scanning = false
            if report then pcall(report, found) end
        end)
    end

    function Extras.armorReport(found)
        local names = {}
        for i, c in ipairs(found) do
            names[#names + 1] = string.format("%s (%.0f, %.0f, %.0f)", c.name, c.part.Position.X, c.part.Position.Y, c.part.Position.Z)
            if i >= 6 then break end
        end
        print("[nagibator.v2] armor items: " .. (#names > 0 and table.concat(names, " | ") or "none"))
        notify(#found > 0 and ("Armor: found " .. #found .. " item(s)") or ("Armor: nothing named '" .. tostring(Settings.Armor.Item) .. "' with a ClickDetector"))
    end

    function Extras.buyArmor()
        if busy then return end
        if type(fireclickdetector) ~= "function" then
            notify("Armor: your executor has no fireclickdetector")
            return
        end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum or hum.Health <= 0 or isKnocked(char) then return end
        if Spectate.target then return end

        local best, bestD
        for _, c in ipairs(candidates) do
            if c.cd.Parent and c.part.Parent then
                local d = (c.part.Position - hrp.Position).Magnitude
                if not bestD or d < bestD then best, bestD = c, d end
            end
        end
        if not best then
            if not scanning then
                notify("Armor: searching for the shop...")
                Extras.scanArmor(function(found)
                    Extras.armorReport(found)
                    if #found > 0 then Extras.buyArmor() end
                end)
            end
            return
        end

        busy = true
        lastBuy = os.clock()
        task.spawn(function()
            local saved = hrp.CFrame
            local spot = CFrame.new(best.part.Position - Vector3.new(0, math.max(Settings.Armor.Depth, 1), 0))
            local before = armorValue()
            -- держим персонажа под магазином, пока идёт покупка
            local hold = RunService.Heartbeat:Connect(function()
                hrp.CFrame = spot
                pcall(function() hrp.AssemblyLinearVelocity = Vector3.zero end)
            end)
            pcall(function()
                task.wait(0.12)
                pcall(fireclickdetector, best.cd)
                task.wait(0.22)
                local now = armorValue()
                -- броня не прибавилась: пробуем ещё один раз
                if before and now and now <= before then
                    pcall(fireclickdetector, best.cd)
                    task.wait(0.2)
                end
            end)
            hold:Disconnect()
            if hrp.Parent then
                hrp.CFrame = saved
                pcall(function() hrp.AssemblyLinearVelocity = Vector3.zero end)
            end
            busy = false
        end)
    end

    track(UserInputService.InputBegan:Connect(function(input, gpe)
        if gpe or Unloaded or listeningBind then return end
        if inputMatches(input, Settings.Armor.BuyKey) then Extras.buyArmor() end
    end))

    -- Авто-покупка: броня ниже порога, не идёт стрельба, прошёл кулдаун
    local timer = 0
    track(RunService.Heartbeat:Connect(function(dt)
        if Unloaded then return end
        timer = timer + dt
        if timer < 0.5 then return end
        timer = 0
        local A = Settings.Armor
        if not A.Enabled or busy then return end
        if os.clock() - lastBuy < A.Cooldown then return end
        local v = armorValue()
        if v and v < A.Threshold and not SilentAim.shooting() then Extras.buyArmor() end
    end))

    -- первый поиск магазина без отчёта, чтобы покупка по клавише была мгновенной
    task.delay(3, function()
        if not Unloaded and (Settings.Armor.Enabled or Settings.Armor.BuyKey ~= "None") then
            Extras.scanArmor()
        end
    end)
end

----------------------------------------------------------------------
-- Авто-экипировка: враг вышел из-за стены -> берём DB, потом Revolver, потом Shotgun
-- (порядок меняется в SWAP). Срабатывает один раз в момент появления врага в поле зрения.
-- Пока зажат Ctrl, не срабатывает (чтобы не выстрелить в пол). Если в руках уже ствол -
-- ничего не меняется.
----------------------------------------------------------------------
do
    local visibleNow = {} -- [plr] = true, если враг был виден на прошлой проверке
    local lastEquip = 0
    local timer = 0

    local function ctrlHeld()
        return UserInputService:IsKeyDown(Enum.KeyCode.LeftControl)
            or UserInputService:IsKeyDown(Enum.KeyCode.RightControl)
    end

    local function pickWeapon(E)
        for _, label in ipairs({ E.First, E.Second, E.Third }) do
            if label ~= "Off" then
                local tool = SwapApi.findTool(label)
                if tool then
                    local a = SwapApi.ammoOf(tool)
                    if not a or a.Value > 0 then return tool end
                end
            end
        end
        return nil
    end

    local function enemyVisible(plr, E, camPos)
        local char = validTarget(plr, Settings.Aimbot)
        if not char then return false end
        local head = char:FindFirstChild("Head")
        local root = char:FindFirstChild("HumanoidRootPart")
        local ref = head or root
        if not ref then return false end
        if (ref.Position - camPos).Magnitude > E.Range then return false end
        if not E.NeedVisible then return true end
        return (head and isVisible(head, char)) or (root and isVisible(root, char)) or false
    end

    track(RunService.Heartbeat:Connect(function(dt)
        if Unloaded then return end
        timer = timer + dt
        if timer < 0.08 then return end
        timer = 0
        local E = Settings.AutoEquip
        if not E.Enabled then
            if next(visibleNow) then table.clear(visibleNow) end
            return
        end
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health <= 0 or isKnocked(char) or Spectate.target then return end
        local camPos = Camera.CFrame.Position
        local appeared = false
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local vis = enemyVisible(plr, E, camPos)
                if vis and not visibleNow[plr] then appeared = true end
                visibleNow[plr] = vis or nil
            end
        end
        if not appeared then return end
        if os.clock() - lastEquip < E.Cooldown then return end
        if E.CtrlBlock and ctrlHeld() then return end
        if UserInputService:GetFocusedTextBox() then return end
        if window and window.Visible then return end
        if isGun(currentTool()) then return end -- ствол уже в руках
        local tool = pickWeapon(E)
        if not tool then return end
        lastEquip = os.clock()
        pcall(function() hum:EquipTool(tool) end)
    end))
end

----------------------------------------------------------------------
-- Revenge: кто тебя убил (или нокаутировал), тот сразу становится Target
-- Убийца берётся из Humanoid.creator, если игра его ставит. Иначе это игрок с оружием,
-- который в момент гибели целился ближе всего к тебе (до 35 градусов, не дальше 300 стадов).
-- Если такого нет, ничего не меняется.
----------------------------------------------------------------------
do
    local lastRevenge = 0

    local function findKiller(char)
        local hum = char:FindFirstChildOfClass("Humanoid")
        local tag = hum and hum:FindFirstChild("creator")
        if tag and tag:IsA("ObjectValue") and typeof(tag.Value) == "Instance" and tag.Value:IsA("Player")
            and tag.Value ~= LocalPlayer then
            return tag.Value
        end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return nil end
        local best, bestScore
        for _, plr in ipairs(Players:GetPlayers()) do
            local ch = plr ~= LocalPlayer and plr.Character
            local head = ch and ch:FindFirstChild("Head")
            local tool = ch and ch:FindFirstChildOfClass("Tool")
            if head and tool and isGun(tool) then
                local toMe = root.Position - head.Position
                local dist = toMe.Magnitude
                if dist > 0.5 and dist <= 300 then
                    local aim = head.CFrame.LookVector
                    local fx = ch:FindFirstChild(Settings.Checks.EffectsFolder)
                    local mp = fx and fx:FindFirstChild("MousePos")
                    if mp and mp:IsA("ValueBase") and typeof(mp.Value) == "Vector3" then
                        local v = mp.Value - head.Position
                        if v.Magnitude > 0.5 then aim = v.Unit end
                    end
                    local ang = math.deg(math.acos(math.clamp(aim:Dot(toMe.Unit), -1, 1)))
                    local score = ang + dist * 0.05
                    if ang <= 35 and (not bestScore or score < bestScore) then
                        best, bestScore = plr, score
                    end
                end
            end
        end
        return best
    end

    local function onMyDeath(char)
        if Unloaded or not Settings.Roster.RevengeTarget then return end
        if os.clock() - lastRevenge < 4 then return end
        lastRevenge = os.clock()
        local killer = findKiller(char)
        if not killer then
            notify("Revenge: could not tell who killed you")
            return
        end
        Relations[killer.UserId] = "Target"
        notify("Revenge: " .. killer.DisplayName .. " -> TARGET")
        onRosterChanged()
    end

    local function watch(char)
        local hum = char:WaitForChild("Humanoid", 10)
        if hum then
            hum.Died:Connect(function() onMyDeath(char) end)
        end
        local fx = char:WaitForChild(Settings.Checks.EffectsFolder, 10)
        local ko = fx and fx:WaitForChild(Settings.Checks.KOName, 10)
        if ko and ko:IsA("BoolValue") then
            ko.Changed:Connect(function(v)
                if v then onMyDeath(char) end
            end)
        end
    end

    track(LocalPlayer.CharacterAdded:Connect(function(char) task.spawn(watch, char) end))
    if LocalPlayer.Character then task.spawn(watch, LocalPlayer.Character) end
end

----------------------------------------------------------------------
-- Shoot back (вкладка AIM): список игроков; когда выбранный игрок стреляет, скрипт стреляет сразу.
-- Выстрел чужого игрока виден по падению Ammo в его оружии (Ammo реплицируется всем). Событие
-- Ammo.Changed приходит сразу при репликации, цикл Heartbeat только подключает слежку к новому
-- оружию и подстраховывает, если событие не пришло. Если у оружия нет Ammo, но это явно DB /
-- револьвер / шотган, слушаются его звуки выстрела (запасной путь, названия reload / equip и т.п.
-- пропускаются).
-- На время выстрела Silent aim наводится на стрелка (SilentAim.forceTarget), но только если он
-- в прямой видимости. Выбранный игрок может быть и Friend: список здесь независим от PLAYERS.
----------------------------------------------------------------------
;(function()
    local SBK = {}
    Extras.shootBack = SBK
    local CAN = { NeedTool = true, KnifeCheck = true, GunsOnly = true }
    local QUIET = { "reload", "equip", "pump", "cock", "empty", "click", "draw", "holster", "step", "walk" }
    local watch = {} -- [plr] = { conns, tool, ammo, last, t, snd }
    local pickSet, pickStr = {}, nil
    local lastReact = 0

    -- выбранные UserId: строка "123,456" из Settings.ShootBack.Picks разбирается только при изменении
    local function picks()
        local s = tostring(Settings.ShootBack.Picks)
        if s ~= pickStr then
            pickStr, pickSet = s, {}
            for id in string.gmatch(s, "%d+") do pickSet[tonumber(id)] = true end
        end
        return pickSet
    end

    function SBK.isPicked(uid) return picks()[uid] == true end

    function SBK.setPicked(uid, on)
        local set = picks()
        set[uid] = on and true or nil
        local ids = {}
        for k in pairs(set) do ids[#ids + 1] = k end
        table.sort(ids)
        local s = table.concat(ids, ",")
        Settings.ShootBack.Picks, pickStr = s, s
    end

    function SBK.count()
        local n = 0
        for _ in pairs(picks()) do n = n + 1 end
        return n
    end

    -- целится ли стрелок в мою сторону (Da Hood: BodyEffects.MousePos, иначе взгляд головы)
    local function aimsAtMe(char)
        local me = LocalPlayer.Character
        local root = me and me:FindFirstChild("HumanoidRootPart")
        local head = char:FindFirstChild("Head")
        if not root or not head then return true end
        local toMe = root.Position - head.Position
        if toMe.Magnitude < 0.5 then return true end
        local aim = head.CFrame.LookVector
        local fx = char:FindFirstChild(Settings.Checks.EffectsFolder)
        local mp = fx and fx:FindFirstChild("MousePos")
        if mp and mp:IsA("ValueBase") and typeof(mp.Value) == "Vector3" then
            local v = mp.Value - head.Position
            if v.Magnitude > 0.5 then aim = v.Unit end
        end
        return math.deg(math.acos(math.clamp(aim:Dot(toMe.Unit), -1, 1))) <= 30
    end

    -- Игрок plr выстрелил. Стреляем в ответ, если все условия выполнены.
    local function react(plr, why)
        local C = Settings.ShootBack
        if Unloaded or not C.Enabled or not bindActive("ShootBack") then return end
        if Spectate.target or not picks()[plr.UserId] then return end
        local now = os.clock()
        if now - lastReact < C.Cooldown / 1000 then return end
        local char = getChar(plr)
        local me = getChar(LocalPlayer)
        if not char or not me then return end
        if not canFire(CAN) then return end
        local myRoot = me:FindFirstChild("HumanoidRootPart")
        local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head")
        if not myRoot or not root then return end
        -- дальность: не больше Range и не больше собственной дальности оружия в руках
        local limit = C.Range
        local tool = currentTool()
        local rg = tool and tool:FindFirstChild("Range")
        if rg and rg:IsA("ValueBase") and type(rg.Value) == "number" and rg.Value > 0 then
            limit = math.min(limit, rg.Value)
        end
        if (root.Position - myRoot.Position).Magnitude > limit then return end
        if C.OnlyAtMe and not aimsAtMe(char) then return end
        if C.NeedVisible then
            local seen = false
            for _, n in ipairs({ "Head", "Torso" }) do
                local p = getPart(char, n)
                if p and isVisible(p, char) then seen = true break end
            end
            if not seen then return end
        end
        lastReact = now
        if C.AimAtShooter then
            SilentAim.forceTarget(plr, 0.35)
            SilentAim.update(getAimOrigin(), false) -- цель готова до самого клика
        end
        task.spawn(fireShot)
        if SBK.onReact then pcall(SBK.onReact, plr, why) end
    end

    -- звук выстрела (запасной путь для оружия без Ammo)
    local function hookSound(plr, w, d, fresh)
        if not d:IsA("Sound") then return end
        local n = string.lower(d.Name)
        for _, q in ipairs(QUIET) do
            if string.find(n, q, 1, true) then return end
        end
        local function heard()
            local t = os.clock()
            if t - w.snd < 0.08 then return end
            w.snd = t
            react(plr, "sound")
        end
        w.conns[#w.conns + 1] = d.Played:Connect(heard)
        if fresh and d.IsPlaying then heard() end
    end

    -- подключить слежку к оружию игрока (или снять, если оружия в руках нет)
    local function attach(plr, w, tool)
        for _, c in ipairs(w.conns) do c:Disconnect() end
        table.clear(w.conns)
        w.tool, w.ammo, w.last, w.t = tool, nil, nil, os.clock()
        if not tool then return end
        local ammo = tool:FindFirstChild("Ammo")
        if ammo and ammo:IsA("ValueBase") and type(ammo.Value) == "number" then
            w.ammo, w.last = ammo, ammo.Value
            w.conns[1] = ammo.Changed:Connect(function(v)
                if type(v) ~= "number" then return end
                local prev = w.last
                w.last = v
                if prev and v < prev then react(plr, "ammo") end
            end)
        elseif not ammo and Settings.ShootBack.Sounds and weaponCategory(tool) ~= "Other" then
            for _, d in ipairs(tool:GetDescendants()) do hookSound(plr, w, d, false) end
            w.conns[#w.conns + 1] = tool.DescendantAdded:Connect(function(d) hookSound(plr, w, d, true) end)
        end
    end

    local function drop(plr)
        local w = watch[plr]
        if not w then return end
        for _, c in ipairs(w.conns) do c:Disconnect() end
        watch[plr] = nil
    end

    track(RunService.Heartbeat:Connect(function()
        if Unloaded then return end
        local set = Settings.ShootBack.Enabled and picks() or nil
        for plr in pairs(watch) do
            if not set or not set[plr.UserId] or plr.Parent ~= Players then drop(plr) end
        end
        if not set then return end
        local now = os.clock()
        for uid in pairs(set) do
            local plr = Players:GetPlayerByUserId(uid)
            if plr and plr ~= LocalPlayer then
                local w = watch[plr]
                if not w then
                    w = { conns = {}, t = 0, snd = 0 }
                    watch[plr] = w
                end
                local char = plr.Character
                local tool = char and char:FindFirstChildOfClass("Tool")
                if tool ~= w.tool or (tool and not w.ammo and #w.conns == 0 and now - w.t > 0.5) then
                    attach(plr, w, tool)
                elseif w.ammo then
                    -- подстраховка: значение упало, а событие не пришло
                    local v = w.ammo.Value
                    if type(v) == "number" then
                        local prev = w.last
                        w.last = v
                        if prev and v < prev then react(plr, "ammo") end
                    end
                end
            end
        end
    end))
end)()

----------------------------------------------------------------------
-- Визуальные эффекты на Drawing (видишь только ты):
--   TargetFx  вращающаяся дуга-круг вокруг цели Silent aim / Aimbot (вместо оранжевой стрелки)
--   HitFx     цифры урона, искры и маркер при попадании
----------------------------------------------------------------------
local FX = { pool = {} }

do
    local function project(v)
        local p = Camera:WorldToViewportPoint(v)
        return Vector2.new(p.X, p.Y), p.Z > 0
    end

    -- Кольцо из отрезков: рисует дугу по функции точек pointFn(угол) -> Vector3
    local Ring = {}
    Ring.__index = Ring
    local function newRing(n)
        local r = setmetatable({ n = n, lines = {} }, Ring)
        for i = 1, n do
            r.lines[i] = newDrawing("Line", { Thickness = 1, Visible = false })
        end
        FX.pool[#FX.pool + 1] = r
        return r
    end
    function Ring:hide()
        for _, l in ipairs(self.lines) do l.Visible = false end
    end
    function Ring:kill()
        for _, l in ipairs(self.lines) do killDrawing(l) end
        self.lines = {}
    end
    -- dash = true: каждый четвёртый отрезок пропускается (видно, что кольцо вращается)
    function Ring:set(pointFn, a0, len, color, alpha, thickness, dash)
        local prev, prevOk = project(pointFn(a0))
        for i = 1, self.n do
            local cur, curOk = project(pointFn(a0 + len * i / self.n))
            local l = self.lines[i]
            if prevOk and curOk and not (dash and i % 4 == 0) then
                l.From, l.To = prev, cur
                l.Color, l.Transparency, l.Thickness = color, alpha, thickness
                l.Visible = true
            else
                l.Visible = false
            end
            prev, prevOk = cur, curOk
        end
    end

    local function myParts()
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hum or not hrp or hum.Health <= 0 then return nil end
        return char, hum, hrp
    end

    ------------------------------------------------------------------
    -- Круг на цели
    ------------------------------------------------------------------
    local tfMain, tfGlow, tfBack
    if hasDrawing then
        tfMain, tfGlow, tfBack = newRing(40), newRing(40), newRing(24)
    end
    local function updateTargetFx(t)
        if not tfMain then return end
        local F = Settings.TargetFx
        local part = SilentAim.part or aimPart
        if not F.Circle or not part or not part.Parent then
            tfMain:hide(); tfGlow:hide(); tfBack:hide()
            return
        end
        local root = part.Parent:FindFirstChild("HumanoidRootPart") or part
        local c = root.Position
        local col = colorOf(F.Color)
        local R = F.Radius
        local spin = t * F.Speed * 2
        local function circle(radius)
            return function(a) return c + Vector3.new(math.cos(a) * radius, 0, math.sin(a) * radius) end
        end
        local arc = math.rad(math.clamp(F.Arc, 30, 360))
        tfGlow:set(circle(R), spin, arc, col, 0.25, 5)
        tfMain:set(circle(R), spin, arc, col, 1, 2)
        -- вторая, короткая дуга в обратную сторону
        tfBack:set(circle(R * 0.8), -spin * 1.3, math.rad(70), col, 0.8, 2)
    end

    ------------------------------------------------------------------
    -- Попадания: цифры урона, искры, маркер
    ------------------------------------------------------------------
    local hp = {}        -- [plr] = здоровье на прошлом кадре
    local numbers = {}   -- летящие цифры
    local sparks = {}    -- искры
    local freeText, freeCircle = {}, {}
    local marker = {}    -- 4 диагональные чёрточки у прицела
    local markerT = -10
    local lastShoot = -10

    local function takeText()
        local d = table.remove(freeText)
        if d then return d end
        local nd = newDrawing("Text", { Center = true, Outline = true, Visible = false, Size = 24 })
        FX.pool[#FX.pool + 1] = { kill = function() killDrawing(nd) end }
        return nd
    end
    local function takeCircle()
        local d = table.remove(freeCircle)
        if d then return d end
        local nd = newDrawing("Circle", { NumSides = 12, Filled = true, Visible = false, Thickness = 1 })
        FX.pool[#FX.pool + 1] = { kill = function() killDrawing(nd) end }
        return nd
    end
    if hasDrawing then
        for i = 1, 4 do
            marker[i] = newDrawing("Line", { Thickness = 2, Visible = false })
        end
    end

    local function spawnHit(char, amount)
        local F = Settings.HitFx
        local head = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
        if not head then return end
        local now = os.clock()
        if F.Numbers then
            numbers[#numbers + 1] = {
                d = takeText(), pos = head.Position + Vector3.new(math.random(-10, 10) / 10, 2.2, math.random(-10, 10) / 10),
                text = tostring(amount), born = now,
            }
            if #numbers > 10 then
                local old = table.remove(numbers, 1)
                old.d.Visible = false
                freeText[#freeText + 1] = old.d
            end
        end
        if F.Sparks then
            for _ = 1, 10 do
                local ang = math.random() * math.pi * 2
                local sp = 6 + math.random() * 8
                sparks[#sparks + 1] = {
                    d = takeCircle(), g = takeCircle(), pos = head.Position,
                    vel = Vector3.new(math.cos(ang) * sp, 4 + math.random() * 8, math.sin(ang) * sp),
                    born = now, life = 0.4 + math.random() * 0.3,
                }
            end
            while #sparks > 60 do
                local old = table.remove(sparks, 1)
                old.d.Visible, old.g.Visible = false, false
                freeCircle[#freeCircle + 1] = old.d
                freeCircle[#freeCircle + 1] = old.g
            end
        end
        if F.Marker then markerT = now end
    end

    -- Урон ищем по падению здоровья у других игроков в момент стрельбы: игра сама не говорит,
    -- кто кого ударил, поэтому берём тех, кто сейчас у прицела (или текущую цель Silent aim)
    local function pollHits(t)
        local F = Settings.HitFx
        if not F.Enabled then
            if next(hp) then table.clear(hp) end
            return
        end
        if SilentAim.shooting() then lastShoot = t end
        local origin = getAimOrigin()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local char = plr.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if hum then
                    local prev, cur = hp[plr], hum.Health
                    hp[plr] = cur
                    if prev and cur < prev - 0.4 and t - lastShoot < 0.55 then
                        local mine = SilentAim.part and SilentAim.part.Parent == char
                        if not mine then
                            local ref = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
                            if ref then
                                local p, on = Camera:WorldToViewportPoint(ref.Position)
                                mine = on and (Vector2.new(p.X, p.Y) - origin).Magnitude < 320
                            end
                        end
                        if mine then spawnHit(char, math.floor(prev - cur + 0.5)) end
                    end
                end
            end
        end
    end

    local function updateHitFx(t, dt)
        local F = Settings.HitFx
        local col = colorOf(F.Color)
        for i = #numbers, 1, -1 do
            local n = numbers[i]
            local age = t - n.born
            if age > 0.9 then
                n.d.Visible = false
                freeText[#freeText + 1] = n.d
                table.remove(numbers, i)
            else
                local pos = n.pos + Vector3.new(0, age * 3, 0)
                local p, on = Camera:WorldToViewportPoint(pos)
                if on and p.Z > 0 then
                    local pop = math.min(1, 0.55 + age * 6) -- быстро вырастает
                    n.d.Text = n.text
                    n.d.Size = math.floor(F.Size * pop)
                    n.d.Position = Vector2.new(p.X, p.Y)
                    n.d.Color = col
                    n.d.Transparency = age > 0.6 and (1 - (age - 0.6) / 0.3) or 1
                    n.d.Visible = true
                else
                    n.d.Visible = false
                end
            end
        end
        for i = #sparks, 1, -1 do
            local s = sparks[i]
            local age = t - s.born
            if age > s.life then
                s.d.Visible, s.g.Visible = false, false
                freeCircle[#freeCircle + 1] = s.d
                freeCircle[#freeCircle + 1] = s.g
                table.remove(sparks, i)
            else
                s.vel = s.vel + Vector3.new(0, -28 * dt, 0)
                s.pos = s.pos + s.vel * dt
                local p, on = Camera:WorldToViewportPoint(s.pos)
                if on and p.Z > 0 then
                    local k = 1 - age / s.life
                    local pos = Vector2.new(p.X, p.Y)
                    s.g.Position, s.g.Radius, s.g.Color, s.g.Transparency, s.g.Visible = pos, 6 * k + 2, col, 0.25 * k, true
                    s.d.Position, s.d.Radius, s.d.Color, s.d.Transparency, s.d.Visible = pos, 2.5 * k + 0.8, Color3.new(1, 1, 1), 1, true
                else
                    s.d.Visible, s.g.Visible = false, false
                end
            end
        end
        local age = t - markerT
        if #marker > 0 then
            if F.Enabled and F.Marker and age < 0.25 then
                local c = getAimOrigin()
                local k = 1 - age / 0.25
                local near, far = 5 + (1 - k) * 4, 12 + (1 - k) * 4
                local dirs = { Vector2.new(1, 1), Vector2.new(-1, 1), Vector2.new(1, -1), Vector2.new(-1, -1) }
                for i, l in ipairs(marker) do
                    local d = dirs[i].Unit
                    l.From, l.To = c + d * near, c + d * far
                    l.Color, l.Transparency, l.Visible = Color3.new(1, 1, 1), k, true
                end
            else
                for _, l in ipairs(marker) do l.Visible = false end
            end
        end
    end

    ------------------------------------------------------------------
    -- Общий цикл
    ------------------------------------------------------------------
    function FX.clear()
        for _, o in ipairs(FX.pool) do pcall(function() o:kill() end) end
        FX.pool = {}
        for _, d in ipairs(marker) do killDrawing(d) end
    end

    track(RunService.Heartbeat:Connect(function()
        if Unloaded or not hasDrawing then return end
        pollHits(os.clock())
    end))

    track(RunService.RenderStepped:Connect(function(dt)
        if Unloaded or not hasDrawing then return end
        local t = os.clock()
        pcall(updateTargetFx, t)
        pcall(updateHitFx, t, dt)
    end))
end

----------------------------------------------------------------------
-- Интерфейс: тема, окно, вкладки, элементы
-- Все цвета, шрифт, размер и масштаб берутся из Settings.Theme (CONFIG) и применяются
-- функцией UI.reskin(). Элементы получают роль цвета (Accent, Bg, Text...) при создании.
----------------------------------------------------------------------
local UI = {
    fonts = { "Gotham", "GothamSemibold", "SourceSans", "Ubuntu", "Roboto", "RobotoMono", "Code",
        "Arial", "Nunito", "Jura", "TitilliumWeb" },
    bold = { Gotham = "GothamBold", GothamSemibold = "GothamBold", SourceSans = "SourceSansBold", Arial = "ArialBold" },
    -- во сколько раз уменьшать размер текста: у Gotham буквы шире, чем у SourceSans
    fontScale = { Gotham = 0.82, GothamSemibold = 0.82, SourceSans = 1, Ubuntu = 0.92, Roboto = 0.94,
        RobotoMono = 0.88, Code = 0.88, Arial = 0.94, Nunito = 0.94, Jura = 0.96, TitilliumWeb = 1 },
    colorKeys = { "Bg", "Strip", "Element", "Border", "Text", "Dim", "Accent", "Warn", "Bad", "Hover", "IconOn" },
    colorLabels = {
        Accent = "Accent", Bg = "Window", Strip = "Cards", Element = "Controls", Border = "Borders",
        Text = "Text", Dim = "Dim text", Warn = "Warning", Bad = "Bad / enemy", Hover = "Hover", IconOn = "Active tab text",
    },
    topLines = { "Off", "Accent", "Rainbow" },
    name = "nagibator.v2",
    version = "v3.3",
    -- короткие описания карточек (под заголовком); для остальных карточек описания нет
    groupDesc = {
        ["Aimbot"] = "Smooth camera aim assist",
        ["Silent aim"] = "Shots go to the target, camera stays",
        ["Triggerbot"] = "Fires when an enemy is under the crosshair",
        ["Repeat fire"] = "Holds the fire button for you",
        ["Shoot back"] = "Fires the moment a picked player fires",
        ["Weapon swap"] = "Switch guns right after a shot",
        ["Auto equip on enemy"] = "Takes a gun out when an enemy shows up",
        ["Player ESP"] = "Boxes, names, health, chams",
        ["Other ESP"] = "Crosshair and target indicator",
        ["Aim viewer"] = "Lines to where other players aim",
        ["Character effects"] = "Glow, aura, halo and trail on you",
        ["Target circle"] = "Rotating ring on the target",
        ["Hit effects"] = "Damage numbers, sparks, marker",
        ["Keystrokes"] = "WASD and mouse buttons on screen",
        ["Screen image"] = "Your picture in a corner of the screen",
        ["Player list"] = "Friend / Target, spectate with the eye",
        ["Roster"] = "How new players are sorted",
        ["Target checks"] = "Who counts as a valid target",
        ["Movement"] = "Speed, jump, fly, noclip",
        ["Auto armor"] = "Buys armor when it runs low",
        ["Menu"] = "Keys, size, font",
        ["Menu colors"] = "Change every color of the menu",
        ["Menu photo"] = "Picture in the menu header",
        ["Presets"] = "Save and load your settings",
    },
    rainbow = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(90, 170, 255)),
        ColorSequenceKeypoint.new(0.35, Color3.fromRGB(170, 100, 255)),
        ColorSequenceKeypoint.new(0.7, Color3.fromRGB(255, 100, 170)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 200, 80)),
    }),
    colorProps = { "BackgroundColor3", "TextColor3", "ImageColor3", "ScrollBarImageColor3", "PlaceholderColor3" },
    imageCache = {},
    tags = {}, texts = {}, panels = {}, lines = {}, after = {}, cleanup = {}, guis = {},
    roleByKey = {},
    pruneAt = 1500,
    minW = 580, minH = 420, maxW = 1100, maxH = 800,
    dirty = false,
    folder = "skeet.hub",
}

local Theme = { Size = 16 }
-- Сначала строим меню на цветах по умолчанию, настоящие значения применит UI.reskin()
for _, k in ipairs(UI.colorKeys) do Theme[k] = colorOf(Defaults.Theme[k]) end
Theme.IconHover = Theme.Dim:Lerp(Theme.IconOn, 0.5)

function UI.ckey(c)
    return string.format("%.3f,%.3f,%.3f", c.R, c.G, c.B)
end
for _, k in ipairs(UI.colorKeys) do UI.roleByKey[UI.ckey(Theme[k])] = k end

function UI.setFont(name)
    local ok, f = pcall(function() return Enum.Font[name] end)
    if not ok or not f then name, f = "SourceSans", Enum.Font.SourceSans end
    local okb, fb = pcall(function() return Enum.Font[UI.bold[name] or name] end)
    Theme.Font = f
    Theme.FontBold = (okb and fb) or f
    Theme.FontFactor = UI.fontScale[name] or 1
end
UI.setFont(Defaults.Theme.Font)

-- Шрифт рисуется чуть ниже центра строки. Каждый текст получает UIPadding,
-- которым его можно поднять или опустить (CONFIG > Text vertical offset).
local TextPads = {}
local function applyTextLift()
    local v = Settings.Misc.TextLift
    for _, pad in ipairs(TextPads) do
        pad.PaddingTop = UDim.new(0, v < 0 and -v * 2 or 0)
        pad.PaddingBottom = UDim.new(0, v > 0 and v * 2 or 0)
    end
end

-- элемент ещё живой: лежит в меню или в HUD (картинки, кнопки WASD)
local function alive(inst)
    for _, g in ipairs(UI.guis) do
        if inst:IsDescendantOf(g) then return true end
    end
    return false
end

function UI.prune()
    if #UI.guis == 0 then return end
    for _, list in ipairs({ UI.tags, UI.texts }) do
        for i = #list, 1, -1 do
            if not alive(list[i][1]) then table.remove(list, i) end
        end
    end
    for i = #TextPads, 1, -1 do
        if not alive(TextPads[i]) then table.remove(TextPads, i) end
    end
    UI.pruneAt = math.max(1500, #UI.texts + 800)
end

-- Создаёт Instance. Для текста запоминает базовый размер (шрифт меню меняется на лету),
-- для цветов темы запоминает роль (при смене цвета в CONFIG всё перекрашивается).
local function new(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props) do
        if k ~= "NoTag" then inst[k] = v end
    end
    if class == "TextLabel" or class == "TextButton" or class == "TextBox" then
        local base = props.TextSize or 14
        local fixed = props.Font == Enum.Font.Code
        local bold = props.Font == Enum.Font.SourceSansBold
        if not fixed then
            inst.Font = bold and Theme.FontBold or Theme.Font
            inst.TextSize = math.max(8, math.floor(base * Theme.FontFactor + 0.5))
        end
        UI.texts[#UI.texts + 1] = { inst, base, bold, fixed }
        if props.TextYAlignment == nil then
            local pad = Instance.new("UIPadding")
            local v = Settings.Misc.TextLift
            pad.PaddingTop = UDim.new(0, v < 0 and -v * 2 or 0)
            pad.PaddingBottom = UDim.new(0, v > 0 and v * 2 or 0)
            pad.Parent = inst
            TextPads[#TextPads + 1] = pad
        end
    end
    inst.Parent = parent
    if not props.NoTag then
        for _, p in ipairs(UI.colorProps) do
            local v = props[p]
            if typeof(v) == "Color3" then
                local role = UI.roleByKey[UI.ckey(v)]
                if role then UI.tags[#UI.tags + 1] = { inst, p, role } end
            end
        end
        if class == "UIStroke" and typeof(props.Color) == "Color3" then
            local role = UI.roleByKey[UI.ckey(props.Color)]
            if role then UI.tags[#UI.tags + 1] = { inst, "Color", role } end
        end
    end
    if #UI.texts > UI.pruneAt then UI.prune() end
    return inst
end

local function stroke(inst, color)
    return new("UIStroke", { Color = color or Theme.Border, Thickness = 1 }, inst)
end

local function topLine(parent, inset)
    inset = inset or 0
    local line = new("Frame", {
        Position = UDim2.fromOffset(inset, 0),
        Size = UDim2.new(1, -inset * 2, 0, 2),
        BackgroundColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0,
        ZIndex = 5,
    }, parent)
    local grad = new("UIGradient", { Color = UI.rainbow }, line)
    UI.lines[#UI.lines + 1] = { line, grad }
    return line
end

local function getGuiParent()
    if type(gethui) == "function" then
        local ok, h = pcall(gethui)
        if ok and h then return h end
    end
    local ok = pcall(function() return CoreGui.Name end)
    if ok then return CoreGui end
    return LocalPlayer:WaitForChild("PlayerGui")
end

screenGui = new("ScreenGui", {
    Name = HttpService:GenerateGUID(false),
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
    DisplayOrder = 999,
}, getGuiParent())
if type(syn) == "table" and syn.protect_gui then pcall(syn.protect_gui, screenGui) end
UI.guis[1] = screenGui

local uiScale = new("UIScale", {
    Scale = math.clamp(Camera.ViewportSize.Y / 520, 0.6, 1),
}, screenGui)

local function makeDraggable(handle, target)
    local dragging, dragStart, startPos, dragInput
    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = target.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and input == dragInput then
            local d = (input.Position - dragStart) / uiScale.Scale
            target.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + d.X,
                startPos.Y.Scale, startPos.Y.Offset + d.Y
            )
        end
    end))
end

-- Короткое уведомление сверху по центру экрана
local toast = new("TextLabel", {
    AnchorPoint = Vector2.new(0.5, 0),
    Position = UDim2.new(0.5, 0, 0, 40),
    Size = UDim2.fromOffset(0, 28),
    AutomaticSize = Enum.AutomaticSize.X,
    BackgroundColor3 = Theme.Bg,
    BorderSizePixel = 0,
    Text = "",
    TextColor3 = Theme.Text,
    Font = Theme.Font,
    TextSize = 14,
    Visible = false,
    ZIndex = 20,
}, screenGui)
new("UICorner", { CornerRadius = UDim.new(0, 8) }, toast)
stroke(toast, Theme.Accent)
local toastToken = 0
notify = function(text)
    toastToken = toastToken + 1
    local mine = toastToken
    toast.Text = "   " .. text .. "   "
    toast.Visible = true
    task.delay(2.2, function()
        if toastToken == mine then toast.Visible = false end
    end)
end


-- Иконки вкладок рисуются из Frame'ов (картинки по rbxassetid без проверки в игре не берём).
-- Каждая иконка живёт в квадрате 26x26, root обрезает всё лишнее.
local function drawIcon(name, parent, scale)
    local kind = ({
        aim = "crosshair", swap = "swap", esp = "eye", visuals = "sun",
        players = "person", misc = "sliders", config = "gear",
    })[string.lower(name)] or "ring"

    local root = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(26, 26),
        BackgroundTransparency = 1,
        ClipsDescendants = true,
        Active = false,
    }, parent)
    -- scale: уменьшенная копия иконки (например, глаз в списке игроков)
    if scale then new("UIScale", { Scale = scale }, root) end
    local fills, lines = {}, {}

    -- сплошной прямоугольник (round = пилюля/круг), cx/cy — центр
    local function bar(cx, cy, w, h, rot, round)
        local f = new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset(cx, cy),
            Size = UDim2.fromOffset(w, h),
            Rotation = rot or 0,
            BackgroundColor3 = Theme.Dim,
            BorderSizePixel = 0,
        }, root)
        if round then new("UICorner", { CornerRadius = UDim.new(0.5, 0) }, f) end
        fills[#fills + 1] = f
        return f
    end
    -- контур w x h (внешний размер вместе с обводкой), толщина t; at - родитель (по умолчанию root)
    local function ring(cx, cy, w, h, t, at)
        local f = new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset(cx, cy),
            Size = UDim2.fromOffset(w - t * 2, h - t * 2),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, at or root)
        new("UICorner", { CornerRadius = UDim.new(0.5, 0) }, f)
        lines[#lines + 1] = new("UIStroke", { Color = Theme.Dim, Thickness = t }, f)
        return f
    end
    -- «ус» стрелки: от кончика (tx,ty) в сторону (dx,dy)
    local function arm(tx, ty, dx, dy, len)
        local off = len / 2 * 0.7071
        bar(tx + dx * off, ty + dy * off, len, 2, (dx * dy > 0) and 45 or -45)
    end
    local function arrow(x1, x2, y, dir) -- dir = 1 вправо, -1 влево
        bar((x1 + x2) / 2, y, x2 - x1, 2)
        local tip = dir == 1 and x2 or x1
        arm(tip, y, -dir, -1, 6)
        arm(tip, y, -dir, 1, 6)
    end

    if kind == "crosshair" then
        ring(13, 13, 14, 14, 2)
        bar(13, 4, 2, 6); bar(13, 22, 2, 6)
        bar(4, 13, 6, 2); bar(22, 13, 6, 2)
        bar(13, 13, 2, 2)
    elseif kind == "swap" then
        arrow(3, 23, 7, 1)
        arrow(3, 23, 19, -1)
    elseif kind == "eye" then
        -- миндалевидный глаз: два века - верхние и нижние сегменты больших окружностей
        local function lid(y, cy)
            local c = new("Frame", {
                Position = UDim2.fromOffset(1, y),
                Size = UDim2.fromOffset(24, 7),
                BackgroundTransparency = 1,
                BorderSizePixel = 0,
                ClipsDescendants = true,
            }, root)
            ring(12, cy, 30, 30, 2, c)
        end
        lid(6, 15)   -- верхнее веко
        lid(13, -8)  -- нижнее веко
        bar(13, 13, 6, 6, 0, true)
    elseif kind == "sun" then
        ring(13, 13, 9, 9, 2)
        for i = 0, 7 do
            local a = math.rad(i * 45)
            bar(13 + math.sin(a) * 9.5, 13 - math.cos(a) * 9.5, 2, 4, i * 45)
        end
    elseif kind == "person" then
        bar(13, 8, 9, 9, 0, true)
        bar(13, 25, 18, 16, 0, true) -- плечи, низ обрезается root
    elseif kind == "sliders" then
        bar(13, 6, 22, 2); bar(13, 13, 22, 2); bar(13, 20, 22, 2)
        bar(8, 6, 6, 6, 0, true); bar(17, 13, 6, 6, 0, true); bar(10, 20, 6, 6, 0, true)
    elseif kind == "search" then
        ring(11, 11, 14, 14, 2)
        bar(20, 20, 8, 2, 45)
    elseif kind == "gear" then
        ring(13, 13, 14, 14, 3)
        for i = 0, 7 do
            local a = math.rad(i * 45)
            local r = (i % 2 == 0) and 8.5 or 8.2
            bar(13 + math.sin(a) * r, 13 - math.cos(a) * r, 4, 4, i * 45)
        end
    else
        ring(13, 13, 16, 16, 2)
    end

    return {
        root = root,
        set = function(c)
            for _, f in ipairs(fills) do f.BackgroundColor3 = c end
            for _, st in ipairs(lines) do st.Color = c end
        end,
    }
end


----------------------------------------------------------------------
-- Окно: скруглённое, шапка с названием и поиском, слева вкладки текстом
----------------------------------------------------------------------
local HEADER_H = 46
local SIDE_W = 128

window = new("Frame", {
    Name = "Window",
    Size = UDim2.fromOffset(Defaults.Theme.WinW, Defaults.Theme.WinH),
    Position = UDim2.new(0.5, -Defaults.Theme.WinW / 2, 0.5, -Defaults.Theme.WinH / 2),
    BackgroundColor3 = Theme.Bg,
    BorderSizePixel = 0,
}, screenGui)
new("UICorner", { CornerRadius = UDim.new(0, 12) }, window)
stroke(window, Theme.Border)
topLine(window, 14)
UI.panels[#UI.panels + 1] = window

local header = new("Frame", {
    Size = UDim2.new(1, 0, 0, HEADER_H),
    BackgroundTransparency = 1,
}, window)
UI.titleLabel = new("TextLabel", {
    Position = UDim2.fromOffset(18, 0),
    Size = UDim2.new(1, -230, 1, 0),
    BackgroundTransparency = 1,
    Text = "",
    RichText = true,
    TextColor3 = Theme.Text,
    Font = Enum.Font.SourceSansBold,
    TextSize = 20,
    TextXAlignment = Enum.TextXAlignment.Left,
}, header)
makeDraggable(header, window)

-- Поиск: фильтрует строки по названию, при необходимости сам открывает вкладку с совпадениями
local searchHolder = new("Frame", {
    AnchorPoint = Vector2.new(1, 0.5),
    Position = UDim2.new(1, -16, 0.5, 0),
    Size = UDim2.fromOffset(190, 28),
    BackgroundColor3 = Theme.Element,
    BorderSizePixel = 0,
}, header)
new("UICorner", { CornerRadius = UDim.new(0, 8) }, searchHolder)
stroke(searchHolder, Theme.Border)
do
    local si = drawIcon("search", searchHolder, 0.62)
    si.root.Position = UDim2.fromOffset(16, 14)
    si.set(Theme.Dim)
end
UI.searchInput = new("TextBox", {
    Position = UDim2.fromOffset(30, 0),
    Size = UDim2.new(1, -36, 1, 0),
    BackgroundTransparency = 1,
    Text = "",
    PlaceholderText = "Search",
    PlaceholderColor3 = Theme.Dim,
    TextColor3 = Theme.Text,
    Font = Theme.Font,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left,
    ClearTextOnFocus = false,
    ClipsDescendants = true,
}, searchHolder)

-- Левая колонка: вкладки (только текст). Фон прозрачный, чтобы не торчать из скруглённых углов.
local tabStrip = new("Frame", {
    Position = UDim2.fromOffset(0, HEADER_H),
    Size = UDim2.new(0, SIDE_W, 1, -HEADER_H),
    BackgroundTransparency = 1,
}, window)
new("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, tabStrip)
new("UIPadding", {
    PaddingTop = UDim.new(0, 6), PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 10),
}, tabStrip)
new("Frame", {
    Position = UDim2.fromOffset(SIDE_W, HEADER_H),
    Size = UDim2.new(0, 1, 1, -(HEADER_H + 16)),
    BackgroundColor3 = Theme.Border,
    BorderSizePixel = 0,
}, window)
-- подсказка внизу слева: клавиши меню и паники
UI.hintLabel = new("TextLabel", {
    AnchorPoint = Vector2.new(0, 1),
    Position = UDim2.new(0, 16, 1, -12),
    Size = UDim2.fromOffset(SIDE_W - 22, 30),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = Theme.Dim,
    Font = Theme.Font,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Bottom,
}, window)

local content = new("Frame", {
    Position = UDim2.fromOffset(SIDE_W + 14, HEADER_H + 4),
    Size = UDim2.new(1, -(SIDE_W + 28), 1, -(HEADER_H + 16)),
    BackgroundTransparency = 1,
}, window)

-- Маленькая кнопка открытия меню (нужна только на телефоне). По умолчанию скрыта.
local openBtn = new("TextButton", {
    Size = UDim2.fromOffset(38, 38),
    Position = UDim2.new(0, 10, 0.5, -19),
    BackgroundColor3 = Theme.Bg,
    Text = "n2",
    TextColor3 = Theme.Accent,
    Font = Enum.Font.SourceSansBold,
    TextSize = 16,
    Visible = false,
}, screenGui)
new("UICorner", { CornerRadius = UDim.new(1, 0) }, openBtn)
stroke(openBtn, Theme.Accent)
openBtn.MouseButton1Click:Connect(function() window.Visible = not window.Visible end)

-- Уголок в правом нижнем углу окна: потянуть - меню станет больше или меньше
do
    local grip = new("TextButton", {
        Name = "Grip",
        AnchorPoint = Vector2.new(1, 1),
        Position = UDim2.new(1, -3, 1, -3),
        Size = UDim2.fromOffset(18, 18),
        BackgroundTransparency = 1,
        Text = "",
        AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 10,
    }, window)
    for _, d in ipairs({ { 13, 13 }, { 9, 13 }, { 13, 9 }, { 5, 13 }, { 9, 9 }, { 13, 5 } }) do
        new("Frame", {
            Position = UDim2.fromOffset(d[1], d[2]),
            Size = UDim2.fromOffset(2, 2),
            BackgroundColor3 = Theme.Dim,
            BorderSizePixel = 0,
        }, grip)
    end
    local resizing, startMouse, startSize = false, Vector2.zero, Vector2.zero
    grip.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            resizing = true
            startMouse = UserInputService:GetMouseLocation()
            startSize = window.AbsoluteSize / uiScale.Scale
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if resizing and input.UserInputType == Enum.UserInputType.MouseMovement then
            local d = (UserInputService:GetMouseLocation() - startMouse) / uiScale.Scale
            local w = math.floor(math.clamp(startSize.X + d.X, UI.minW, UI.maxW))
            local h = math.floor(math.clamp(startSize.Y + d.Y, UI.minH, UI.maxH))
            Settings.Theme.WinW, Settings.Theme.WinH = w, h
            window.Size = UDim2.fromOffset(w, h)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then resizing = false end
    end))
end

----------------------------------------------------------------------
-- Вкладки, карточки и элементы
----------------------------------------------------------------------
local refreshers = {}
refreshers[1] = applyTextLift
local function syncUI()
    for _, f in ipairs(refreshers) do f() end
end

local Page = {}
Page.__index = Page
local Group = {}
Group.__index = Group
local pages = {}

local function makeColumn(xScale, xOffset)
    local col = new("ScrollingFrame", {
        Position = UDim2.new(xScale, xOffset, 0, 0),
        Size = UDim2.new(0.5, -6, 1, 0),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Theme.Accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        Visible = false,
    }, content)
    new("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder }, col)
    new("UIPadding", {
        PaddingTop = UDim.new(0, 2), PaddingBottom = UDim.new(0, 12), PaddingRight = UDim.new(0, 8),
    }, col)
    return col
end

local function selectTab(page)
    if not page then return end
    UI.page = page
    for _, p in ipairs(pages) do
        local on = (p == page)
        p.On = on
        p.Left.Visible = on
        p.Right.Visible = on
        p.Bar.Visible = on
        p.Label.TextColor3 = on and Theme.IconOn or Theme.Dim
        p.Button.BackgroundTransparency = on and 0.86 or 1
    end
end

-- Поиск по строкам: показываем карточку, если совпало название карточки или любая её строка
function UI.applySearch()
    local q = string.lower(UI.query or "")
    for _, p in ipairs(pages) do
        p.hits = 0
        for _, g in ipairs(p.groups) do
            local byTitle = (q == "") or (string.find(g.key, q, 1, true) ~= nil)
            local any = false
            for _, r in ipairs(g.rows) do
                local show
                if byTitle then
                    show = true
                elseif r.text then
                    show = string.find(r.text, q, 1, true) ~= nil
                else
                    show = false
                end
                r.frame.Visible = show
                if show and r.text then any = true end
            end
            local vis = byTitle or any
            g.Holder.Visible = vis
            if vis and q ~= "" then p.hits = p.hits + 1 end
        end
    end
    if q ~= "" and UI.page and UI.page.hits == 0 then
        for _, p in ipairs(pages) do
            if p.hits > 0 then
                selectTab(p)
                break
            end
        end
    end
end
UI.searchInput:GetPropertyChangedSignal("Text"):Connect(function()
    UI.query = UI.searchInput.Text
    UI.applySearch()
end)

local function addTab(name)
    local btn = new("TextButton", {
        Name = name,
        Size = UDim2.new(1, 0, 0, 32),
        BackgroundColor3 = Theme.Accent,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        Text = "",
        TextYAlignment = Enum.TextYAlignment.Center,
        AutoButtonColor = false,
        LayoutOrder = #pages + 1,
    }, tabStrip)
    new("UICorner", { CornerRadius = UDim.new(0, 8) }, btn)
    local label = new("TextLabel", {
        Position = UDim2.fromOffset(14, 0),
        Size = UDim2.new(1, -14, 1, 0),
        BackgroundTransparency = 1,
        Text = name,
        TextColor3 = Theme.Dim,
        Font = Theme.Font,
        TextSize = 16,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, btn)
    local bar = new("Frame", {
        AnchorPoint = Vector2.new(0, 0.5),
        Position = UDim2.new(0, 0, 0.5, 0),
        Size = UDim2.fromOffset(3, 16),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0,
        Visible = false,
    }, btn)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, bar)
    local page = setmetatable({
        Button = btn, Bar = bar, Label = label, On = false, hits = 0, groups = {},
        Left = makeColumn(0, 0), Right = makeColumn(0.5, 6),
        countL = 0, countR = 0,
    }, Page)
    pages[#pages + 1] = page
    btn.MouseButton1Click:Connect(function()
        if UI.closePopup then UI.closePopup() end
        selectTab(page)
    end)
    btn.MouseEnter:Connect(function() if not page.On then label.TextColor3 = Theme.Text end end)
    btn.MouseLeave:Connect(function() if not page.On then label.TextColor3 = Theme.Dim end end)
    return page
end

-- Карточка: заголовок, необязательное описание, ниже элементы
function Page:Group(title, side, desc)
    desc = desc or UI.groupDesc[title]
    local col, order
    if side == "right" then
        col = self.Right
        self.countR = self.countR + 1
        order = self.countR
    else
        col = self.Left
        self.countL = self.countL + 1
        order = self.countL
    end
    local holder = new("Frame", {
        Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1,
        LayoutOrder = order,
    }, col)
    local box = new("Frame", {
        Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = Theme.Strip,
        BorderSizePixel = 0,
    }, holder)
    new("UICorner", { CornerRadius = UDim.new(0, 10) }, box)
    UI.panels[#UI.panels + 1] = box
    stroke(box, Theme.Border)
    new("UIPadding", {
        PaddingTop = UDim.new(0, 12), PaddingBottom = UDim.new(0, 12),
        PaddingLeft = UDim.new(0, 14), PaddingRight = UDim.new(0, 14),
    }, box)
    new("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }, box)
    new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 18),
        BackgroundTransparency = 1,
        Text = title,
        TextColor3 = Theme.Text,
        Font = Enum.Font.SourceSansBold,
        TextSize = 17,
        TextXAlignment = Enum.TextXAlignment.Left,
        LayoutOrder = -2,
    }, box)
    if desc and desc ~= "" then
        new("TextLabel", {
            Size = UDim2.new(1, 0, 0, 0),
            AutomaticSize = Enum.AutomaticSize.Y,
            BackgroundTransparency = 1,
            Text = desc,
            TextColor3 = Theme.Dim,
            Font = Theme.Font,
            TextSize = 13,
            TextWrapped = true,
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Top,
            LayoutOrder = -1,
        }, box)
    end
    local g = setmetatable({
        Box = box, Holder = holder, count = 0, rows = {},
        key = string.lower(title .. " " .. (desc or "")),
    }, Group)
    self.groups[#self.groups + 1] = g
    return g
end

function Group:Order()
    self.count = self.count + 1
    return self.count
end

-- Запоминает строку для поиска (text = nil: строка без названия, показывается только вместе с карточкой)
function Group:Reg(frame, text)
    self.rows[#self.rows + 1] = { frame = frame, text = text and string.lower(tostring(text)) or nil }
end

local function keyLabel(key)
    if key == nil or key == "None" then return "none" end
    if key == "MouseButton1" then return "LMB" end
    if key == "MouseButton2" then return "RMB" end
    if key == "MouseButton3" then return "MMB" end
    return tostring(key)
end

-- Кнопка выбора клавиши в скруглённой рамке. Левый клик: назначить клавишу.
-- Если есть modeField: рядом шестерёнка (и правый клик по кнопке) - открывает список режимов
-- Hold / Toggle / Always с описанием. Возвращает занятую ширину (примерно).
local function addBindButton(parent, rightOffset, tbl, keyField, modeField)
    local gearW = modeField and 24 or 0
    local btn = new("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -(rightOffset + gearW), 0.5, 0),
        Size = UDim2.fromOffset(0, 22),
        AutomaticSize = Enum.AutomaticSize.X,
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        AutoButtonColor = false,
        Text = "",
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = 13,
        ZIndex = 3,
    }, parent)
    new("UICorner", { CornerRadius = UDim.new(0, 6) }, btn)
    stroke(btn, Theme.Border)
    local pad = btn:FindFirstChildOfClass("UIPadding")
    if pad then
        pad.PaddingLeft = UDim.new(0, 9)
        pad.PaddingRight = UDim.new(0, 9)
    end
    local listening = false
    local function refresh()
        if listening then
            btn.Text = "..."
            return
        end
        local s = keyLabel(tbl[keyField])
        if modeField then s = s .. " | " .. string.lower(tostring(tbl[modeField])) end
        btn.Text = s
    end
    btn.MouseButton1Click:Connect(function()
        listening = true
        listeningBind = true
        refresh()
    end)
    if modeField then
        local gear = new("TextButton", {
            AnchorPoint = Vector2.new(1, 0.5),
            Size = UDim2.fromOffset(20, 20),
            Position = UDim2.new(1, -rightOffset, 0.5, 0),
            BackgroundTransparency = 1,
            Text = "",
            AutoButtonColor = false,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 3,
        }, parent)
        local gi = drawIcon("config", gear, 0.55)
        gi.set(Theme.Dim)
        gear.MouseEnter:Connect(function() gi.set(Theme.Text) end)
        gear.MouseLeave:Connect(function() gi.set(Theme.Dim) end)
        local function openModes()
            UI.openList(gear, BindModes, tbl[modeField], function(v)
                tbl[modeField] = v
                refresh()
            end, { desc = BindModeInfo, width = 240 })
        end
        gear.MouseButton1Click:Connect(openModes)
        btn.MouseButton2Click:Connect(openModes)
    end
    track(UserInputService.InputBegan:Connect(function(input)
        if not listening then return end
        if input.UserInputType == Enum.UserInputType.Keyboard then
            if input.KeyCode == Enum.KeyCode.Escape or input.KeyCode == Enum.KeyCode.Backspace then
                tbl[keyField] = "None"
            else
                tbl[keyField] = input.KeyCode.Name
            end
        elseif input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.MouseButton2
            or input.UserInputType == Enum.UserInputType.MouseButton3 then
            tbl[keyField] = input.UserInputType.Name
        else
            return
        end
        listening = false
        -- небольшая задержка, чтобы эта же клавиша не сработала как переключатель
        task.delay(0.2, function() listeningBind = false end)
        refresh()
    end))
    refreshers[#refreshers + 1] = refresh
    refresh()
    return btn, 100 + gearW + 6
end

-- Переключатель-пилюля справа, название слева
function Group:Toggle(text, tbl, key, cb)
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 24),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    local click = new("TextButton", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Text = "",
        AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, row)
    local label = new("TextLabel", {
        Size = UDim2.new(1, -48, 1, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
        ZIndex = 2,
    }, row)
    local pill = new("Frame", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, 0, 0.5, 0),
        Size = UDim2.fromOffset(32, 18),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        ZIndex = 2,
    }, row)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, pill)
    stroke(pill, Theme.Border)
    local knob = new("Frame", {
        AnchorPoint = Vector2.new(0, 0.5),
        Position = UDim2.fromOffset(3, 9),
        Size = UDim2.fromOffset(12, 12),
        BackgroundColor3 = Theme.Dim,
        BorderSizePixel = 0,
        ZIndex = 3,
    }, pill)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)

    local obj = { Row = row, right = 42 }
    local function refresh()
        local on = tbl[key] and true or false
        pill.BackgroundColor3 = on and Theme.Accent or Theme.Element
        knob.Position = UDim2.fromOffset(on and 17 or 3, 9)
        knob.BackgroundColor3 = on and Color3.new(1, 1, 1) or Theme.Dim
    end
    click.MouseButton1Click:Connect(function()
        tbl[key] = not tbl[key]
        refresh()
        if cb then cb(tbl[key]) end
    end)
    refreshers[#refreshers + 1] = refresh
    refresh()

    local function fitLabel()
        label.Size = UDim2.new(1, -(obj.right + 6), 1, 0)
    end

    -- Цветная плашка слева от пилюли: клик открывает выбор цвета
    function obj:Color(ctbl, ckey)
        local sw = new("TextButton", {
            AnchorPoint = Vector2.new(1, 0.5),
            Size = UDim2.fromOffset(24, 14),
            Position = UDim2.new(1, -self.right, 0.5, 0),
            BackgroundColor3 = colorOf(ctbl[ckey]),
            BorderSizePixel = 0,
            Text = "",
            AutoButtonColor = false,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 3,
            NoTag = true,
        }, row)
        new("UICorner", { CornerRadius = UDim.new(0, 5) }, sw)
        stroke(sw, Theme.Border)
        local function refreshSwatch() sw.BackgroundColor3 = colorOf(ctbl[ckey]) end
        sw.MouseButton1Click:Connect(function()
            UI.openColor(sw, colorOf(ctbl[ckey]), function(hex)
                ctbl[ckey] = hex
                refreshSwatch()
            end)
        end)
        refreshers[#refreshers + 1] = refreshSwatch
        self.right = self.right + 32
        fitLabel()
        return self
    end

    -- Бинд слева от пилюли: btbl.Key и btbl.Mode
    function obj:Bind(btbl)
        local _, used = addBindButton(row, self.right, btbl, "Key", "Mode")
        self.right = self.right + used
        fitLabel()
        return self
    end

    return obj
end

-- Ползунок: название слева, значение справа, тонкая дорожка с круглой ручкой
function Group:Slider(text, tbl, key, min, max, step, suffix, cb)
    step = step or 1
    suffix = suffix or ""
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 40),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    new("TextLabel", {
        Size = UDim2.new(1, -90, 0, 18),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local value = new("TextLabel", {
        AnchorPoint = Vector2.new(1, 0),
        Position = UDim2.new(1, 0, 0, 0),
        Size = UDim2.fromOffset(88, 18),
        BackgroundTransparency = 1,
        Text = "",
        TextColor3 = Theme.Dim,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Right,
    }, row)
    local bar = new("Frame", {
        Position = UDim2.fromOffset(0, 29),
        Size = UDim2.new(1, 0, 0, 4),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
    }, row)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, bar)
    local fill = new("Frame", {
        Size = UDim2.new(0, 0, 1, 0),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0,
    }, bar)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, fill)
    local knob = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.new(0, 0, 0.5, 0),
        Size = UDim2.fromOffset(12, 12),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0,
        ZIndex = 2,
    }, bar)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)
    local hit = new("TextButton", {
        Position = UDim2.fromOffset(0, 18),
        Size = UDim2.new(1, 0, 0, 22),
        BackgroundTransparency = 1,
        Text = "",
        AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 3,
    }, row)

    local function refresh()
        local v = tbl[key]
        local a = math.clamp((v - min) / (max - min), 0, 1)
        fill.Size = UDim2.new(a, 0, 1, 0)
        knob.Position = UDim2.new(a, 0, 0.5, 0)
        value.Text = tostring(v) .. suffix
    end
    local dragging = false
    local function setFromX(x)
        local a = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
        local v = math.floor((min + (max - min) * a) / step + 0.5) * step
        tbl[key] = math.clamp(math.floor(v * 1000 + 0.5) / 1000, min, max)
        refresh()
        if cb then cb(tbl[key]) end
    end
    hit.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            setFromX(input.Position.X)
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            setFromX(input.Position.X)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end))
    refreshers[#refreshers + 1] = refresh
    refresh()
end

-- Выпадающий список: скруглённое поле со стрелкой, клик открывает окно со всеми вариантами
function Group:Dropdown(text, tbl, key, options, cb)
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 50),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 18),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local btn = new("TextButton", {
        Position = UDim2.fromOffset(0, 22),
        Size = UDim2.new(1, 0, 0, 28),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        Text = "",
        AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, row)
    new("UICorner", { CornerRadius = UDim.new(0, 7) }, btn)
    stroke(btn, Theme.Border)
    local value = new("TextLabel", {
        Position = UDim2.fromOffset(10, 0),
        Size = UDim2.new(1, -32, 1, 0),
        BackgroundTransparency = 1,
        Text = "",
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, btn)
    -- стрелка вниз из двух повёрнутых полосок
    for i = 0, 1 do
        new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.new(1, -15 + (i == 0 and -2.5 or 2.5), 0.5, 0),
            Size = UDim2.fromOffset(7, 2),
            Rotation = i == 0 and 45 or -45,
            BackgroundColor3 = Theme.Dim,
            BorderSizePixel = 0,
        }, btn)
    end
    local function refresh()
        local v = tbl[key]
        value.Text = (v ~= nil and v ~= "") and tostring(v) or "-"
    end
    btn.MouseButton1Click:Connect(function()
        UI.openList(btn, options, tbl[key], function(v)
            tbl[key] = v
            refresh()
            if cb then cb(v) end
        end)
    end)
    refreshers[#refreshers + 1] = refresh
    refresh()
end

function Group:Button(text, cb)
    local btn = new("TextButton", {
        Size = UDim2.new(1, 0, 0, 30),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = 15,
        AutoButtonColor = false,
        LayoutOrder = self:Order(),
    }, self.Box)
    new("UICorner", { CornerRadius = UDim.new(0, 7) }, btn)
    stroke(btn, Theme.Border)
    self:Reg(btn, text)
    btn.MouseEnter:Connect(function() btn.BackgroundColor3 = Theme.Hover end)
    btn.MouseLeave:Connect(function() btn.BackgroundColor3 = Theme.Element end)
    btn.MouseButton1Click:Connect(cb)
    return btn
end

function Group:Label(text, color)
    local l = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = color or Theme.Dim,
        Font = Theme.Font,
        TextSize = 14,
        TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Top,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(l, nil)
    return l
end

function Group:TextBox(text, tbl, key, placeholder)
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 50),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 18),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local box = new("TextBox", {
        Position = UDim2.fromOffset(0, 22),
        Size = UDim2.new(1, 0, 0, 28),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        Text = tostring(tbl[key]),
        PlaceholderText = placeholder or "",
        PlaceholderColor3 = Theme.Dim,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left,
        ClearTextOnFocus = false,
        ClipsDescendants = true,
    }, row)
    new("UICorner", { CornerRadius = UDim.new(0, 7) }, box)
    stroke(box, Theme.Border)
    -- у текстовых элементов уже есть UIPadding (сдвиг текста): добавляем к нему отступ слева
    local pad = box:FindFirstChildOfClass("UIPadding")
    if pad then
        pad.PaddingLeft = UDim.new(0, 10)
    else
        new("UIPadding", { PaddingLeft = UDim.new(0, 10) }, box)
    end
    box.FocusLost:Connect(function() tbl[key] = box.Text end)
    refreshers[#refreshers + 1] = function() box.Text = tostring(tbl[key]) end
    return box
end

-- Строка только с выбором клавиши (без режима)
function Group:KeyOnly(text, tbl, key)
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 26),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    new("TextLabel", {
        Size = UDim2.new(0.6, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    addBindButton(row, 0, tbl, key, nil)
end

-- Строка с цветом: подпись слева, плашка справа открывает выбор цвета.
-- defaultHex (необязательно) включает кнопку "сбросить" в окне выбора.
function Group:Color(text, tbl, key, defaultHex, cb)
    local row = new("Frame", {
        Size = UDim2.new(1, 0, 0, 24),
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    self:Reg(row, text)
    new("TextLabel", {
        Size = UDim2.new(1, -56, 1, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Theme.Font,
        TextSize = Theme.Size,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local sw = new("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Size = UDim2.fromOffset(44, 18),
        Position = UDim2.new(1, 0, 0.5, 0),
        BackgroundColor3 = colorOf(tbl[key]),
        BorderSizePixel = 0,
        Text = "",
        AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
        NoTag = true,
    }, row)
    new("UICorner", { CornerRadius = UDim.new(0, 6) }, sw)
    stroke(sw, Theme.Border)
    local function refresh() sw.BackgroundColor3 = colorOf(tbl[key]) end
    sw.MouseButton1Click:Connect(function()
        UI.openColor(sw, colorOf(tbl[key]), function(hex)
            tbl[key] = hex
            refresh()
            if cb then cb(hex) end
        end, defaultHex)
    end)
    refreshers[#refreshers + 1] = refresh
    refresh()
end

-- Пустой контейнер для динамических строк (список игроков)
function Group:Container()
    local frame = new("Frame", {
        Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1,
        LayoutOrder = self:Order(),
    }, self.Box)
    new("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.Name }, frame)
    self:Reg(frame, nil)
    return frame
end

----------------------------------------------------------------------
-- Список биндов (как в gamesense): клавиша, режим и активна ли функция
----------------------------------------------------------------------
bindFrame = new("Frame", {
    Name = "Binds",
    Size = UDim2.fromOffset(210, 0),
    AutomaticSize = Enum.AutomaticSize.Y,
    Position = UDim2.new(0, 12, 0.35, 0),
    BackgroundColor3 = Theme.Bg,
    BorderSizePixel = 0,
    Visible = false,
}, screenGui)
new("UICorner", { CornerRadius = UDim.new(0, 10) }, bindFrame)
stroke(bindFrame, Theme.Border)
topLine(bindFrame, 8)
new("UIPadding", { PaddingBottom = UDim.new(0, 8) }, bindFrame)
local bindTitle = new("TextLabel", {
    Position = UDim2.fromOffset(0, 4),
    Size = UDim2.new(1, 0, 0, 20),
    BackgroundTransparency = 1,
    Text = "keybinds",
    TextColor3 = Theme.Text,
    Font = Enum.Font.SourceSansBold,
    TextSize = 15,
}, bindFrame)
bindText = new("TextLabel", {
    Position = UDim2.fromOffset(10, 26),
    Size = UDim2.new(1, -20, 0, 0),
    AutomaticSize = Enum.AutomaticSize.Y,
    BackgroundTransparency = 1,
    Text = "",
    RichText = true,
    TextColor3 = Theme.Text,
    Font = Enum.Font.Code,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
}, bindFrame)
makeDraggable(bindTitle, bindFrame)

updateBindList = function()
    local lines = {}
    local on, off = toHex(Theme.Accent), toHex(Theme.Dim)
    for _, b in ipairs(BindList) do
        local cfg = Settings[b[2]]
        if cfg.Enabled then
            local active = bindActive(b[2])
            local always = (cfg.Key == "None" or cfg.Mode == "Always")
            local mode = always and "always" or string.lower(cfg.Mode)
            lines[#lines + 1] = string.format(
                '<font color="%s">%-12s [%s] %s %s</font>',
                active and on or off,
                b[1], keyLabel(cfg.Key), mode, active and "ON" or "off"
            )
        end
    end
    bindText.Text = table.concat(lines, "\n")
    bindFrame.Visible = Settings.Misc.ShowBinds and #lines > 0
end

----------------------------------------------------------------------
-- Применение темы: цвета по ролям, шрифт, масштаб, размер окна, верхняя линия
----------------------------------------------------------------------
function UI.applyFonts()
    for _, t in ipairs(UI.texts) do
        if not t[4] then
            t[1].Font = t[3] and Theme.FontBold or Theme.Font
            t[1].TextSize = math.max(8, math.floor(t[2] * Theme.FontFactor + 0.5))
        end
    end
end

function UI.reskin()
    local st = Settings.Theme
    for _, k in ipairs(UI.colorKeys) do Theme[k] = colorOf(st[k]) end
    Theme.IconHover = Theme.Dim:Lerp(Theme.IconOn, 0.5)
    UI.setFont(st.Font)
    for _, t in ipairs(UI.tags) do t[1][t[2]] = Theme[t[3]] end
    UI.applyFonts()

    uiScale.Scale = math.clamp(Camera.ViewportSize.Y / 520, 0.6, 1) * math.clamp(st.Scale, 60, 160) / 100
    window.Size = UDim2.fromOffset(
        math.clamp(st.WinW, UI.minW, UI.maxW), math.clamp(st.WinH, UI.minH, UI.maxH))
    local alpha = math.clamp(st.PanelAlpha, 0, 0.7)
    for _, f in ipairs(UI.panels) do f.BackgroundTransparency = alpha end

    local lineColor = (st.TopLine == "Rainbow") and UI.rainbow or ColorSequence.new(Theme.Accent)
    for _, l in ipairs(UI.lines) do
        l[1].Visible = st.TopLine ~= "Off"
        l[2].Color = lineColor
    end
    UI.titleLabel.Text = string.format('nagibator<font color="%s">.v2</font>  <font color="%s" size="13">%s</font>',
        toHex(Theme.Accent), toHex(Theme.Dim), UI.version)
    openBtn.Visible = st.OpenButton and true or false
    UI.hintLabel.Text = string.format("Menu: %s\nPanic: %s",
        keyLabel(Settings.Misc.MenuKey), keyLabel(Settings.Misc.PanicKey))

    syncUI()
    selectTab(UI.page)
    pcall(updateBindList)
    if Spectate and type(Spectate.onChange) == "function" then pcall(Spectate.onChange) end
    for _, f in ipairs(UI.after) do pcall(f) end
end

-- Цвета можно менять ползунком мыши по несколько раз за кадр: перекрашиваем один раз за кадр
function UI.markDirty() UI.dirty = true end
track(RunService.Heartbeat:Connect(function()
    if UI.dirty then
        UI.dirty = false
        UI.reskin()
    end
end))

----------------------------------------------------------------------
-- Всплывающие окна: список выбора и выбор цвета. Закрываются кликом мимо.
----------------------------------------------------------------------
local popupLayer = new("TextButton", {
    Name = "Popups",
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    Text = "",
    AutoButtonColor = false,
    Visible = false,
    TextYAlignment = Enum.TextYAlignment.Center,
    ZIndex = 100,
}, screenGui)
UI.popupConns = {}

function UI.closePopup()
    for _, c in ipairs(UI.popupConns) do pcall(function() c:Disconnect() end) end
    UI.popupConns = {}
    for _, child in ipairs(popupLayer:GetChildren()) do child:Destroy() end
    popupLayer.Visible = false
    UI.prune()
end
popupLayer.MouseButton1Down:Connect(UI.closePopup)
popupLayer.MouseButton2Down:Connect(UI.closePopup)
window:GetPropertyChangedSignal("Visible"):Connect(function()
    if not window.Visible then UI.closePopup() end
end)

-- Ставит окно под элементом anchor (или над ним, если снизу нет места), не выходя за экран
function UI.place(frame, anchor, w, h)
    local s = uiScale.Scale
    local vp = Camera.ViewportSize
    local ap, as = anchor.AbsolutePosition, anchor.AbsoluteSize
    local x, y = ap.X, ap.Y + as.Y + 2
    if x + w * s > vp.X - 4 then x = vp.X - 4 - w * s end
    if y + h * s > vp.Y - 4 then y = ap.Y - 2 - h * s end
    x, y = math.max(4, x), math.max(4, y)
    frame.Position = UDim2.fromOffset(x / s, y / s)
end

-- options: список значений; current: выбранное сейчас; onPick(value)
-- opts.desc: таблица значение -> описание (вторая строка), opts.width: ширина окна
function UI.openList(anchor, options, current, onPick, opts)
    opts = opts or {}
    UI.closePopup()
    if #options == 0 then return end
    popupLayer.Visible = true
    local s = uiScale.Scale
    local desc = opts.desc
    local rowH = desc and 32 or 20
    local w = opts.width or math.max(anchor.AbsoluteSize.X / s, 120)
    local h = math.min(#options * rowH + 4, opts.maxHeight or 240)
    local frame = new("Frame", {
        Size = UDim2.fromOffset(w, h),
        BackgroundColor3 = Theme.Bg,
        BorderSizePixel = 0,
        Active = true,
    }, popupLayer)
    stroke(frame, Theme.Accent)
    UI.place(frame, anchor, w, h)
    local list = new("ScrollingFrame", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 2,
        ScrollBarImageColor3 = Theme.Accent,
        CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
    }, frame)
    new("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }, list)
    new("UIPadding", { PaddingTop = UDim.new(0, 2), PaddingBottom = UDim.new(0, 2) }, list)
    for i, opt in ipairs(options) do
        local picked = (opt == current)
        local row = new("TextButton", {
            Size = UDim2.new(1, 0, 0, rowH),
            BackgroundColor3 = Theme.Hover,
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            Text = "",
            AutoButtonColor = false,
            TextYAlignment = Enum.TextYAlignment.Center,
            LayoutOrder = i,
        }, list)
        new("TextLabel", {
            Position = UDim2.fromOffset(10, desc and 2 or 0),
            Size = UDim2.new(1, -20, 0, desc and 16 or rowH),
            BackgroundTransparency = 1,
            Text = tostring(opt),
            TextColor3 = picked and Theme.Accent or Theme.Text,
            Font = Theme.Font,
            TextSize = 14,
            TextXAlignment = Enum.TextXAlignment.Left,
            TextTruncate = Enum.TextTruncate.AtEnd,
            NoTag = true,
        }, row)
        if desc and desc[opt] then
            new("TextLabel", {
                Position = UDim2.fromOffset(10, 16),
                Size = UDim2.new(1, -20, 0, 14),
                BackgroundTransparency = 1,
                Text = tostring(desc[opt]),
                TextColor3 = Theme.Dim,
                Font = Theme.Font,
                TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left,
                TextTruncate = Enum.TextTruncate.AtEnd,
            }, row)
        end
        row.MouseEnter:Connect(function() row.BackgroundTransparency = 0 end)
        row.MouseLeave:Connect(function() row.BackgroundTransparency = 1 end)
        row.MouseButton1Click:Connect(function()
            UI.closePopup()
            onPick(opt)
        end)
    end
end

-- Выбор цвета: квадрат насыщенность/яркость, полоса оттенка, hex, быстрые цвета.
-- onSet(hex) вызывается при каждом движении; defaultHex включает кнопку сброса.
function UI.openColor(anchor, current, onSet, defaultHex)
    UI.closePopup()
    popupLayer.Visible = true
    local W, H = 190, 202
    local frame = new("Frame", {
        Size = UDim2.fromOffset(W, H),
        BackgroundColor3 = Theme.Bg,
        BorderSizePixel = 0,
        Active = true,
    }, popupLayer)
    stroke(frame, Theme.Accent)
    UI.place(frame, anchor, W, H)

    local h, sat, val = current:ToHSV()

    -- квадрат: слева белый, снизу чёрный поверх цвета оттенка
    local sv = new("Frame", {
        Position = UDim2.fromOffset(10, 10),
        Size = UDim2.fromOffset(170, 110),
        BackgroundColor3 = Color3.fromHSV(h, 1, 1),
        BorderSizePixel = 0,
        NoTag = true,
    }, frame)
    local white = new("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, NoTag = true,
    }, sv)
    new("UIGradient", { Transparency = NumberSequence.new(0, 1) }, white)
    local black = new("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0, NoTag = true,
    }, sv)
    new("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0) }, black)
    local svMark = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Size = UDim2.fromOffset(8, 8),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, sv)
    new("UIStroke", { Color = Color3.new(1, 1, 1), Thickness = 2 }, svMark)
    local svHit = new("TextButton", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, sv)

    -- полоса оттенка
    local hueBar = new("Frame", {
        Position = UDim2.fromOffset(10, 126),
        Size = UDim2.fromOffset(170, 12),
        BackgroundColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0,
        NoTag = true,
    }, frame)
    local keys = {}
    for i = 0, 6 do keys[#keys + 1] = ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(i / 6 >= 1 and 0 or i / 6, 1, 1)) end
    new("UIGradient", { Color = ColorSequence.new(keys) }, hueBar)
    local hueMark = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromOffset(0, 6),
        Size = UDim2.fromOffset(4, 16),
        BackgroundColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0,
        NoTag = true,
    }, hueBar)
    new("UIStroke", { Color = Color3.new(0, 0, 0), Thickness = 1 }, hueMark)
    local hueHit = new("TextButton", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, hueBar)

    -- hex, плашка предпросмотра, сброс
    local hexBox = new("TextBox", {
        Position = UDim2.fromOffset(10, 146),
        Size = UDim2.fromOffset(88, 20),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        Text = "",
        TextColor3 = Theme.Text,
        PlaceholderText = "#RRGGBB",
        PlaceholderColor3 = Theme.Dim,
        Font = Theme.Font,
        TextSize = 14,
        ClearTextOnFocus = false,
    }, frame)
    stroke(hexBox, Theme.Border)
    do
        local pad = hexBox:FindFirstChildOfClass("UIPadding")
        if pad then pad.PaddingLeft = UDim.new(0, 6) end
    end
    local swatch = new("Frame", {
        Position = UDim2.fromOffset(104, 146),
        Size = UDim2.fromOffset(34, 20),
        BackgroundColor3 = current,
        BorderSizePixel = 0,
        NoTag = true,
    }, frame)
    stroke(swatch, Theme.Border)

    local function render()
        local c = Color3.fromHSV(h, sat, val)
        sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
        svMark.Position = UDim2.fromOffset(sat * 170, (1 - val) * 110)
        hueMark.Position = UDim2.fromOffset(h * 170, 6)
        swatch.BackgroundColor3 = c
        if not hexBox:IsFocused() then hexBox.Text = toHex(c) end
    end
    local function push()
        render()
        onSet(toHex(Color3.fromHSV(h, sat, val)))
    end
    local function setColor(c)
        h, sat, val = c:ToHSV()
        push()
    end

    if defaultHex then
        local reset = new("TextButton", {
            Position = UDim2.fromOffset(144, 146),
            Size = UDim2.fromOffset(36, 20),
            BackgroundColor3 = Theme.Element,
            BorderSizePixel = 0,
            Text = "reset",
            TextColor3 = Theme.Text,
            Font = Theme.Font,
            TextSize = 13,
            AutoButtonColor = false,
        }, frame)
        stroke(reset, Theme.Border)
        reset.MouseButton1Click:Connect(function() setColor(colorOf(defaultHex)) end)
    end

    -- быстрые цвета
    for i, name in ipairs(ColorNames) do
        local chip = new("TextButton", {
            Position = UDim2.fromOffset(10 + (i - 1) * 19, 174),
            Size = UDim2.fromOffset(16, 16),
            BackgroundColor3 = ColorPresets[name],
            BorderSizePixel = 0,
            Text = "",
            AutoButtonColor = false,
            TextYAlignment = Enum.TextYAlignment.Center,
            NoTag = true,
        }, frame)
        stroke(chip, Theme.Border)
        chip.MouseButton1Click:Connect(function() setColor(ColorPresets[name]) end)
    end

    hexBox.FocusLost:Connect(function()
        local t = hexBox.Text:gsub("%s", "")
        if string.sub(t, 1, 1) ~= "#" then t = "#" .. t end
        if #t == 7 and tonumber(string.sub(t, 2), 16) then
            setColor(colorOf(string.upper(t)))
        else
            render()
        end
    end)

    local dragging
    local function update()
        local m = UserInputService:GetMouseLocation()
        if dragging == "sv" then
            local p, sz = sv.AbsolutePosition, sv.AbsoluteSize
            sat = math.clamp((m.X - p.X) / math.max(sz.X, 1), 0, 1)
            val = 1 - math.clamp((m.Y - p.Y) / math.max(sz.Y, 1), 0, 1)
        elseif dragging == "hue" then
            local p, sz = hueBar.AbsolutePosition, hueBar.AbsoluteSize
            h = math.clamp((m.X - p.X) / math.max(sz.X, 1), 0, 0.999)
        else
            return
        end
        push()
    end
    svHit.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = "sv"
            update()
        end
    end)
    hueHit.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = "hue"
            update()
        end
    end)
    UI.popupConns[#UI.popupConns + 1] = UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then update() end
    end)
    UI.popupConns[#UI.popupConns + 1] = UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = nil end
    end)
    render()
end

----------------------------------------------------------------------
-- Картинки: файл в папке executor-а, ссылка (скачивается один раз), rbxassetid или id
-- Вызывать из task.spawn: скачивание блокирует поток.
----------------------------------------------------------------------
function UI.image(src)
    src = tostring(src or ""):gsub("^%s+", ""):gsub("%s+$", "")
    if src == "" then return nil end
    if UI.imageCache[src] then return UI.imageCache[src] end
    local id
    if string.match(src, "^rbxassetid://") or string.match(src, "^rbxasset://") or string.match(src, "^rbxthumb://") then
        id = src
    elseif string.match(src, "^%d+$") then
        id = "rbxassetid://" .. src
    elseif type(getcustomasset) == "function" and hasFS then
        local path
        if string.match(src, "^https?://") then
            local ok, data = pcall(function() return game:HttpGet(src) end)
            if ok and type(data) == "string" and #data > 100 then
                local sum = 0
                for i = 1, #src do sum = (sum * 31 + string.byte(src, i)) % 1000000007 end
                if not isfolder(UI.folder) then makefolder(UI.folder) end
                path = UI.folder .. "/img_" .. tostring(sum) .. ".png"
                pcall(writefile, path, data)
            end
        elseif isfile(src) then
            path = src
        elseif isfile(UI.folder .. "/" .. src) then
            path = UI.folder .. "/" .. src
        elseif isfile(UI.folder .. "/images/" .. src) then
            path = UI.folder .. "/images/" .. src
        end
        if path then
            local ok, asset = pcall(getcustomasset, path)
            if ok and asset then id = asset end
        end
    end
    if id then UI.imageCache[src] = id end
    return id
end

----------------------------------------------------------------------
-- Оверлеи: кнопки WASD, картинка в углу экрана, фото в меню, свой курсор
-- (отдельный ScreenGui без масштаба меню, чтобы размеры не зависели от Scale меню)
----------------------------------------------------------------------
local hudGui = new("ScreenGui", {
    Name = HttpService:GenerateGUID(false),
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
    DisplayOrder = 990,
}, getGuiParent())
if type(syn) == "table" and syn.protect_gui then pcall(syn.protect_gui, hudGui) end
UI.guis[#UI.guis + 1] = hudGui
UI.cleanup[#UI.cleanup + 1] = function() hudGui:Destroy() end

----------------------------------------------------------------------
-- Кнопки на экране: W A S D, ЛКМ, ПКМ, пробел (подсвечиваются при нажатии)
----------------------------------------------------------------------
do
    local box = new("Frame", {
        Name = "Keys",
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.new(0, 24, 1, -24),
        Size = UDim2.fromOffset(110, 148),
        BackgroundTransparency = 1,
        Visible = false,
    }, hudGui)
    local scale = new("UIScale", { Scale = 1 }, box)

    local keys = {}
    local function addKey(label, x, y, w, h, test)
        local cell = new("Frame", {
            Position = UDim2.fromOffset(x, y),
            Size = UDim2.fromOffset(w, h),
            BackgroundColor3 = Theme.Element,
            BackgroundTransparency = 0.15,
            BorderSizePixel = 0,
        }, box)
        new("UICorner", { CornerRadius = UDim.new(0, 7) }, cell)
        stroke(cell, Theme.Border)
        local text = new("TextLabel", {
            Size = UDim2.fromScale(1, 1),
            BackgroundTransparency = 1,
            Text = label,
            TextColor3 = Theme.Dim,
            Font = Enum.Font.SourceSansBold,
            TextSize = 15,
        }, cell)
        keys[#keys + 1] = { cell = cell, text = text, test = test, last = nil }
    end
    local function kb(code)
        return function() return UserInputService:IsKeyDown(code) end
    end
    local function mb(kind)
        return function() return UserInputService:IsMouseButtonPressed(kind) end
    end
    -- ЛКМ горит и когда стреляет сам скрипт (Triggerbot / Repeat fire / Weapon swap)
    local function lmb()
        return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
            or (os.clock() - (SilentAim.shotAt or -1)) < 0.12
    end
    addKey("W", 38, 0, 34, 34, kb(Enum.KeyCode.W))
    addKey("A", 0, 38, 34, 34, kb(Enum.KeyCode.A))
    addKey("S", 38, 38, 34, 34, kb(Enum.KeyCode.S))
    addKey("D", 76, 38, 34, 34, kb(Enum.KeyCode.D))
    addKey("LMB", 0, 76, 53, 30, lmb)
    addKey("RMB", 57, 76, 53, 30, mb(Enum.UserInputType.MouseButton2))
    addKey("SPACE", 0, 110, 110, 26, kb(Enum.KeyCode.Space))

    UI.after[#UI.after + 1] = function()
        for _, k in ipairs(keys) do k.last = nil end
    end

    track(RunService.RenderStepped:Connect(function()
        local K = Settings.Keys
        box.Visible = K.Enabled and true or false
        if not K.Enabled then return end
        scale.Scale = math.clamp(K.Scale, 50, 200) / 100
        box.Position = UDim2.new(0, K.X, 1, -K.Y)
        for _, k in ipairs(keys) do
            local down = k.test() and true or false
            if down ~= k.last then
                k.last = down
                k.cell.BackgroundColor3 = down and Theme.Accent or Theme.Element
                k.text.TextColor3 = down and Theme.Bg or Theme.Dim
            end
        end
    end))
end

----------------------------------------------------------------------
-- Картинка в углу экрана (Overlay): файл из папки skeet.hub/images, ссылка или rbxassetid
----------------------------------------------------------------------
do
    local img = new("ImageLabel", {
        Name = "Overlay",
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScaleType = Enum.ScaleType.Fit,
        Size = UDim2.fromOffset(300, 300),
        Image = "",
        Visible = false,
        ZIndex = 1,
    }, hudGui)
    local corners = {
        ["Bottom left"] = { Vector2.new(0, 1), UDim2.new(0, 0, 1, 0) },
        ["Bottom right"] = { Vector2.new(1, 1), UDim2.new(1, 0, 1, 0) },
        ["Top left"] = { Vector2.new(0, 0), UDim2.new(0, 0, 0, 0) },
        ["Top right"] = { Vector2.new(1, 0), UDim2.new(1, 0, 0, 0) },
    }
    UI.corners = { "Bottom left", "Bottom right", "Top left", "Top right" }
    local loadedSrc, loading = nil, false

    local function refresh()
        local O = Settings.Overlay
        local src = tostring(O["Img" .. tostring(O.Slot)] or "")
        if not O.Enabled or src == "" then
            img.Visible = false
            return
        end
        local c = corners[O.Corner] or corners["Bottom left"]
        img.AnchorPoint, img.Position = c[1], c[2]
        img.Size = UDim2.fromOffset(O.Size, O.Size)
        img.ImageTransparency = math.clamp(O.Alpha, 0, 0.95)
        if src ~= loadedSrc and not loading then
            loading = true
            task.spawn(function()
                local id = UI.image(src)
                loading = false
                loadedSrc = src -- повторная попытка только после смены пути или кнопки Reload
                if id then
                    img.Image = id
                else
                    img.Image = ""
                    notify("Overlay: could not load the image")
                end
            end)
        end
        img.Visible = img.Image ~= ""
    end

    function UI.reloadImages()
        UI.imageCache = {}
        loadedSrc = nil
    end

    local timer = 0
    track(RunService.Heartbeat:Connect(function(dt)
        timer = timer + dt
        if timer < 0.25 then return end
        timer = 0
        refresh()
    end))

    -- Кладёт файлы из skeet.hub/images в пустые слоты Img1..Img4
    function UI.scanImages()
        if not hasFS or type(listfiles) ~= "function" then
            notify("Your executor has no file functions")
            return 0
        end
        local dir = UI.folder .. "/images"
        if not isfolder(UI.folder) then makefolder(UI.folder) end
        if not isfolder(dir) then makefolder(dir) end
        local files, used = {}, {}
        local O = Settings.Overlay
        for slot = 1, 4 do used[O["Img" .. slot]] = true end
        for _, path in ipairs(listfiles(dir)) do
            local name = tostring(path):match("([^/\\]+)$")
            local ext = name and string.lower(name):match("%.(%w+)$")
            if (ext == "png" or ext == "jpg" or ext == "jpeg") and not used[name] then
                files[#files + 1] = name
            end
        end
        table.sort(files)
        local idx = 1
        for slot = 1, 4 do
            if O["Img" .. slot] == "" and files[idx] then
                O["Img" .. slot] = files[idx]
                idx = idx + 1
            end
        end
        syncUI()
        return idx - 1
    end
end

----------------------------------------------------------------------
-- Фото в левом нижнем углу меню: аватар Roblox или своя картинка
----------------------------------------------------------------------
do
    local photo = new("ImageLabel", {
        Name = "Photo",
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.new(0, 17, 1, -12),
        Size = UDim2.fromOffset(44, 44),
        BackgroundColor3 = Theme.Element,
        BorderSizePixel = 0,
        ScaleType = Enum.ScaleType.Crop,
        Image = "",
        Visible = false,
    }, window)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, photo)
    stroke(photo, Theme.Accent)
    local loadedKey, loading = nil, false

    local function refresh()
        local st = Settings.Theme
        local mode = st.PhotoMode
        if mode ~= "Avatar" and mode ~= "Custom" then
            photo.Visible = false
            return
        end
        local key = mode .. "|" .. (mode == "Custom" and tostring(st.PhotoSource) or "")
        if key ~= loadedKey and not loading then
            loading = true
            task.spawn(function()
                local id
                if mode == "Avatar" then
                    local ok, res = pcall(function()
                        return Players:GetUserThumbnailAsync(
                            LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size150x150)
                    end)
                    if ok then id = res end
                else
                    id = UI.image(st.PhotoSource)
                end
                loading = false
                loadedKey = key
                photo.Image = id or ""
            end)
        end
        photo.Visible = photo.Image ~= ""
    end
    UI.refreshPhoto = function() loadedKey = nil end

    local timer = 0
    track(RunService.Heartbeat:Connect(function(dt)
        timer = timer + dt
        if timer < 0.25 then return end
        timer = 0
        refresh()
    end))
end

----------------------------------------------------------------------
-- Свой курсор (зелёная стрелка), пока открыто меню
----------------------------------------------------------------------
do
    local verts = { { 0, 0 }, { 0, 16 }, { 4, 12.5 }, { 7.5, 19 }, { 10, 18 }, { 6.5, 11.5 }, { 11.5, 11.5 } }
    local tris = { { 1, 2, 3 }, { 1, 3, 6 }, { 3, 4, 5 }, { 3, 5, 6 }, { 1, 6, 7 } }
    local fills, edges = {}, {}
    local function top(d) pcall(function() d.ZIndex = 1000 end) end
    if hasDrawing then
        for i = 1, #tris do
            fills[i] = newDrawing("Triangle", { Filled = true, Thickness = 1, Visible = false })
            top(fills[i])
        end
        for i = 1, #verts do
            edges[i] = newDrawing("Line", { Thickness = 1, Color = Color3.new(0, 0, 0), Visible = false })
            top(edges[i])
        end
    end
    local hidden, prevIcon = false, true

    local function restore()
        if hidden then
            hidden = false
            pcall(function() UserInputService.MouseIconEnabled = prevIcon end)
        end
    end
    local function hideAll()
        for _, d in ipairs(fills) do d.Visible = false end
        for _, d in ipairs(edges) do d.Visible = false end
    end

    UI.cleanup[#UI.cleanup + 1] = function()
        restore()
        for _, d in ipairs(fills) do killDrawing(d) end
        for _, d in ipairs(edges) do killDrawing(d) end
        fills, edges = {}, {}
    end

    track(RunService.RenderStepped:Connect(function()
        if not hasDrawing or #fills == 0 then return end
        if Panic.on or not (Settings.Theme.Cursor and window.Visible) then
            hideAll()
            restore()
            return
        end
        if not hidden then
            hidden = true
            prevIcon = UserInputService.MouseIconEnabled
        end
        UserInputService.MouseIconEnabled = false
        local m = UserInputService:GetMouseLocation()
        local col = colorOf(Settings.Theme.CursorColor)
        local pts = {}
        for i, v in ipairs(verts) do pts[i] = Vector2.new(m.X + v[1], m.Y + v[2]) end
        for i, t in ipairs(tris) do
            local f = fills[i]
            f.PointA, f.PointB, f.PointC = pts[t[1]], pts[t[2]], pts[t[3]]
            f.Color = col
            f.Visible = true
        end
        for i = 1, #verts do
            local e = edges[i]
            e.From, e.To = pts[i], pts[i % #verts + 1]
            e.Visible = true
        end
    end))
end

----------------------------------------------------------------------
-- Вкладка AIM
----------------------------------------------------------------------
local tabAim = addTab("Aim")
;(function()
    local g = tabAim:Group("Aimbot", "left")
    g:Toggle("Enabled", Settings.Aimbot, "Enabled"):Bind(Settings.Aimbot)
    g:Dropdown("Target part", Settings.Aimbot, "TargetPart", PartNames)
    g:Dropdown("Target priority", Settings.Aimbot, "Priority", PriorityNames)
    g:Slider("Smoothness", Settings.Aimbot, "Smooth", 1, 20, 1)
    g:Slider("FOV radius", Settings.Aimbot, "FOV", 20, 600, 5)
    g:Toggle("Show FOV circle", Settings.Aimbot, "ShowFOV"):Color(Settings.Aimbot, "FOVColor")
    g:Slider("Prediction", Settings.Aimbot, "Prediction", 0, 0.5, 0.005)
    g:Toggle("Aim shake", Settings.Aimbot, "Shake")
    g:Slider("Shake amount", Settings.Aimbot, "ShakeAmount", 10, 100, 5, "%")
    g:Toggle("Team check", Settings.Aimbot, "TeamCheck")
    g:Toggle("Wall check", Settings.Aimbot, "WallCheck")
    g:Slider("Max distance", Settings.Aimbot, "MaxDistance", 100, 3000, 50)

    local s = tabAim:Group("Silent aim", "left")
    if not hasHook then
        s:Label("Your executor has no hookmetamethod/checkcaller: silent aim will not work.", Theme.Warn)
    end
    s:Toggle("Enabled", Settings.Silent, "Enabled"):Bind(Settings.Silent)
    s:Slider("Hit chance", Settings.Silent, "HitChance", 1, 100, 1, "%")
    s:Dropdown("Target part", Settings.Silent, "TargetPart", PartNames)
    s:Dropdown("Target priority", Settings.Silent, "Priority", PriorityNames)
    s:Slider("FOV radius", Settings.Silent, "FOV", 20, 800, 5)
    s:Toggle("Show FOV circle", Settings.Silent, "ShowFOV"):Color(Settings.Silent, "FOVColor")
    s:Toggle("FOV by weapon type", Settings.Silent, "WeaponFOV")
    s:Slider("Revolver FOV", Settings.Silent, "RevFOV", 20, 800, 5)
    s:Slider("Double-barrel FOV", Settings.Silent, "DBFOV", 20, 800, 5)
    s:Slider("Shotgun FOV", Settings.Silent, "ShotgunFOV", 20, 800, 5)
    s:Slider("Prediction", Settings.Silent, "Prediction", 0, 0.5, 0.005)
    s:Toggle("Aim shake (vary the hit point)", Settings.Silent, "Shake")
    s:Slider("Shake amount", Settings.Silent, "ShakeAmount", 10, 100, 5, "%")
    s:Toggle("Team check", Settings.Silent, "TeamCheck")
    s:Toggle("Only while shooting", Settings.Silent, "OnlyOnShot")
    s:Toggle("Wall check", Settings.Silent, "WallCheck")
    s:Toggle("Lock target while shooting", Settings.Silent, "LockOnShot")
    s:Toggle("Retarget ShootGun shots", Settings.Silent, "ShootPayload")
    s:Toggle("...also for DB and shotguns", Settings.Silent, "ShootPayloadShotguns")
    s:Label("Only while shooting: the aim is changed only while LMB is held or the script itself fires (triggerbot, repeat fire, swap). Shot records are rewritten only for a target in plain sight: with Wall check off the target can be picked behind a wall, but a wall hit is never turned into a player hit.")
    s:Toggle("Hook camera rays (all weapons)", Settings.Silent, "CameraRays")
    s:Toggle("Camera rays for DB and shotguns", Settings.Silent, "CameraRaysShotguns")
    s:Toggle("Keep shotgun spread", Settings.Silent, "KeepSpread")
    s:Slider("Shotgun spread", Settings.Silent, "SpreadScale", 0, 100, 5, "%")
    s:Label("DB and shotguns: pellets keep the game's own spread around the target instead of all flying into one point (the server does not count a spreadless point-blank shot). 100% = normal spread; lower it if you want the pellets tighter.")
    s:Toggle("Sync mouse position before the shot", Settings.Silent, "MouseSync")
    s:Label("If the DB shot is drawn but does no damage, or the first point-blank shot is lost: keep the two toggles above on, turn on Debug and look at the F9 console after a shot. The line shows which of the game's calls were redirected (raycasts, camera rays, mouse reads) and which mouse remote the game uses.")
    s:Slider("Max distance", Settings.Silent, "MaxDistance", 100, 3000, 50)
    s:Toggle("Distance by weapon type", Settings.Silent, "WeaponDist")
    s:Slider("Revolver distance", Settings.Silent, "RevDist", 50, 1500, 5)
    s:Slider("Double-barrel distance", Settings.Silent, "DBDist", 50, 1500, 5)
    s:Slider("Shotgun distance", Settings.Silent, "ShotgunDist", 50, 1500, 5)
    s:Slider("Other weapons distance", Settings.Silent, "OtherDist", 50, 1500, 5)
    s:Label("With distance by weapon type on, targets farther than the weapon reaches are skipped, so a far player cannot take the lock from a close one.")
    s:Toggle("Debug: log shots to console", Settings.Silent, "Debug")

    local t = tabAim:Group("Triggerbot", "right")
    if not hasClick then
        t:Label("Your executor has no mouse1click/VirtualInputManager: use fire method Activate.", Theme.Warn)
    end
    t:Toggle("Enabled", Settings.Trigger, "Enabled"):Bind(Settings.Trigger)
    t:Slider("Delay before shot", Settings.Trigger, "Delay", 0, 500, 5, " ms")
    t:Slider("Min interval between shots", Settings.Trigger, "Interval", 20, 1000, 10, " ms")
    t:Slider("Aim tolerance", Settings.Trigger, "Tolerance", 0, 40, 1, " px")
    t:Toggle("Head only", Settings.Trigger, "HeadOnly")
    t:Toggle("Only with a tool equipped", Settings.Trigger, "NeedTool")
    t:Toggle("Knife check (skip melee)", Settings.Trigger, "KnifeCheck")
    t:Toggle("Fire when silent aim has a target", Settings.Trigger, "UseSilent")
    t:Toggle("Team check", Settings.Trigger, "TeamCheck")
    t:Slider("Max distance", Settings.Trigger, "MaxDistance", 50, 1500, 10)
    t:Toggle("Distance by weapon type", Settings.Trigger, "WeaponDist")
    t:Slider("Revolver distance", Settings.Trigger, "RevDist", 50, 1500, 5)
    t:Slider("Double-barrel distance", Settings.Trigger, "DBDist", 50, 1500, 5)
    t:Slider("Shotgun distance", Settings.Trigger, "ShotgunDist", 50, 1500, 5)
    t:Slider("Other weapons distance", Settings.Trigger, "OtherDist", 50, 1500, 5)

    local r = tabAim:Group("Repeat fire", "right")
    r:Toggle("Enabled", Settings.RepeatFire, "Enabled"):Bind(Settings.RepeatFire)
    r:Slider("Shot interval", Settings.RepeatFire, "Interval", 10, 500, 5, " ms")
    r:Toggle("Guns only (tools with Ammo)", Settings.RepeatFire, "GunsOnly")
    r:Dropdown("Fire method", Settings.Misc, "FireMethod", FireMethods)
    r:Label("Repeat fire and triggerbot only press the fire button. The game still limits the fire rate of each weapon.")

end)()

----------------------------------------------------------------------
-- Вкладка SWAP: у каждого оружия своё правило переключения
----------------------------------------------------------------------
local tabSwap = addTab("Swap")
do
    local choices = { "Off", "Double-Barrel", "Revolver", "Shotgun", "Tactical Shotgun" }

    local function ruleGroup(title, side, key)
        local g = tabSwap:Group(title, side)
        g:Slider("Swap after N shots", Settings.Swap[key], "Shots", 1, 6, 1)
        g:Dropdown("Swap to", Settings.Swap[key], "To", choices)
        g:Dropdown("Then swap to", Settings.Swap[key], "Then", choices)
        g:Slider("Delay after the shot", Settings.Swap[key], "Delay", 0, 500, 5, " ms")
        g:KeyOnly("If empty, press key", Settings.Swap[key], "EmptyKey")
    end

    local m = tabSwap:Group("Weapon swap", "left")
    m:Toggle("Enabled", Settings.Swap, "Enabled"):Bind(Settings.Swap)
    m:Toggle("Fire after swapping", Settings.Swap, "Fire")
    m:Slider("Fire delay after equip", Settings.Swap, "EquipDelay", 0, 300, 5, " ms")
    m:Toggle("Give the first weapon back", Settings.Swap, "Return")
    m:Toggle("Swap after my own shots", Settings.Swap, "OnManual")
    m:Toggle("Swap after triggerbot shots", Settings.Swap, "OnAuto")
    m:Toggle("Show swap status on screen", Settings.Swap, "Debug")
    m:Button("Show my weapons", function() swapReport() end)
    m:Label("Each box below is a rule for the weapon in its title. After the number of shots set in 'Swap after N shots' (Double-Barrel: 2, both shells; the swap also starts at once if the ammo runs out earlier), the script waits the delay, equips the first target, then the second one (Off = skip). The weapons must be in your backpack and have ammo. Every weapon keeps its own cooldown. Triggerbot and repeat fire shots count too (see the switches above), the shots made by the swap itself never start a new swap. If you set 'If empty, press key' (for example 4) and that weapon runs out of ammo, the script presses that key instead and the game's hotbar takes the weapon from that slot.")

    ruleGroup("After Double-Barrel", "right", "DB")
    ruleGroup("After Revolver", "left", "Revolver")
    ruleGroup("After Shotgun", "right", "Shotgun")
    ruleGroup("After Tactical Shotgun", "left", "Tactical")

    local ae = tabSwap:Group("Auto equip on enemy", "right")
    local weaponChoices = { "DB", "Revolver", "Shotgun", "Tactical", "Off" }
    ae:Toggle("Enabled", Settings.AutoEquip, "Enabled")
    ae:Dropdown("First weapon", Settings.AutoEquip, "First", weaponChoices)
    ae:Dropdown("Second weapon", Settings.AutoEquip, "Second", weaponChoices)
    ae:Dropdown("Third weapon", Settings.AutoEquip, "Third", weaponChoices)
    ae:Slider("Enemy range", Settings.AutoEquip, "Range", 20, 400, 5, " studs")
    ae:Toggle("Only when the enemy is in sight", Settings.AutoEquip, "NeedVisible")
    ae:Toggle("Not while Ctrl is held", Settings.AutoEquip, "CtrlBlock")
    ae:Slider("Cooldown", Settings.AutoEquip, "Cooldown", 0.1, 3, 0.1, " s")
    ae:Label("When an enemy steps into view (for example from behind a wall) and you hold no gun, the script takes the first weapon from this list that is in your backpack and has ammo. It triggers once per appearance. Hold Ctrl to stop it, so you do not shoot the floor.")
end

----------------------------------------------------------------------
-- Вкладка ESP
----------------------------------------------------------------------
local tabESP = addTab("ESP")
do
    local e = tabESP:Group("Player ESP", "left")
    if not hasDrawing then
        e:Label("Your executor has no Drawing API: only chams will work.", Theme.Warn)
    end
    e:Toggle("Enabled", Settings.ESP, "Enabled"):Color(Settings.ESP, "Color")
    e:Toggle("Bounding box", Settings.ESP, "Box")
    e:Toggle("Name", Settings.ESP, "Name")
    e:Toggle("Health bar", Settings.ESP, "Health")
    e:Toggle("Distance", Settings.ESP, "Distance")
    e:Toggle("Weapon text", Settings.ESP, "Weapon")
    e:Toggle("[KO] tag", Settings.ESP, "KOTag")
    e:Toggle("Skeleton", Settings.ESP, "Skeleton")
    e:Toggle("Tracers", Settings.ESP, "Tracer")
    e:Toggle("Chams", Settings.ESP, "Chams")
    e:Toggle("Show friends", Settings.ESP, "ShowFriends"):Color(Settings.ESP, "FriendColor")
    e:Toggle("Hide teammates", Settings.ESP, "TeamCheck")
    e:Toggle("Use team color", Settings.ESP, "TeamColor")
    e:Slider("Max distance", Settings.ESP, "MaxDistance", 100, 5000, 50)

    local o = tabESP:Group("Other ESP", "right")
    o:Toggle("Line and dot to the target", Settings.ESP, "TargetLine")
    o:Toggle("Crosshair", Settings.Visuals, "Crosshair"):Color(Settings.Visuals, "CrossColor")
    o:Slider("Crosshair size", Settings.Visuals, "CrossSize", 2, 30, 1)
    o:Slider("Crosshair gap", Settings.Visuals, "CrossGap", 0, 20, 1)
    o:Label("Knocked players are drawn grey. Friends use the friend color, targets use the main color.")

    local av = tabESP:Group("Aim viewer", "right")
    if not hasDrawing then
        av:Label("Your executor has no Drawing API: the aim viewer will not work.", Theme.Warn)
    end
    av:Toggle("Enabled", Settings.AimView, "Enabled"):Color(Settings.AimView, "Color")
    av:Toggle("Only players with a weapon", Settings.AimView, "OnlyArmed")
    av:Toggle("Warn when aimed at me", Settings.AimView, "WarnAtMe")
    av:Toggle("Show friends", Settings.AimView, "ShowFriends")
    av:Toggle("Turn on automatically while spectating", Settings.AimView, "AutoOnSpectate")
    av:Slider("Line length", Settings.AimView, "Length", 20, 400, 5, " studs")
    av:Slider("Max distance", Settings.AimView, "MaxDistance", 50, 2000, 25)
    av:Slider("Thickness", Settings.AimView, "Thickness", 1, 4, 1)
    av:Label("Draws where other players aim: the line starts at the gun and ends at the first wall. It reads BodyEffects.MousePos (Da Hood style games); if the game has none, it uses where the head looks. The line turns red with a tag when someone aims at you.")
end

----------------------------------------------------------------------
-- Вкладка VISUALS
----------------------------------------------------------------------
local tabVis = addTab("Visuals")
;(function()
    local c = tabVis:Group("Character effects", "left")
    c:Toggle("Glow", Settings.Visuals, "SelfGlow"):Color(Settings.Visuals, "SelfGlowColor")
    c:Toggle("Aura", Settings.Visuals, "Aura"):Color(Settings.Visuals, "AuraColor")
    c:Toggle("Halo", Settings.Visuals, "Halo"):Color(Settings.Visuals, "HaloColor")
    c:Toggle("Trail", Settings.Visuals, "Trail"):Color(Settings.Visuals, "TrailColor")
    c:Label("These effects are visible only to you.")

    local cam = tabVis:Group("Camera", "left")
    cam:Toggle("Custom FOV", Settings.Misc, "FOVOn")
    cam:Slider("Field of view", Settings.Misc, "FOV", 40, 120, 1)

    local w = tabVis:Group("World", "right")
    w:Toggle("Fullbright", Settings.World, "Fullbright")
    w:Toggle("Remove fog", Settings.World, "NoFog")
    w:Toggle("Time of day", Settings.World, "TimeOn")
    w:Slider("Clock time", Settings.World, "Time", 0, 24, 0.5)
    w:Toggle("Night stars", Settings.World, "Stars")
    w:Toggle("Bloom", Settings.World, "Bloom")
    w:Slider("Bloom intensity", Settings.World, "BloomIntensity", 0, 3, 0.1)
    w:Toggle("Color tint", Settings.World, "Tint"):Color(Settings.World, "TintColor")
    w:Slider("Saturation", Settings.World, "Saturation", -1, 1, 0.05)
    w:Label("Stars are visible at night: turn on Time of day and set the clock to 0.")

    local tf = tabVis:Group("Target circle", "left")
    tf:Toggle("Rotating circle on the target", Settings.TargetFx, "Circle"):Color(Settings.TargetFx, "Color")
    tf:Slider("Radius", Settings.TargetFx, "Radius", 1, 10, 0.5, " studs")
    tf:Slider("Spin speed", Settings.TargetFx, "Speed", 0.2, 8, 0.1)
    tf:Slider("Arc length", Settings.TargetFx, "Arc", 40, 360, 5, " deg")
    tf:Label("Replaces the target line of the ESP tab. It follows the Silent aim target (or the Aimbot target).")

    local hf = tabVis:Group("Hit effects", "left")
    hf:Toggle("Enabled", Settings.HitFx, "Enabled"):Color(Settings.HitFx, "Color")
    hf:Toggle("Damage numbers", Settings.HitFx, "Numbers")
    hf:Toggle("Hit sparks", Settings.HitFx, "Sparks")
    hf:Toggle("Hit marker at the crosshair", Settings.HitFx, "Marker")
    hf:Slider("Number size", Settings.HitFx, "Size", 12, 48, 1)
    hf:Label("A hit is detected when an enemy near your crosshair loses health while you are shooting. The number is the health they lost.")

    local ky = tabVis:Group("Keystrokes", "right")
    ky:Toggle("Show W A S D / LMB / RMB / Space", Settings.Keys, "Enabled")
    ky:Slider("Size", Settings.Keys, "Scale", 50, 200, 5, "%")
    ky:Slider("Left offset", Settings.Keys, "X", 0, 1600, 2, " px")
    ky:Slider("Bottom offset", Settings.Keys, "Y", 0, 900, 2, " px")

    local ov = tabVis:Group("Screen image", "right")
    ov:Toggle("Show image in the screen corner", Settings.Overlay, "Enabled")
    ov:Dropdown("Image slot", Settings.Overlay, "Slot", { "1", "2", "3", "4" })
    ov:Dropdown("Corner", Settings.Overlay, "Corner", UI.corners)
    ov:Slider("Size", Settings.Overlay, "Size", 100, 900, 10, " px")
    ov:Slider("Transparency", Settings.Overlay, "Alpha", 0, 0.9, 0.05)
    ov:TextBox("Slot 1: file, link or asset id", Settings.Overlay, "Img1", "girl.png")
    ov:TextBox("Slot 2", Settings.Overlay, "Img2", "")
    ov:TextBox("Slot 3", Settings.Overlay, "Img3", "")
    ov:TextBox("Slot 4", Settings.Overlay, "Img4", "")
    ov:Button("Fill empty slots from skeet.hub/images", function()
        local n = UI.scanImages()
        notify("Images added to slots: " .. tostring(n))
    end)
    ov:Button("Reload images", function() UI.reloadImages() end)
    ov:Label("Put your own pictures (png or jpg) into the executor's workspace folder skeet.hub/images, type the file name in a slot (or paste a link or a Roblox asset id) and pick that slot above.")
end)()

----------------------------------------------------------------------
-- Вкладка PLAYERS: Friend / Target
----------------------------------------------------------------------
local tabPlayers = addTab("Players")
;(function()
    local list = tabPlayers:Group("Player list", "left")
    list:Label("Click a player to switch Friend / Target. The eye next to a name spectates that player (click it again to stop).")
    local spectStatus = list:Label("Not spectating anyone.")
    local plistBox = list:Container()
    local eyes = {} -- [plr] = иконка глаза в строке
    local rowFns = {} -- обновление цвета статуса в строках (при смене темы)
    refreshers[#refreshers + 1] = function()
        for _, f in ipairs(rowFns) do f() end
    end

    local function rebuildRoster()
        if Unloaded then return end
        for _, child in ipairs(plistBox:GetChildren()) do
            if child:IsA("TextButton") then child:Destroy() end
        end
        for k in pairs(eyes) do eyes[k] = nil end
        table.clear(rowFns)
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local row = new("TextButton", {
                    Name = plr.Name,
                    Size = UDim2.new(1, 0, 0, 28),
                    BackgroundColor3 = Theme.Element,
                    BorderSizePixel = 0,
                    Text = "",
                    AutoButtonColor = false,
                }, plistBox)
                new("UICorner", { CornerRadius = UDim.new(0, 7) }, row)
                stroke(row, Theme.Border)
                new("TextLabel", {
                    Position = UDim2.fromOffset(10, 0),
                    Size = UDim2.new(1, -108, 1, 0),
                    BackgroundTransparency = 1,
                    Text = plr.DisplayName .. " (@" .. plr.Name .. ")",
                    TextColor3 = Theme.Text,
                    Font = Theme.Font,
                    TextSize = 14,
                    TextXAlignment = Enum.TextXAlignment.Left,
                    TextTruncate = Enum.TextTruncate.AtEnd,
                }, row)
                local state = new("TextLabel", {
                    Position = UDim2.new(1, -66, 0, 0),
                    Size = UDim2.fromOffset(58, 28),
                    BackgroundTransparency = 1,
                    Text = "",
                    Font = Enum.Font.SourceSansBold,
                    TextSize = 13,
                    TextXAlignment = Enum.TextXAlignment.Right,
                }, row)
                -- глаз: смотреть за этим игроком
                local eyeBtn = new("TextButton", {
                    Position = UDim2.new(1, -96, 0, 0),
                    Size = UDim2.fromOffset(26, 28),
                    BackgroundTransparency = 1,
                    Text = "",
                    TextYAlignment = Enum.TextYAlignment.Center,
                    AutoButtonColor = false,
                }, row)
                local eye = drawIcon("esp", eyeBtn, 0.7)
                eye.set(Spectate.target == plr and Theme.Accent or Theme.Dim)
                eyes[plr] = eye
                eyeBtn.MouseButton1Click:Connect(function() Spectate.toggle(plr) end)
                local function refreshRow()
                    local rel = relationOf(plr)
                    state.Text = string.upper(rel)
                    state.TextColor3 = (rel == "Friend") and Theme.Accent or Theme.Bad
                end
                refreshRow()
                rowFns[#rowFns + 1] = refreshRow
                row.MouseButton1Click:Connect(function()
                    Relations[plr.UserId] = (relationOf(plr) == "Friend") and "Target" or "Friend"
                    refreshRow()
                end)
            end
        end
    end

    onRosterChanged = function()
        task.delay(0.2, rebuildRoster)
    end

    Spectate.onChange = function()
        local t = Spectate.target
        spectStatus.Text = t and ("Spectating " .. t.DisplayName .. ".") or "Not spectating anyone."
        syncUI() -- Aim viewer мог включиться или выключиться сам
        for plr, eye in pairs(eyes) do
            eye.set(plr == t and Theme.Accent or Theme.Dim)
        end
    end
    list:Button("Stop spectating", function() Spectate.stop() end)

    list:Button("All -> Target", function()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then Relations[plr.UserId] = "Target" end
        end
        rebuildRoster()
    end)
    list:Button("All -> Friend", function()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then Relations[plr.UserId] = "Friend" end
        end
        rebuildRoster()
    end)
    list:Button("Refresh list", rebuildRoster)
    rebuildRoster()

    local ro = tabPlayers:Group("Roster", "right")
    ro:Toggle("New players join as Friend", Settings.Roster, "AutoFriend")
    ro:Toggle("Roblox friends are never targets", Settings.Checks, "RobloxFriends")
    ro:Toggle("Revenge: killer becomes Target", Settings.Roster, "RevengeTarget")
    ro:Label("Players already in the server when the script starts are Targets. Use All -> Friend to flip them.")

    local wl = tabPlayers:Group("Quick Friend / Target", "right")
    wl:KeyOnly("Quick whitelist key", Settings.Roster, "QuickKey")
    wl:Label("Press the key with the cursor on a player: Friend <-> Target.")
    wl:Toggle("Friend members of Roblox groups", Settings.Roster, "GroupFriend", function(on)
        if on then
            for _, p in ipairs(Players:GetPlayers()) do friendByGroup(p) end
        end
    end)
    wl:TextBox("Group IDs (comma separated)", Settings.Roster, "GroupIds", "123456, 789012")
    wl:Button("Apply groups to players now", function()
        for _, p in ipairs(Players:GetPlayers()) do friendByGroup(p) end
    end)

    local ck = tabPlayers:Group("Target checks", "right")
    ck:Toggle("Skip knocked / dead", Settings.Checks, "Knock")
    ck:Toggle("Skip grabbed players", Settings.Checks, "Grabbed")
    ck:Toggle("Skip forcefield", Settings.Checks, "ForceField")
    ck:Slider("Skip targets with HP <=", Settings.Checks, "MinHP", 0, 50, 1)
    ck:Toggle("Wall check ignores see-through parts", Settings.Checks, "IgnoreTransparent")
    ck:Label("K.O is read from character.<folder>.<flag> (BoolValue). Defaults match Da Hood and Boom Hood.")
    ck:TextBox("Flags folder", Settings.Checks, "EffectsFolder", "BodyEffects")
    ck:TextBox("K.O flag", Settings.Checks, "KOName", "K.O")
    ck:TextBox("Dead flag", Settings.Checks, "DeadName", "Dead")

    local dbg = tabPlayers:Group("Debug", "right")
    local dumpStatus = dbg:Label("Prints info about the nearest player to the console (F9), to find real flag names.")
    dbg:Button("Print nearest player info", function()
        local myChar = LocalPlayer.Character
        local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not myRoot then
            dumpStatus.Text = "Your character is not loaded."
            return
        end
        local best, bestD
        for _, plr in ipairs(Players:GetPlayers()) do
            local root = plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
            if root then
                local d = (root.Position - myRoot.Position).Magnitude
                if not bestD or d < bestD then best, bestD = plr, d end
            end
        end
        if not best then
            dumpStatus.Text = "No other players found."
            return
        end
        local char = best.Character
        local hum = char:FindFirstChildOfClass("Humanoid")
        print(string.format("[nagibator.v2] ---- %s | distance %.0f | health %s ----",
            best.Name, bestD, hum and string.format("%.1f/%.1f", hum.Health, hum.MaxHealth) or "?"))
        for _, c in ipairs(char:GetChildren()) do
            if not c:IsA("BasePart") and not c:IsA("Accessory") then
                print(string.format("[nagibator.v2]   %s (%s)", c.Name, c.ClassName))
                if c:IsA("Folder") or c:IsA("Configuration") then
                    for _, v in ipairs(c:GetChildren()) do
                        local val = v:IsA("ValueBase") and tostring(v.Value) or ""
                        print(string.format("[nagibator.v2]      %s (%s) %s", v.Name, v.ClassName, val))
                    end
                end
            end
        end
        for k, v in pairs(char:GetAttributes()) do
            print(string.format("[nagibator.v2]   attribute %s = %s", tostring(k), tostring(v)))
        end
        dumpStatus.Text = "Printed info about " .. best.Name .. " to the console (F9)."
    end)
end)()

----------------------------------------------------------------------
-- Shoot back: карточка во вкладке AIM (создаётся здесь, чтобы подключиться к списку игроков)
----------------------------------------------------------------------
;(function()
    local SBK = Extras.shootBack
    local C = Settings.ShootBack
    local g = tabAim:Group("Shoot back", "right")
    g:Toggle("Enabled", C, "Enabled"):Bind(C)
    local status = g:Label("Pick players below. Nothing seen yet.")
    g:Slider("Range", C, "Range", 20, 500, 5, " studs")
    g:Toggle("Only when he is in sight", C, "NeedVisible")
    g:Toggle("Aim silently at the shooter", C, "AimAtShooter")
    g:Toggle("Only if he aims at me", C, "OnlyAtMe")
    g:Slider("Cooldown between shots", C, "Cooldown", 0, 500, 5, " ms")
    g:Toggle("Listen to gun sounds if Ammo is hidden", C, "Sounds")
    g:Label("Click a player to pick him. When a picked player fires (the Ammo of his gun drops) your script fires at once. With 'Aim silently at the shooter' that shot goes to him, if he is in plain sight, even when Silent aim is off or he is a Friend. You need a gun in your hands and the menu closed. Use Fire method in Repeat fire if the shot does not go off.")

    local box = g:Container()
    local rowFns = {}
    refreshers[#refreshers + 1] = function()
        for _, f in ipairs(rowFns) do f() end
    end

    local function count()
        status.Text = "Picked players: " .. tostring(SBK.count())
    end

    SBK.onReact = function(plr, why)
        status.Text = string.format("Last shot seen: @%s (%s) at %s", plr.Name, why, os.date("%H:%M:%S"))
    end

    local function rebuild()
        if Unloaded then return end
        for _, child in ipairs(box:GetChildren()) do
            if child:IsA("TextButton") then child:Destroy() end
        end
        table.clear(rowFns)
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local row = new("TextButton", {
                    Name = plr.Name,
                    Size = UDim2.new(1, 0, 0, 28),
                    BackgroundColor3 = Theme.Element,
                    BorderSizePixel = 0,
                    Text = "",
                    AutoButtonColor = false,
                }, box)
                new("UICorner", { CornerRadius = UDim.new(0, 7) }, row)
                stroke(row, Theme.Border)
                new("TextLabel", {
                    Position = UDim2.fromOffset(10, 0),
                    Size = UDim2.new(1, -86, 1, 0),
                    BackgroundTransparency = 1,
                    Text = plr.DisplayName .. " (@" .. plr.Name .. ")",
                    TextColor3 = Theme.Text,
                    Font = Theme.Font,
                    TextSize = 14,
                    TextXAlignment = Enum.TextXAlignment.Left,
                    TextTruncate = Enum.TextTruncate.AtEnd,
                }, row)
                local mark = new("TextLabel", {
                    Position = UDim2.new(1, -72, 0, 0),
                    Size = UDim2.fromOffset(62, 28),
                    BackgroundTransparency = 1,
                    Text = "",
                    Font = Enum.Font.SourceSansBold,
                    TextSize = 13,
                    TextXAlignment = Enum.TextXAlignment.Right,
                }, row)
                local function refreshRow()
                    local on = SBK.isPicked(plr.UserId)
                    mark.Text = on and "PICKED" or "off"
                    mark.TextColor3 = on and Theme.Accent or Theme.Dim
                end
                refreshRow()
                rowFns[#rowFns + 1] = refreshRow
                row.MouseButton1Click:Connect(function()
                    SBK.setPicked(plr.UserId, not SBK.isPicked(plr.UserId))
                    refreshRow()
                    count()
                end)
            end
        end
        count()
    end

    g:Button("Pick everyone", function()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then SBK.setPicked(plr.UserId, true) end
        end
        rebuild()
    end)
    g:Button("Clear picks", function()
        Settings.ShootBack.Picks = ""
        rebuild()
    end)
    g:Button("Refresh list", rebuild)

    -- список обновляется вместе со списком игроков (вход / выход, загрузка конфига)
    local prevRoster = onRosterChanged
    onRosterChanged = function()
        prevRoster()
        task.delay(0.2, rebuild)
    end
    rebuild()
end)()

----------------------------------------------------------------------
-- Вкладка MISC
----------------------------------------------------------------------
local tabMisc = addTab("Misc")
do
    local m = tabMisc:Group("Movement", "left")
    m:Toggle("Walk speed", Settings.Move, "SpeedOn")
    m:Slider("Speed value", Settings.Move, "Speed", 16, 200, 1)
    m:Toggle("Jump power", Settings.Move, "JumpOn")
    m:Slider("Jump value", Settings.Move, "Jump", 50, 300, 1)
    m:Toggle("Infinite jump", Settings.Move, "InfJump")
    m:Toggle("Fly", Settings.Fly, "Enabled"):Bind(Settings.Fly)
    m:Slider("Fly speed", Settings.Fly, "Speed", 10, 200, 1)
    m:Toggle("Noclip", Settings.Noclip, "Enabled"):Bind(Settings.Noclip)

    local ar = tabMisc:Group("Auto armor", "right")
    ar:Toggle("Buy automatically when low", Settings.Armor, "Enabled")
    ar:Slider("Buy when armor below", Settings.Armor, "Threshold", 1, 100, 1)
    ar:KeyOnly("Buy now key", Settings.Armor, "BuyKey")
    ar:Slider("Hide depth under the shop", Settings.Armor, "Depth", 2, 12, 0.5, " studs")
    ar:Slider("Cooldown", Settings.Armor, "Cooldown", 2, 60, 1, " s")
    ar:TextBox("Shop item name contains", Settings.Armor, "Item", "armor")
    ar:Button("Find armor shops (prints to F9)", function()
        Extras.scanArmor(Extras.armorReport)
    end)
    ar:Button("Buy armor now", function() Extras.buyArmor() end)
    ar:Label("The character is moved under the armor shop for a fraction of a second, clicks it and goes back to where it was. It needs a shop object with a ClickDetector whose name contains the text above, and an executor with fireclickdetector. The armor value is read from BodyEffects.Armor. Nothing here is guaranteed for every game: use Find armor shops first.")

    local o = tabMisc:Group("Other", "right")
    o:Toggle("Keybind list", Settings.Misc, "ShowBinds")
    o:Toggle("Anti-AFK", Settings.Misc, "AntiAFK")
    o:Button("Rejoin server", function()
        pcall(function() TeleportService:Teleport(game.PlaceId, LocalPlayer) end)
    end)
end

----------------------------------------------------------------------
-- Конфиги (настройки + список Friend / Target)
----------------------------------------------------------------------
local FOLDER = "skeet.hub" -- имя папки осталось старым, чтобы не потерять конфиги
local ConfigUI = { Name = "default", Selected = "" }
local configList = {}

local function sanitize(name)
    name = tostring(name or ""):gsub("[^%w_%- ]", "")
    return (name:gsub("^%s+", ""):gsub("%s+$", ""))
end

-- Автозагрузка: имя конфига лежит в skeet.hub/autoload.txt, пустой файл или его отсутствие = выключено
local AUTOFILE = FOLDER .. "/autoload.txt"
local function writeAuto(name)
    if not hasFS then return end
    pcall(function()
        if not isfolder(FOLDER) then makefolder(FOLDER) end
        writefile(AUTOFILE, name or "")
    end)
end
do
    local name = ""
    if hasFS then
        local ok, v = pcall(function() return isfile(AUTOFILE) and readfile(AUTOFILE) or "" end)
        if ok then name = sanitize(v) end
    end
    ConfigUI.Auto = name ~= ""
    if name ~= "" then ConfigUI.Name = name end
end

local function refreshConfigList()
    for i = #configList, 1, -1 do configList[i] = nil end
    if hasFS and isfolder(FOLDER) then
        for _, path in ipairs(listfiles(FOLDER)) do
            local name = tostring(path):match("([^/\\]+)%.json$")
            if name then configList[#configList + 1] = name end
        end
    end
    table.sort(configList)
end

local function snapshot()
    local data = deepCopy(Settings)
    local rel = {}
    for uid, r in pairs(Relations) do rel[tostring(uid)] = r end
    data.__relations = rel
    return data
end

local function saveConfig(name)
    if not hasFS then return false, "Executor has no file support" end
    if name == "" then return false, "Enter a config name" end
    if not isfolder(FOLDER) then makefolder(FOLDER) end
    local ok, err = pcall(function()
        writefile(FOLDER .. "/" .. name .. ".json", HttpService:JSONEncode(snapshot()))
    end)
    if not ok then return false, tostring(err) end
    return true
end

local function loadConfig(name)
    if not hasFS then return false, "Executor has no file support" end
    if name == "" then return false, "Enter a config name" end
    local path = FOLDER .. "/" .. name .. ".json"
    if not isfile(path) then return false, "Config not found" end
    local ok, data = pcall(function() return HttpService:JSONDecode(readfile(path)) end)
    if not ok or type(data) ~= "table" then return false, "Config is corrupted" end
    merge(Settings, data)
    if type(data.__relations) == "table" then
        for uid, r in pairs(data.__relations) do
            local n = tonumber(uid)
            if n and (r == "Friend" or r == "Target") then Relations[n] = r end
        end
    end
    UI.reskin()
    onRosterChanged()
    return true
end

local function deleteConfig(name)
    if not hasFS or type(delfile) ~= "function" then return false, "Delete is not supported" end
    local path = FOLDER .. "/" .. name .. ".json"
    if not isfile(path) then return false, "Config not found" end
    local ok, err = pcall(delfile, path)
    if not ok then return false, tostring(err) end
    return true
end

----------------------------------------------------------------------
-- Вкладка CONFIG
----------------------------------------------------------------------
local tabConfig = addTab("Config")
;(function()
    local dirty = UI.markDirty
    local function now() UI.reskin() end

    local menu = tabConfig:Group("Menu", "left")
    menu:KeyOnly("Menu key", Settings.Misc, "MenuKey")
    menu:KeyOnly("Panic key (hide everything)", Settings.Misc, "PanicKey")
    menu:Button("Panic now (hide everything)", function() UI.setPanic(true) end)
    menu:Label("Panic hides the menu, keystrokes, images, ESP, circles, effects and the custom cursor at once. Press the Panic key again to bring them back. It cannot hide anything from a screen recorder that is already running: press it before you start sharing your screen.")
    menu:Slider("Text vertical offset", Settings.Misc, "TextLift", -3, 4, 1, " px", applyTextLift)
    menu:Dropdown("Font", Settings.Theme, "Font", UI.fonts, now)
    menu:Slider("Menu scale", Settings.Theme, "Scale", 70, 150, 5, "%", dirty)
    menu:Dropdown("Top line", Settings.Theme, "TopLine", UI.topLines, now)
    menu:Slider("Panel transparency", Settings.Theme, "PanelAlpha", 0, 0.6, 0.05, "", dirty)
    menu:Toggle("Small open button on the left (phone)", Settings.Theme, "OpenButton", now)
    menu:Button("Reset menu size", function()
        Settings.Theme.WinW, Settings.Theme.WinH = Defaults.Theme.WinW, Defaults.Theme.WinH
        UI.reskin()
    end)
    menu:Label("Resize the menu by dragging the dotted corner at its bottom right.")

    local accents = {
        Orange = "#F26A13", Green = "#9FCA2B", Pink = "#FF5FD2", Purple = "#A66BFF", Blue = "#4DA3FF",
        Red = "#FF5050", White = "#E6E6E6",
    }
    local accentNames = { "Orange", "Green", "Pink", "Purple", "Blue", "Red", "White" }
    local colors = tabConfig:Group("Menu colors", "right")
    local quick = { Accent = "Orange" }
    colors:Dropdown("Quick accent", quick, "Accent", accentNames, function(v)
        Settings.Theme.Accent = accents[v]
        UI.reskin()
    end)
    for _, k in ipairs(UI.colorKeys) do
        colors:Color(UI.colorLabels[k], Settings.Theme, k, Defaults.Theme[k], dirty)
    end
    colors:Button("Reset all menu colors", function()
        for _, k in ipairs(UI.colorKeys) do Settings.Theme[k] = Defaults.Theme[k] end
        UI.reskin()
    end)
    colors:Label("Click a color box to open the picker: drag in the square and on the hue bar, type a hex code or pick a quick color.")

    local ph = tabConfig:Group("Menu photo", "right")
    ph:Dropdown("Photo", Settings.Theme, "PhotoMode", { "Off", "Avatar", "Custom" })
    ph:TextBox("Custom: file, link or asset id", Settings.Theme, "PhotoSource", "me.png")
    ph:Button("Reload photo", function()
        UI.imageCache = {}
        UI.refreshPhoto()
    end)
    ph:Label("Avatar shows your Roblox head. Custom takes a png / jpg from the executor's workspace (also skeet.hub/ and skeet.hub/images/), a direct link, or a Roblox asset id.")

    local cu = tabConfig:Group("Cursor", "right")
    cu:Toggle("Custom cursor while the menu is open", Settings.Theme, "Cursor"):Color(Settings.Theme, "CursorColor")

    local cfgGroup = tabConfig:Group("Presets", "left")
    local statusLabel = cfgGroup:Label("", Theme.Dim)
    local function setStatus(text, good)
        statusLabel.Text = text
        statusLabel.TextColor3 = good and Theme.Accent or Theme.Bad
    end
    cfgGroup:TextBox("Config name", ConfigUI, "Name", "default")
    cfgGroup:Dropdown("Saved configs", ConfigUI, "Selected", configList, function(v)
        ConfigUI.Name = v
        syncUI()
    end)
    cfgGroup:Toggle("Load this config on start", ConfigUI, "Auto", function(on)
        local name = sanitize(ConfigUI.Name)
        if not on then
            writeAuto("")
            setStatus("Auto load is off", true)
            return
        end
        local function fail(msg)
            ConfigUI.Auto = false
            syncUI()
            setStatus(msg, false)
        end
        if name == "" then return fail("Enter a config name first") end
        -- конфига ещё нет: сохраняем текущие настройки под этим именем, чтобы было что загружать
        if not (hasFS and isfile(FOLDER .. "/" .. name .. ".json")) then
            local ok, err = saveConfig(name)
            if not ok then return fail(err) end
            refreshConfigList()
        end
        writeAuto(name)
        setStatus("Auto load on start: " .. name, true)
    end)
    cfgGroup:Button("Save", function()
        local name = sanitize(ConfigUI.Name)
        local ok, err = saveConfig(name)
        if ok then
            refreshConfigList()
            if ConfigUI.Auto then writeAuto(name) end
            setStatus("Saved: " .. name, true)
        else
            setStatus(err, false)
        end
    end)
    cfgGroup:Button("Load", function()
        local name = sanitize(ConfigUI.Name)
        local ok, err = loadConfig(name)
        if ok and ConfigUI.Auto then writeAuto(name) end
        setStatus(ok and ("Loaded: " .. name) or err, ok)
    end)
    cfgGroup:Button("Delete", function()
        local name = sanitize(ConfigUI.Name)
        local ok, err = deleteConfig(name)
        if ok then
            refreshConfigList()
            ConfigUI.Selected = ""
            syncUI()
            setStatus("Deleted: " .. name, true)
        else
            setStatus(err, false)
        end
    end)
    cfgGroup:Button("Refresh list", function()
        refreshConfigList()
        setStatus("Found configs: " .. #configList, true)
    end)
    cfgGroup:Button("Reset all to defaults", function()
        merge(Settings, Defaults)
        UI.reskin()
        setStatus("Settings reset", true)
    end)

    local info = tabConfig:Group("Info", "left")
    local function yn(v) return v and "yes" or "no" end
    info:Label(string.format(
        "Drawing API: %s\nhookmetamethod (silent aim): %s\nClicks (mouse1click / VIM): %s\nFile functions (configs, images): %s\nfireclickdetector (auto armor): %s",
        yn(hasDrawing), yn(hasHook), yn(hasClick), yn(hasFS), yn(type(fireclickdetector) == "function")
    ), Theme.Text)
    info:Label(env.NAG_SESSION
        and string.format("Licensed to: %s (%s)", tostring(env.NAG_SESSION.name), tostring(env.NAG_SESSION.role))
        or "Build: test, without whitelist", Theme.Text)
    info:Label("Click a bind to set its key. The small gear next to it (or a right click) opens the list: Hold, Toggle or Always.")
    info:Button("Unload script", function()
        if env.SkeetHubUnload then env.SkeetHubUnload() end
    end)
end)()

refreshConfigList()
UI.reskin()
selectTab(tabAim)

-- Автозагрузка конфига при запуске
if ConfigUI.Auto then
    local name = sanitize(ConfigUI.Name)
    local ok, err = loadConfig(name)
    notify(ok and ("Config loaded: " .. name) or ("Auto load failed: " .. tostring(err)))
end

----------------------------------------------------------------------
-- Panic: мгновенно прячет меню, HUD и всё на Drawing. Повторный вызов возвращает.
-- Меню после Panic остаётся закрытым (открыть клавишей меню).
----------------------------------------------------------------------
function UI.setPanic(on)
    on = on and true or false
    if Panic.on == on then return end
    Panic.on = on
    if on then
        pcall(UI.closePopup)
        window.Visible = false
        pcall(Panic.hideDrawings)
    end
    for _, g in ipairs(UI.guis) do
        pcall(function() g.Enabled = not on end)
    end
end

----------------------------------------------------------------------
-- Горячие клавиши: переключатели биндов и меню
----------------------------------------------------------------------
-- Быстрый вайтлист: игрок под курсором переключается Friend <-> Target
local function quickRelation()
    local plr
    local target = Mouse.Target
    if target then
        local _, p = ownerModel(target)
        plr = p
    end
    if not plr then
        -- курсор рядом с игроком, но не на его части: берём ближайшего в радиусе 80 px
        local origin = getAimOrigin()
        local best = 80
        for _, p in ipairs(Players:GetPlayers()) do
            local char = p ~= LocalPlayer and p.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if root then
                local v, onScreen = Camera:WorldToViewportPoint(root.Position)
                if onScreen then
                    local d = (Vector2.new(v.X, v.Y) - origin).Magnitude
                    if d < best then
                        best, plr = d, p
                    end
                end
            end
        end
    end
    if not plr or plr == LocalPlayer then
        notify("Quick whitelist: no player under the cursor")
        return
    end
    local newRel = (relationOf(plr) == "Friend") and "Target" or "Friend"
    Relations[plr.UserId] = newRel
    notify(plr.DisplayName .. " -> " .. string.upper(newRel))
    onRosterChanged()
end

track(UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe or Unloaded or listeningBind then return end

    -- Panic: прячет всё и возвращает обратно той же клавишей
    if Settings.Misc.PanicKey ~= "None" and inputMatches(input, Settings.Misc.PanicKey) then
        UI.setPanic(not Panic.on)
        return
    end

    if inputMatches(input, Settings.Roster.QuickKey) then quickRelation() end

    for _, b in ipairs(BindList) do
        local cfg = Settings[b[2]]
        if cfg.Mode == "Toggle" and inputMatches(input, cfg.Key) then
            ToggleState[b[2]] = not ToggleState[b[2]]
        end
    end

    if input.UserInputType == Enum.UserInputType.Keyboard and not Panic.on
        and input.KeyCode.Name == Settings.Misc.MenuKey then
        window.Visible = not window.Visible
    end
end))

----------------------------------------------------------------------
-- Выгрузка
----------------------------------------------------------------------
local function unload()
    if Unloaded then return end
    Unloaded = true

    -- возвращаем всё, что меняли
    Settings.Move.SpeedOn = false
    Settings.Move.JumpOn = false
    Settings.Fly.Enabled = false
    Settings.Visuals.SelfGlow = false
    Settings.Visuals.Aura = false
    Settings.Visuals.Halo = false
    Settings.Visuals.Trail = false
    Settings.World.Fullbright = false
    Settings.World.NoFog = false
    Settings.World.TimeOn = false
    Settings.World.Stars = false
    Settings.World.Bloom = false
    Settings.World.Tint = false
    Settings.Misc.FOVOn = false
    pcall(updateMove)
    pcall(updateWorld)
    pcall(applyCameraFOV)
    pcall(stopFly)
    pcall(function() updateSelfVisuals(0) end)
    pcall(function() RunService:UnbindFromRenderStep(AIM_BIND) end)

    for _, c in ipairs(connections) do
        pcall(function() c:Disconnect() end)
    end
    for plr in pairs(ESPObjects) do removeESP(plr) end
    if fovAim then killDrawing(fovAim) end
    if fovSilent then killDrawing(fovSilent) end
    if targetLine then killDrawing(targetLine) end
    if targetDot then killDrawing(targetDot) end
    for _, l in ipairs(crossLines) do killDrawing(l) end
    SilentAim.clear()
    pcall(Spectate.stop)
    pcall(AimView.clear)
    pcall(FX.clear)
    for _, f in ipairs(UI.cleanup) do pcall(f) end
    screenGui:Destroy()
    env.SkeetHubUnload = nil
end
env.SkeetHubUnload = unload
