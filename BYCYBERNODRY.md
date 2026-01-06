--[[ 
    Ugc Script Hub - PHYSICAL REAPER (NO-KICK)
    - Kill 360: Movimentação baseada em física (Anti-Exploit).
    - Colado no Tronco: Raio de 2.1 studs.
    - Auto TP: PRIORIDADE TOTAL (Leva você do Cube para a Farm).
    - BY CYBERNODRY
]]

local player = game.Players.LocalPlayer
local rs = game:GetService("RunService")

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "UgcScriptHub_V91"
ScreenGui.Parent = game:GetService("CoreGui")

local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
MainFrame.Position = UDim2.new(0.5, -110, 0.5, -150)
MainFrame.Size = UDim2.new(0, 220, 0, 310)
MainFrame.Active = true
MainFrame.Draggable = true
Instance.new("UICorner", MainFrame)

local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "Ugc Script Hub"
Title.TextColor3 = Color3.fromRGB(0, 255, 150)
Title.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 15
Instance.new("UICorner", Title)

local function createMenuBtn(text, pos)
    local b = Instance.new("TextButton")
    b.Parent = MainFrame
    b.Position = pos
    b.Size = UDim2.new(0.9, 0, 0, 45)
    b.Text = text
    b.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    Instance.new("UICorner", b)
    return b
end

local ComboBtn = createMenuBtn("KILL 360 (FISICO)", UDim2.new(0.05, 0, 0.16, 0))
local AutoTPBtn = createMenuBtn("Auto TP (5s): OFF", UDim2.new(0.05, 0, 0.33, 0))
local DeathTPBtn = createMenuBtn("Morte TP: OFF", UDim2.new(0.05, 0, 0.5, 0))

local Credits = Instance.new("TextLabel")
Credits.Parent = MainFrame
Credits.Position = UDim2.new(0, 0, 0.88, 0)
Credits.Size = UDim2.new(1, 0, 0, 30)
Credits.Text = "BY CYBERNODRY"
Credits.TextColor3 = Color3.fromRGB(255, 255, 255)
Credits.BackgroundTransparency = 1
Credits.Font = Enum.Font.GothamBold
Credits.TextSize = 16

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Parent = MainFrame
MinimizeBtn.Position = UDim2.new(0.75, 0, 0, 10)
MinimizeBtn.Size = UDim2.new(0, 20, 0, 20)
MinimizeBtn.Text = "-"
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
MinimizeBtn.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", MinimizeBtn)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = MainFrame
CloseBtn.Position = UDim2.new(0.88, 0, 0, 10)
CloseBtn.Size = UDim2.new(0, 20, 0, 20)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", CloseBtn)

local function checkIsOnCube(char)
    if not char or not char:FindFirstChild("HumanoidRootPart") then return false end
    local ray = Ray.new(char.HumanoidRootPart.Position, Vector3.new(0, -15, 0))
    local part = workspace:FindPartOnRay(ray, char)
    return (part and part.Name == "Cube")
end

local comboActive, autoTPActive, deathTPActive = false, false, false
local lastDeathPos, angle, minimized = nil, 0, false

task.spawn(function()
    while true do
        if autoTPActive and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = player.Character.HumanoidRootPart
            local zone = workspace:FindFirstChild("5XTimezoneTouch")
            local tpPart = zone and zone:FindFirstChild("TouchPart")
            if tpPart then
                hrp.CFrame = tpPart.CFrame
            end
        end
        task.wait(5)
    end
end)

rs.Heartbeat:Connect(function()
    if comboActive and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        if checkIsOnCube(player.Character) then return end
        
        local myHrp = player.Character.HumanoidRootPart
        local myHum = player.Character:FindFirstChild("Humanoid")
        local target, dist = nil, 20
        
        for _, v in pairs(game.Players:GetPlayers()) do
            if v ~= player and v.Character and v.Character:FindFirstChild("Humanoid") and v.Character.Humanoid.Health > 0 then
                if not checkIsOnCube(v.Character) then
                    local eHrp = v.Character:FindFirstChild("HumanoidRootPart")
                    if eHrp then
                        local d = (myHrp.Position - eHrp.Position).Magnitude
                        if d < dist then target, dist = eHrp, d end
                    end
                end
            end
        end
        
        if target and myHum then
            local tool = player.Character:FindFirstChildOfClass("Tool") or player.Backpack:FindFirstChildOfClass("Tool")
            if tool then tool.Parent = player.Character tool:Activate() end
            
            angle = angle + 0.15 
            local offset = Vector3.new(math.cos(angle) * 2.1, 0, math.sin(angle) * 2.1)
            local finalPos = target.Position + offset
            
            -- MOVIMENTAÇÃO POR VELOCIDADE (Bypass Kick)
            myHrp.CFrame = CFrame.new(myHrp.Position, target.Position)
            myHrp.Velocity = (finalPos - myHrp.Position) * 15 -- Empurra o corpo fisicamente
        end
    end
end)

task.spawn(function()
    while task.wait(0.5) do
        if deathTPActive and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            lastDeathPos = player.Character.HumanoidRootPart.CFrame
        end
    end
end)

player.CharacterAdded:Connect(function(char)
    if deathTPActive and lastDeathPos then
        task.wait(2)
        char:WaitForChild("HumanoidRootPart").CFrame = lastDeathPos
    end
end)

MinimizeBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    MainFrame:TweenSize(minimized and UDim2.new(0, 220, 0, 40) or UDim2.new(0, 220, 0, 310), "Out", "Quad", 0.3, true)
    local v = not minimized
    ComboBtn.Visible, AutoTPBtn.Visible, DeathTPBtn.Visible, Credits.Visible = v, v, v, v
end)

CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

ComboBtn.MouseButton1Click:Connect(function()
    comboActive = not comboActive
    ComboBtn.BackgroundColor3 = comboActive and Color3.fromRGB(0, 150, 255) or Color3.fromRGB(40, 40, 40)
end)

AutoTPBtn.MouseButton1Click:Connect(function()
    autoTPActive = not autoTPActive
    AutoTPBtn.Text = autoTPActive and "Auto TP: ATIVO" or "Auto TP (5s): OFF"
    AutoTPBtn.BackgroundColor3 = autoTPActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(40, 40, 40)
end)

DeathTPBtn.MouseButton1Click:Connect(function()
    deathTPActive = not deathTPActive
    DeathTPBtn.BackgroundColor3 = deathTPActive and Color3.fromRGB(200, 150, 0) or Color3.fromRGB(40, 40, 40)
end)
