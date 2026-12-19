--================================
--          LỰC ĐẸP TRAI
--================================

local Players = game:GetService("Players")
local Player = Players.LocalPlayer

local GUI = Instance.new("ScreenGui")
GUI.Name = "LUC_DEP_TRAI"
GUI.ResetOnSpawn = false
GUI.Parent = Player:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(300, 310)
Main.Position = UDim2.new(0.5, -150, 0.5, -155)
Main.BackgroundColor3 = Color3.fromRGB(25,25,35)
Main.Active = true
Main.Draggable = true
Main.Parent = GUI

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0,45)
Title.BackgroundColor3 = Color3.fromRGB(0,170,120)
Title.Text = "LỰC ĐẸP TRAI"
Title.TextScaled = true
Title.TextColor3 = Color3.new(1,1,1)
Title.Parent = Main

local function MakeButton(name,y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1,-30,0,38)
    b.Position = UDim2.fromOffset(15,y)
    b.BackgroundColor3 = Color3.fromRGB(50,50,65)
    b.TextColor3 = Color3.new(1,1,1)
    b.Text = name
    b.Parent = Main
    return b
end

local Level = MakeButton("LEVEL: Loading...",55)
local ESP = MakeButton("ESP: OFF",105)
local Quest = MakeButton("THEO DÕI NHIỆM VỤ",155)
local Close = MakeButton("ĐÓNG MENU",205)

-- Cập nhật Level
task.spawn(function()
    while GUI.Parent do
        local data = Player:FindFirstChild("Data")
        local lv = data and data:FindFirstChild("Level")

        if lv then
            Level.Text = "LEVEL: "..lv.Value
        end

        task.wait(1)
    end
end)

-- ESP
local enabled = false
local function UpdateESP()
    for _,p in ipairs(Players:GetPlayers()) do
        if p ~= Player and p.Character then
            local old = p.Character:FindFirstChild("LucESP")
            if old then old:Destroy() end

            if enabled then
                local h = Instance.new("Highlight")
                h.Name = "LucESP"
                h.Adornee = p.Character
                h.FillColor = Color3.fromRGB(0,255,100)
                h.Parent = p.Character
            end
        end
    end
end

ESP.MouseButton1Click:Connect(function()
    enabled = not enabled
    ESP.Text = enabled and "ESP: ON" or "ESP: OFF"
    UpdateESP()
end)

Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function()
        task.wait(1)
        UpdateESP()
    end)
end)

Quest.MouseButton1Click:Connect(function()
    Quest.Text = "ĐANG THEO DÕI NHIỆM VỤ"
end)

Close.MouseButton1Click:Connect(function()
    GUI:Destroy()
end)

print("LUC DEP TRAI LOADED")
