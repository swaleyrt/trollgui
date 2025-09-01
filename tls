-- Création de l'interface graphique
local player = game.Players.LocalPlayer
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = player.PlayerGui
screenGui.Name = "TrollGui"

-- Frame principal avec fond emoji
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 300, 0, 400)
frame.Position = UDim2.new(0.5, -150, 0.5, -200)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 2
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

-- Image de fond (emoji 😈)
local backgroundImage = Instance.new("ImageLabel")
backgroundImage.Size = UDim2.new(1, 0, 1, 0)
backgroundImage.Image = "rbxassetid://123456789" -- Remplacez par un ID d'emoji 😈 valide si disponible
backgroundImage.BackgroundTransparency = 0.7
backgroundImage.Parent = frame

-- Titre
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 50)
title.Position = UDim2.new(0, 0, 0, 0)
title.Text = "TLS.WIN TROLL GUI"
title.TextColor3 = Color3.fromRGB(255, 0, 0)
title.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
title.TextScaled = true
title.Font = Enum.Font.SourceSansBold
title.Parent = frame

-- ScrollingFrame pour les boutons
local scrollingFrame = Instance.new("ScrollingFrame")
scrollingFrame.Size = UDim2.new(1, -10, 1, -60)
scrollingFrame.Position = UDim2.new(0, 5, 0, 55)
scrollingFrame.BackgroundTransparency = 1
scrollingFrame.ScrollBarThickness = 5
scrollingFrame.Parent = frame

-- Layout pour organiser les boutons
local uiListLayout = Instance.new("UIListLayout")
uiListLayout.Padding = UDim.new(0, 5)
uiListLayout.Parent = scrollingFrame

-- Fonction pour créer un bouton
local function createButton(name, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 40)
    button.Text = name
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    button.TextScaled = true
    button.Font = Enum.Font.SourceSans
    button.Parent = scrollingFrame
    button.MouseButton1Click:Connect(callback)
end

-- Options de trolling
createButton("1. Speed Boost", function()
    player.Character.Humanoid.WalkSpeed = 50
end)

createButton("2. Super Saut", function()
    player.Character.Humanoid.JumpPower = 100
end)

createButton("3. Téléportation Aléatoire", function()
    local characters = game.Players:GetPlayers()
    local randomPlayer = characters[math.random(1, #characters)]
    if randomPlayer.Character then
        player.Character.HumanoidRootPart.CFrame = randomPlayer.Character.HumanoidRootPart.CFrame
    end
end)

createButton("4. Taille Géante", function()
    local humanoid = player.Character.Humanoid
    humanoid.BodyDepthScale.Value = 3
    humanoid.BodyHeightScale.Value = 3
    humanoid.BodyWidthScale.Value = 3
end)

createButton("5. Invisibilité", function()
    for _, part in pairs(player.Character:GetChildren()) do
        if part:IsA("BasePart") then
            part.Transparency = 0.8
        end
    end
end)

createButton("6. Spam Chat", function()
    for i = 1, 5 do
        game.ReplicatedStorage.DefaultChatSystemChatEvents.SayMessageRequest:FireServer("TROLLED BY TLS.WIN!", "All")
        wait(0.5)
    end
end)

createButton("7. Gravité Faible", function()
    game.Workspace.Gravity = 50
end)

createButton("8. Couleur Aléatoire", function()
    local randomColor = Color3.fromRGB(math.random(0, 255), math.random(0, 255), math.random(0, 255))
    for _, part in pairs(player.Character:GetChildren()) do
        if part:IsA("BasePart") then
            part.BrickColor = BrickColor.new(randomColor)
        end
    end
end)

createButton("9. Danse", function()
    local anim = Instance.new("Animation")
    anim.AnimationId = "rbxassetid://507771019"
    local track = player.Character.Humanoid:LoadAnimation(anim)
    track:Play()
end)

createButton("10. Réinitialiser", function()
    player.Character.Humanoid.WalkSpeed = 16
    player.Character.Humanoid.JumpPower = 50
    game.Workspace.Gravity = 196.2
    for _, part in pairs(player.Character:GetChildren()) do
        if part:IsA("BasePart") then
            part.Transparency = 0
            part.BrickColor = BrickColor.new("Really white")
        end
    end
    local humanoid = player.Character.Humanoid
    humanoid.BodyDepthScale.Value = 1
    humanoid.BodyHeightScale.Value = 1
    humanoid.BodyWidthScale.Value = 1
end)

-- Ajuster la taille du ScrollingFrame
scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, uiListLayout.AbsoluteContentSize.Y)
