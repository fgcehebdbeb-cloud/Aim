-- AIMBOT PRO V3 (UPGRADED + UI CONTROL)

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/KavoLib.lua"))()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local mouse = player:GetMouse()
local camera = workspace.CurrentCamera

-------------------------
-- CONFIG
-------------------------

local settings = {
Enabled = false,
Smoothness = 0.25,
FOVRadius = 150,
AimPart = "Head",
ShowFOV = true,
Prediction = 0.12,
HoldToAim = false
}

local aiming = false
local uiOpen = true -- CONTROLE DA UI

-------------------------
-- FOV
-------------------------

local fov = Drawing.new("Circle")
fov.Radius = settings.FOVRadius
fov.Visible = false
fov.Thickness = 2
fov.Color = Color3.fromRGB(255,50,100)
fov.Transparency = 0.5
fov.Filled = false

-------------------------
-- VISIBILITY CHECK
-------------------------

local function isVisible(targetPart)
local origin = camera.CFrame.Position
local direction = (targetPart.Position - origin)

local rayParams = RaycastParams.new()
rayParams.FilterDescendantsInstances = {player.Character}
rayParams.FilterType = Enum.RaycastFilterType.Blacklist

local result = workspace:Raycast(origin, direction, rayParams)

if result then
return result.Instance:IsDescendantOf(targetPart.Parent)
end

return true
end

-------------------------
-- TARGET SYSTEM
-------------------------

local function getTarget()

local best = nil
local shortest = math.huge

for _,p in pairs(Players:GetPlayers()) do

if p ~= player and p.Character and p.Character:FindFirstChild("Humanoid") then

if p.Team ~= nil and player.Team ~= nil then
if p.Team == player.Team then
continue
end
end

local hum = p.Character.Humanoid
if hum.Health <= 0 then continue end

local part = p.Character:FindFirstChild(settings.AimPart) or p.Character:FindFirstChild("Head")
if not part then continue end

local pos, onScreen = camera:WorldToViewportPoint(part.Position)

if onScreen then

local dist = (Vector2.new(mouse.X,mouse.Y) - Vector2.new(pos.X,pos.Y)).Magnitude

if dist < settings.FOVRadius then
if isVisible(part) then

local score = dist + (100 - hum.Health)

if score < shortest then
shortest = score
best = p
end

end
end
end
end
end

return best
end

-------------------------
-- AIM
-------------------------

local function aim(target)

local part = target.Character:FindFirstChild(settings.AimPart)
if not part then return end

local velocity = part.Velocity * settings.Prediction
local predicted = part.Position + velocity

local pos, onScreen = camera:WorldToViewportPoint(predicted)

if onScreen then

local current = Vector2.new(mouse.X,mouse.Y)
local targetPos = Vector2.new(pos.X,pos.Y)

local new = current:Lerp(targetPos, settings.Smoothness)

mousemoverel(new.X - current.X, new.Y - current.Y)

end
end

-------------------------
-- INPUT
-------------------------

local lastTap = 0

UIS.InputBegan:Connect(function(input, gp)
if gp then return end

-- ABRIR / FECHAR MENU (INSERT)
if input.KeyCode == Enum.KeyCode.Insert then
uiOpen = not uiOpen
Library:ToggleUI()
end

if input.UserInputType == Enum.UserInputType.MouseButton2 then
aiming = true
end

if input.UserInputType == Enum.UserInputType.Touch then
local now = tick()
if now - lastTap < 0.3 then
settings.Enabled = not settings.Enabled
end
lastTap = now
end

end)

UIS.InputEnded:Connect(function(input)
if input.UserInputType == Enum.UserInputType.MouseButton2 then
aiming = false
end
end)

-------------------------
-- UI
-------------------------

local Window = Library.CreateLib("🔥 Aimbot Pro V3", "DarkTheme")
local Tab = Window:NewTab("Main")
local Sec = Tab:NewSection("Controle")

Sec:NewToggle("Ativar Aimbot", "", function(v)
settings.Enabled = v
end)

Sec:NewToggle("Segurar pra mirar", "", function(v)
settings.HoldToAim = v
end)

Sec:NewToggle("Mostrar FOV", "", function(v)
settings.ShowFOV = v
end)

Sec:NewSlider("Suavidade", "", 100, 1, function(v)
settings.Smoothness = v/100
end)

Sec:NewSlider("FOV", "", 500, 50, function(v)
settings.FOVRadius = v
fov.Radius = v
end)

Sec:NewSlider("Predição", "", 50, 0, function(v)
settings.Prediction = v/100
end)

-------------------------
-- LOOP
-------------------------

RunService.RenderStepped:Connect(function()

fov.Position = Vector2.new(mouse.X,mouse.Y)
fov.Visible = settings.ShowFOV and settings.Enabled
fov.Radius = settings.FOVRadius

if settings.Enabled then

if settings.HoldToAim and not aiming then return end

local target = getTarget()

if target then
fov.Color = Color3.fromRGB(0,255,100)
aim(target)
else
fov.Color = Color3.fromRGB(255,50,100)
end

end

end)
