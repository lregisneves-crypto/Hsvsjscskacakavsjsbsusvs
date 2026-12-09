-- Painel Piter Admin (WindUI) - tags: DONO (borda arco-íris) e userpainel (quem usa o painel)
-- Comandos pelo chat (a barra / ou ; é opcional):
--   bloquear painel <nick> [seg]   kick <nick>   kill <nick>   killplus <nick>
--   fling <nick>   freeze <nick> [seg]   unfreeze <nick>   bring <nick>
--   jail <nick> [seg]   unjail <nick>   view <nick>   unview
--   viewpaineladm

local DONO = "torradinhosdeleite" -- dono fixo: sempre recebe a tag DONO com borda arco-íris
local TAG = "·" -- mensagem curta que cada painel manda no chat para o viewpaineladm e ao abrir o painel

local UIS = game:GetService("UserInputService")
local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")
local TweenService = game:GetService("TweenService")
local Debris = game:GetService("Debris")
local lp = Players.LocalPlayer

local parent = (gethui and gethui()) or game:GetService("CoreGui")
pcall(function()
	local old = parent:FindFirstChild("PainelPiterAdminUI")
	if old then old:Destroy() end
end)

local gui = Instance.new("ScreenGui")
gui.Name = "PainelPiterAdminUI"
gui.ResetOnSpawn = false
gui.Parent = parent

local function round(obj, r)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r)
	c.Parent = obj
end

------------------------------------------------ Interface (WindUI)
local WindUILib = loadstring(game:HttpGet(
	"https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

local Window = WindUILib:CreateWindow({
	Title = "Painel Piter Admin",
	Icon = "shield",
	Author = "",
	Folder = "PainelPiterAdmin",
	Size = UDim2.fromOffset(580, 460),
	Transparent = true,
	Theme = nil,
	Resizable = false,
	SideBarWidth = 200,
	BackgroundImageTransparency = 0.42,
	HideSearchBar = true,
	ScrollBarEnabled = true,
})

local Tab = Window:Tab({
	Title = "Comandos",
	Icon = "terminal",
	Locked = false
})

local Section = Tab:Section({
	Title = "Admin",
	Icon = "user-cog",
	Opened = true
})

-- notificações (usa as do WindUI)
local function notificar(texto)
	pcall(function()
		WindUILib:Notify({ Title = "Painel Piter Admin", Content = texto, Duration = 3.5 })
	end)
end

-- tela de bloqueio (cobre a tela toda enquanto o painel está bloqueado)
local overlay = Instance.new("Frame")
overlay.Size = UDim2.fromScale(1, 1)
overlay.BackgroundColor3 = Color3.fromRGB(14, 8, 24)
overlay.BorderSizePixel = 0
overlay.Active = true
overlay.Visible = false
overlay.ZIndex = 100
overlay.Parent = gui

local msg = Instance.new("TextLabel")
msg.Size = UDim2.new(1, -30, 1, -30)
msg.Position = UDim2.fromOffset(15, 15)
msg.BackgroundTransparency = 1
msg.Text = "Seu painel foi bloqueado pelos moderadores."
msg.TextColor3 = Color3.fromRGB(255, 110, 140)
msg.Font = Enum.Font.GothamBold
msg.TextSize = 22
msg.TextWrapped = true
msg.ZIndex = 101
msg.Parent = overlay

------------------------------------------------ Ações
local function souEu(nick)
	return nick == lp.Name:lower() or nick == lp.DisplayName:lower()
end

local function acharJogador(nick)
	for _, p in ipairs(Players:GetPlayers()) do
		if p.Name:lower() == nick or p.DisplayName:lower() == nick then return p end
	end
end

-- bloquear painel
local lockId = 0
local function bloquear(seg)
	overlay.Visible = true
	lockId += 1
	local meu = lockId
	if seg then
		task.delay(seg, function()
			if lockId == meu then overlay.Visible = false end
		end)
	end
end

-- freeze (só em mim)
local freezeId = 0
local function descongelar()
	freezeId += 1
	local r = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	if r then r.Anchored = false end
end
local function congelar(seg)
	local r = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	if not r then return end
	r.Anchored = true
	freezeId += 1
	local meu = freezeId
	if seg then
		task.delay(seg, function()
			if freezeId == meu then descongelar() end
		end)
	end
end

-- killplus (só em mim): morre e blocos neon explodem
local function killPlus()
	local c = lp.Character
	if not c then return end
	local root = c:FindFirstChild("HumanoidRootPart")
	local cf = root and root.CFrame
	c:BreakJoints()
	if not cf then return end
	for _ = 1, 10 do
		local part = Instance.new("Part")
		part.Size = Vector3.new(4, 4, 4)
		part.CanCollide = false
		part.Material = Enum.Material.Neon
		part.BrickColor = BrickColor.Random()
		part.CFrame = cf
		part.AssemblyLinearVelocity = Vector3.new(math.random(-50, 50), math.random(20, 80), math.random(-50, 50))
		part.Parent = workspace
		Debris:AddItem(part, 3)
	end
end

-- fling (só em mim): arremessa para o alto
local function fling()
	local r = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	if r then
		r.AssemblyLinearVelocity = Vector3.new(math.random(-300, 300), 2500, math.random(-300, 300))
	end
end

-- bring (só em mim): vai até quem mandou o comando
local function trazerPara(remetente)
	local p = acharJogador(remetente:lower())
	local alvoRoot = p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	local r = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	if alvoRoot and r then
		r.CFrame = alvoRoot.CFrame * CFrame.new(0, 0, -3)
	end
end

-- prisão simples (cada painel cria uma caixa em volta do jogador alvo)
local jaulas = {}
local function soltar(plr)
	if jaulas[plr] then
		jaulas[plr]:Destroy()
		jaulas[plr] = nil
	end
end

local function prender(plr, seg)
	soltar(plr)
	local r = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
	if not r then return end

	local c = r.Position
	local model = Instance.new("Model")
	model.Name = "Jaula_" .. plr.Name

	local function parede(size, offset)
		local x = Instance.new("Part")
		x.Size = size
		x.Anchored = true
		x.Material = Enum.Material.Metal
		x.Color = Color3.fromRGB(60, 60, 66)
		x.Transparency = 0.4
		x.CastShadow = false
		x.CFrame = CFrame.new(c + offset)
		x.Parent = model
	end

	parede(Vector3.new(10, 1, 10), Vector3.new(0, -3.5, 0)) -- chão
	parede(Vector3.new(10, 1, 10), Vector3.new(0, 6.5, 0)) -- teto
	parede(Vector3.new(1, 10, 10), Vector3.new(5, 1.5, 0))
	parede(Vector3.new(1, 10, 10), Vector3.new(-5, 1.5, 0))
	parede(Vector3.new(10, 10, 1), Vector3.new(0, 1.5, 5))
	parede(Vector3.new(10, 10, 1), Vector3.new(0, 1.5, -5))

	model.Parent = workspace
	jaulas[plr] = model
	if seg then
		task.delay(seg, function()
			if jaulas[plr] == model then soltar(plr) end
		end)
	end
end

-- ESP de quem usa o painel (10 segundos)
local function esp(p)
	local c = p.Character
	if not c then return end
	local h = Instance.new("Highlight")
	h.FillColor = Color3.fromRGB(150, 80, 255)
	h.OutlineColor = Color3.new(1, 1, 1)
	h.FillTransparency = 0.5
	h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	h.Parent = c

	local bb = Instance.new("BillboardGui")
	bb.Size = UDim2.fromOffset(140, 22)
	bb.StudsOffset = Vector3.new(0, 3.5, 0)
	bb.AlwaysOnTop = true
	bb.Adornee = c:FindFirstChild("Head") or c:FindFirstChild("HumanoidRootPart")
	bb.Parent = c
	local t = Instance.new("TextLabel")
	t.Size = UDim2.fromScale(1, 1)
	t.BackgroundColor3 = Color3.fromRGB(60, 30, 100)
	t.Text = p.DisplayName
	t.TextColor3 = Color3.new(1, 1, 1)
	t.Font = Enum.Font.GothamBold
	t.TextSize = 13
	t.Parent = bb
	round(t, 6)

	task.delay(10, function()
		h:Destroy()
		bb:Destroy()
	end)
end

-- fala no chat (usado pelo /viewpaineladm e /verifique)
local function falar(txt)
	local ok = pcall(function()
		TextChatService.TextChannels.RBXGeneral:SendAsync(txt)
	end)
	if not ok then
		pcall(function()
			game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(txt, "All")
		end)
	end
end

------------------------------------------------ Tags (DONO / userpainel) acima da cabeça
local tagTexto = {} -- nome do player -> "DONO" ou "userpainel"

local function arcoIris(stroke)
	local g = Instance.new("UIGradient")
	g.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)),
		ColorSequenceKeypoint.new(0.17, Color3.fromRGB(255, 255, 0)),
		ColorSequenceKeypoint.new(0.33, Color3.fromRGB(0, 255, 0)),
		ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 255, 255)),
		ColorSequenceKeypoint.new(0.67, Color3.fromRGB(0, 0, 255)),
		ColorSequenceKeypoint.new(0.83, Color3.fromRGB(255, 0, 255)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 0, 0)),
	})
	g.Parent = stroke
	task.spawn(function()
		while g.Parent do
			g.Rotation = (g.Rotation + 4) % 360
			task.wait()
		end
	end)
end

local function aplicarTag(player)
	local texto = tagTexto[player.Name]
	local function apply()
		local char = player.Character
		local head = char and char:FindFirstChild("Head")
		if not head then return end
		local old = head:FindFirstChild("SpecialTag")
		if old then old:Destroy() end
		if not texto then return end

		local g = Instance.new("BillboardGui")
		g.Name = "SpecialTag"
		g.Size = texto == "DONO" and UDim2.fromOffset(120, 36) or UDim2.fromOffset(160, 34)
		g.StudsOffset = Vector3.new(0, 3, 0)
		g.AlwaysOnTop = true
		g.Adornee = head
		g.Parent = head

		local l = Instance.new("TextLabel")
		l.Size = UDim2.fromScale(1, 1)
		l.BackgroundColor3 = Color3.new(0, 0, 0)
		l.BackgroundTransparency = texto == "DONO" and 0.3 or 0.5
		l.Font = Enum.Font.GothamBold
		l.TextScaled = true
		l.TextColor3 = Color3.new(1, 1, 1)
		l.Text = texto
		l.Parent = g
		round(l, 8)

		if texto == "DONO" then
			local st = Instance.new("UIStroke")
			st.Thickness = 3
			st.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
			st.Color = Color3.new(1, 1, 1)
			st.Parent = l
			arcoIris(st)
		end
	end
	pcall(apply)
end

local tagLigados = {}
local function definirTag(player, texto)
	if not player then return end
	if texto == "userpainel" and tagTexto[player.Name] == "DONO" then return end
	tagTexto[player.Name] = texto
	aplicarTag(player)
	if not tagLigados[player] then
		tagLigados[player] = true
		player.CharacterAdded:Connect(function()
			task.wait(0.4)
			aplicarTag(player)
		end)
	end
end

------------------------------------------------ Chat
local donos = { [DONO:lower()] = true }

-- sempre que o dono entrar no jogo, ele fica com a tag DONO
local function marcarDono(p)
	if p and p.Name:lower() == DONO:lower() then definirTag(p, "DONO") end
end
for _, p in ipairs(Players:GetPlayers()) do marcarDono(p) end
Players.PlayerAdded:Connect(marcarDono)

local ALVO = {
	kick = true, kill = true, killplus = true, fling = true, freeze = true,
	unfreeze = true, bring = true, jail = true, unjail = true, view = true,
}

local function avisar(cmd, remetente, alvoNick)
	if souEu(alvoNick) then
		notificar(remetente .. " usou /" .. cmd .. " com você")
	elseif remetente:lower() == lp.Name:lower() then
		local p = acharJogador(alvoNick)
		notificar("Você usou /" .. cmd .. " em " .. (p and p.DisplayName or alvoNick))
	end
end

-- o dono é protegido: ninguém usa comandos nele, só ele mesmo
local function ehDono(nick)
	nick = nick:lower()
	if nick == DONO:lower() then return true end
	local p = acharJogador(nick)
	return p ~= nil and p.Name:lower() == DONO:lower()
end

local procurandoAte = 0
local respondeuAte = 0
local ultimaChave, ultimoTempo = "", 0

local function onMessage(remetente, texto)
	-- evita processar a mesma mensagem duas vezes (os dois sistemas de chat)
	local chave = remetente .. "|" .. texto
	if chave == ultimaChave and os.clock() - ultimoTempo < 0.7 then return end
	ultimaChave, ultimoTempo = chave, os.clock()

	local euMesmo = remetente:lower() == lp.Name:lower()

	-- resposta de outro painel ao /viewpaineladm e /verifique
	if texto == TAG then
		definirTag(Players:FindFirstChild(remetente), "userpainel")
		if os.clock() < procurandoAte and not euMesmo then
			local p = Players:FindFirstChild(remetente)
			if p then
				esp(p)
				notificar(p.DisplayName .. " usa o painel")
			end
		end
		return
	end

	if not donos[remetente:lower()] then return end
	local t = texto:lower()

	-- bloquear painel
	local nick, num = t:match("^%s*bloquear painel%s+(%S+)%s*(%d*)")
	if nick then
		if ehDono(nick) and remetente:lower() ~= DONO:lower() then return end
		avisar("bloquear painel", remetente, nick)
		if souEu(nick) then bloquear(tonumber(num)) end
		return
	end

	local cmd, alvo, n = t:match("^%s*[/;]?(%a+)%s*(%S*)%s*(%d*)")
	if not cmd then return end
	n = tonumber(n)

	if ALVO[cmd] and ehDono(alvo) and remetente:lower() ~= DONO:lower() then return end
	if ALVO[cmd] then avisar(cmd, remetente, alvo) end

	if cmd == "kick" then
		if souEu(alvo) then
			task.wait(1) -- dá tempo de ver a notificação
			lp:Kick("Você foi kickado pelos moderadores.")
		end
	elseif cmd == "kill" then
		if souEu(alvo) then
			local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
			if h then h.Health = 0 end
		end
	elseif cmd == "killplus" then
		if souEu(alvo) then killPlus() end
	elseif cmd == "fling" then
		if souEu(alvo) then fling() end
	elseif cmd == "freeze" then
		if souEu(alvo) then congelar(n) end
	elseif cmd == "unfreeze" then
		if souEu(alvo) then descongelar() end
	elseif cmd == "bring" then
		if souEu(alvo) then trazerPara(remetente) end
	elseif cmd == "jail" then
		local p = acharJogador(alvo)
		if p then prender(p, n) end
	elseif cmd == "unjail" then
		local p = acharJogador(alvo)
		if p then soltar(p) end
	elseif cmd == "view" then
		if euMesmo then
			local p = acharJogador(alvo)
			local h = p and p.Character and p.Character:FindFirstChildOfClass("Humanoid")
			if h then workspace.CurrentCamera.CameraSubject = h end
		end
	elseif cmd == "unview" then
		if euMesmo then
			local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
			if h then workspace.CurrentCamera.CameraSubject = h end
		end
	elseif cmd == "viewpaineladm" then
		if euMesmo then
			procurandoAte = os.clock() + 6
			notificar("Procurando quem usa o painel...")
		elseif os.clock() > respondeuAte then
			respondeuAte = os.clock() + 5
			task.delay(math.random() * 1.5, function() falar(TAG) end)
		end
	end
end

-- escuta o chat o tempo todo (não depende do chat estar aberto)
pcall(function()
	TextChatService.MessageReceived:Connect(function(m)
		if m.TextSource then
			local p = Players:GetPlayerByUserId(m.TextSource.UserId)
			if p then task.spawn(onMessage, p.Name, m.Text) end
		end
	end)
end)

local function hook(p)
	p.Chatted:Connect(function(t) task.spawn(onMessage, p.Name, t) end)
end
for _, p in ipairs(Players:GetPlayers()) do hook(p) end
Players.PlayerAdded:Connect(hook)

------------------------------------------------ Controles do painel
local alvoSelecionado = ""

local function listaJogadores()
	local t = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p.Name:lower() ~= DONO:lower() or lp.Name:lower() == DONO:lower() then
			table.insert(t, p.Name)
		end
	end
	return t
end

local Dropdown = Section:Dropdown({
	Title = "Selecionar Jogador",
	Values = listaJogadores(),
	Value = "",
	Callback = function(opt)
		if type(opt) == "table" then opt = opt.Title or opt[1] end
		alvoSelecionado = opt or ""
	end
})

local function atualizarLista()
	local l = listaJogadores()
	if not pcall(function() Dropdown:Refresh(l) end) then
		pcall(function() Dropdown:SetValues(l) end)
	end
end
Players.PlayerAdded:Connect(atualizarLista)
Players.PlayerRemoving:Connect(function() task.defer(atualizarLista) end)

-- clicou no comando -> manda no chat
local function enviar(texto, precisaAlvo)
	if lp.Name:lower() ~= DONO:lower() then
		notificar("Só o dono (" .. DONO .. ") pode mandar comandos.")
		return
	end
	if precisaAlvo and alvoSelecionado == "" then
		notificar("Selecione um jogador primeiro.")
		return
	end
	falar(texto .. (precisaAlvo and (" " .. alvoSelecionado) or ""))
end

local comandos = {
	{ "kick", "O jogador é kickado com a mensagem dos moderadores.", true },
	{ "kill", "O personagem do jogador morre.", true },
	{ "killplus", "O jogador morre e blocos neon explodem em volta.", true },
	{ "fling", "Arremessa o jogador para o alto.", true },
	{ "freeze", "Congela o jogador até o unfreeze.", true },
	{ "unfreeze", "Descongela o jogador.", true },
	{ "bring", "O jogador é teleportado até você.", true },
	{ "jail", "Prisão em volta do jogador para todos que usam o painel.", true },
	{ "unjail", "Solta o jogador da prisão.", true },
	{ "view", "Sua câmera passa a observar o jogador.", true },
	{ "unview", "Sua câmera volta para o seu personagem.", false },
	{ "viewpaineladm", "Mostra com ESP por 10s quem usa o mesmo painel.", false },
}

for _, c in ipairs(comandos) do
	Section:Button({
		Title = c[1],
		Desc = c[2],
		Callback = function() enviar(";" .. c[1], c[3]) end
	})
end

Section:Button({
	Title = "bloquear painel",
	Desc = "Bloqueia o painel do jogador selecionado.",
	Callback = function() enviar("bloquear painel", true) end
})

-- avisa no chat que este painel está em uso (quem tem o painel ganha a tag userpainel)
task.delay(2, function() falar(TAG) end)
