--[[
KrolekHub - Universal ESP
Made is script: https://t.me/KrolekChannelScripts
--]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer

--// ================= WATERMARK =================
do
    local gui = Instance.new("ScreenGui")
    gui.ResetOnSpawn = false
    gui.Parent = CoreGui

    local frame = Instance.new("Frame")
    frame.Parent = gui
    frame.Size = UDim2.new(0, 460, 0, 140)
    frame.Position = UDim2.new(0.5, -230, 0.4, 0)
    frame.BackgroundColor3 = Color3.fromRGB(18,18,18)
    frame.BorderSizePixel = 0
    frame.BackgroundTransparency = 1
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0,26)

    local text = Instance.new("TextLabel")
    text.Parent = frame
    text.Size = UDim2.new(1, -40, 1, -40)
    text.Position = UDim2.new(0, 20, 0, 20)
    text.BackgroundTransparency = 1
    text.Text = "Made is script:\nhttps://t.me/KrolekChannelScripts"
    text.Font = Enum.Font.GothamBold
    text.TextScaled = true
    text.TextColor3 = Color3.new(1,1,1)
    text.TextTransparency = 1
    text.ZIndex = 2
    text.TextStrokeTransparency = 0.4

    TweenService:Create(frame, TweenInfo.new(0.6), {BackgroundTransparency = 0}):Play()
    TweenService:Create(text, TweenInfo.new(0.6), {TextTransparency = 0}):Play()

    task.delay(5,function()
        TweenService:Create(frame, TweenInfo.new(1), {BackgroundTransparency = 1}):Play()
        TweenService:Create(text, TweenInfo.new(1), {TextTransparency = 1}):Play()
        task.wait(1)
        gui:Destroy()
        KrolekHub()
    end)
end

--// ================= KrolekHub MENU =================
function KrolekHub()
    local Gui = Instance.new("ScreenGui", CoreGui)
    Gui.ResetOnSpawn = false

    local Main = Instance.new("Frame", Gui)
    Main.Size = UDim2.new(0, 400, 0, 70)
    Main.Position = UDim2.new(0.05,0,0.05,0)
    Main.BackgroundColor3 = Color3.fromRGB(22,22,22)
    Main.BorderSizePixel = 0
    Main.Active = true
    Main.Draggable = true
    Instance.new("UICorner", Main).CornerRadius = UDim.new(0,18)

    local Layout = Instance.new("UIListLayout", Main)
    Layout.FillDirection = Enum.FillDirection.Horizontal
    Layout.Padding = UDim.new(0,10)
    Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    Layout.VerticalAlignment = Enum.VerticalAlignment.Center

    ESPState = {Box=false, Aura=false, Health=false}

    local function Toggle(name,key)
        local b = Instance.new("TextButton", Main)
        b.Size = UDim2.new(0, 120, 0, 50)
        b.Font = Enum.Font.GothamBold
        b.TextScaled = true
        b.TextColor3 = Color3.new(1,1,1)
        b.Text = name..": OFF"
        Instance.new("UICorner", b).CornerRadius = UDim.new(0,12)
        b.BackgroundColor3 = Color3.fromRGB(120,40,40)

        b.MouseButton1Click:Connect(function()
            ESPState[key] = not ESPState[key]
            if ESPState[key] then
                b.Text = name..": ON"
                b.BackgroundColor3 = Color3.fromRGB(40,120,40)
            else
                b.Text = name..": OFF"
                b.BackgroundColor3 = Color3.fromRGB(120,40,40)
            end
        end)
    end

    Toggle("Box ESP","Box")
    Toggle("Aura ESP","Aura")
    Toggle("Health ESP","Health")

    -- Кнопка убрать меню в сторону
    local hideBtn = Instance.new("TextButton", Main)
    hideBtn.Size = UDim2.new(0,50,0,50)
    hideBtn.Text = "⇦"
    hideBtn.Font = Enum.Font.GothamBold
    hideBtn.TextScaled = true
    hideBtn.BackgroundColor3 = Color3.fromRGB(60,60,60)
    Instance.new("UICorner", hideBtn).CornerRadius = UDim.new(0,12)

    hideBtn.MouseButton1Click:Connect(function()
        if Main.Position.X.Scale > 0.6 then
            Main.Position = UDim2.new(0.05,0,Main.Position.Y.Scale,0)
        else
            Main.Position = UDim2.new(0.8,0,Main.Position.Y.Scale,0)
        end
    end)
end

--// ================= ESP LOGIC =================
local function DrawESP()
    RunService.RenderStepped:Connect(function()
        for _,plr in pairs(Players:GetPlayers()) do
            if plr~=LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = plr.Character.HumanoidRootPart

                -- Aura ESP
                if ESPState.Aura then
                    if not hrp:FindFirstChild("KrolekAura") then
                        local part = Instance.new("BoxHandleAdornment")
                        part.Name = "KrolekAura"
                        part.Adornee = hrp
                        part.AlwaysOnTop = true
                        part.ZIndex = 10
                        part.Size = Vector3.new(4,6,2)
                        part.Transparency = 0.7
                        part.Color3 = Color3.fromRGB(255,0,0)
                        part.Parent = hrp
                    end
                else
                    if hrp:FindFirstChild("KrolekAura") then
                        hrp:FindFirstChild("KrolekAura"):Destroy()
                    end
                end

                -- Box ESP
                if ESPState.Box then
                    if not hrp:FindFirstChild("KrolekBox") then
                        local box = Instance.new("BoxHandleAdornment")
                        box.Name = "KrolekBox"
                        box.Adornee = hrp
                        box.AlwaysOnTop = true
                        box.ZIndex = 10
                        box.Size = Vector3.new(2,4,1)
                        box.Transparency = 0.5
                        box.Color3 = Color3.fromRGB(0,255,0)
                        box.Parent = hrp
                    end
                else
                    if hrp:FindFirstChild("KrolekBox") then
                        hrp:FindFirstChild("KrolekBox"):Destroy()
                    end
                end

                -- Health ESP
                if ESPState.Health then
                    local hum = plr.Character:FindFirstChild("Humanoid")
                    if hum then
                        if not hrp:FindFirstChild("KrolekHealth") then
                            local bill = Instance.new("BillboardGui")
                            bill.Name = "KrolekHealth"
                            bill.Size = UDim2.new(0,50,0,20)
                            bill.Adornee = hrp
                            bill.AlwaysOnTop = true
                            bill.StudsOffset = Vector3.new(0,3,0)
                            local text = Instance.new("TextLabel")
                            text.Size = UDim2.new(1,0,1,0)
                            text.BackgroundTransparency = 1
                            text.TextColor3 = Color3.new(1,0,0)
                            text.Font = Enum.Font.GothamBold
                            text.TextScaled = true
                            text.Text = hum.Health.."/"..hum.MaxHealth
                            text.Parent = bill
                            bill.Parent = hrp
                        else
                            hrp.KrolekHealth.TextLabel.Text = hum.Health.."/"..hum.MaxHealth
                        end
                    end
                else
                    if hrp:FindFirstChild("KrolekHealth") then
                        hrp:FindFirstChild("KrolekHealth"):Destroy()
                    end
                end
            end
        end
    end)
end

DrawESP()
