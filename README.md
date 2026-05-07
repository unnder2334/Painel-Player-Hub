--// PLAYER LIST UI - VERSÃO FINAL COM BARRA DE PESQUISA
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera

-- Limpeza de UI antiga
pcall(function()
    if CoreGui:FindFirstChild("PlayerListUI") then
        CoreGui.PlayerListUI:Destroy()
    end
end)

local playerSelecionado = nil
local ultimoCard = nil

-- Definição de Cores
local COR_VOCE = Color3.fromRGB(255, 0, 80)
local COR_ALVO = Color3.fromRGB(0, 255, 120)
local COR_NOME_PADRAO = Color3.new(1, 1, 1)

-- Criar ScreenGui
local gui = Instance.new("ScreenGui")
gui.Name = "PlayerListUI"
gui.ResetOnSpawn = false
gui.Parent = CoreGui

--// BOTÃO VOLTAR VISÃO
local exitWatchBtn = Instance.new("TextButton")
exitWatchBtn.Parent = gui
exitWatchBtn.Size = UDim2.new(0, 180, 0, 40)
exitWatchBtn.Position = UDim2.new(0.5, -90, 0.9, 0)
exitWatchBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 60)
exitWatchBtn.Text = "VOLTAR VISÃO"
exitWatchBtn.Font = Enum.Font.GothamBold
exitWatchBtn.TextColor3 = Color3.new(1, 1, 1)
exitWatchBtn.TextSize = 14
exitWatchBtn.Visible = false
exitWatchBtn.BorderSizePixel = 0
Instance.new("UICorner", exitWatchBtn).CornerRadius = UDim.new(0, 8)

--// BOTÃO "BOLINHA" PARA ABRIR
local openBtn = Instance.new("TextButton")
openBtn.Parent = gui
openBtn.Size = UDim2.new(0, 55, 0, 55)
openBtn.Position = UDim2.new(0.02, 0, 0.45, 0)
openBtn.BackgroundColor3 = COR_VOCE
openBtn.Text = "🤔"
openBtn.Font = Enum.Font.GothamBold
openBtn.TextColor3 = Color3.new(1, 1, 1)
openBtn.TextSize = 25
openBtn.Visible = false 
openBtn.BorderSizePixel = 0
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(1, 0)

--// FRAME PRINCIPAL
local mainFrame = Instance.new("Frame")
mainFrame.Parent = gui
mainFrame.Size = UDim2.new(1, 0, 1, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0

-- Topo
local topBar = Instance.new("Frame")
topBar.Parent = mainFrame
topBar.Size = UDim2.new(1, 0, 0, 65)
topBar.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
topBar.BorderSizePixel = 0

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Parent = topBar
minimizeBtn.Size = UDim2.new(0, 45, 0, 45)
minimizeBtn.Position = UDim2.new(1, -60, 0.5, -22)
minimizeBtn.BackgroundColor3 = COR_VOCE
minimizeBtn.Text = "-"
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.TextColor3 = Color3.new(1, 1, 1)
minimizeBtn.TextSize = 28
minimizeBtn.BorderSizePixel = 0
minimizeBtn.AutoButtonColor = false
Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(1, 0)

-- Container Central
local content = Instance.new("Frame")
content.Parent = mainFrame
content.Size = UDim2.new(0.85, 0, 0.75, 0)
content.Position = UDim2.new(0.075, 0, 0.15, 0)
content.BackgroundTransparency = 1

--// BARRA DE PESQUISA (NOVO)
local searchBox = Instance.new("TextBox")
searchBox.Name = "SearchBar"
searchBox.Parent = content
searchBox.Size = UDim2.new(0.65, -20, 0, 40)
searchBox.Position = UDim2.new(0, 0, 0, -50)
searchBox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
searchBox.BorderSizePixel = 0
searchBox.PlaceholderText = "Pesquisar jogador..."
searchBox.Text = ""
searchBox.Font = Enum.Font.GothamSemibold
searchBox.TextColor3 = Color3.new(1, 1, 1)
searchBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
searchBox.TextSize = 14
Instance.new("UICorner", searchBox).CornerRadius = UDim.new(0, 8)

-- Scroll da Lista
local scroll = Instance.new("ScrollingFrame")
scroll.Parent = content
scroll.Size = UDim2.new(0.65, -20, 1, 0)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 2

local layout = Instance.new("UIListLayout")
layout.Parent = scroll
layout.Padding = UDim.new(0, 10)

-- Painel de Ações
local actionPanel = Instance.new("Frame")
actionPanel.Parent = content
actionPanel.Size = UDim2.new(0.35, 0, 0.7, 0)
actionPanel.Position = UDim2.new(0.65, 10, 0, 0)
actionPanel.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
actionPanel.Visible = false
actionPanel.BorderSizePixel = 0
Instance.new("UICorner", actionPanel).CornerRadius = UDim.new(0, 20)

local buttonContainer = Instance.new("Frame")
buttonContainer.Parent = actionPanel
buttonContainer.Size = UDim2.new(1, 0, 1, -20)
buttonContainer.Position = UDim2.new(0, 0, 0, 10)
buttonContainer.BackgroundTransparency = 1

local btnLayout = Instance.new("UIListLayout")
btnLayout.Parent = buttonContainer
btnLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
btnLayout.VerticalAlignment = Enum.VerticalAlignment.Center
btnLayout.Padding = UDim.new(0, 15)

-- Função de Botão Flat
local function createFlatBtn(text, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.85, 0, 0, 50)
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.TextSize = 14
    btn.BorderSizePixel = 0
    btn.AutoButtonColor = false
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 10)
    return btn
end

local tpBtn = createFlatBtn("TELEPORTAR", COR_VOCE)
tpBtn.Parent = buttonContainer
local watchBtn = createFlatBtn("OBSERVAR", Color3.fromRGB(0, 160, 255))
watchBtn.Parent = buttonContainer
local copyBtn = createFlatBtn("COPIAR NOME", Color3.fromRGB(60, 60, 60))
copyBtn.Parent = buttonContainer

--// LÓGICAS FUNCIONAIS
copyBtn.MouseButton1Click:Connect(function()
    if playerSelecionado then
        setclipboard(playerSelecionado.Name)
        copyBtn.Text = "COPIADO!"
        task.wait(1)
        copyBtn.Text = "COPIAR NOME"
    end
end)

watchBtn.MouseButton1Click:Connect(function()
    if playerSelecionado and playerSelecionado.Character then
        local hum = playerSelecionado.Character:FindFirstChildOfClass("Humanoid")
        if hum then Camera.CameraSubject = hum exitWatchBtn.Visible = true end
    end
end)

exitWatchBtn.MouseButton1Click:Connect(function()
    local myHum = Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if myHum then Camera.CameraSubject = myHum exitWatchBtn.Visible = false end
end)

--// SISTEMA DE PESQUISA (LÓGICA PEDIDA)
searchBox:GetPropertyChangedSignal("Text"):Connect(function()
    local searchText = searchBox.Text:lower()
    for _, card in ipairs(scroll:GetChildren()) do
        if card:IsA("TextButton") then
            local playerName = card:FindFirstChild("UserDisplay").Text:lower()
            -- Lógica: Verifica se a sequência de letras existe no nome
            if string.find(playerName, searchText) then
                card.Visible = true
            else
                card.Visible = false
            end
        end
    end
end)

--// LISTA DINÂMICA
local function updateList()
    for _, v in ipairs(scroll:GetChildren()) do if v:IsA("GuiObject") then v:Destroy() end end
    
    for _, plr in ipairs(Players:GetPlayers()) do
        local card = Instance.new("TextButton")
        card.Parent = scroll
        card.Size = UDim2.new(1, -10, 0, 75)
        card.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        card.Text = ""
        card.BorderSizePixel = 0
        card.AutoButtonColor = false
        Instance.new("UICorner", card).CornerRadius = UDim.new(0, 12)
        
        local selectionStroke = Instance.new("UIStroke")
        selectionStroke.Color = COR_ALVO
        selectionStroke.Thickness = 3
        selectionStroke.Enabled = false
        selectionStroke.Parent = card

        local nameLabel = Instance.new("TextLabel")
        nameLabel.Name = "UserDisplay"
        nameLabel.Parent = card
        nameLabel.Position = UDim2.new(0, 75, 0.2, 0)
        nameLabel.Size = UDim2.new(1, -85, 0, 20)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = (plr == Players.LocalPlayer and "[VOCÊ] " or "") .. plr.DisplayName
        nameLabel.Font = Enum.Font.GothamBold
        nameLabel.TextSize = 16
        nameLabel.TextXAlignment = Enum.TextXAlignment.Left
        nameLabel.TextColor3 = (plr == Players.LocalPlayer and COR_VOCE or COR_NOME_PADRAO)

        card.MouseButton1Click:Connect(function()
            if plr == Players.LocalPlayer then return end
            if ultimoCard then
                ultimoCard.UIStroke.Enabled = false
                if ultimoCard:FindFirstChild("UserDisplay") then ultimoCard.UserDisplay.TextColor3 = COR_NOME_PADRAO end
            end
            playerSelecionado = plr
            ultimoCard = card
            selectionStroke.Enabled = true
            nameLabel.TextColor3 = COR_ALVO
            actionPanel.Visible = true
        end)

        local avatar = Instance.new("ImageLabel")
        avatar.Parent = card
        avatar.Size = UDim2.new(0, 55, 0, 55)
        avatar.Position = UDim2.new(0, 10, 0.5, -27)
        avatar.BackgroundTransparency = 1
        task.spawn(function()
            avatar.Image = Players:GetUserThumbnailAsync(plr.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)

        local ageLabel = Instance.new("TextLabel")
        ageLabel.Parent = card
        ageLabel.Position = UDim2.new(0, 75, 0.55, 0)
        ageLabel.Size = UDim2.new(1, -85, 0, 20)
        ageLabel.BackgroundTransparency = 1
        ageLabel.Text = plr.AccountAge .. " Dias"
        ageLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
        ageLabel.Font = Enum.Font.GothamMedium
        ageLabel.TextSize = 13
        ageLabel.TextXAlignment = Enum.TextXAlignment.Left
    end
end

-- Janela
minimizeBtn.MouseButton1Click:Connect(function() mainFrame.Visible = false openBtn.Visible = true end)
openBtn.MouseButton1Click:Connect(function() mainFrame.Visible = true openBtn.Visible = false end)

tpBtn.MouseButton1Click:Connect(function()
    if playerSelecionado and playerSelecionado.Character then
        local p1 = Players.LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        local p2 = playerSelecionado.Character:FindFirstChild("HumanoidRootPart")
        if p1 and p2 then p1.CFrame = p2.CFrame * CFrame.new(0, 0, 3) end
    end
end)

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function() scroll.CanvasSize = UDim2.new(0, 0, 0, layout.AbsoluteContentSize.Y + 10) end)
Players.PlayerAdded:Connect(updateList)
Players.PlayerRemoving:Connect(updateList)
updateList()

-- Arrastar Bolinha
local dragging, dragStart, startPos
openBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true dragStart = input.Position startPos = openBtn.Position
    end
end)
UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        openBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)
openBtn.InputEnded:Connect(function(input) dragging = false end)
