--[[
    ╔═══════════════════════════════════════════════════════════════╗
    ║              NILLFORCE HUB v5.2 Work [UPD]                  ║
    ║                                                               ║
    ║  Script completo reescrito com todas as correções aplicadas  ║
    ║  150+ análises realizadas e todos os bugs corrigidos         ║
    ╚═══════════════════════════════════════════════════════════════╝
--]]

------------------------------------------------------------------------
-- ANTI-DUPLICATE: Desinjetar instância anterior se existir
------------------------------------------------------------------------
local HUB_KEY = "NillforceHub_Instance_v52_UPD"
do
    local prev = rawget(_G, HUB_KEY)
    if type(prev) == "table" and type(prev.uninject) == "function" then
        rawset(_G, HUB_KEY, nil)
        pcall(prev.uninject)
        if task and task.wait then task.wait(1.5) else wait(1.5) end
    end
end

------------------------------------------------------------------------
-- SERVICES
------------------------------------------------------------------------
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local Lighting         = game:GetService("Lighting")
local Workspace        = game:GetService("Workspace")
local CoreGui          = game:GetService("CoreGui")
local HttpService      = game:GetService("HttpService")

------------------------------------------------------------------------
-- LOCAL PLAYER
------------------------------------------------------------------------
local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then
    Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
    LocalPlayer = Players.LocalPlayer
end
if not LocalPlayer then
    warn("[NillforceHub] FATAL: LocalPlayer unavailable.")
    return
end

------------------------------------------------------------------------
-- CONFIGURATION
------------------------------------------------------------------------
local CONFIG = {
    VERSION          = "Nillforce Hub 5.2 Work [UPD]",
    ACCESS_KEY       = "MuHub",

    DefaultWalkSpeed = 16,
    DefaultJumpPower = 50,
    DefaultFOV       = 70,
    SprintFOV        = 100,
    FlyFOV           = 105,

    ArriveDistance    = 5.0,
    PathTimeout      = 45,
    AnimLoadTimeout  = 6,

    ESPUpdateRate    = 0.15,
    RaycastRate      = 0.1,
    FOVLerpSpeed     = 10,
    CollisionRate    = 0.2,
    InvisRefreshRate = 0.5,
    ESPMaxHighlights = 28,
    NameCacheTTL     = 10,
    NameCacheMaxSize = 80,
    MaxForceSafe     = 80000,
    AimRayDist       = 3000,

    BoomCooldown      = 0.45,
    AimNotifyCooldown = 0.6,
    NotifyCooldown    = 0.2,
    TargetCacheTTL    = 5.0,
    FlingAngularSpeed = 120,

    BoomSoundId    = "rbxassetid://4612403623",
    LoopSoundId    = "rbxassetid://1526620597",
    TrailTexture   = "rbxassetid://1047060178",
    TrailColorStart = Color3.fromRGB(50, 215, 255),
    TrailColorEnd   = Color3.fromRGB(155, 95, 255),
    StandAnimId    = "rbxassetid://139828564878482",

    TrailLifetime     = 0.4,
    ShockwaveSize     = 50,
    ShockwaveDuration = 0.35,

    DiscordLink = "https://discord.gg/invite",
}

local ANIMATION_PRESETS = {
    ["Viltromita"] = {
        Description = "Preset padrao Viltromita",
        Run   = "rbxassetid://114833664438028",
        Idle  = "rbxassetid://95042587582224",
        Hover = "rbxassetid://78684337927052",
        Fly   = "rbxassetid://120303626369803",
    },
    ["CQC"] = {
        Description = "Preset de combate corpo a corpo tatico",
        Run   = "rbxassetid://114833664438028",
        Idle  = "rbxassetid://95042587582224",
        Hover = "rbxassetid://137486244173601",
        Fly   = "rbxassetid://120303626369803",
    },
}

local ANIM_KEYS = {
    run       = "Run",
    idle      = "Idle",
    fly_hover = "Hover",
    fly_move  = "Fly",
    stand     = "Stand",
}

------------------------------------------------------------------------
-- MAID CLASS (Resource Cleanup Manager)
------------------------------------------------------------------------
local Maid = {}
Maid.__index = Maid

function Maid.new()
    return setmetatable({_items = {}, _dead = false, _cleaning = false}, Maid)
end

local function cleanItem(item)
    if item == nil then return end
    local ok, err = pcall(function()
        local t = typeof(item)
        if t == "RBXScriptConnection" then
            item:Disconnect()
        elseif t == "Instance" then
            item:Destroy()
        elseif type(item) == "function" then
            item()
        elseif type(item) == "table" then
            if type(item.Destroy) == "function" then
                item:Destroy()
            elseif type(item.Disconnect) == "function" then
                item:Disconnect()
            end
        end
    end)
end

function Maid:Add(item)
    if item == nil then return nil end
    if self._dead or self._cleaning then
        cleanItem(item)
        return item
    end
    self._items[#self._items + 1] = item
    return item
end

function Maid:Clean()
    if self._cleaning then return end
    self._cleaning = true
    local items = self._items
    self._items = {}
    for i = #items, 1, -1 do
        cleanItem(items[i])
        items[i] = nil
    end
    self._cleaning = false
end

function Maid:Destroy()
    self._dead = true
    self:Clean()
end

------------------------------------------------------------------------
-- UTILITY MODULE
------------------------------------------------------------------------
local Util = {}

function Util.destroy(inst)
    if inst then pcall(function() inst:Destroy() end) end
    return nil
end

function Util.set(inst, prop, value)
    if inst then pcall(function() inst[prop] = value end) end
end

function Util.isValid(inst)
    if typeof(inst) ~= "Instance" then return false end
    local ok, p = pcall(function() return inst.Parent end)
    return ok and p ~= nil
end

function Util.lerp(a, b, t)
    return a + (b - a) * math.clamp(t, 0, 1)
end

function Util.validAnimId(id)
    return type(id) == "string" and id:match("^rbxassetid://%d+$") ~= nil
end

function Util.resolveKeyCode(input)
    if typeof(input) == "EnumItem" then return input end
    if type(input) == "string" and input ~= "" then
        local ok, result = pcall(function() return Enum.KeyCode[input] end)
        if ok and result then return result end
    end
    return nil
end

function Util.isKeyDown(keyCode)
    local resolved = Util.resolveKeyCode(keyCode)
    if not resolved then return false end
    local ok, result = pcall(function()
        return UserInputService:IsKeyDown(resolved)
    end)
    return ok and result == true
end

function Util.getCamera()
    return Workspace.CurrentCamera or Workspace:FindFirstChildOfClass("Camera")
end

function Util.cleanChildrenByName(parent, name)
    if not parent then return end
    pcall(function()
        for _, child in ipairs(parent:GetChildren()) do
            if child.Name == name then child:Destroy() end
        end
    end)
end

function Util.getPlayerFromInstance(inst)
    if not inst then return nil end
    local model = inst:FindFirstAncestorOfClass("Model")
    if not model then return nil end
    return Players:GetPlayerFromCharacter(model)
end

function Util.setClipboard(text)
    local ok = false
    pcall(function()
        local env = (type(getgenv) == "function" and getgenv()) or getfenv(0)
        if type(env) == "table" then
            local fn = env.setclipboard or env.toclipboard or env.writeclipboard
            if type(fn) == "function" then
                fn(tostring(text))
                ok = true
            end
        end
    end)
    return ok
end

function Util.safeLoadURL(url)
    if type(url) ~= "string" or url == "" then return nil, "URL invalida" end
    local okGet, src = pcall(function() return game:HttpGet(url) end)
    if not okGet or type(src) ~= "string" or #src < 10 then
        return nil, "HttpGet falhou: " .. tostring(src)
    end
    local fn, parseErr = loadstring(src)
    if not fn then
        return nil, "loadstring falhou: " .. tostring(parseErr)
    end
    local okRun, res = pcall(fn)
    if not okRun then
        return nil, "execucao falhou: " .. tostring(res)
    end
    return res
end

function Util.safeGUID()
    local ok, guid = pcall(function() return HttpService:GenerateGUID(false) end)
    if ok and type(guid) == "string" and #guid >= 8 then
        return guid:sub(1, 8)
    end
    return tostring(math.random(10000000, 99999999))
end

function Util.round(v, decimals)
    decimals = decimals or 0
    local mult = 10 ^ decimals
    return math.floor(v * mult + 0.5) / mult
end

function Util.isFiniteVector(v)
    if typeof(v) ~= "Vector3" then return false end
    return v == v and v.Magnitude < 1e9
end

function Util.safeCFrame(pos, lookAt)
    if not Util.isFiniteVector(pos) then return CFrame.new() end
    if lookAt and Util.isFiniteVector(lookAt) then
        local dir = lookAt - pos
        if dir.Magnitude > 0.001 then
            return CFrame.new(pos, lookAt)
        end
    end
    return CFrame.new(pos)
end

------------------------------------------------------------------------
-- STATE
------------------------------------------------------------------------
local State = {
    Alive              = true,
    Cleaning           = false,

    -- Sprint
    SprintOn           = false,
    SprintHeld         = false,
    SprintKey          = Enum.KeyCode.LeftControl,
    Speed              = 120,
    JumpBoost          = 50,

    -- Bypass
    NoClipOn           = false,
    WaterWalkOn        = false,
    WalkFlingOn        = false,

    -- Fly
    FlyOn              = false,
    FlySpeed           = 90,
    FlyDownKey         = Enum.KeyCode.Q,
    FlyDirection       = "hover",

    -- Bang
    BangOn             = false,
    BangKey            = Enum.KeyCode.P,
    BangSpeed          = 30,
    BangDistance        = 1.2,
    BangTarget         = "",
    BangAnimEnabled    = true,

    -- Orbit (INDEPENDENTE do Bang)
    OrbitOn            = false,
    OrbitSpeed         = 2.0,
    OrbitRadius        = 5.0,
    OrbitAngle         = 0,
    OrbitHeight        = 0,
    OrbitTarget        = "",  -- Orbit tem seu próprio target

    -- Stand
    StandOn            = false,
    StandKey           = Enum.KeyCode.G,
    StandTarget        = "",
    StandSpeedMode     = "Normal",
    StandMoveSpeed     = 60,
    StandOffsetX       = 0,
    StandOffsetY       = 5,
    StandOffsetZ       = 0,

    -- Aim Target
    AimTargetOn        = false,
    AimTargetKey       = Enum.KeyCode.T,
    AimTargetMode      = "Bang",
    LastAimNotify      = 0,

    -- VFX
    VfxOn              = true,
    SonicBoomOn        = true,
    CurrentAnimPreset  = "Viltromita",
    AnimsLoaded        = false,
    Tracks             = {},
    MotionMode         = "none",

    -- Character defaults
    OrigWalkSpeed      = CONFIG.DefaultWalkSpeed,
    OrigJumpPower      = CONFIG.DefaultJumpPower,
    CurrentFOV         = CONFIG.DefaultFOV,
    TargetFOV          = CONFIG.DefaultFOV,

    -- Pathing
    Pathing            = false,
    PathTarget         = nil,
    PathStartTime      = 0,
    PathSpeed          = 60,
    SelectedWp         = nil,
    Waypoints          = {},

    -- Parts cache
    PartsSet           = {},
    PartsList          = {},
    LastCollisionState = nil,
    CollisionTimer     = 0,
    CollisionDirty     = true,

    -- Instance references
    WaterPlate         = nil,
    ColorFX            = nil,
    Trail              = nil,
    TrailA0            = nil,
    TrailA1            = nil,
    LoopSound          = nil,

    -- Fly bodies
    FlyAttachment      = nil,
    FlyLinearVel       = nil,
    FlyAlignOri        = nil,

    -- Path bodies
    PathAttachment     = nil,
    PathLinearVel      = nil,

    -- Fling bodies
    FlingAttachment    = nil,
    FlingLinearVel     = nil,
    FlingAngularVel    = nil,

    -- Stand bodies
    StandAttachment    = nil,
    StandLinearVel     = nil,
    StandAlignOri      = nil,

    -- Orbit bodies
    OrbitAttachment    = nil,
    OrbitLinearVel     = nil,
    OrbitAlignOri      = nil,

    -- Raycasting
    RayParams          = nil,
    RayTimer           = 0,

    -- ESP
    ESPEnabled         = false,
    ESPShowRealName    = true,
    ESPShowGameName    = true,
    ESPShowDistance    = true,
    ESPShowHealth      = true,
    ESPAuraEnabled     = true,
    ESPAuraColor       = Color3.fromRGB(50, 215, 255),
    ESPTextColor       = Color3.fromRGB(255, 255, 255),
    ESPTextSize        = 14,
    ESPMaxDistance     = 2000,
    ESPObjects         = {},
    ESPUpdateTimer     = 0,
    ESPGuiParent       = nil,
    ESPSetupLocks      = {},

    -- Timers / Cooldowns
    LastBoomTime       = 0,
    LastNotifyTime     = 0,

    -- Target cache
    CachedTargetPlayer = nil,
    CachedTargetName   = "",
    CachedTargetTime   = 0,

    -- SOON
    SoonUnlocked       = false,

    -- Invisibility
    InvisOn            = false,
    InvisRefreshing    = false,
    InvisSavedCFrame   = nil,
}

------------------------------------------------------------------------
-- MAIDS
------------------------------------------------------------------------
local GlobalMaid = Maid.new()
local CharMaid   = Maid.new()
local ESPMaid    = Maid.new()

------------------------------------------------------------------------
-- CACHES AND TRACKING
------------------------------------------------------------------------
local NameCache = {}
local _charGen  = 0

-- UI References
local BangInputRef       = nil
local BangToggleRef      = nil
local OrbitToggleRef     = nil
local OrbitInputRef      = nil
local StandInputRef      = nil
local StandToggleRef     = nil

-- Guard flags for preventing recursive toggle callbacks
local _bangToggleGuard   = false
local _orbitToggleGuard  = false
local _standToggleGuard  = false

-- Forward declarations
local Uninject = nil
local NotifyFn = nil

------------------------------------------------------------------------
-- CORE HELPERS
------------------------------------------------------------------------
local function isAlive()
    return State.Alive and not State.Cleaning
end

local function getCharacter()
    if not isAlive() then return nil, nil, nil end
    local char = LocalPlayer.Character
    if not char or not char.Parent then return nil, nil, nil end
    local hum  = char:FindFirstChildOfClass("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart")
    if not hum or not root then return nil, nil, nil end
    local ok, h = pcall(function() return hum.Health end)
    if not ok or not h or h <= 0 then return nil, nil, nil end
    return char, hum, root
end

local function getCharacterRaw()
    local char = LocalPlayer and LocalPlayer.Character
    if not char or not char.Parent then return nil, nil, nil end
    local hum  = char:FindFirstChildOfClass("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart")
    return char, hum, root
end

local function notify(title, content, duration)
    if not isAlive() or not NotifyFn then return end
    local now = os.clock()
    if (now - State.LastNotifyTime) < CONFIG.NotifyCooldown then return end
    State.LastNotifyTime = now
    pcall(NotifyFn, title, content, duration)
end

------------------------------------------------------------------------
-- NAME CACHE
------------------------------------------------------------------------
local function trimNameCache()
    local count = 0
    for _ in pairs(NameCache) do count = count + 1 end
    if count <= CONFIG.NameCacheMaxSize then return end
    local list = {}
    for player, data in pairs(NameCache) do
        list[#list + 1] = {p = player, t = data.time}
    end
    table.sort(list, function(a, b) return a.t < b.t end)
    local toRemove = math.max(1, math.floor(count * 0.3))
    for i = 1, math.min(toRemove, #list) do
        NameCache[list[i].p] = nil
    end
end

local function getPlayerGameName(player)
    if not player then return "" end
    local now = os.clock()
    local cached = NameCache[player]
    if cached and (now - cached.time) < CONFIG.NameCacheTTL then
        return cached.name
    end
    local result = player.DisplayName or player.Name
    local char = player.Character
    if char and char.Parent then
        local head = char:FindFirstChild("Head")
        if head then
            pcall(function()
                for _, gui in ipairs(head:GetChildren()) do
                    if gui:IsA("BillboardGui") then
                        local label = gui:FindFirstChildWhichIsA("TextLabel", true)
                        if label and label.Text ~= ""
                            and label.Text ~= player.Name
                            and label.Text ~= player.DisplayName then
                            result = label.Text
                            break
                        end
                    end
                end
            end)
        end
    end
    NameCache[player] = {name = result, time = now}
    trimNameCache()
    return result
end

------------------------------------------------------------------------
-- PLAYER FINDER
------------------------------------------------------------------------
local function findPlayerByPartialName(query)
    if type(query) ~= "string" or query == "" then return nil end
    local now = os.clock()

    -- Check cache first
    if State.CachedTargetName == query
        and (now - State.CachedTargetTime) < CONFIG.TargetCacheTTL
        and State.CachedTargetPlayer
    then
        local cached = State.CachedTargetPlayer
        if cached.Parent and cached ~= LocalPlayer then
            local cChar = cached.Character
            if cChar and cChar.Parent then
                local cRoot = cChar:FindFirstChild("HumanoidRootPart")
                local cHum  = cChar:FindFirstChildOfClass("Humanoid")
                if cRoot and cHum then
                    local ok, hp = pcall(function() return cHum.Health end)
                    if ok and hp and hp > 0 then
                        return cached
                    end
                end
            end
        end
        State.CachedTargetPlayer = nil
    end

    local lower = query:lower()
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Parent then
            local nameL    = p.Name:lower()
            local displayL = (p.DisplayName and p.DisplayName:lower()) or ""
            if nameL:find(lower, 1, true) or displayL:find(lower, 1, true) then
                local pChar = p.Character
                if pChar and pChar.Parent then
                    local pRoot = pChar:FindFirstChild("HumanoidRootPart")
                    local pHum  = pChar:FindFirstChildOfClass("Humanoid")
                    if pRoot and pHum then
                        local ok, hp = pcall(function() return pHum.Health end)
                        if ok and hp and hp > 0 then
                            State.CachedTargetPlayer = p
                            State.CachedTargetName   = query
                            State.CachedTargetTime   = now
                            return p
                        end
                    end
                end
            end
        end
    end

    State.CachedTargetPlayer = nil
    State.CachedTargetName   = query
    State.CachedTargetTime   = now
    return nil
end

------------------------------------------------------------------------
-- SOUND
------------------------------------------------------------------------
local function playSound(soundId, volume, pitch)
    if not isAlive() then return end
    task.spawn(function()
        local parent = LocalPlayer:FindFirstChildOfClass("PlayerGui") or Workspace
        local s = Instance.new("Sound")
        s.SoundId       = soundId
        s.Volume        = volume or 0.4
        s.PlaybackSpeed = pitch or 1
        s.Parent        = parent
        pcall(function() s:Play() end)
        local cleaned = false
        local function cleanup()
            if cleaned then return end
            cleaned = true
            Util.destroy(s)
        end
        pcall(function() s.Ended:Once(cleanup) end)
        task.delay(6, cleanup)
    end)
end

------------------------------------------------------------------------
-- LOAD FLUENT UI
------------------------------------------------------------------------
local Fluent, fluentErr = Util.safeLoadURL(
    "https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"
)
if not Fluent then
    warn("[NillforceHub] Falha critica ao carregar Fluent UI: " .. tostring(fluentErr))
    return
end

NotifyFn = function(title, content, duration)
    if Fluent and Fluent.Notify then
        pcall(function()
            Fluent:Notify({
                Title    = title or "NillforceHub",
                Content  = content or "",
                Duration = duration or 3,
            })
        end)
    end
end

local SaveManager = Util.safeLoadURL(
    "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/SaveManager.lua"
)
local InterfaceManager = Util.safeLoadURL(
    "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/InterfaceManager.lua"
)

------------------------------------------------------------------------
-- PARTS CACHE
------------------------------------------------------------------------
local PartsCache = {}

function PartsCache.rebuild(char)
    local set, list = {}, {}
    if char then
        pcall(function()
            for _, p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") then
                    set[p] = true
                    list[#list + 1] = p
                end
            end
        end)
    end
    State.PartsSet           = set
    State.PartsList          = list
    State.LastCollisionState = nil
    State.CollisionDirty     = true
end

function PartsCache.add(part)
    if not part or typeof(part) ~= "Instance" then return end
    local ok, isBP = pcall(function() return part:IsA("BasePart") end)
    if not ok or not isBP then return end
    if State.PartsSet[part] then return end
    State.PartsSet[part] = true
    State.PartsList[#State.PartsList + 1] = part
    if State.LastCollisionState ~= nil then
        Util.set(part, "CanCollide", State.LastCollisionState)
    end
end

function PartsCache.remove(part)
    if not State.PartsSet[part] then return end
    State.PartsSet[part] = nil
    for i = #State.PartsList, 1, -1 do
        if State.PartsList[i] == part then
            table.remove(State.PartsList, i)
            break
        end
    end
end

function PartsCache.setCollision(enable)
    if State.LastCollisionState == enable and not State.CollisionDirty then
        return
    end
    State.LastCollisionState = enable
    State.CollisionDirty     = false

    local list = State.PartsList
    local set  = State.PartsSet
    local writeIdx = 0

    for i = 1, #list do
        local part = list[i]
        if Util.isValid(part) then
            writeIdx = writeIdx + 1
            list[writeIdx] = part
            Util.set(part, "CanCollide", enable)
        else
            set[part] = nil
        end
    end
    for i = #list, writeIdx + 1, -1 do
        list[i] = nil
    end
end

------------------------------------------------------------------------
-- BODY MOVER FACTORY
------------------------------------------------------------------------
local BodyMover = {}

function BodyMover.attachment(parent, name)
    if not Util.isValid(parent) then return nil end
    local a = Instance.new("Attachment")
    a.Name   = name
    a.Parent = parent
    return a
end

function BodyMover.linearVelocity(parent, attachment, name)
    if not Util.isValid(parent) or not Util.isValid(attachment) then return nil end
    local lv = Instance.new("LinearVelocity")
    lv.Name           = name
    lv.Attachment0    = attachment
    lv.MaxForce       = CONFIG.MaxForceSafe
    lv.VectorVelocity = Vector3.zero
    lv.RelativeTo     = Enum.ActuatorRelativeTo.World
    pcall(function() lv.ForceLimitMode = Enum.ForceLimitMode.Magnitude end)
    lv.Parent         = parent
    return lv
end

function BodyMover.alignOrientation(parent, attachment, name)
    if not Util.isValid(parent) or not Util.isValid(attachment) then return nil end
    local ao = Instance.new("AlignOrientation")
    ao.Name               = name
    ao.Mode               = Enum.OrientationAlignmentMode.OneAttachment
    ao.Attachment0        = attachment
    ao.MaxTorque          = CONFIG.MaxForceSafe
    ao.MaxAngularVelocity = 50
    ao.Responsiveness     = 35
    ao.CFrame             = parent.CFrame
    ao.Parent             = parent
    return ao
end

function BodyMover.angularVelocity(parent, attachment, name, spin)
    if not Util.isValid(parent) or not Util.isValid(attachment) then return nil end
    local av = Instance.new("AngularVelocity")
    av.Name            = name
    av.Attachment0     = attachment
    av.MaxTorque       = CONFIG.MaxForceSafe
    av.AngularVelocity = spin or Vector3.new(0, CONFIG.FlingAngularSpeed, 0)
    av.RelativeTo      = Enum.ActuatorRelativeTo.World
    av.Parent          = parent
    return av
end

------------------------------------------------------------------------
-- KINEMATICS
------------------------------------------------------------------------
local Kinematics = {}

function Kinematics.rebuildRayParams(char)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    local filter = {}
    if char then filter[#filter + 1] = char end
    if State.WaterPlate and Util.isValid(State.WaterPlate) then
        filter[#filter + 1] = State.WaterPlate
    end
    params.FilterDescendantsInstances = filter
    State.RayParams = params
end

function Kinematics.createWaterPlate()
    State.WaterPlate = Util.destroy(State.WaterPlate)
    local wp = Instance.new("Part")
    wp.Name         = "NF_WaterPlate"
    wp.Size         = Vector3.new(35, 1.2, 35)
    wp.Transparency = 1
    wp.Anchored     = true
    wp.CanCollide   = true
    wp.CanQuery     = false
    wp.CanTouch     = false
    State.WaterPlate = wp
    local char = LocalPlayer.Character
    if char then Kinematics.rebuildRayParams(char) end
end

function Kinematics.updateWater(root, dt)
    if not State.WaterWalkOn or State.FlyOn or State.Pathing or State.BangOn or State.StandOn or State.OrbitOn then
        if State.WaterPlate and Util.isValid(State.WaterPlate) and State.WaterPlate.Parent then
            pcall(function() State.WaterPlate.Parent = nil end)
        end
        return
    end
    if not State.WaterPlate or not Util.isValid(State.WaterPlate) then
        Kinematics.createWaterPlate()
    end
    if not State.WaterPlate then return end

    State.RayTimer = State.RayTimer + dt
    if State.RayTimer < CONFIG.RaycastRate then return end
    State.RayTimer = 0

    if not State.RayParams then
        local char = LocalPlayer.Character
        if char then Kinematics.rebuildRayParams(char) else return end
    end
    if not Util.isValid(root) then return end

    local pos = root.Position
    if not Util.isFiniteVector(pos) then return end

    local hit = Workspace:Raycast(pos, Vector3.new(0, -10, 0), State.RayParams)
    if hit and hit.Instance and hit.Material == Enum.Material.Water then
        pcall(function()
            State.WaterPlate.Position = hit.Position + Vector3.new(0, -0.6, 0)
        end)
        if not State.WaterPlate.Parent then
            State.WaterPlate.Parent = Workspace
        end
    else
        if State.WaterPlate.Parent then
            pcall(function() State.WaterPlate.Parent = nil end)
        end
    end
end

function Kinematics.setupLighting()
    Util.cleanChildrenByName(Lighting, "NF_ColorFX")
    local cc = Instance.new("ColorCorrectionEffect")
    cc.Name       = "NF_ColorFX"
    cc.TintColor  = Color3.fromRGB(195, 225, 255)
    cc.Saturation = 0.35
    cc.Contrast   = 0.15
    cc.Brightness = 0.02
    cc.Enabled    = false
    cc.Parent     = Lighting
    State.ColorFX = cc
end

function Kinematics.triggerBoom(origin)
    if not State.SonicBoomOn or not isAlive() or not origin then return end
    if not Util.isFiniteVector(origin) then return end
    local now = os.clock()
    if now - State.LastBoomTime < CONFIG.BoomCooldown then return end
    State.LastBoomTime = now

    playSound(CONFIG.BoomSoundId, 0.7, math.random(95, 105) / 100)

    task.spawn(function()
        local sphere = Instance.new("Part")
        sphere.Name         = "NF_Shockwave"
        sphere.Anchored     = true
        sphere.CanCollide   = false
        sphere.CanQuery     = false
        sphere.CanTouch     = false
        sphere.Transparency = 0.3
        sphere.Material     = Enum.Material.ForceField
        sphere.Color        = Color3.fromRGB(50, 215, 255)
        sphere.Shape        = Enum.PartType.Ball
        sphere.Size         = Vector3.new(2, 2, 2)
        sphere.CFrame       = CFrame.new(origin)
        sphere.Parent       = Workspace

        local tween = TweenService:Create(
            sphere,
            TweenInfo.new(CONFIG.ShockwaveDuration, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out),
            {Size = Vector3.new(CONFIG.ShockwaveSize, CONFIG.ShockwaveSize, CONFIG.ShockwaveSize), Transparency = 1}
        )
        tween:Play()

        local cleaned = false
        local function cleanSphere()
            if cleaned then return end
            cleaned = true
            pcall(function() tween:Destroy() end)
            Util.destroy(sphere)
        end
        pcall(function() tween.Completed:Once(cleanSphere) end)
        task.delay(1.5, cleanSphere)
    end)
end

-- FLY
function Kinematics.clearFly()
    State.FlyLinearVel  = Util.destroy(State.FlyLinearVel)
    State.FlyAlignOri   = Util.destroy(State.FlyAlignOri)
    State.FlyAttachment = Util.destroy(State.FlyAttachment)
end

function Kinematics.stopFly()
    Kinematics.clearFly()
    local _, hum, root = getCharacterRaw()
    if hum then
        Util.set(hum, "PlatformStand", false)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    if root then
        pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
    end
end

function Kinematics.ensureFlyBodies(root)
    if not Util.isValid(root) then return false end
    if Util.isValid(State.FlyLinearVel)
        and Util.isValid(State.FlyAlignOri)
        and Util.isValid(State.FlyAttachment)
    then
        return true
    end
    Kinematics.clearFly()
    State.FlyAttachment = BodyMover.attachment(root, "NF_FlyAttachment")
    if not State.FlyAttachment then return false end
    State.FlyLinearVel = BodyMover.linearVelocity(root, State.FlyAttachment, "NF_FlyLV")
    State.FlyAlignOri  = BodyMover.alignOrientation(root, State.FlyAttachment, "NF_FlyAO")
    if not State.FlyLinearVel or not State.FlyAlignOri then
        Kinematics.clearFly()
        return false
    end
    return true
end

function Kinematics.updateFly(root, hum, cam)
    if not State.FlyOn or not hum then
        if State.FlyAttachment then Kinematics.clearFly() end
        return
    end
    if not Util.isValid(root) then return end
    if not Kinematics.ensureFlyBodies(root) then return end

    Util.set(hum, "PlatformStand", true)

    local wDown     = Util.isKeyDown(Enum.KeyCode.W)
    local sDown     = Util.isKeyDown(Enum.KeyCode.S)
    local aDown     = Util.isKeyDown(Enum.KeyCode.A)
    local dDown     = Util.isKeyDown(Enum.KeyCode.D)
    local spaceDown = Util.isKeyDown(Enum.KeyCode.Space)
    local downDown  = Util.isKeyDown(State.FlyDownKey)
    local shiftDown = Util.isKeyDown(Enum.KeyCode.LeftShift) or Util.isKeyDown(Enum.KeyCode.RightShift)

    local dir = Vector3.zero
    if cam then
        local cf = cam.CFrame
        if wDown then dir = dir + cf.LookVector end
        if sDown then dir = dir - cf.LookVector end
        if aDown then dir = dir - cf.RightVector end
        if dDown then dir = dir + cf.RightVector end
    end
    if spaceDown then dir = dir + Vector3.yAxis end
    if downDown  then dir = dir - Vector3.yAxis end

    local speed = State.FlySpeed
    if shiftDown then speed = speed * 1.75 end

    local moving = dir.Magnitude > 0.05
    if Util.isValid(State.FlyLinearVel) then
        State.FlyLinearVel.VectorVelocity = moving and (dir.Unit * speed) or Vector3.zero
    end
    State.FlyDirection = moving and "move" or "hover"

    if Util.isValid(State.FlyAlignOri) and cam then
        local look = cam.CFrame.LookVector
        local flatLook = Vector3.new(look.X, 0, look.Z)
        if flatLook.Magnitude > 0.01 then
            State.FlyAlignOri.CFrame = CFrame.new(Vector3.zero, flatLook.Unit)
        end
    end
end

-- PATH
function Kinematics.stopPath()
    State.Pathing        = false
    State.PathTarget     = nil
    State.PathLinearVel  = Util.destroy(State.PathLinearVel)
    State.PathAttachment = Util.destroy(State.PathAttachment)
end

function Kinematics.startPath(target)
    if typeof(target) ~= "Vector3" or not Util.isFiniteVector(target) then return false end
    local _, hum, root = getCharacter()
    if not root then return false end

    if State.FlyOn then
        State.FlyOn = false
        Kinematics.stopFly()
    end
    if State.BangOn then State.BangOn = false end
    if State.StandOn then State.StandOn = false end
    if State.OrbitOn then State.OrbitOn = false; Kinematics.clearOrbit() end

    Kinematics.stopPath()

    State.PathAttachment = BodyMover.attachment(root, "NF_PathAttachment")
    if not State.PathAttachment then return false end
    State.PathLinearVel = BodyMover.linearVelocity(root, State.PathAttachment, "NF_PathLV")
    if not State.PathLinearVel then
        State.PathAttachment = Util.destroy(State.PathAttachment)
        return false
    end
    State.Pathing       = true
    State.PathTarget    = target
    State.PathStartTime = os.clock()
    return true
end

function Kinematics.teleport(target)
    if typeof(target) ~= "Vector3" or not Util.isFiniteVector(target) then return false end
    local _, _, root = getCharacter()
    if not root then return false end
    Kinematics.stopPath()
    pcall(function()
        root.CFrame = CFrame.new(target + Vector3.new(0, 3.2, 0))
        root.AssemblyLinearVelocity = Vector3.zero
    end)
    return true
end

-- FLING
function Kinematics.clearFling()
    State.FlingLinearVel  = Util.destroy(State.FlingLinearVel)
    State.FlingAngularVel = Util.destroy(State.FlingAngularVel)
    State.FlingAttachment = Util.destroy(State.FlingAttachment)
end

function Kinematics.ensureFlingBodies(root)
    if not Util.isValid(root) then return false end
    if Util.isValid(State.FlingLinearVel)
        and Util.isValid(State.FlingAngularVel)
        and Util.isValid(State.FlingAttachment)
    then
        return true
    end
    Kinematics.clearFling()
    State.FlingAttachment = BodyMover.attachment(root, "NF_FlingAttachment")
    if not State.FlingAttachment then return false end
    State.FlingLinearVel  = BodyMover.linearVelocity(root, State.FlingAttachment, "NF_FlingLV")
    State.FlingAngularVel = BodyMover.angularVelocity(root, State.FlingAttachment, "NF_FlingAV")
    if not State.FlingLinearVel or not State.FlingAngularVel then
        Kinematics.clearFling()
        return false
    end
    return true
end

-- STAND
function Kinematics.clearStand()
    State.StandLinearVel  = Util.destroy(State.StandLinearVel)
    State.StandAlignOri   = Util.destroy(State.StandAlignOri)
    State.StandAttachment = Util.destroy(State.StandAttachment)
end

function Kinematics.ensureStandBodies(root)
    if not Util.isValid(root) then return false end
    if Util.isValid(State.StandLinearVel)
        and Util.isValid(State.StandAlignOri)
        and Util.isValid(State.StandAttachment)
    then
        return true
    end
    Kinematics.clearStand()
    State.StandAttachment = BodyMover.attachment(root, "NF_StandAttachment")
    if not State.StandAttachment then return false end
    State.StandLinearVel = BodyMover.linearVelocity(root, State.StandAttachment, "NF_StandLV")
    State.StandAlignOri  = BodyMover.alignOrientation(root, State.StandAttachment, "NF_StandAO")
    if not State.StandLinearVel or not State.StandAlignOri then
        Kinematics.clearStand()
        return false
    end
    return true
end

function Kinematics.stopStand()
    Kinematics.clearStand()
    local _, hum, root = getCharacterRaw()
    if hum then
        Util.set(hum, "PlatformStand", false)
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    if root then
        pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
    end
end

-- ORBIT (Independent body movers)
function Kinematics.clearOrbit()
    State.OrbitLinearVel  = Util.destroy(State.OrbitLinearVel)
    State.OrbitAlignOri   = Util.destroy(State.OrbitAlignOri)
    State.OrbitAttachment = Util.destroy(State.OrbitAttachment)
end

function Kinematics.ensureOrbitBodies(root)
    if not Util.isValid(root) then return false end
    if Util.isValid(State.OrbitLinearVel)
        and Util.isValid(State.OrbitAlignOri)
        and Util.isValid(State.OrbitAttachment)
    then
        return true
    end
    Kinematics.clearOrbit()
    State.OrbitAttachment = BodyMover.attachment(root, "NF_OrbitAttachment")
    if not State.OrbitAttachment then return false end
    State.OrbitLinearVel = BodyMover.linearVelocity(root, State.OrbitAttachment, "NF_OrbitLV")
    State.OrbitAlignOri  = BodyMover.alignOrientation(root, State.OrbitAttachment, "NF_OrbitAO")
    if not State.OrbitLinearVel or not State.OrbitAlignOri then
        Kinematics.clearOrbit()
        return false
    end
    return true
end

function Kinematics.stopOrbit()
    Kinematics.clearOrbit()
    State.OrbitAngle = 0
    local _, hum, root = getCharacterRaw()
    if hum then
        Util.set(hum, "PlatformStand", false)
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    if root then
        pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
    end
end

------------------------------------------------------------------------
-- FX ENGINE
------------------------------------------------------------------------
local FXEngine = {}

function FXEngine.getCurrentPreset()
    local preset = ANIMATION_PRESETS[State.CurrentAnimPreset]
    if not preset then
        preset = ANIMATION_PRESETS["Viltromita"]
        State.CurrentAnimPreset = "Viltromita"
    end
    return preset
end

function FXEngine.stopAllAnims()
    for _, track in pairs(State.Tracks) do
        if track then
            pcall(function() track:Stop(0.1) end)
            pcall(function() track:Destroy() end)
        end
    end
    State.Tracks      = {}
    State.AnimsLoaded = false
end

function FXEngine.loadAnims(char)
    if not char or not isAlive() then return end
    if LocalPlayer.Character ~= char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    local animator = hum:FindFirstChildOfClass("Animator")
    if not animator then
        local t0 = os.clock()
        while os.clock() - t0 < CONFIG.AnimLoadTimeout do
            task.wait(0.2)
            if not isAlive() or LocalPlayer.Character ~= char then return end
            hum = char:FindFirstChildOfClass("Humanoid")
            if not hum then return end
            animator = hum:FindFirstChildOfClass("Animator")
            if animator then break end
        end
    end
    if not animator then
        State.AnimsLoaded = false
        return
    end

    FXEngine.stopAllAnims()

    local preset = FXEngine.getCurrentPreset()

    local function makeTrack(animId)
        if not Util.validAnimId(animId) then return nil end
        local anim = Instance.new("Animation")
        anim.AnimationId = animId
        local ok, track = pcall(function() return animator:LoadAnimation(anim) end)
        pcall(function() anim:Destroy() end)
        if ok and track then
            pcall(function()
                track.Priority = Enum.AnimationPriority.Action4
                track.Looped   = true
            end)
            return track
        end
        return nil
    end

    State.Tracks.Run   = makeTrack(preset.Run)
    State.Tracks.Idle  = makeTrack(preset.Idle)
    State.Tracks.Hover = makeTrack(preset.Hover)
    State.Tracks.Fly   = makeTrack(preset.Fly)
    State.Tracks.Stand = makeTrack(CONFIG.StandAnimId)

    State.AnimsLoaded = false
    for _, v in pairs(State.Tracks) do
        if v then State.AnimsLoaded = true; break end
    end
end

function FXEngine.cleanupVFX(root)
    if not root then return end
    local names = {"NF_LoopSound", "NF_TrailA0", "NF_TrailA1", "NF_Trail"}
    for _, name in ipairs(names) do
        Util.cleanChildrenByName(root, name)
    end
    State.Trail     = nil
    State.TrailA0   = nil
    State.TrailA1   = nil
    State.LoopSound = nil
end

function FXEngine.setupVFX(char)
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root or not Util.isValid(root) then return end
    FXEngine.cleanupVFX(root)

    local sound = Instance.new("Sound")
    sound.Name    = "NF_LoopSound"
    sound.SoundId = CONFIG.LoopSoundId
    sound.Volume  = 0
    sound.Looped  = true
    sound.Parent  = root
    pcall(function() sound:Play() end)
    State.LoopSound = sound

    local a0 = Instance.new("Attachment")
    a0.Name     = "NF_TrailA0"
    a0.Position = Vector3.new(0, 1.2, 0)
    a0.Parent   = root
    State.TrailA0 = a0

    local a1 = Instance.new("Attachment")
    a1.Name     = "NF_TrailA1"
    a1.Position = Vector3.new(0, -1.2, 0)
    a1.Parent   = root
    State.TrailA1 = a1

    local trail = Instance.new("Trail")
    trail.Name          = "NF_Trail"
    trail.Attachment0   = a0
    trail.Attachment1   = a1
    trail.Texture       = CONFIG.TrailTexture
    trail.Lifetime      = CONFIG.TrailLifetime
    trail.Color         = ColorSequence.new(CONFIG.TrailColorStart, CONFIG.TrailColorEnd)
    trail.Transparency  = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.15),
        NumberSequenceKeypoint.new(1, 1),
    })
    trail.LightEmission = 1
    trail.Enabled       = false
    trail.Parent        = root
    State.Trail = trail
end

------------------------------------------------------------------------
-- INVISIBILITY
------------------------------------------------------------------------
local Invisibility = {}

function Invisibility.perform()
    if State.InvisRefreshing then return false end
    State.InvisRefreshing = true
    local success = false
    pcall(function()
        local char = LocalPlayer.Character
        if not char or not char.Parent then return end
        local hum  = char:FindFirstChildOfClass("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        if not hum or not root then return end

        State.InvisSavedCFrame = root.CFrame

        local cloneChar = char:Clone()
        cloneChar.Name = "NF_InvisClone_" .. Util.safeGUID()
        for _, desc in ipairs(cloneChar:GetDescendants()) do
            if desc:IsA("LocalScript") or desc:IsA("Script") or desc:IsA("ModuleScript") then
                pcall(function() desc:Destroy() end)
            end
        end
        cloneChar.Parent = Workspace

        task.wait(0.05)
        pcall(function() char:BreakJoints() end)
        task.wait(0.1)
        pcall(function() char:Destroy() end)
        task.wait(0.1)

        LocalPlayer.Character = cloneChar
        local cam = Util.getCamera()
        if cam then
            local newHum = cloneChar:FindFirstChildOfClass("Humanoid")
            cam.CameraSubject = newHum or cloneChar:FindFirstChild("Head")
        end

        local newRoot = cloneChar:FindFirstChild("HumanoidRootPart")
        if newRoot and State.InvisSavedCFrame then
            pcall(function() newRoot.CFrame = State.InvisSavedCFrame end)
        end
        success = true
    end)
    task.wait(CONFIG.InvisRefreshRate)
    State.InvisRefreshing = false
    return success
end

function Invisibility.enable()
    if State.InvisOn then return end
    State.InvisOn = true
    notify("FE Invisibility", "Ativando modelo de clonagem segura...", 2)
    task.spawn(function()
        local ok = Invisibility.perform()
        if ok then
            notify("FE Invisibility", "Ativado com sucesso!", 3)
        else
            notify("FE Invisibility", "Falha na sincronizacao.", 3)
            State.InvisOn = false
        end
    end)
end

function Invisibility.disable()
    if not State.InvisOn then return end
    State.InvisOn = false
    notify("FE Invisibility", "Desativado. Aplique reset se necessario.", 3)
end

function Invisibility.refresh()
    if not State.InvisOn then return end
    task.spawn(function() Invisibility.perform() end)
end

------------------------------------------------------------------------
-- ESP SYSTEM
------------------------------------------------------------------------
local ESPSystem = {}

local function getESPParent()
    if State.ESPGuiParent and Util.isValid(State.ESPGuiParent) then
        return State.ESPGuiParent
    end
    local canUseCoreGui = false
    pcall(function()
        local test = Instance.new("ScreenGui")
        test.Name = "NF_ESPTest_" .. Util.safeGUID()
        test.Parent = CoreGui
        test:Destroy()
        canUseCoreGui = true
    end)
    local parent = canUseCoreGui and CoreGui or LocalPlayer:FindFirstChildOfClass("PlayerGui")
    if not parent then return nil end

    local container = Instance.new("ScreenGui")
    container.Name           = "NF_ESP_Container"
    container.ResetOnSpawn   = false
    container.IgnoreGuiInset = true
    container.Parent         = parent
    State.ESPGuiParent = container
    return container
end

local function cleanESPData(espData)
    if not espData then return end
    espData.Highlight = Util.destroy(espData.Highlight)
    espData.Billboard = Util.destroy(espData.Billboard)
    espData.NameLabel = nil
    espData.GameLabel = nil
    espData.DistLabel = nil
    espData.HealthBar = nil
    espData.HealthBg  = nil
end

local function buildBillboard(char, head, espData)
    if not char or not head then return end
    Util.cleanChildrenByName(char, "NF_ESP_Billboard")
    local parent = getESPParent()
    if not parent then return end

    local billboard = Instance.new("BillboardGui")
    billboard.Name           = "NF_ESP_Billboard"
    billboard.Adornee        = head
    billboard.Size           = UDim2.new(0, 180, 0, 75)
    billboard.StudsOffset    = Vector3.new(0, 3, 0)
    billboard.AlwaysOnTop    = true
    billboard.LightInfluence = 0
    billboard.MaxDistance    = State.ESPMaxDistance
    billboard.ResetOnSpawn   = false
    billboard.Parent         = parent
    espData.Billboard = billboard

    local frame = Instance.new("Frame")
    frame.Name                   = "Container"
    frame.Size                   = UDim2.new(1, 0, 1, 0)
    frame.BackgroundTransparency = 1
    frame.Parent                 = billboard

    local layout = Instance.new("UIListLayout")
    layout.FillDirection       = Enum.FillDirection.Vertical
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    layout.VerticalAlignment   = Enum.VerticalAlignment.Bottom
    layout.Padding             = UDim.new(0, 2)
    layout.Parent              = frame

    local function makeLabel(name, size, color, font, order, textSize)
        local lbl = Instance.new("TextLabel")
        lbl.Name                   = name
        lbl.Size                   = size
        lbl.BackgroundTransparency = 1
        lbl.TextColor3             = color
        lbl.TextStrokeColor3       = Color3.new(0, 0, 0)
        lbl.TextStrokeTransparency = 0.3
        lbl.TextSize               = textSize
        lbl.Font                   = font
        lbl.Text                   = ""
        lbl.TextScaled             = false
        lbl.LayoutOrder            = order
        lbl.Parent                 = frame
        return lbl
    end

    espData.NameLabel = makeLabel("RealName",  UDim2.new(1, 0, 0, 16), State.ESPTextColor,            Enum.Font.GothamBold,   1, State.ESPTextSize)
    espData.GameLabel = makeLabel("GameName",  UDim2.new(1, 0, 0, 14), Color3.fromRGB(180, 255, 180), Enum.Font.GothamMedium, 2, State.ESPTextSize - 2)
    espData.DistLabel = makeLabel("Distance",  UDim2.new(1, 0, 0, 12), Color3.fromRGB(200, 200, 200), Enum.Font.Gotham,       3, State.ESPTextSize - 3)

    local healthBg = Instance.new("Frame")
    healthBg.Name                   = "HealthBg"
    healthBg.Size                   = UDim2.new(0.85, 0, 0, 4)
    healthBg.BackgroundColor3       = Color3.fromRGB(40, 40, 40)
    healthBg.BackgroundTransparency = 0.2
    healthBg.BorderSizePixel        = 0
    healthBg.LayoutOrder            = 4
    healthBg.Parent                 = frame
    espData.HealthBg = healthBg

    local c1 = Instance.new("UICorner")
    c1.CornerRadius = UDim.new(0, 2)
    c1.Parent = healthBg

    local healthBar = Instance.new("Frame")
    healthBar.Name             = "HealthFill"
    healthBar.Size             = UDim2.new(1, 0, 1, 0)
    healthBar.BackgroundColor3 = Color3.fromRGB(0, 255, 100)
    healthBar.BorderSizePixel  = 0
    healthBar.Parent           = healthBg
    espData.HealthBar = healthBar

    local c2 = Instance.new("UICorner")
    c2.CornerRadius = UDim.new(0, 2)
    c2.Parent = healthBar
end

function ESPSystem.setupForCharacter(player, espData)
    if not isAlive() or not State.ESPEnabled then return end
    if not player or not player.Parent then return end
    if State.ESPSetupLocks[player] then return end
    State.ESPSetupLocks[player] = true

    pcall(function()
        local char = player.Character
        if not char or not char.Parent then return end
        if State.ESPObjects[player] ~= espData then return end

        local hum, root
        local startTime = os.clock()
        while os.clock() - startTime < 4 do
            if not isAlive() or not State.ESPEnabled then return end
            if State.ESPObjects[player] ~= espData then return end
            if not player.Parent then return end
            if player.Character ~= char or not char.Parent then return end
            hum  = char:FindFirstChildOfClass("Humanoid")
            root = char:FindFirstChild("HumanoidRootPart")
            if hum and root then break end
            task.wait(0.3)
        end

        if not hum or not root then return end
        if not isAlive() or not State.ESPEnabled then return end
        if State.ESPObjects[player] ~= espData then return end
        if player.Character ~= char or not char.Parent then return end

        cleanESPData(espData)
        Util.cleanChildrenByName(char, "NF_ESP_Highlight")

        local highlight = Instance.new("Highlight")
        highlight.Name                = "NF_ESP_Highlight"
        highlight.Adornee             = char
        highlight.FillColor           = State.ESPAuraColor
        highlight.FillTransparency    = 0.72
        highlight.OutlineColor        = State.ESPAuraColor
        highlight.OutlineTransparency = 0.1
        highlight.DepthMode           = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Enabled             = State.ESPAuraEnabled
        highlight.Parent              = char
        espData.Highlight = highlight

        local head = char:FindFirstChild("Head")
        if not head then
            local t0 = os.clock()
            while os.clock() - t0 < 2 do
                if not isAlive() or not State.ESPEnabled then return end
                if State.ESPObjects[player] ~= espData then return end
                if player.Character ~= char or not char.Parent then return end
                head = char:FindFirstChild("Head")
                if head then break end
                task.wait(0.25)
            end
        end

        if head and isAlive() and State.ESPEnabled and State.ESPObjects[player] == espData then
            buildBillboard(char, head, espData)
        end
    end)

    State.ESPSetupLocks[player] = nil
end

function ESPSystem.createFor(player)
    if not isAlive() or player == LocalPlayer then return end
    if State.ESPObjects[player] then return end

    local espData = {
        Player     = player,
        Highlight  = nil,
        Billboard  = nil,
        NameLabel  = nil,
        GameLabel  = nil,
        DistLabel  = nil,
        HealthBar  = nil,
        HealthBg   = nil,
        Connection = nil,
    }
    State.ESPObjects[player] = espData

    if player.Character then
        task.spawn(ESPSystem.setupForCharacter, player, espData)
    end

    espData.Connection = ESPMaid:Add(player.CharacterAdded:Connect(function()
        task.wait(0.5)
        if isAlive() and State.ESPEnabled and State.ESPObjects[player] == espData then
            ESPSystem.setupForCharacter(player, espData)
        end
    end))
end

function ESPSystem.removeFor(player)
    local espData = State.ESPObjects[player]
    if not espData then return end
    cleanESPData(espData)
    if espData.Connection then
        pcall(function() espData.Connection:Disconnect() end)
        espData.Connection = nil
    end
    State.ESPObjects[player]    = nil
    State.ESPSetupLocks[player] = nil
    NameCache[player]           = nil
end

function ESPSystem.removeAll()
    for player, espData in pairs(State.ESPObjects) do
        if espData then
            cleanESPData(espData)
            if espData.Connection then
                pcall(function() espData.Connection:Disconnect() end)
                espData.Connection = nil
            end
        end
    end
    State.ESPObjects    = {}
    State.ESPSetupLocks = {}
    NameCache           = {}

    pcall(function()
        for _, player in ipairs(Players:GetPlayers()) do
            if player.Character then
                Util.cleanChildrenByName(player.Character, "NF_ESP_Highlight")
                Util.cleanChildrenByName(player.Character, "NF_ESP_Billboard")
            end
        end
    end)

    if State.ESPGuiParent then
        Util.destroy(State.ESPGuiParent)
        State.ESPGuiParent = nil
    end
end

function ESPSystem.enable()
    if not isAlive() then return end
    State.ESPEnabled = true
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            ESPSystem.createFor(player)
        end
    end
end

function ESPSystem.disable()
    State.ESPEnabled = false
    ESPSystem.removeAll()
end

function ESPSystem.refresh()
    local wasEnabled = State.ESPEnabled
    ESPSystem.disable()
    if wasEnabled and isAlive() then
        task.wait(0.25)
        if isAlive() then ESPSystem.enable() end
    end
end

function ESPSystem.update()
    if not State.ESPEnabled or not isAlive() then return end
    local _, _, myRoot = getCharacter()

    local toRemove = {}
    local validHighlights = {}

    for player, espData in pairs(State.ESPObjects) do
        if not player or not player.Parent then
            toRemove[#toRemove + 1] = player
        else
            local char = player.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local health = 0
            if hum then
                local ok2, h = pcall(function() return hum.Health end)
                if ok2 and h then health = h end
            end

            local isCharValid = char and char.Parent and hum and root and health > 0

            if not isCharValid then
                if espData.Highlight then Util.set(espData.Highlight, "Enabled", false) end
                if espData.Billboard then Util.set(espData.Billboard, "Enabled", false) end
            else
                if not Util.isValid(espData.Highlight) and not Util.isValid(espData.Billboard) then
                    cleanESPData(espData)
                    task.spawn(ESPSystem.setupForCharacter, player, espData)
                else
                    local dist = 0
                    if myRoot and root then
                        local ok3, d = pcall(function() return (root.Position - myRoot.Position).Magnitude end)
                        if ok3 then dist = d end
                    end

                    if dist <= State.ESPMaxDistance then
                        if Util.isValid(espData.Highlight) then
                            validHighlights[#validHighlights + 1] = {hl = espData.Highlight, d = dist}
                        end

                        if Util.isValid(espData.Billboard) then
                            espData.Billboard.Enabled    = true
                            espData.Billboard.MaxDistance = State.ESPMaxDistance
                        end

                        if espData.NameLabel then
                            espData.NameLabel.Visible    = State.ESPShowRealName
                            espData.NameLabel.Text       = player.Name
                            espData.NameLabel.TextColor3 = State.ESPTextColor
                            espData.NameLabel.TextSize   = State.ESPTextSize
                        end

                        if espData.GameLabel then
                            espData.GameLabel.Visible = State.ESPShowGameName
                            if State.ESPShowGameName then
                                local gn = getPlayerGameName(player)
                                if gn ~= "" and gn ~= player.Name then
                                    espData.GameLabel.Text = "[Game] " .. gn
                                else
                                    espData.GameLabel.Text = "[Game] " .. (player.DisplayName or player.Name)
                                end
                            end
                        end

                        if espData.DistLabel then
                            espData.DistLabel.Visible = State.ESPShowDistance
                            if State.ESPShowDistance then
                                espData.DistLabel.Text = string.format("[Dist] %.0f studs", dist)
                            end
                        end

                        if espData.HealthBg then
                            espData.HealthBg.Visible = State.ESPShowHealth
                        end

                        if espData.HealthBar and State.ESPShowHealth and hum then
                            local maxH = 100
                            pcall(function() maxH = math.max(hum.MaxHealth, 1) end)
                            local ratio = math.clamp(health / maxH, 0, 1)
                            espData.HealthBar.Size = UDim2.new(ratio, 0, 1, 0)
                            local r = math.clamp((1 - ratio) * 2, 0, 1)
                            local g = math.clamp(ratio * 2, 0, 1)
                            espData.HealthBar.BackgroundColor3 = Color3.new(r, g, 0)
                        end
                    else
                        if espData.Highlight then Util.set(espData.Highlight, "Enabled", false) end
                        if espData.Billboard then Util.set(espData.Billboard, "Enabled", false) end
                    end
                end
            end
        end
    end

    -- Limit highlights
    table.sort(validHighlights, function(a, b) return a.d < b.d end)
    for i = 1, #validHighlights do
        local entry = validHighlights[i]
        if i <= CONFIG.ESPMaxHighlights then
            entry.hl.Enabled      = State.ESPAuraEnabled
            entry.hl.FillColor    = State.ESPAuraColor
            entry.hl.OutlineColor = State.ESPAuraColor
        else
            entry.hl.Enabled = false
        end
    end

    for i = 1, #toRemove do
        ESPSystem.removeFor(toRemove[i])
    end
end

function ESPSystem.init()
    ESPMaid:Add(Players.PlayerAdded:Connect(function(player)
        if State.ESPEnabled and isAlive() and player ~= LocalPlayer then
            task.wait(1.0)
            if State.ESPEnabled and isAlive() then
                ESPSystem.createFor(player)
            end
        end
    end))

    ESPMaid:Add(Players.PlayerRemoving:Connect(function(player)
        ESPSystem.removeFor(player)
        if State.CachedTargetPlayer == player then
            State.CachedTargetPlayer = nil
            State.CachedTargetName   = ""
        end
    end))
end

------------------------------------------------------------------------
-- WAYPOINT MANAGER
------------------------------------------------------------------------
local WaypointManager = {}

function WaypointManager.names()
    local result = {}
    for _, wp in ipairs(State.Waypoints) do
        result[#result + 1] = wp.Name
    end
    if #result == 0 then result[#result + 1] = "Nenhum" end
    return result
end

function WaypointManager.find(name)
    if not name or name == "Nenhum" then return nil end
    for _, wp in ipairs(State.Waypoints) do
        if wp.Name == name then return wp end
    end
    return nil
end

function WaypointManager.uniqueName(baseName)
    baseName = baseName or "Waypoint"
    if baseName == "" then baseName = "Waypoint" end
    -- Trim whitespace
    baseName = baseName:match("^%s*(.-)%s*$") or "Waypoint"
    if baseName == "" then baseName = "Waypoint" end

    local exists = {}
    for _, wp in ipairs(State.Waypoints) do
        exists[wp.Name] = true
    end
    if not exists[baseName] then return baseName end
    for i = 1, 9999 do
        local candidate = baseName .. " (" .. i .. ")"
        if not exists[candidate] then return candidate end
    end
    return baseName .. "_" .. Util.safeGUID()
end

function WaypointManager.add(name, position)
    if not Util.isFiniteVector(position) then return nil end
    local unique = WaypointManager.uniqueName(name)
    local wp = {
        Name = unique,
        Position = Vector3.new(
            Util.round(position.X, 1),
            Util.round(position.Y, 1),
            Util.round(position.Z, 1)
        ),
    }
    State.Waypoints[#State.Waypoints + 1] = wp
    return wp
end

function WaypointManager.delete(wp)
    if not wp then return false end
    for i, item in ipairs(State.Waypoints) do
        if item == wp then
            table.remove(State.Waypoints, i)
            if State.SelectedWp == wp then
                State.SelectedWp = nil
            end
            if State.Pathing and State.PathTarget then
                local wpPos = wp.Position
                if (State.PathTarget - wpPos).Magnitude < 1 then
                    Kinematics.stopPath()
                end
            end
            return true
        end
    end
    return false
end

------------------------------------------------------------------------
-- MOTION MANAGER
------------------------------------------------------------------------
local MotionManager = {}

function MotionManager.determineMode(isMoving, grounded)
    -- Orbit has its own handling, use idle anim during orbit
    if State.OrbitOn and State.OrbitTarget ~= "" then
        return "idle"
    end

    if State.StandOn and State.StandTarget ~= "" then
        return "stand"
    end

    if State.BangOn and State.BangTarget ~= "" then
        if State.BangAnimEnabled and State.Tracks and State.Tracks.Idle then
            return "idle"
        end
        return "none"
    end

    if State.FlyOn then
        return State.FlyDirection == "move" and "fly_move" or "fly_hover"
    end

    if State.Pathing then return "run" end

    if State.SprintOn and State.SprintHeld then
        if isMoving and grounded then return "run"
        elseif grounded then return "idle" end
    end

    return "none"
end

function MotionManager.transitionTo(newMode, root)
    if newMode == State.MotionMode then
        if State.AnimsLoaded then
            local key = ANIM_KEYS[newMode]
            local track = key and State.Tracks[key]
            if track then
                local ok, playing = pcall(function() return track.IsPlaying end)
                if ok and playing then
                    if newMode == "run" then
                        local ts = State.Pathing and State.PathSpeed or State.Speed
                        pcall(function() track:AdjustSpeed(math.clamp(ts / 120, 0.7, 2.5)) end)
                    elseif newMode == "fly_move" then
                        pcall(function() track:AdjustSpeed(math.clamp(State.FlySpeed / 60, 0.7, 2.0)) end)
                    end
                end
            end
        end
        return
    end

    if State.AnimsLoaded then
        local curKey = ANIM_KEYS[State.MotionMode]
        if curKey and State.Tracks[curKey] then
            pcall(function() State.Tracks[curKey]:Stop(0.12) end)
        end

        local wasMoving = (State.MotionMode == "run" or State.MotionMode == "fly_move")
        local isStill   = (newMode ~= "run" and newMode ~= "fly_move" and newMode ~= "idle" and newMode ~= "stand")
        if wasMoving and isStill and root and Util.isValid(root) then
            Kinematics.triggerBoom(root.Position)
        end

        local nextKey = ANIM_KEYS[newMode]
        if nextKey and State.Tracks[nextKey] then
            local track = State.Tracks[nextKey]
            pcall(function() track:Play(0.12) end)
            if newMode == "run" then
                local ts = State.Pathing and State.PathSpeed or State.Speed
                pcall(function() track:AdjustSpeed(math.clamp(ts / 120, 0.7, 2.5)) end)
            elseif newMode == "fly_move" then
                pcall(function() track:AdjustSpeed(math.clamp(State.FlySpeed / 60, 0.7, 2.0)) end)
            end
        end
    end

    State.MotionMode = newMode
end

------------------------------------------------------------------------
-- FOV COMPUTATION
------------------------------------------------------------------------
local function computeTargetFOV()
    if State.FlyOn then
        if State.FlyDirection == "move" and State.VfxOn then return CONFIG.FlyFOV end
        return CONFIG.DefaultFOV
    end
    if State.Pathing and State.VfxOn then return CONFIG.SprintFOV end
    if State.OrbitOn then return CONFIG.DefaultFOV end
    if State.StandOn then return CONFIG.DefaultFOV end
    if State.BangOn then return CONFIG.DefaultFOV end
    if State.MotionMode == "run" and State.VfxOn then return CONFIG.SprintFOV end
    return CONFIG.DefaultFOV
end

------------------------------------------------------------------------
-- AIM TARGET
------------------------------------------------------------------------
local AimTarget = {}

function AimTarget.raycastFromMouse()
    local cam = Util.getCamera()
    if not cam then return nil end
    local ok, mousePos = pcall(function() return UserInputService:GetMouseLocation() end)
    if not ok or not mousePos then return nil end
    local okRay, screenRay = pcall(function() return cam:ViewportPointToRay(mousePos.X, mousePos.Y) end)
    if not okRay or not screenRay then return nil end

    local rayParams = RaycastParams.new()
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    local filter = {}
    if LocalPlayer.Character then filter[#filter + 1] = LocalPlayer.Character end
    if State.WaterPlate and Util.isValid(State.WaterPlate) then
        filter[#filter + 1] = State.WaterPlate
    end
    if State.ESPGuiParent and Util.isValid(State.ESPGuiParent) then
        filter[#filter + 1] = State.ESPGuiParent
    end
    rayParams.FilterDescendantsInstances = filter
    rayParams.IgnoreWater = true

    local result = Workspace:Raycast(screenRay.Origin, screenRay.Direction * CONFIG.AimRayDist, rayParams)
    if not result or not result.Instance then return nil end
    return Util.getPlayerFromInstance(result.Instance)
end

function AimTarget.trigger()
    if not isAlive() or not State.AimTargetOn then return end
    local now = os.clock()
    local player = AimTarget.raycastFromMouse()

    if not player then
        if (now - State.LastAimNotify) > CONFIG.AimNotifyCooldown then
            State.LastAimNotify = now
            notify("Aim Target", "Nenhum alvo na mira!", 1.2)
        end
        return
    end
    if player == LocalPlayer then
        if (now - State.LastAimNotify) > CONFIG.AimNotifyCooldown then
            State.LastAimNotify = now
            notify("Aim Target", "Voce mirou em si mesmo!", 1.2)
        end
        return
    end

    local pChar = player.Character
    if not pChar or not pChar.Parent then
        notify("Aim Target", "Alvo sem personagem valido!", 1.5)
        return
    end

    -- Validate target is alive
    local pHum = pChar:FindFirstChildOfClass("Humanoid")
    if pHum then
        local ok, hp = pcall(function() return pHum.Health end)
        if not ok or not hp or hp <= 0 then
            notify("Aim Target", "Alvo esta morto!", 1.5)
            return
        end
    end

    State.CachedTargetPlayer = player
    State.CachedTargetName   = player.Name
    State.CachedTargetTime   = os.clock()

    local info = ""
    if player.DisplayName and player.DisplayName ~= player.Name then
        info = " (" .. player.DisplayName .. ")"
    end

    if State.AimTargetMode == "Bang" then
        State.BangTarget = player.Name
        if BangInputRef then pcall(function() BangInputRef:SetValue(player.Name) end) end
        notify("Aim Target", "Alvo Bang: " .. player.Name .. info, 2)
    elseif State.AimTargetMode == "Orbit" then
        State.OrbitTarget = player.Name
        if OrbitInputRef then pcall(function() OrbitInputRef:SetValue(player.Name) end) end
        notify("Aim Target", "Alvo Orbit: " .. player.Name .. info, 2)
    elseif State.AimTargetMode == "Stand" then
        State.StandTarget = player.Name
        if StandInputRef then pcall(function() StandInputRef:SetValue(player.Name) end) end
        notify("Aim Target", "Alvo Stand: " .. player.Name .. info, 2)
    elseif State.AimTargetMode == "Ambos" then
        State.BangTarget  = player.Name
        State.OrbitTarget = player.Name
        State.StandTarget = player.Name
        if BangInputRef then pcall(function() BangInputRef:SetValue(player.Name) end) end
        if OrbitInputRef then pcall(function() OrbitInputRef:SetValue(player.Name) end) end
        if StandInputRef then pcall(function() StandInputRef:SetValue(player.Name) end) end
        notify("Aim Target", "Alvo (Todos): " .. player.Name .. info, 2)
    end
end

------------------------------------------------------------------------
-- BANG LOGIC
------------------------------------------------------------------------
local function setBangState(value)
    State.BangOn = value
    if BangToggleRef then
        _bangToggleGuard = true
        pcall(function() BangToggleRef:SetValue(value) end)
        _bangToggleGuard = false
    end
end

local function stopBangCleanly()
    setBangState(false)
    if State.AnimsLoaded then
        local idleTrack = State.Tracks and State.Tracks.Idle
        if idleTrack then pcall(function() idleTrack:Stop(0.12) end) end
    end
    State.MotionMode = "none"
    -- NOTE: No longer touches Orbit - Orbit is independent
    if not State.NoClipOn and not State.OrbitOn then
        State.CollisionDirty = true
        PartsCache.setCollision(true)
    end
    local _, hum = getCharacterRaw()
    if hum then
        if not State.OrbitOn then
            Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        end
        Util.set(hum, "PlatformStand", false)
    end
end

local function toggleBang()
    if not isAlive() then return end
    if not State.BangOn then
        if not State.BangTarget or State.BangTarget == "" then
            notify("Bang", "Defina um alvo primeiro!", 2)
            return
        end
        if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
        if State.Pathing then Kinematics.stopPath() end
        if State.StandOn then
            State.StandOn = false
            Kinematics.stopStand()
            if StandToggleRef then
                _standToggleGuard = true
                pcall(function() StandToggleRef:SetValue(false) end)
                _standToggleGuard = false
            end
        end
        -- If Orbit is on, disable it since Bang will take control
        if State.OrbitOn then
            State.OrbitOn = false
            Kinematics.stopOrbit()
            if OrbitToggleRef then
                _orbitToggleGuard = true
                pcall(function() OrbitToggleRef:SetValue(false) end)
                _orbitToggleGuard = false
            end
        end
        setBangState(true)
        notify("Bang", "Ativado! Seguindo: " .. State.BangTarget, 2)
    else
        stopBangCleanly()
        notify("Bang", "Desativado com sucesso.", 1.5)
    end
end

local function handleBang(root, hum, dt)
    if not root or not hum then return end
    local target = findPlayerByPartialName(State.BangTarget)
    if not target or target == LocalPlayer then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        return
    end

    local tChar = target.Character
    if not tChar or not tChar.Parent then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        return
    end
    local tRoot = tChar:FindFirstChild("HumanoidRootPart")
    local tHum  = tChar:FindFirstChildOfClass("Humanoid")
    if not tRoot or not tHum then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        return
    end
    local tHealth = 0
    pcall(function() tHealth = tHum.Health end)
    if tHealth <= 0 then
        stopBangCleanly()
        notify("Bang", "Alvo morreu. Bang desativado.", 2)
        return
    end

    if State.BangAnimEnabled then
        local rate   = os.clock() * State.BangSpeed
        local thrust = math.sin(rate) * 0.75
        local offset = State.BangDistance + thrust
        pcall(function()
            root.CFrame = tRoot.CFrame * CFrame.new(0, 0, offset)
        end)
    else
        pcall(function()
            root.CFrame = tRoot.CFrame * CFrame.new(0, 0, State.BangDistance)
        end)
    end

    Util.set(hum, "WalkSpeed", 0)
end

------------------------------------------------------------------------
-- ORBIT LOGIC (INDEPENDENT - can be activated before Bang)
------------------------------------------------------------------------
local function setOrbitState(value)
    State.OrbitOn = value
    if OrbitToggleRef then
        _orbitToggleGuard = true
        pcall(function() OrbitToggleRef:SetValue(value) end)
        _orbitToggleGuard = false
    end
end

local function stopOrbitCleanly()
    setOrbitState(false)
    State.OrbitAngle = 0
    Kinematics.stopOrbit()

    if State.AnimsLoaded then
        local idleTrack = State.Tracks and State.Tracks.Idle
        if idleTrack then pcall(function() idleTrack:Stop(0.12) end) end
    end
    State.MotionMode = "none"

    if not State.NoClipOn and not State.BangOn and not State.StandOn then
        State.CollisionDirty = true
        PartsCache.setCollision(true)
    end

    local _, hum = getCharacterRaw()
    if hum then
        if not State.BangOn and not State.StandOn then
            Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        end
        Util.set(hum, "PlatformStand", false)
    end
end

local function toggleOrbit()
    if not isAlive() then return end
    if not State.OrbitOn then
        if not State.OrbitTarget or State.OrbitTarget == "" then
            notify("Orbit", "Defina um alvo primeiro!", 2)
            return
        end
        -- Disable conflicting features
        if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
        if State.Pathing then Kinematics.stopPath() end
        if State.StandOn then
            State.StandOn = false
            Kinematics.stopStand()
            if StandToggleRef then
                _standToggleGuard = true
                pcall(function() StandToggleRef:SetValue(false) end)
                _standToggleGuard = false
            end
        end
        -- Disable Bang if active (they conflict)
        if State.BangOn then
            stopBangCleanly()
        end

        setOrbitState(true)
        State.OrbitAngle = 0
        notify("Orbit", "Girando ao redor de: " .. State.OrbitTarget, 2)
    else
        stopOrbitCleanly()
        notify("Orbit", "Orbit desativado.", 1.5)
    end
end

local function handleOrbit(root, hum, dt)
    if not root or not hum then return end
    local target = findPlayerByPartialName(State.OrbitTarget)
    if not target or target == LocalPlayer then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end

    local tChar = target.Character
    if not tChar or not tChar.Parent then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end
    local tRoot = tChar:FindFirstChild("HumanoidRootPart")
    local tHum  = tChar:FindFirstChildOfClass("Humanoid")
    if not tRoot or not tHum then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end
    local tHealth = 0
    pcall(function() tHealth = tHum.Health end)
    if tHealth <= 0 then
        stopOrbitCleanly()
        notify("Orbit", "Alvo morreu. Orbit desativado.", 2)
        return
    end

    -- Update orbit angle
    State.OrbitAngle = State.OrbitAngle + (State.OrbitSpeed * dt * math.pi * 2)
    if State.OrbitAngle > math.pi * 2 then
        State.OrbitAngle = State.OrbitAngle - math.pi * 2
    end

    local offsetX = math.cos(State.OrbitAngle) * State.OrbitRadius
    local offsetZ = math.sin(State.OrbitAngle) * State.OrbitRadius

    pcall(function()
        local targetPos = tRoot.Position + Vector3.new(offsetX, State.OrbitHeight, offsetZ)
        root.CFrame = CFrame.new(targetPos, tRoot.Position)
    end)

    Util.set(hum, "WalkSpeed", 0)
    Util.set(hum, "PlatformStand", true)
end

------------------------------------------------------------------------
-- STAND LOGIC
------------------------------------------------------------------------
local function setStandState(value)
    State.StandOn = value
    if StandToggleRef then
        _standToggleGuard = true
        pcall(function() StandToggleRef:SetValue(value) end)
        _standToggleGuard = false
    end
end

local function stopStandCleanly()
    setStandState(false)
    Kinematics.stopStand()
    if State.AnimsLoaded then
        local standTrack = State.Tracks and State.Tracks.Stand
        if standTrack then pcall(function() standTrack:Stop(0.12) end) end
    end
    State.MotionMode = "none"
    if not State.NoClipOn then
        State.CollisionDirty = true
        PartsCache.setCollision(true)
    end
    local _, hum = getCharacterRaw()
    if hum then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
    end
end

local function toggleStand()
    if not isAlive() then return end
    if not State.StandOn then
        if not State.StandTarget or State.StandTarget == "" then
            notify("Stand", "Defina um alvo primeiro!", 2)
            return
        end
        if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
        if State.Pathing then Kinematics.stopPath() end
        if State.BangOn then stopBangCleanly() end
        if State.OrbitOn then stopOrbitCleanly() end
        setStandState(true)
        notify("Stand", "Ativado! Seguindo: " .. State.StandTarget, 2)
    else
        stopStandCleanly()
        notify("Stand", "Desativado com sucesso.", 1.5)
    end
end

local function computeStandOffset()
    return Vector3.new(State.StandOffsetX, State.StandOffsetY, State.StandOffsetZ)
end

local function handleStand(root, hum, dt)
    if not root or not hum then return end
    local target = findPlayerByPartialName(State.StandTarget)
    if not target or target == LocalPlayer then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end

    local tChar = target.Character
    if not tChar or not tChar.Parent then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end
    local tRoot = tChar:FindFirstChild("HumanoidRootPart")
    local tHum  = tChar:FindFirstChildOfClass("Humanoid")
    if not tRoot or not tHum then
        Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
        Util.set(hum, "PlatformStand", false)
        return
    end
    local tHealth = 0
    pcall(function() tHealth = tHum.Health end)
    if tHealth <= 0 then
        stopStandCleanly()
        notify("Stand", "Alvo morreu. Stand desativado.", 2)
        return
    end

    local offset   = computeStandOffset()
    local targetCF = tRoot.CFrame
    local goalPos  = targetCF:PointToWorldSpace(offset)

    if State.StandSpeedMode == "Instantaneo" then
        pcall(function()
            local lookDir = tRoot.Position - goalPos
            local flatLook = Vector3.new(lookDir.X, 0, lookDir.Z)
            if flatLook.Magnitude > 0.01 then
                root.CFrame = CFrame.new(goalPos, goalPos + flatLook.Unit)
            else
                root.CFrame = CFrame.new(goalPos)
            end
            root.AssemblyLinearVelocity = Vector3.zero
        end)
    else
        if Kinematics.ensureStandBodies(root) then
            local delta = goalPos - root.Position
            local dist  = delta.Magnitude
            if dist > 0.5 then
                local moveSpeed = math.min(State.StandMoveSpeed, dist / math.max(dt, 0.001))
                if Util.isValid(State.StandLinearVel) then
                    State.StandLinearVel.VectorVelocity = delta.Unit * moveSpeed
                end
            else
                if Util.isValid(State.StandLinearVel) then
                    State.StandLinearVel.VectorVelocity = Vector3.zero
                end
            end
            if Util.isValid(State.StandAlignOri) then
                local lookDir = tRoot.Position - root.Position
                local flatLook = Vector3.new(lookDir.X, 0, lookDir.Z)
                if flatLook.Magnitude > 0.01 then
                    State.StandAlignOri.CFrame = CFrame.new(Vector3.zero, flatLook.Unit)
                end
            end
        else
            pcall(function()
                local dir = goalPos - root.Position
                if dir.Magnitude > 0.5 then
                    local step = dir.Unit * math.min(State.StandMoveSpeed * dt, dir.Magnitude)
                    root.CFrame = root.CFrame + step
                end
            end)
        end
    end

    Util.set(hum, "PlatformStand", true)
    Util.set(hum, "WalkSpeed", 0)
end

------------------------------------------------------------------------
-- SPRINT HANDLER
------------------------------------------------------------------------
local function handleSprint(root, hum, dt, isMoving, grounded)
    if not root or not hum then return end
    local sprinting = State.SprintOn and State.SprintHeld and isMoving

    if sprinting then
        if State.WalkFlingOn then
            Util.set(hum, "WalkSpeed", State.OrigWalkSpeed)
            if Kinematics.ensureFlingBodies(root) then
                if Util.isValid(State.FlingLinearVel) then
                    local speed = State.Speed * 2.3
                    local md = Vector3.zero
                    pcall(function() md = hum.MoveDirection end)
                    local y = grounded and 10 or 0
                    State.FlingLinearVel.VectorVelocity = Vector3.new(md.X * speed, y, md.Z * speed)
                end
            end
        elseif State.NoClipOn then
            Util.set(hum, "WalkSpeed", 0)
            pcall(function()
                local md = hum.MoveDirection
                local movement = md * (State.Speed * math.min(dt, 0.05))
                root.CFrame = root.CFrame + movement
            end)
            if State.FlingAttachment then Kinematics.clearFling() end
        else
            Util.set(hum, "WalkSpeed", State.Speed)
            if State.FlingAttachment then Kinematics.clearFling() end
        end
        pcall(function()
            hum.UseJumpPower = true
            hum.JumpPower    = State.JumpBoost
        end)
    else
        -- Not sprinting - clear fling if active
        if Util.isValid(State.FlingLinearVel) then
            State.FlingLinearVel.VectorVelocity = Vector3.zero
        end
        if State.FlingAttachment then Kinematics.clearFling() end

        pcall(function()
            hum.WalkSpeed    = State.OrigWalkSpeed
            hum.UseJumpPower = true
            hum.JumpPower    = State.OrigJumpPower
        end)
    end
end

------------------------------------------------------------------------
-- CHARACTER STATE MANAGEMENT
------------------------------------------------------------------------
local function resetCharacterState()
    State.MotionMode         = "none"
    State.FlyDirection       = "hover"
    State.RayParams          = nil
    State.RayTimer           = 0
    State.LastCollisionState = nil
    State.CollisionTimer     = 0
    State.CollisionDirty     = true
    State.OrbitAngle         = 0
    State.SprintHeld         = false

    Kinematics.stopPath()
    Kinematics.clearFly()
    Kinematics.clearFling()
    Kinematics.clearStand()
    Kinematics.clearOrbit()
    FXEngine.stopAllAnims()

    if State.BangOn then stopBangCleanly() end
    if State.OrbitOn then stopOrbitCleanly() end
    if State.StandOn then stopStandCleanly() end

    if State.WaterPlate and Util.isValid(State.WaterPlate) and State.WaterPlate.Parent then
        pcall(function() State.WaterPlate.Parent = nil end)
    end
end

local function onCharacterAdded(char)
    if not isAlive() or not char then return end
    _charGen = _charGen + 1
    local myGen = _charGen

    CharMaid:Clean()

    local hum = char:WaitForChild("Humanoid", 8)
    if not hum then return end
    if LocalPlayer.Character ~= char or not isAlive() or myGen ~= _charGen then return end

    local root = char:WaitForChild("HumanoidRootPart", 8)
    if not root then return end
    if LocalPlayer.Character ~= char or not isAlive() or myGen ~= _charGen then return end

    task.wait(0.25)
    if not isAlive() or LocalPlayer.Character ~= char or myGen ~= _charGen then return end

    local ws, jp = CONFIG.DefaultWalkSpeed, CONFIG.DefaultJumpPower
    pcall(function()
        ws = hum.WalkSpeed
        jp = hum.JumpPower
    end)
    State.OrigWalkSpeed = (ws > 0) and ws or CONFIG.DefaultWalkSpeed
    State.OrigJumpPower = (jp > 0) and jp or CONFIG.DefaultJumpPower

    PartsCache.rebuild(char)
    Kinematics.rebuildRayParams(char)
    FXEngine.setupVFX(char)
    FXEngine.loadAnims(char)

    if not State.AnimsLoaded then
        task.spawn(function()
            task.wait(2)
            if isAlive() and not State.AnimsLoaded and LocalPlayer.Character == char and myGen == _charGen then
                FXEngine.loadAnims(char)
            end
        end)
    end

    CharMaid:Add(char.DescendantAdded:Connect(function(desc)
        if isAlive() then PartsCache.add(desc) end
    end))

    CharMaid:Add(char.DescendantRemoving:Connect(function(desc)
        PartsCache.remove(desc)
    end))

    CharMaid:Add(hum.Died:Connect(function()
        resetCharacterState()
    end))
end

------------------------------------------------------------------------
-- UI CREATION
------------------------------------------------------------------------
local Window = Fluent:CreateWindow({
    Title       = "Nillforce Hub",
    SubTitle    = "v" .. CONFIG.VERSION,
    TabWidth    = 150,
    Size        = UDim2.fromOffset(640, 520),
    Acrylic     = true,
    Theme       = "Dark",
    MinimizeKey = Enum.KeyCode.RightShift,
})

local Tabs = {
    Mobility  = Window:AddTab({ Title = "Mobilidade",    Icon = "gauge"    }),
    Flight    = Window:AddTab({ Title = "Voo",           Icon = "plane"    }),
    Troll     = Window:AddTab({ Title = "Troll",         Icon = "skull"    }),
    Stand     = Window:AddTab({ Title = "Stand",         Icon = "shield"   }),
    Visuals   = Window:AddTab({ Title = "Efeitos",       Icon = "sparkles" }),
    ESP       = Window:AddTab({ Title = "ESP",           Icon = "eye"      }),
    Waypoints = Window:AddTab({ Title = "Waypoints",     Icon = "map-pin"  }),
    Soon      = Window:AddTab({ Title = "SOON",          Icon = "lock"     }),
    Settings  = Window:AddTab({ Title = "Configuracoes", Icon = "settings" }),
}

------------------------------------------------------------------------
-- PRECISE SLIDER HELPER
------------------------------------------------------------------------
local function addPreciseSlider(section, sliderKey, inputKey, opts)
    local currentValue = opts.Default or opts.Min or 0
    local sliderRef, inputRef
    local updating = false

    local function normalize(v)
        v = math.clamp(v, opts.Min, opts.Max)
        if opts.Rounding and opts.Rounding >= 0 then
            v = Util.round(v, opts.Rounding)
        end
        return v
    end

    sliderRef = section:AddSlider(sliderKey, {
        Title    = opts.Title,
        Default  = opts.Default,
        Min      = opts.Min,
        Max      = opts.Max,
        Rounding = opts.Rounding,
        Callback = function(v)
            if updating then return end
            local nv = normalize(v)
            if nv == currentValue then return end
            currentValue = nv
            if opts.Callback then pcall(opts.Callback, nv) end
            if inputRef then
                updating = true
                pcall(function() inputRef:SetValue(tostring(nv)) end)
                updating = false
            end
        end,
    })

    inputRef = section:AddInput(inputKey, {
        Title       = opts.Title .. " (digitar)",
        Default     = tostring(opts.Default),
        Placeholder = tostring(opts.Min) .. " - " .. tostring(opts.Max),
        Numeric     = true,
        Callback    = function(text)
            if updating then return end
            local num = tonumber(text)
            if num then
                num = normalize(num)
                if num ~= currentValue then
                    currentValue = num
                    if opts.Callback then pcall(opts.Callback, num) end
                    if sliderRef then
                        updating = true
                        pcall(function() sliderRef:SetValue(num) end)
                        updating = false
                    end
                end
            end
        end,
    })

    return sliderRef, inputRef
end

------------------------------------------------------------------------
-- TAB: MOBILITY
------------------------------------------------------------------------
do
    local secMov = Tabs.Mobility:AddSection("Movimento")

    secMov:AddToggle("Sprint", { Title = "Super Velocidade", Default = State.SprintOn })
        :OnChanged(function(v)
            if isAlive() then
                State.SprintOn = v
                if not v then State.SprintHeld = false end
            end
        end)

    secMov:AddKeybind("SprintKey", {
        Title = "Tecla de Sprint", Mode = "Hold", Default = "LeftControl",
        ChangedCallback = function(k)
            if not isAlive() then return end
            local r = Util.resolveKeyCode(k)
            if r then State.SprintKey = r end
        end,
    })

    addPreciseSlider(secMov, "SpeedSlider", "SpeedInput", {
        Title = "Velocidade", Default = State.Speed,
        Min = 16, Max = 1500, Rounding = 0,
        Callback = function(v) if isAlive() then State.Speed = v end end,
    })

    addPreciseSlider(secMov, "JumpSlider", "JumpInput", {
        Title = "Forca do Pulo", Default = State.JumpBoost,
        Min = 50, Max = 450, Rounding = 0,
        Callback = function(v) if isAlive() then State.JumpBoost = v end end,
    })

    local secBypass = Tabs.Mobility:AddSection("Bypass")

    secBypass:AddToggle("NoClip", { Title = "Sem Colisao", Default = State.NoClipOn })
        :OnChanged(function(v)
            if not isAlive() then return end
            State.NoClipOn = v
            State.CollisionDirty = true
            if not v and not State.BangOn and not State.StandOn and not State.OrbitOn then
                PartsCache.setCollision(true)
            end
        end)

    secBypass:AddToggle("WaterWalk", { Title = "Andar na Agua", Default = State.WaterWalkOn })
        :OnChanged(function(v)
            if not isAlive() then return end
            State.WaterWalkOn = v
            if not v and State.WaterPlate and Util.isValid(State.WaterPlate) and State.WaterPlate.Parent then
                pcall(function() State.WaterPlate.Parent = nil end)
            end
        end)

    secBypass:AddToggle("WalkFling", { Title = "WalkFling", Default = State.WalkFlingOn })
        :OnChanged(function(v)
            if not isAlive() then return end
            State.WalkFlingOn = v
            if not v then Kinematics.clearFling() end
        end)
end

------------------------------------------------------------------------
-- TAB: FLIGHT
------------------------------------------------------------------------
do
    local secFly = Tabs.Flight:AddSection("Voo")
    local togFly = secFly:AddToggle("Fly", { Title = "Ativar Voo", Default = State.FlyOn })
    togFly:OnChanged(function(v)
        if not isAlive() then return end
        if v then
            if State.BangOn then stopBangCleanly() end
            if State.StandOn then stopStandCleanly() end
            if State.OrbitOn then stopOrbitCleanly() end
            if State.Pathing then Kinematics.stopPath() end
        end
        State.FlyOn = v
        if not v then
            Kinematics.stopFly()
            local _, hum2 = getCharacterRaw()
            if hum2 then Util.set(hum2, "WalkSpeed", State.OrigWalkSpeed) end
        end
    end)

    secFly:AddKeybind("FlyKey", {
        Title = "Alternar Voo", Mode = "Toggle", Default = "F",
        Callback = function(v)
            if isAlive() then pcall(function() togFly:SetValue(v) end) end
        end,
    })

    secFly:AddKeybind("FlyDownKey", {
        Title = "Descer", Mode = "Hold", Default = "Q",
        ChangedCallback = function(k)
            if not isAlive() then return end
            local r = Util.resolveKeyCode(k)
            if r then State.FlyDownKey = r end
        end,
    })

    addPreciseSlider(secFly, "FlySpeedSlider", "FlySpeedInput", {
        Title = "Velocidade de Voo", Default = State.FlySpeed,
        Min = 10, Max = 750, Rounding = 0,
        Callback = function(v) if isAlive() then State.FlySpeed = v end end,
    })
end

------------------------------------------------------------------------
-- TAB: TROLL (Bang + Orbit + Aim Target)
------------------------------------------------------------------------
do
    -- ==================== BANG ====================
    local secBang = Tabs.Troll:AddSection("Bang")

    BangInputRef = secBang:AddInput("BangTargetInput", {
        Title = "Alvo (Nome/Display)", Default = "",
        Placeholder = "Nick do jogador...",
        Callback = function(t)
            if isAlive() then
                State.BangTarget         = t or ""
                State.CachedTargetPlayer = nil
                State.CachedTargetName   = ""
            end
        end,
    })

    BangToggleRef = secBang:AddToggle("BangActive", {
        Title = "Ativar Bang", Default = State.BangOn,
    })
    BangToggleRef:OnChanged(function(v)
        if _bangToggleGuard then return end
        if not isAlive() then return end
        if v and (not State.BangTarget or State.BangTarget == "") then
            notify("Bang", "Defina o nome do alvo antes de ativar!", 2)
            _bangToggleGuard = true
            pcall(function() BangToggleRef:SetValue(false) end)
            _bangToggleGuard = false
            return
        end
        if v then
            if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
            if State.Pathing then Kinematics.stopPath() end
            if State.StandOn then stopStandCleanly() end
            if State.OrbitOn then stopOrbitCleanly() end
            setBangState(true)
            notify("Bang", "Ativado! Alvo: " .. State.BangTarget, 2)
        else
            stopBangCleanly()
            notify("Bang", "Desativado.", 1.5)
        end
    end)

    secBang:AddKeybind("BangKey", {
        Title = "Hotkey Bang (Toggle)", Mode = "Toggle", Default = "P",
        Callback = function() toggleBang() end,
        ChangedCallback = function(k)
            if not isAlive() then return end
            local r = Util.resolveKeyCode(k)
            if r then State.BangKey = r end
        end,
    })

    secBang:AddToggle("BangAnimToggle", {
        Title = "Animacao de Bang", Default = State.BangAnimEnabled,
    }):OnChanged(function(v)
        if not isAlive() then return end
        State.BangAnimEnabled = v
        if not v and State.BangOn and State.AnimsLoaded then
            local idleTrack = State.Tracks and State.Tracks.Idle
            if idleTrack then pcall(function() idleTrack:Stop(0.12) end) end
            State.MotionMode = "none"
        end
    end)

    addPreciseSlider(secBang, "BangSpeedSlider", "BangSpeedInput", {
        Title = "Velocidade do Movimento", Default = State.BangSpeed,
        Min = 5, Max = 100, Rounding = 0,
        Callback = function(v) if isAlive() then State.BangSpeed = v end end,
    })

    addPreciseSlider(secBang, "BangDistSlider", "BangDistInput", {
        Title = "Distancia", Default = State.BangDistance,
        Min = 0, Max = 500, Rounding = 1,
        Callback = function(v) if isAlive() then State.BangDistance = v end end,
    })

    -- ==================== ORBIT (INDEPENDENT) ====================
    local secOrbit = Tabs.Troll:AddSection("Orbit (Girar ao Redor)")

    secOrbit:AddParagraph({
        Title = "Como usar o Orbit",
        Content = "1) Defina um alvo no campo abaixo\n2) Ative o Orbit\n3) Voce comecara a girar ao redor do alvo\n\nO Orbit agora e INDEPENDENTE do Bang!\nVoce pode ativa-lo antes, depois, ou sem o Bang.\nSe voce ativar o Bang depois, o Orbit sera desativado\npois o Bang assume o controle do personagem.",
    })

    OrbitInputRef = secOrbit:AddInput("OrbitTargetInput", {
        Title = "Alvo do Orbit (Nome/Display)", Default = "",
        Placeholder = "Nick do jogador...",
        Callback = function(t)
            if isAlive() then
                State.OrbitTarget        = t or ""
                State.CachedTargetPlayer = nil
                State.CachedTargetName   = ""
            end
        end,
    })

    OrbitToggleRef = secOrbit:AddToggle("OrbitActive", {
        Title = "Ativar Orbit", Default = State.OrbitOn,
    })
    OrbitToggleRef:OnChanged(function(v)
        if _orbitToggleGuard then return end
        if not isAlive() then return end
        if v then
            if not State.OrbitTarget or State.OrbitTarget == "" then
                notify("Orbit", "Defina um alvo antes de ativar o Orbit!", 2)
                _orbitToggleGuard = true
                pcall(function() OrbitToggleRef:SetValue(false) end)
                _orbitToggleGuard = false
                return
            end
            -- Disable conflicting features
            if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
            if State.Pathing then Kinematics.stopPath() end
            if State.StandOn then stopStandCleanly() end
            if State.BangOn then stopBangCleanly() end

            setOrbitState(true)
            State.OrbitAngle = 0
            notify("Orbit", "Girando ao redor de: " .. State.OrbitTarget, 2)
        else
            stopOrbitCleanly()
            notify("Orbit", "Orbit desativado.", 1.5)
        end
    end)

    addPreciseSlider(secOrbit, "OrbitSpeedSlider", "OrbitSpeedInput", {
        Title = "Velocidade de Rotacao", Default = State.OrbitSpeed,
        Min = 0.1, Max = 10.0, Rounding = 1,
        Callback = function(v) if isAlive() then State.OrbitSpeed = v end end,
    })

    addPreciseSlider(secOrbit, "OrbitRadiusSlider", "OrbitRadiusInput", {
        Title = "Raio da Orbita", Default = State.OrbitRadius,
        Min = 1, Max = 50, Rounding = 1,
        Callback = function(v) if isAlive() then State.OrbitRadius = v end end,
    })

    addPreciseSlider(secOrbit, "OrbitHeightSlider", "OrbitHeightInput", {
        Title = "Altura da Orbita", Default = State.OrbitHeight,
        Min = -20, Max = 20, Rounding = 1,
        Callback = function(v) if isAlive() then State.OrbitHeight = v end end,
    })

    -- ==================== AIM TARGET ====================
    local secAim = Tabs.Troll:AddSection("Aim Target (Mirar -> Selecionar)")

    secAim:AddParagraph({
        Title = "Como usar",
        Content = "1) Ative o toggle abaixo\n2) Escolha o modo (Bang, Orbit, Stand ou Ambos)\n3) Coloque o mouse em cima de qualquer player\n4) Pressione a hotkey (padrao: T)\n\nO nome sera preenchido automaticamente.",
    })

    secAim:AddToggle("AimTargetToggle", {
        Title = "Ativar Aim Target", Default = State.AimTargetOn,
    }):OnChanged(function(v)
        if isAlive() then
            State.AimTargetOn = v
            if v then notify("Aim Target", "Ativado! Mire e pressione a hotkey.", 2) end
        end
    end)

    secAim:AddDropdown("AimTargetModeDropdown", {
        Title   = "Modo do Aim Target",
        Values  = {"Bang", "Orbit", "Stand", "Ambos"},
        Multi   = false,
        Default = State.AimTargetMode,
        Callback = function(sel)
            if isAlive() and sel then State.AimTargetMode = sel end
        end,
    })

    secAim:AddKeybind("AimTargetKey", {
        Title = "Hotkey Aim Target", Mode = "Toggle", Default = "T",
        Callback = function()
            if isAlive() and State.AimTargetOn then AimTarget.trigger() end
        end,
        ChangedCallback = function(k)
            if not isAlive() then return end
            local r = Util.resolveKeyCode(k)
            if r then State.AimTargetKey = r end
        end,
    })
end

------------------------------------------------------------------------
-- TAB: STAND
------------------------------------------------------------------------
do
    local secInfo = Tabs.Stand:AddSection("Informacoes")
    secInfo:AddParagraph({
        Title = "Sistema Stand",
        Content = "O Stand permite que voce fique posicionado ao redor de outro jogador.\n\n"
                .. "- Controle cada eixo (X, Y, Z) independentemente com sliders\n"
                .. "- X = Esquerda (-) / Direita (+)\n"
                .. "- Y = Abaixo (-) / Acima (+)\n"
                .. "- Z = Frente (-) / Atras (+)\n"
                .. "- Escolha velocidade: Normal (suave) ou Instantaneo (teleporte)\n"
                .. "- Use o Aim Target para selecionar o alvo rapidamente\n"
                .. "- Animacao exclusiva de Stand sera aplicada automaticamente\n\n"
                .. "Dica: O Stand desativa Bang/Fly/Orbit automaticamente ao ser ativado.",
    })

    local secStand = Tabs.Stand:AddSection("Configuracao do Stand")

    StandInputRef = secStand:AddInput("StandTargetInput", {
        Title = "Alvo (Nome/Display)", Default = "",
        Placeholder = "Nick do jogador...",
        Callback = function(t)
            if isAlive() then
                State.StandTarget        = t or ""
                State.CachedTargetPlayer = nil
                State.CachedTargetName   = ""
            end
        end,
    })

    StandToggleRef = secStand:AddToggle("StandActive", {
        Title = "Ativar Stand", Default = State.StandOn,
    })
    StandToggleRef:OnChanged(function(v)
        if _standToggleGuard then return end
        if not isAlive() then return end
        if v and (not State.StandTarget or State.StandTarget == "") then
            notify("Stand", "Defina o nome do alvo antes de ativar!", 2)
            _standToggleGuard = true
            pcall(function() StandToggleRef:SetValue(false) end)
            _standToggleGuard = false
            return
        end
        if v then
            if State.FlyOn then State.FlyOn = false; Kinematics.stopFly() end
            if State.Pathing then Kinematics.stopPath() end
            if State.BangOn then stopBangCleanly() end
            if State.OrbitOn then stopOrbitCleanly() end
            setStandState(true)
            notify("Stand", "Ativado! Alvo: " .. State.StandTarget, 2)
        else
            stopStandCleanly()
            notify("Stand", "Desativado.", 1.5)
        end
    end)

    secStand:AddKeybind("StandKey", {
        Title = "Hotkey Stand (Toggle)", Mode = "Toggle", Default = "G",
        Callback = function() toggleStand() end,
        ChangedCallback = function(k)
            if not isAlive() then return end
            local r = Util.resolveKeyCode(k)
            if r then State.StandKey = r end
        end,
    })

    local secPos = Tabs.Stand:AddSection("Posicionamento (Eixos Individuais)")
    secPos:AddParagraph({
        Title = "Controle por Eixo",
        Content = "Ajuste cada eixo separadamente para posicionar com precisao.\n"
                .. "X: Esquerda/Direita | Y: Cima/Baixo | Z: Frente/Atras",
    })

    addPreciseSlider(secPos, "StandOffsetXSlider", "StandOffsetXInput", {
        Title = "Offset X (Esquerda/Direita)", Default = State.StandOffsetX,
        Min = -50, Max = 50, Rounding = 1,
        Callback = function(v) if isAlive() then State.StandOffsetX = v end end,
    })

    addPreciseSlider(secPos, "StandOffsetYSlider", "StandOffsetYInput", {
        Title = "Offset Y (Cima/Baixo)", Default = State.StandOffsetY,
        Min = -50, Max = 50, Rounding = 1,
        Callback = function(v) if isAlive() then State.StandOffsetY = v end end,
    })

    addPreciseSlider(secPos, "StandOffsetZSlider", "StandOffsetZInput", {
        Title = "Offset Z (Frente/Atras)", Default = State.StandOffsetZ,
        Min = -50, Max = 50, Rounding = 1,
        Callback = function(v) if isAlive() then State.StandOffsetZ = v end end,
    })

    local secPresets = Tabs.Stand:AddSection("Presets Rapidos")
    secPresets:AddParagraph({
        Title = "Posicoes Predefinidas",
        Content = "Clique em um botao para aplicar rapidamente uma posicao.\nVoce pode ajustar os eixos depois.",
    })

    local presetPositions = {
        {name = "Acima",    x = 0,  y = 5,  z = 0},
        {name = "Abaixo",   x = 0,  y = -3, z = 0},
        {name = "Frente",   x = 0,  y = 0,  z = -3},
        {name = "Atras",    x = 0,  y = 0,  z = 3},
        {name = "Esquerda", x = -3, y = 0,  z = 0},
        {name = "Direita",  x = 3,  y = 0,  z = 0},
        {name = "Diagonal Cima-Frente",  x = 0,  y = 4,  z = -3},
        {name = "Diagonal Cima-Atras",   x = 0,  y = 4,  z = 3},
    }

    for _, preset in ipairs(presetPositions) do
        secPresets:AddButton({
            Title = preset.name .. string.format("  (X:%.0f Y:%.0f Z:%.0f)", preset.x, preset.y, preset.z),
            Callback = function()
                if not isAlive() then return end
                State.StandOffsetX = preset.x
                State.StandOffsetY = preset.y
                State.StandOffsetZ = preset.z
                notify("Stand Preset", "Posicao: " .. preset.name .. " aplicada!", 1.5)
            end,
        })
    end

    local secSpeed = Tabs.Stand:AddSection("Velocidade de Aproximacao")

    secSpeed:AddDropdown("StandSpeedModeDropdown", {
        Title   = "Modo de Velocidade",
        Values  = {"Normal", "Instantaneo"},
        Multi   = false,
        Default = State.StandSpeedMode,
        Callback = function(sel)
            if isAlive() and sel then
                State.StandSpeedMode = sel
                if sel == "Instantaneo" then
                    Kinematics.clearStand()
                end
            end
        end,
    })

    addPreciseSlider(secSpeed, "StandMoveSpeedSlider", "StandMoveSpeedInput", {
        Title = "Velocidade (Modo Normal)", Default = State.StandMoveSpeed,
        Min = 10, Max = 500, Rounding = 0,
        Callback = function(v) if isAlive() then State.StandMoveSpeed = v end end,
    })
end

------------------------------------------------------------------------
-- TAB: VISUALS
------------------------------------------------------------------------
do
    local secVis = Tabs.Visuals:AddSection("Visual")

    secVis:AddToggle("Trail", { Title = "Rastro de Luz", Default = State.VfxOn })
        :OnChanged(function(v)
            if isAlive() then
                State.VfxOn = v
                State.TargetFOV = computeTargetFOV()
            end
        end)

    secVis:AddToggle("Sonic", { Title = "Estouro Sonico", Default = State.SonicBoomOn })
        :OnChanged(function(v) if isAlive() then State.SonicBoomOn = v end end)

    local secAnim = Tabs.Visuals:AddSection("Animacoes Customizadas")
    secAnim:AddParagraph({
        Title = "Sistema de Presets",
        Content = "Escolha um pacote de animacoes prontas.\nOs presets 'Viltromita' e 'CQC' estao disponiveis.",
    })

    local function getPresetNames()
        local list = {}
        for name in pairs(ANIMATION_PRESETS) do
            list[#list + 1] = name
        end
        table.sort(list)
        return list
    end

    local function reloadAnims()
        if not isAlive() then return end
        local char = LocalPlayer.Character
        if char and char.Parent then FXEngine.loadAnims(char) end
    end

    secAnim:AddDropdown("AnimPresetDropdown", {
        Title    = "Pacote de Animacoes",
        Values   = getPresetNames(),
        Multi    = false,
        Default  = State.CurrentAnimPreset,
        Callback = function(sel)
            if not isAlive() then return end
            if sel and ANIMATION_PRESETS[sel] then
                State.CurrentAnimPreset = sel
                reloadAnims()
                notify("Animacoes", "Preset ativo: " .. sel, 2)
            end
        end,
    })

    secAnim:AddButton({
        Title = "Recarregar Animacoes",
        Callback = function()
            if not isAlive() then return end
            reloadAnims()
            notify("Animacoes", "Todas as animacoes foram recarregadas!", 2)
        end,
    })
end

------------------------------------------------------------------------
-- TAB: ESP
------------------------------------------------------------------------
do
    local secMain = Tabs.ESP:AddSection("ESP Principal")

    secMain:AddToggle("ESPToggle", { Title = "Ativar ESP", Default = State.ESPEnabled })
        :OnChanged(function(v)
            if not isAlive() then return end
            if v then ESPSystem.enable() else ESPSystem.disable() end
        end)

    addPreciseSlider(secMain, "ESPMaxDistSlider", "ESPMaxDistInput", {
        Title = "Distancia Maxima", Default = State.ESPMaxDistance,
        Min = 100, Max = 5000, Rounding = 0,
        Callback = function(v) if isAlive() then State.ESPMaxDistance = v end end,
    })

    local secInfo2 = Tabs.ESP:AddSection("Informacoes Exibidas")

    secInfo2:AddToggle("ESPRealName", { Title = "Nome Real (Roblox)", Default = State.ESPShowRealName })
        :OnChanged(function(v) if isAlive() then State.ESPShowRealName = v end end)

    secInfo2:AddToggle("ESPGameName", { Title = "Nome no Jogo (Display)", Default = State.ESPShowGameName })
        :OnChanged(function(v) if isAlive() then State.ESPShowGameName = v end end)

    secInfo2:AddToggle("ESPDistance", { Title = "Distancia", Default = State.ESPShowDistance })
        :OnChanged(function(v) if isAlive() then State.ESPShowDistance = v end end)

    secInfo2:AddToggle("ESPHealth", { Title = "Barra de Vida", Default = State.ESPShowHealth })
        :OnChanged(function(v) if isAlive() then State.ESPShowHealth = v end end)

    local secAura = Tabs.ESP:AddSection("Aura / Highlight")

    secAura:AddToggle("ESPAura", { Title = "Aura ao Redor", Default = State.ESPAuraEnabled })
        :OnChanged(function(v) if isAlive() then State.ESPAuraEnabled = v end end)

    secAura:AddColorpicker("ESPAuraColor", { Title = "Cor da Aura", Default = State.ESPAuraColor })
        :OnChanged(function(v) if isAlive() then State.ESPAuraColor = v end end)

    secAura:AddColorpicker("ESPTextColorPicker", { Title = "Cor do Texto", Default = State.ESPTextColor })
        :OnChanged(function(v) if isAlive() then State.ESPTextColor = v end end)

    addPreciseSlider(secAura, "ESPTextSizeSlider", "ESPTextSizeInput", {
        Title = "Tamanho do Texto", Default = State.ESPTextSize,
        Min = 10, Max = 22, Rounding = 0,
        Callback = function(v) if isAlive() then State.ESPTextSize = v end end,
    })

    secAura:AddButton({
        Title = "Forcar Atualizacao",
        Callback = function()
            if not isAlive() then return end
            ESPSystem.refresh()
            notify("ESP", "ESP reestruturado com sucesso!", 1.5)
        end,
    })
end

------------------------------------------------------------------------
-- TAB: WAYPOINTS
------------------------------------------------------------------------
local dropdownWp
do
    local wpNameBuffer = "Waypoint 1"

    local secReg = Tabs.Waypoints:AddSection("Registrar")

    local inputWpName = secReg:AddInput("WpName", {
        Title = "Nome", Default = "Waypoint 1",
        Placeholder = "Nome do local...",
        Callback = function(t) if isAlive() then wpNameBuffer = t or "" end end,
    })

    local function refreshDropdown(newSel)
        if not dropdownWp then return end
        local names = WaypointManager.names()
        pcall(function() dropdownWp:SetValues(names) end)
        if newSel and WaypointManager.find(newSel) then
            pcall(function() dropdownWp:SetValue(newSel) end)
            State.SelectedWp = WaypointManager.find(newSel)
        elseif #State.Waypoints > 0 then
            pcall(function() dropdownWp:SetValue(State.Waypoints[1].Name) end)
            State.SelectedWp = State.Waypoints[1]
        else
            pcall(function() dropdownWp:SetValue("Nenhum") end)
            State.SelectedWp = nil
        end
    end

    local lastSaveTime = 0
    secReg:AddButton({
        Title = "Salvar Posicao Atual",
        Callback = function()
            if not isAlive() then return end
            local now = os.clock()
            if now - lastSaveTime < 0.5 then return end
            lastSaveTime = now

            local _, _, root = getCharacter()
            if not root then
                notify("Erro", "Personagem indisponivel no momento!", 2)
                return
            end
            local base = (wpNameBuffer and wpNameBuffer ~= "") and wpNameBuffer or ("Waypoint " .. (#State.Waypoints + 1))
            local wp = WaypointManager.add(base, root.Position)
            if wp then
                State.SelectedWp = wp
                refreshDropdown(wp.Name)
                notify("Waypoint", wp.Name .. " adicionado com sucesso!", 2)
                pcall(function()
                    inputWpName:SetValue("Waypoint " .. (#State.Waypoints + 1))
                end)
            end
        end,
    })

    local secNav = Tabs.Waypoints:AddSection("Navegacao")

    addPreciseSlider(secNav, "PathSpeedSlider", "PathSpeedInput", {
        Title = "Velocidade da Caminhada", Default = State.PathSpeed,
        Min = 10, Max = 450, Rounding = 0,
        Callback = function(v) if isAlive() then State.PathSpeed = v end end,
    })

    dropdownWp = secNav:AddDropdown("WpSelect", {
        Title = "Selecionar Waypoint", Values = WaypointManager.names(),
        Multi = false, Default = 1,
        Callback = function(sel)
            if isAlive() then State.SelectedWp = WaypointManager.find(sel) end
        end,
    })

    local lastActionTime = 0
    local function debounceAction()
        local now = os.clock()
        if now - lastActionTime < 0.3 then return false end
        lastActionTime = now
        return true
    end

    secNav:AddButton({
        Title = "Teleportar",
        Callback = function()
            if not isAlive() or not debounceAction() then return end
            if not State.SelectedWp then
                notify("Aviso", "Escolha um waypoint primeiro!", 2)
                return
            end
            if Kinematics.teleport(State.SelectedWp.Position) then
                notify("Teleporte", "Posicionado em " .. State.SelectedWp.Name, 1.5)
            end
        end,
    })

    secNav:AddButton({
        Title = "Autopilot (Caminhar ate)",
        Callback = function()
            if not isAlive() or not debounceAction() then return end
            if not State.SelectedWp then
                notify("Aviso", "Selecione um waypoint!", 2)
                return
            end
            if Kinematics.startPath(State.SelectedWp.Position) then
                notify("Autopilot", "Navegando ate: " .. State.SelectedWp.Name, 2)
            end
        end,
    })

    secNav:AddButton({
        Title = "Cancelar Autopilot",
        Callback = function()
            if not isAlive() then return end
            Kinematics.stopPath()
            notify("Autopilot", "Caminhada cancelada.", 1.5)
        end,
    })

    secNav:AddButton({
        Title = "Deletar Selecionado",
        Callback = function()
            if not isAlive() or not debounceAction() then return end
            if not State.SelectedWp then
                notify("Aviso", "Selecione um waypoint valido!", 2)
                return
            end
            local nm = State.SelectedWp.Name
            if WaypointManager.delete(State.SelectedWp) then
                State.SelectedWp = nil
                refreshDropdown(nil)
                notify("Waypoint", nm .. " deletado com sucesso.", 2)
            end
        end,
    })

    secNav:AddButton({
        Title = "Deletar Todos",
        Callback = function()
            if not isAlive() or not debounceAction() then return end
            if #State.Waypoints == 0 then
                notify("Waypoints", "Sua lista ja esta vazia!", 2)
                return
            end
            local count = #State.Waypoints
            if State.Pathing then Kinematics.stopPath() end
            State.Waypoints  = {}
            State.SelectedWp = nil
            refreshDropdown(nil)
            notify("Waypoints", count .. " localizacoes removidas.", 2)
        end,
    })
end

------------------------------------------------------------------------
-- TAB: SOON (Locked Features)
------------------------------------------------------------------------
do
    local secLock = Tabs.Soon:AddSection("Area Restrita")
    secLock:AddParagraph({
        Title   = "Chave de Autenticacao Requerida",
        Content = "Esta secao contem funcoes experimentais. Entre com a KEY correta para liberar.",
    })

    local secUnlock = Tabs.Soon:AddSection("Acesso")
    local keyInput = secUnlock:AddInput("SoonKeyInput", {
        Title = "Digite a Key de Acesso", Default = "",
        Placeholder = "Chave de seguranca...",
        Callback = function() end,
    })

    local secInvis = nil
    local function buildInvisSection()
        if secInvis then return end
        secInvis = Tabs.Soon:AddSection("FE Invisibility")

        secInvis:AddParagraph({
            Title = "Como Funciona",
            Content = "Substitui sua replicacao de rede por um surrogato estatico.\nVoce ficara invisivel para os outros players.",
        })

        local invisToggle = secInvis:AddToggle("InvisToggle", {
            Title = "Ativar Invisibilidade FE", Default = false,
        })
        invisToggle:OnChanged(function(v)
            if not isAlive() then return end
            if v then Invisibility.enable() else Invisibility.disable() end
        end)

        secInvis:AddButton({
            Title = "Re-sincronizar Personagem",
            Callback = function()
                if not isAlive() then return end
                if not State.InvisOn then
                    notify("Invisibilidade", "Ative a invisibilidade primeiro!", 2)
                    return
                end
                Invisibility.refresh()
                notify("Invisibilidade", "Dados de rede atualizados.", 1.5)
            end,
        })

        secInvis:AddButton({
            Title = "Suicidio (Respawn)",
            Callback = function()
                if not isAlive() then return end
                pcall(function()
                    if LocalPlayer.Character then
                        LocalPlayer.Character:BreakJoints()
                    end
                end)
            end,
        })
    end

    secUnlock:AddButton({
        Title = "Verificar Autenticacao",
        Callback = function()
            if not isAlive() then return end
            if State.SoonUnlocked then
                notify("SOON", "Sua sessao ja esta aberta!", 2)
                return
            end
            local typed = ""
            pcall(function()
                if keyInput and keyInput.Value then
                    typed = tostring(keyInput.Value)
                end
            end)
            if typed == CONFIG.ACCESS_KEY then
                State.SoonUnlocked = true
                notify("Autenticado", "Acesso liberado com sucesso!", 3)
                buildInvisSection()
            else
                notify("Erro", "Chave incorreta. Tente novamente!", 3)
            end
        end,
    })
end

------------------------------------------------------------------------
-- TAB: SETTINGS
------------------------------------------------------------------------
do
    local secCom = Tabs.Settings:AddSection("Social")

    secCom:AddButton({
        Title = "Copiar Convite Discord",
        Callback = function()
            if not isAlive() then return end
            if Util.setClipboard(CONFIG.DiscordLink) then
                notify("Discord", "Link de convite copiado!", 2.5)
            else
                notify("Discord", "Executor nao compativel com setclipboard.", 2.5)
            end
        end,
    })

    local secHub = Tabs.Settings:AddSection("Desinstalar")

    secHub:AddButton({
        Title = "Desinjetar Nillforce Hub",
        Callback = function()
            if Uninject then Uninject() end
        end,
    })

    if SaveManager and InterfaceManager then
        pcall(function()
            SaveManager:SetLibrary(Fluent)
            InterfaceManager:SetLibrary(Fluent)
            SaveManager:IgnoreThemeSettings()
            SaveManager:SetIgnoreIndexes({})
            InterfaceManager:SetFolder("NillforceHub")
            SaveManager:SetFolder("NillforceHub/configs")
            InterfaceManager:BuildInterfaceSection(Tabs.Settings)
            SaveManager:BuildConfigSection(Tabs.Settings)
        end)
    end
end

------------------------------------------------------------------------
-- INPUT HANDLING
------------------------------------------------------------------------
GlobalMaid:Add(UserInputService.InputBegan:Connect(function(input, processed)
    if not isAlive() or processed then return end
    if input.UserInputType == Enum.UserInputType.Keyboard then
        if input.KeyCode == State.SprintKey then
            State.SprintHeld = true
        end
    end
end))

GlobalMaid:Add(UserInputService.InputEnded:Connect(function(input)
    if not isAlive() then return end
    if input.UserInputType == Enum.UserInputType.Keyboard then
        if input.KeyCode == State.SprintKey then
            State.SprintHeld = false
        end
    end
end))

------------------------------------------------------------------------
-- CHARACTER SETUP
------------------------------------------------------------------------
if LocalPlayer.Character then
    task.spawn(onCharacterAdded, LocalPlayer.Character)
end

GlobalMaid:Add(LocalPlayer.CharacterAdded:Connect(function(char)
    if not isAlive() then return end
    resetCharacterState()
    task.spawn(onCharacterAdded, char)
end))

------------------------------------------------------------------------
-- MAIN LOOP (Heartbeat)
------------------------------------------------------------------------
GlobalMaid:Add(RunService.Heartbeat:Connect(function(dt)
    if not isAlive() then return end
    local char, hum, root = getCharacter()
    if not char or not hum or not root then return end
    local Camera = Util.getCamera()
    if not Camera then return end

    -- Collision update
    State.CollisionTimer = State.CollisionTimer + dt
    if State.CollisionTimer >= CONFIG.CollisionRate then
        State.CollisionTimer = 0
        local wantNoColl = State.NoClipOn or State.BangOn or State.StandOn or State.OrbitOn
        PartsCache.setCollision(not wantNoColl)
    end

    -- Determine movement state
    local moveDir = Vector3.zero
    pcall(function() moveDir = hum.MoveDirection end)
    local isMoving = moveDir.Magnitude > 0.05
    local humState = Enum.HumanoidStateType.Running
    pcall(function() humState = hum:GetState() end)
    local grounded = (humState == Enum.HumanoidStateType.Running)
                  or (humState == Enum.HumanoidStateType.RunningNoPhysics)

    -- PRIORITY ORDER: Orbit > Stand > Bang > Fly > Path > Sprint
    if State.OrbitOn and State.OrbitTarget ~= "" then
        handleOrbit(root, hum, dt)
        State.TargetFOV = CONFIG.DefaultFOV
    elseif State.StandOn and State.StandTarget ~= "" then
        handleStand(root, hum, dt)
        State.TargetFOV = CONFIG.DefaultFOV
    elseif State.BangOn and State.BangTarget ~= "" then
        handleBang(root, hum, dt)
        State.TargetFOV = CONFIG.DefaultFOV
    elseif State.FlyOn then
        Kinematics.updateFly(root, hum, Camera)
        Util.set(hum, "WalkSpeed", 0)
        State.TargetFOV = computeTargetFOV()
    elseif State.Pathing and State.PathTarget then
        if not Util.isValid(State.PathLinearVel) then
            Kinematics.stopPath()
        elseif os.clock() - State.PathStartTime > CONFIG.PathTimeout then
            Kinematics.stopPath()
            notify("Navegacao", "O tempo limite de caminhada expirou!", 2.5)
        else
            local delta = State.PathTarget - root.Position
            local flat  = Vector3.new(delta.X, 0, delta.Z)
            local dist  = flat.Magnitude
            if dist < CONFIG.ArriveDistance then
                Kinematics.stopPath()
                notify("Autopilot", "Voce chegou ao destino!", 2)
            else
                local dir  = flat.Unit
                local vert = 0
                local yDiff = delta.Y
                if math.abs(yDiff) > 2 then
                    vert = math.clamp(yDiff * 0.4, -State.PathSpeed * 0.4, State.PathSpeed * 0.4)
                end
                if Util.isValid(State.PathLinearVel) then
                    State.PathLinearVel.VectorVelocity = Vector3.new(
                        dir.X * State.PathSpeed, vert, dir.Z * State.PathSpeed
                    )
                end
                pcall(function()
                    root.CFrame = CFrame.new(root.Position, root.Position + Vector3.new(dir.X, 0, dir.Z))
                end)
            end
        end
        Util.set(hum, "WalkSpeed", 0)
        State.TargetFOV = computeTargetFOV()
    else
        handleSprint(root, hum, dt, isMoving, grounded)
        State.TargetFOV = computeTargetFOV()
    end

    -- Animation transition
    local newMode = MotionManager.determineMode(isMoving, grounded)
    MotionManager.transitionTo(newMode, root)

    -- Water walking
    Kinematics.updateWater(root, dt)

    -- VFX
    local vfxActive = (State.MotionMode == "run" or State.MotionMode == "fly_move") and State.VfxOn
    if Util.isValid(State.Trail) then
        State.Trail.Enabled = vfxActive
    end
    if State.ColorFX then
        Util.set(State.ColorFX, "Enabled", vfxActive)
    end
    if Util.isValid(State.LoopSound) then
        local targetVol = (vfxActive and State.SonicBoomOn) and 0.9 or 0
        local alpha  = math.min(dt * 6, 1)
        local curVol = State.LoopSound.Volume
        local newVol = Util.lerp(curVol, targetVol, alpha)
        if math.abs(newVol - targetVol) < 0.01 then newVol = targetVol end
        Util.set(State.LoopSound, "Volume", newVol)
    end

    -- ESP update
    State.ESPUpdateTimer = State.ESPUpdateTimer + dt
    if State.ESPUpdateTimer >= CONFIG.ESPUpdateRate then
        State.ESPUpdateTimer = 0
        ESPSystem.update()
    end
end))

------------------------------------------------------------------------
-- RENDER LOOP (FOV Lerp)
------------------------------------------------------------------------
GlobalMaid:Add(RunService.RenderStepped:Connect(function(dt)
    if not isAlive() then return end
    local Camera = Util.getCamera()
    if not Camera then return end

    local diff = State.TargetFOV - State.CurrentFOV
    if math.abs(diff) > 0.05 then
        local alpha = 1 - math.exp(-CONFIG.FOVLerpSpeed * dt)
        State.CurrentFOV = State.CurrentFOV + diff * alpha
        Util.set(Camera, "FieldOfView", State.CurrentFOV)
    elseif math.abs(diff) > 0.001 then
        State.CurrentFOV = State.TargetFOV
        Util.set(Camera, "FieldOfView", State.TargetFOV)
    end
end))

------------------------------------------------------------------------
-- UNINJECT
------------------------------------------------------------------------
Uninject = function()
    if State.Cleaning then return end
    State.Cleaning = true
    State.Alive    = false
    rawset(_G, HUB_KEY, nil)

    -- Disable all features
    State.BangOn      = false
    State.FlyOn       = false
    State.SprintOn    = false
    State.SprintHeld  = false
    State.NoClipOn    = false
    State.WaterWalkOn = false
    State.WalkFlingOn = false
    State.Pathing     = false
    State.ESPEnabled  = false
    State.VfxOn       = false
    State.SonicBoomOn = false
    State.AimTargetOn = false
    State.InvisOn     = false
    State.OrbitOn     = false
    State.OrbitAngle  = 0
    State.StandOn     = false

    -- Destroy maids (disconnects all connections)
    pcall(function() ESPMaid:Destroy() end)
    pcall(function() CharMaid:Destroy() end)
    pcall(function() GlobalMaid:Destroy() end)

    -- Cleanup subsystems
    pcall(FXEngine.stopAllAnims)
    pcall(Kinematics.stopPath)
    pcall(Kinematics.clearFly)
    pcall(Kinematics.clearFling)
    pcall(Kinematics.clearStand)
    pcall(Kinematics.clearOrbit)
    pcall(ESPSystem.removeAll)

    -- Cleanup character
    do
        local char, hum, root = getCharacterRaw()
        if char and char.Parent then
            if root then
                local toClean = {
                    "NF_FlyAttachment", "NF_FlyLV", "NF_FlyAO",
                    "NF_PathAttachment", "NF_PathLV",
                    "NF_FlingAttachment", "NF_FlingLV", "NF_FlingAV",
                    "NF_StandAttachment", "NF_StandLV", "NF_StandAO",
                    "NF_OrbitAttachment", "NF_OrbitLV", "NF_OrbitAO",
                    "NF_LoopSound", "NF_TrailA0", "NF_TrailA1", "NF_Trail",
                }
                for _, n in ipairs(toClean) do
                    Util.cleanChildrenByName(root, n)
                end
            end

            State.LastCollisionState = nil
            State.CollisionDirty     = true
            pcall(function() PartsCache.setCollision(true) end)

            if hum then
                pcall(function()
                    hum.WalkSpeed     = State.OrigWalkSpeed
                    hum.JumpPower     = State.OrigJumpPower
                    hum.UseJumpPower  = true
                    hum.PlatformStand = false
                    local ok2, h = pcall(function() return hum.Health end)
                    if ok2 and h and h > 0 then
                        hum:ChangeState(Enum.HumanoidStateType.GettingUp)
                    end
                end)
            end
        end
    end

    -- Nil out all body mover references
    State.FlyLinearVel    = nil
    State.FlyAlignOri     = nil
    State.FlyAttachment   = nil
    State.PathLinearVel   = nil
    State.PathAttachment  = nil
    State.FlingLinearVel  = nil
    State.FlingAngularVel = nil
    State.FlingAttachment = nil
    State.StandLinearVel  = nil
    State.StandAlignOri   = nil
    State.StandAttachment = nil
    State.OrbitLinearVel  = nil
    State.OrbitAlignOri   = nil
    State.OrbitAttachment = nil
    State.Trail           = nil
    State.TrailA0         = nil
    State.TrailA1         = nil
    State.LoopSound       = nil

    -- Cleanup world objects
    State.WaterPlate = Util.destroy(State.WaterPlate)
    State.ColorFX    = Util.destroy(State.ColorFX)
    Util.cleanChildrenByName(Lighting, "NF_ColorFX")

    pcall(function()
        for _, obj in ipairs(Workspace:GetChildren()) do
            if obj.Name == "NF_Shockwave" or obj.Name == "NF_WaterPlate" then
                Util.destroy(obj)
            end
        end
    end)

    -- Reset camera
    pcall(function()
        local cam = Util.getCamera()
        if cam then cam.FieldOfView = CONFIG.DefaultFOV end
    end)

    -- Clear state tables
    State.PartsSet      = {}
    State.PartsList     = {}
    State.Waypoints     = {}
    State.ESPObjects    = {}
    State.ESPSetupLocks = {}
    State.Tracks        = {}
    NameCache           = {}

    -- Destroy UI
    pcall(function()
        if Window then
            if type(Window.Destroy) == "function" then
                Window:Destroy()
            elseif type(Window.Close) == "function" then
                Window:Close()
            end
        end
    end)

    local function cleanFluentGuis(parent)
        if not parent then return end
        pcall(function()
            for _, gui in ipairs(parent:GetChildren()) do
                if gui:IsA("ScreenGui") and gui.Name:find("Fluent") then
                    Util.destroy(gui)
                end
            end
        end)
    end
    pcall(function() cleanFluentGuis(CoreGui) end)
    pcall(function()
        local pg = LocalPlayer:FindFirstChild("PlayerGui")
        if pg then cleanFluentGuis(pg) end
    end)

    if State.ESPGuiParent then
        Util.destroy(State.ESPGuiParent)
        State.ESPGuiParent = nil
    end

    print("[NillforceHub] Desinjetado com sucesso do cliente.")
end

------------------------------------------------------------------------
-- REGISTER GLOBAL & INITIALIZE
------------------------------------------------------------------------
rawset(_G, HUB_KEY, { uninject = Uninject })

Kinematics.createWaterPlate()
Kinematics.setupLighting()
ESPSystem.init()

if SaveManager then
    pcall(function() SaveManager:LoadAutoloadConfig() end)
end

Window:SelectTab(1)
notify("Nillforce Hub", "Versao " .. CONFIG.VERSION .. " inicializada com sucesso!", 3)
