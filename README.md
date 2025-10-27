-- Serviços
local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

-- GUI principal
local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
gui.Name = "BrainrotAutoGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true

-- Janela de entrada
local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0.5, 0, 0.4, 0)
frame.Position = UDim2.new(0.25, 0, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
frame.BorderSizePixel = 0
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.ClipsDescendants = true
frame.Active = true
Instance.new("UICorner", frame)

-- Título
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, -20, 0.2, 0)
title.Position = UDim2.new(0, 10, 0.05, 0)
title.Text = "🚀 Envie seu link do servidor privado com consentimento"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.BackgroundTransparency = 1
title.TextScaled = true
title.Font = Enum.Font.GothamBold

-- Caixa de texto
local textbox = Instance.new("TextBox", frame)
textbox.Size = UDim2.new(0.9, 0, 0.25, 0)
textbox.Position = UDim2.new(0.05, 0, 0.3, 0)
textbox.PlaceholderText = "Cole o link do servidor privado aqui"
textbox.Text = ""
textbox.TextScaled = true
textbox.Font = Enum.Font.Gotham
textbox.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
textbox.TextColor3 = Color3.fromRGB(255, 255
