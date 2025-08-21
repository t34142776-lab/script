# script--[[ 
ESP Simples com Team Check
Feito para uso autorizado em testes anti-cheat
--]]

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")

-- Tabela para armazenar os desenhos
local ESPBoxes = {}

-- Função para criar ou atualizar uma caixa
local function createOrUpdateBox(player)
    if not ESPBoxes[player] then
        ESPBoxes[player] = Drawing.new("Square")
        ESPBoxes[player].Thickness = 1
        ESPBoxes[player].Color = Color3.new(1, 0, 0) -- vermelho
        ESPBoxes[player].Transparency = 1
        ESPBoxes[player].Filled = false
    end

    local char = player.Character
    if char and char:FindFirstChild("HumanoidRootPart") and char:FindFirstChild("Humanoid") and char.Humanoid.Health > 0 then
        local hrp = char.HumanoidRootPart
        local pos, onScreen = workspace.CurrentCamera:WorldToViewportPoint(hrp.Position)
        if onScreen then
            local size = Vector2.new(50, 100) -- largura, altura da caixa (ajuste conforme necessário)
            ESPBoxes[player].Position = Vector2.new(pos.X - size.X / 2, pos.Y - size.Y / 2)
            ESPBoxes[player].Size = size
            ESPBoxes[player].Visible = true
        else
            ESPBoxes[player].Visible = false
        end
    else
        ESPBoxes[player].Visible = false
    end
end

-- Atualizador contínuo
RunService.RenderStepped:Connect(function()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            -- Team check
            if player.Team ~= LocalPlayer.Team then
                createOrUpdateBox(player)
            elseif ESPBoxes[player] then
                ESPBoxes[player].Visible = false
            end
        end
    end
end)

-- Remover caixas ao sair
Players.PlayerRemoving:Connect(function(player)
    if ESPBoxes[player] then
        ESPBoxes[player]:Remove()
        ESPBoxes[player] = nil
    end
end)
