-- SERVIÇOS
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui") -- Melhor para não sumir

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- VARIÁVEIS DE ESTADO
local fovEnabled = false
local fovValue = 70
local menuVisible = true
local draggingSlider = false

-- CRIAR INTERFACE NO COREGUI (Mais difícil de ser bloqueada)
local sg = Instance.new("ScreenGui")
sg.Name = "AntiFovSystem_D"
sg.ResetOnSpawn = false
-- Tenta colocar no CoreGui, se falhar (dependendo do executor), vai para PlayerGui
local success, err = pcall(function()
    sg.Parent = CoreGui
end)
if not success then
    sg.Parent = player:WaitForChild("PlayerGui")
end

-- FUNÇÃO DE ARRASTE PARA MOBILE (SMOOTH)
local function makeDraggable(gui)
    local dragging, dragInput, dragStart, startPos
    gui.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = gui.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            gui.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    gui.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- 1. BOTÃO FLUTUANTE MÉDIO COM "D"
local floatBtn = Instance.new("TextButton", sg)
floatBtn.Size = UDim2.new(0, 55, 0, 55) -- Tamanho Médio
floatBtn.Position = UDim2.new(0, 20, 0.5, -27)
floatBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
floatBtn.Text = "D"
floatBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
floatBtn.Font = Enum.Font.GothamBold
floatBtn.TextSize = 24
floatBtn.ZIndex = 10

local floatCorner = Instance.new("UICorner", floatBtn)
floatCorner.CornerRadius = UDim.new(0, 12)
local floatStroke = Instance.new("UIStroke", floatBtn)
floatStroke.Thickness = 2
floatStroke.Color = Color3.fromRGB(0, 150, 255)

makeDraggable(floatBtn)

-- 2. PAINEL PRINCIPAL
local mainFrame = Instance.new("Frame", sg)
mainFrame.Size = UDim2.new(0, 240, 0, 170)
mainFrame.Position = UDim2.new(0.5, -120, 0.5, -85)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
mainFrame.Visible = true
mainFrame.BorderSizePixel = 0

Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)
local mainStroke = Instance.new("UIStroke", mainFrame)
mainStroke.Thickness = 2
mainStroke.Color = Color3.fromRGB(40, 40, 40)

-- TÍTULO (Também serve para arrastar o menu)
local title = Instance.new("TextLabel", mainFrame)
title.Size = UDim2.new(1, 0, 0, 40)
title.Text = "FOV SYSTEM"
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.GothamBold
title.BackgroundTransparency = 1
makeDraggable(mainFrame)

-- 3. BOTÃO RETANGULAR (ON/OFF)
local toggleBtn = Instance.new("TextButton", mainFrame)
toggleBtn.Size = UDim2.new(0.85, 0, 0, 40)
toggleBtn.Position = UDim2.new(0.075, 0, 0.25, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(150, 40, 40)
toggleBtn.Text = "DESATIVADO"
toggleBtn.TextColor3 = Color3.new(1, 1, 1)
toggleBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", toggleBtn)

-- 4. SLIDER E VALOR
local sliderLabel = Instance.new("TextLabel", mainFrame)
sliderLabel.Size = UDim2.new(1, 0, 0, 20)
sliderLabel.Position = UDim2.new(0, 0, 0.55, 0)
sliderLabel.Text = "CAMPO DE VISÃO: 70"
sliderLabel.TextColor3 = Color3.new(1, 1, 1)
sliderLabel.BackgroundTransparency = 1

local sliderBack = Instance.new("Frame", mainFrame)
sliderBack.Size = UDim2.new(0.85, 0, 0, 12)
sliderBack.Position = UDim2.new(0.075, 0, 0.75, 0)
sliderBack.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
Instance.new("UICorner", sliderBack)

local sliderBar = Instance.new("Frame", sliderBack)
sliderBar.Size = UDim2.new(0.44, 0, 1, 0)
sliderBar.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
Instance.new("UICorner", sliderBar)

--- LOGICA DE FUNCIONAMENTO ---

-- Abrir/Fechar Menu
floatBtn.MouseButton1Click:Connect(function()
    menuVisible = not menuVisible
    mainFrame.Visible = menuVisible
end)

-- Botão ON/OFF
toggleBtn.MouseButton1Click:Connect(function()
    fovEnabled = not fovEnabled
    if fovEnabled then
        toggleBtn.Text = "ATIVADO"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(40, 150, 40)
    else
        toggleBtn.Text = "DESATIVADO"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(150, 40, 40)
        camera.FieldOfView = 70
    end
end)

-- Slider Mobile (Touch)
local function updateSlider(input)
    local ratio = math.clamp((input.Position.X - sliderBack.AbsolutePosition.X) / sliderBack.AbsoluteSize.X, 0, 1)
    sliderBar.Size = UDim2.new(ratio, 0, 1, 0)
    fovValue = math.floor(30 + (ratio * (120 - 30)))
    sliderLabel.Text = "CAMPO DE VISÃO: " .. tostring(fovValue)
end

sliderBack.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingSlider = true
        updateSlider(input)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if draggingSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        updateSlider(input)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingSlider = false
    end
end)

-- LOOP ANTI-FOV (RENDER STEPPED)
RunService.RenderStepped:Connect(function()
    if fovEnabled then
        camera.FieldOfView = fovValue
    end
end)
