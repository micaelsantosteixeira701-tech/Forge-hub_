# Forge-hub_
The forge
-- UI The Forge | MicAEL10384

local player = game.Players.LocalPlayer
local stats = player:WaitForChild("leaderstats")

local minerios = stats:WaitForChild("Minerios")
local barras = stats:WaitForChild("Barras")

local painel = script.Parent

-- Nome fixo no painel
if painel:FindFirstChild("Titulo") then
	painel.Titulo.Text = "⚒️ FORGE PANEL\nMicAEL10384"
end

-- Função de atualização
local function atualizar()
	if painel:FindFirstChild("Minerios") then
		painel.Minerios.Text = "Minérios: " .. minerios.Value
	end
	if painel:FindFirstChild("Barras") then
		painel.Barras.Text = "Barras: " .. barras.Value
	end
end

-- Atualiza ao iniciar
atualizar()

-- Atualiza em tempo real
minerios.Changed:Connect(atualizar)
barras.Changed:Connect(atualizar)
