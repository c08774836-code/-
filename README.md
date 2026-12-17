-- ================================================
-- LUCKY BLOCK ALL-IN-ONE (มือถือ)
-- วางใน Command Bar → Enter → Play
-- ================================================

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")
local StarterPlayerScripts = game:GetService("StarterPlayer"):WaitForChild("StarterPlayerScripts")

-- ลบของเก่า
for _, obj in ipairs(Workspace:GetChildren()) do
    if obj.Name == "LuckyBlocks" then obj:Destroy() end
end
for _, obj in ipairs(ReplicatedStorage:GetChildren()) do
    if obj.Name == "SpawnLuckyBlock" or obj.Name == "LuckyBlockTool" then obj:Destroy() end
end
local oldS = ServerScriptService:FindFirstChild("LuckyBlockServer_AIO")
if oldS then oldS:Destroy() end
local oldC = StarterPlayerScripts:FindFirstChild("LuckyBlockClient_AIO")
if oldC then oldC:Destroy() end

-- ==== Folder + Template ====
local folder = Instance.new("Folder")
folder.Name = "LuckyBlocks"
folder.Parent = Workspace

local template = Instance.new("Part")
template.Name = "BlockTemplate"
template.Anchored = true
template.Transparency = 1
template.CanCollide = false
template.Size = Vector3.new(4, 4, 4)
template.Parent = folder

-- ==== Tool ต้นแบบ ====
local toolTemplate = Instance.new("Tool")
toolTemplate.Name = "LuckyBlockTool"
toolTemplate.RequiresHandle = true
toolTemplate.CanBeDropped = false

local handle = Instance.new("Part")
handle.Name = "Handle"
handle.Size = Vector3.new(1, 1, 1)
handle.Transparency = 0
handle.CanCollide = false
handle.Anchored = false
handle.Color = Color3.fromRGB(255, 215, 0)
handle.Material = Enum.Material.Neon
handle.Parent = toolTemplate
toolTemplate.Parent = ReplicatedStorage

-- ==== Remote ====
local remote = Instance.new("RemoteEvent")
remote.Name = "SpawnLuckyBlock"
remote.Parent = ReplicatedStorage

-- ==== Server Script ====
local serverScript = Instance.new("Script")
serverScript.Name = "LuckyBlockServer_AIO"
serverScript.Source = [[
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local folder = Workspace:WaitForChild("LuckyBlocks")
local template = folder:WaitForChild("BlockTemplate")
local toolTemplate = ReplicatedStorage:WaitForChild("LuckyBlockTool")
local remote = ReplicatedStorage:WaitForChild("SpawnLuckyBlock")

local MAX_ITEMS = 100

local function countItems(player)
    local n = 0
    local bp = player:FindFirstChild("Backpack")
    if bp then
        for _, item in ipairs(bp:GetChildren()) do
            if item:IsA("Tool") and item.Name == "LuckyBlockTool" then n += 1 end
        end
    end
    local char = player.Character
    if char then
        for _, item in ipairs(char:GetChildren()) do
            if item:IsA("Tool") and item.Name == "LuckyBlockTool" then n += 1 end
        end
    end
    return n
end

local function placeBlock(player)
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end

    local pos = root.Position + root.CFrame.LookVector * 6
    pos = Vector3.new(pos.X, 6, pos.Z)

    local block = template:Clone()
    block.Name = "LuckyBlock"
    block.Transparency = 0
    block.CanCollide = true
    block.Anchored = true
    block.Size = Vector3.new(4, 4, 4)
    block.Color = Color3.fromRGB(255, 255, 255)
    block.Position = pos
    block.Parent = folder

    local effect = Instance.new("SelectionBox")
    effect.Adornee = block
    effect.Color3 = Color3.fromRGB(255, 215, 0)
    effect.LineThickness = 0.1
    effect.Parent = block
    task.delay(0.5, function() effect:Destroy() end)

    block.Touched:Connect(function(hit)
        if block:GetAttribute("Hit") then return end
        local p = Players:GetPlayerFromCharacter(hit.Parent)
        if not p then return end
        block:SetAttribute("Hit", true)
        block.Color = Color3.fromRGB(255, 215, 0)
        task.wait(0.2)
        block:Destroy()
    end)
end

remote.OnServerEvent:Connect(function(player)
    if countItems(player) >= MAX_ITEMS then return end
    local backpack = player:FindFirstChild("Backpack")
    if not backpack then return end

    local tool = toolTemplate:Clone()
    tool.Name = "LuckyBlockTool"
    tool.Parent = backpack

    tool.Activated:Connect(function()
        placeBlock(player)
        tool:Destroy()
    end)
end)

print("[LuckyBlock] Server พร้อมแล้ว")
]]
serverScript.Parent = ServerScriptService

-- ==== Client Script (ปุ่มบนจอมือถือ) ====
local clientScript = Instance.new("LocalScript")
clientScript.Name = "LuckyBlockClient_AIO"
clientScript.Source = [[
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local remote = ReplicatedStorage:WaitForChild("SpawnLuckyBlock")

-- สร้าง GUI ปุ่ม
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LuckyBlockGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

local button = Instance.new("TextButton")
button.Name = "SpawnButton"
button.Size = UDim2.new(0, 120, 0, 120)
button.Position = UDim2.new(1, -140, 1, -180)
button.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
button.BackgroundTransparency = 0.1
button.BorderSizePixel = 0
button.Text = "🎲\nเสกบล็อก"
button.TextColor3 = Color3.fromRGB(60, 40, 0)
button.TextScaled = true
button.Font = Enum.Font.GothamBold
button.AutoButtonColor = true
button.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 20)
corner.Parent = button

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(200, 140, 0)
stroke.Thickness = 4
stroke.Parent = button

-- กดแล้วเสก (มีคูลดาวน์ 0.2 วิ)
local COOLDOWN = 0.2
local lastTime = 0
button.Activated:Connect(function()
    if tick() - lastTime < COOLDOWN then return end
    lastTime = tick()
    remote:FireServer()
end)

-- เอฟเฟกต์กด
button.MouseButton1Down:Connect(function()
    button.Size = UDim2.new(0, 110, 0, 110)
end)
button.MouseButton1Up:Connect(function()
    button.Size = UDim2.new(0, 120, 0, 120)
end)
]]
clientScript.Parent = StarterPlayerScripts

print("[LuckyBlock] ติดตั้งเสร็จ! กด Play แล้วกดปุ่ม 🎲 บนจอได้เลย")
