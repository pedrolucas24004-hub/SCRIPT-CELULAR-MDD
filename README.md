--[[
    ARNA MOBILE UPDATE - SAFE PLAYER SELECTOR
    Tipo: LocalScript
    Local: StarterPlayer > StarterPlayerScripts

    Recursos:
      - Interface responsiva para PC, tablet e celular.
      - Botao flutuante fixo para abrir/fechar o painel.
      - Abas adaptaveis: barra lateral no PC e botoes no celular.
      - Lista manual de jogadores presentes na partida.
      - Toque/clique em um personagem VISIVEL para selecionar esse jogador.
      - Exibe o nome do jogador selecionado e permite limpar a selecao.
      - Atalho RightControl no PC.

    Limites intencionais:
      - Nao move a camera e nao faz aimlock/aimbot.
      - Nao revela jogadores atraves de paredes.
      - Nao executa ataques, teleportes, auto farm ou alteracoes de combate.
      - A selecao e apenas um estado local da interface, util como base de UI
        para uma experiencia propria no Roblox Studio.
]]

--============================================================
-- 0. SISTEMA DE KEYS 8 BIT X MURDER MYSTERY
-- Validacao local: adequada para prototipo; nao e antifraude.
-- Para keys realmente seguras e expiracao persistente, valide no servidor.
--============================================================

local KEY_CONFIG = {
    Master = "999KEY999",
    Demo = {
    ["KBDEMO-ODLF-I5M8"] = 1,
    ["KBDEMO-44RT-BN6N"] = 1,
    ["KBDEMO-1IK5-6W6N"] = 1,
    ["KBDEMO-DG4A-CB23"] = 1,
    ["KBDEMO-AURR-J8SD"] = 1,
    ["KBDEMO-71ID-65D5"] = 1,
    ["KBDEMO-PN2T-0R3F"] = 1,
    ["KBDEMO-DPDV-QMCR"] = 1,
    ["KBDEMO-ZWEH-Z4RY"] = 1,
    ["KBDEMO-OKFZ-NBQ0"] = 1,
    ["KBDEMO-O1N5-3XOL"] = 1,
    ["KBDEMO-62YH-U8G8"] = 1,
    ["KBDEMO-FEB2-C0ZT"] = 1,
    ["KBDEMO-5ISM-NBV2"] = 1,
    ["KBDEMO-T17M-084X"] = 1,
    ["KBDEMO-41IK-OX0C"] = 1,
    ["KBDEMO-OJEB-3YBB"] = 1,
    ["KBDEMO-BUYC-H8CE"] = 1,
    ["KBDEMO-1JKV-L0AM"] = 1,
    ["KBDEMO-K5H1-9L10"] = 1,
    ["KBDEMO-A58B-1NYV"] = 2,
    ["KBDEMO-VCJM-92RL"] = 2,
    ["KBDEMO-T5UZ-F2GW"] = 2,
    ["KBDEMO-E003-V4J3"] = 2,
    ["KBDEMO-A1VR-6LYY"] = 2,
    ["KBDEMO-JT8H-Z38U"] = 2,
    ["KBDEMO-2UVN-MYAT"] = 2,
    ["KBDEMO-ASVK-A85E"] = 2,
    ["KBDEMO-TEEJ-MSBA"] = 2,
    ["KBDEMO-4RSM-NY25"] = 2,
    ["KBDEMO-6XL9-ZC78"] = 2,
    ["KBDEMO-L93J-ZQ4D"] = 2,
    ["KBDEMO-1J9O-HCNM"] = 2,
    ["KBDEMO-00XH-3BIX"] = 2,
    ["KBDEMO-VNAM-7QPN"] = 2,
    ["KBDEMO-DTW5-1S3E"] = 2,
    ["KBDEMO-YZHW-95D0"] = 2,
    ["KBDEMO-MHWR-RDUV"] = 2,
    ["KBDEMO-VSM3-FUSK"] = 2,
    ["KBDEMO-3J0E-HBJT"] = 2,
    ["KBDEMO-D0UK-FQJ9"] = 3,
    ["KBDEMO-3CUL-NEDJ"] = 3,
    ["KBDEMO-2K5K-8C0S"] = 3,
    ["KBDEMO-E3L4-PIF6"] = 3,
    ["KBDEMO-YZAP-941B"] = 3,
    ["KBDEMO-IPW3-25JK"] = 3,
    ["KBDEMO-4BM0-M3SX"] = 3,
    ["KBDEMO-5BKJ-2SJJ"] = 3,
    ["KBDEMO-ZYH9-QBFD"] = 3,
    ["KBDEMO-6LNI-OUZ4"] = 3
},
    OneDay = {
    ["KB1D-F7L0-2TXK"] = true,
    ["KB1D-MFME-ONEU"] = true,
    ["KB1D-47LX-ZJ6F"] = true,
    ["KB1D-HZ5N-S48Y"] = true,
    ["KB1D-7U2C-3O8S"] = true,
    ["KB1D-2F13-J169"] = true,
    ["KB1D-DPHF-7YUW"] = true,
    ["KB1D-R11E-DHCG"] = true,
    ["KB1D-F6W6-TZUD"] = true,
    ["KB1D-T8MY-74DF"] = true,
    ["KB1D-K57T-ASBH"] = true,
    ["KB1D-BMXJ-5NGQ"] = true,
    ["KB1D-24U0-GMVB"] = true,
    ["KB1D-G433-W66H"] = true,
    ["KB1D-MVIQ-5MK6"] = true
},
    SevenDays = {
    ["KB7D-CT20-HU2S"] = true,
    ["KB7D-KVMI-ZXZ3"] = true,
    ["KB7D-DALO-06U5"] = true,
    ["KB7D-ECJ3-ULJA"] = true,
    ["KB7D-42QO-LF3B"] = true,
    ["KB7D-WNY6-JBUG"] = true,
    ["KB7D-WPVJ-A5ZZ"] = true,
    ["KB7D-N49H-PEPZ"] = true,
    ["KB7D-PUA0-HYTJ"] = true,
    ["KB7D-C4BP-3K1J"] = true,
    ["KB7D-WZOP-FEE7"] = true,
    ["KB7D-KLN4-WLVZ"] = true,
    ["KB7D-SAUF-W4YB"] = true,
    ["KB7D-751F-E305"] = true,
    ["KB7D-4N3T-3PC4"] = true
},
    ThirtyDays = {
    ["KB30D-KXA5-JWAE"] = true,
    ["KB30D-11IY-UPDO"] = true,
    ["KB30D-A5QF-N2E6"] = true,
    ["KB30D-LQLT-CN65"] = true,
    ["KB30D-F8NU-B1X3"] = true,
    ["KB30D-F8QV-DMLX"] = true,
    ["KB30D-G8JA-YLUP"] = true,
    ["KB30D-HATA-I9DC"] = true,
    ["KB30D-Q3Q7-17NJ"] = true,
    ["KB30D-KV1B-JK3E"] = true
},
    Lifetime = {
    ["KBLIFE-2KFG-QL6M"] = true,
    ["KBLIFE-NBFJ-1ABS"] = true,
    ["KBLIFE-6BYF-EQYB"] = true,
    ["KBLIFE-EX9S-QG22"] = true,
    ["KBLIFE-XNK5-Z0LQ"] = true,
    ["KBLIFE-NXW0-9AER"] = true,
    ["KBLIFE-NG7I-40RC"] = true,
    ["KBLIFE-AB4J-A4TE"] = true,
    ["KBLIFE-NT5C-7F6L"] = true,
    ["KBLIFE-75S2-WS9M"] = true
},
}

local function getKeyInfo(rawKey)
    local key = string.upper((rawKey or ""):gsub("%s+", ""))
    if key == KEY_CONFIG.Master then
        return {name = "MASTER", points = 50, duration = nil, expires = false}
    end

    local demoLevel = KEY_CONFIG.Demo[key]
    if demoLevel then
        local points = demoLevel == 1 and 10 or (demoLevel == 2 and 25 or 40)
        return {name = "DEMONSTRATIVA NIVEL " .. demoLevel, points = points, duration = nil, expires = false}
    end
    if KEY_CONFIG.OneDay[key] then
        return {name = "NORMAL - 1 DIA", points = 50, duration = 86400, expires = true}
    end
    if KEY_CONFIG.SevenDays[key] then
        return {name = "NORMAL - 7 DIAS", points = 50, duration = 604800, expires = true}
    end
    if KEY_CONFIG.ThirtyDays[key] then
        return {name = "NORMAL - 30 DIAS", points = 50, duration = 2592000, expires = true}
    end
    if KEY_CONFIG.Lifetime[key] then
        return {name = "NORMAL - VITALICIA", points = 50, duration = nil, expires = false}
    end
    return nil
end

local keyGui = Instance.new("ScreenGui")
keyGui.Name = "EightBitKeyGate"
keyGui.ResetOnSpawn = false
keyGui.IgnoreGuiInset = true
keyGui.DisplayOrder = 999
keyGui.Parent = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

local keyPanel = Instance.new("Frame")
keyPanel.Size = UDim2.fromOffset(330, 205)
keyPanel.AnchorPoint = Vector2.new(0.5, 0.5)
keyPanel.Position = UDim2.fromScale(0.5, 0.5)
keyPanel.BackgroundColor3 = Color3.fromRGB(12, 9, 19)
keyPanel.BorderSizePixel = 0
keyPanel.Parent = keyGui
Instance.new("UICorner", keyPanel).CornerRadius = UDim.new(0, 12)
local keyStroke = Instance.new("UIStroke", keyPanel)
keyStroke.Color = Color3.fromRGB(153, 91, 235)
keyStroke.Thickness = 1.5

local keyTitle = Instance.new("TextLabel")
keyTitle.BackgroundTransparency = 1
keyTitle.Position = UDim2.fromOffset(14, 12)
keyTitle.Size = UDim2.new(1, -28, 0, 30)
keyTitle.Font = Enum.Font.GothamBlack
keyTitle.Text = "8 BIT X  |  KEY SYSTEM"
keyTitle.TextColor3 = Color3.fromRGB(250, 247, 255)
keyTitle.TextSize = 17
keyTitle.Parent = keyPanel

local keyInput = Instance.new("TextBox")
keyInput.Position = UDim2.fromOffset(16, 58)
keyInput.Size = UDim2.new(1, -32, 0, 42)
keyInput.BackgroundColor3 = Color3.fromRGB(29, 22, 41)
keyInput.BorderSizePixel = 0
keyInput.Font = Enum.Font.Gotham
keyInput.PlaceholderText = "Digite sua key..."
keyInput.Text = ""
keyInput.TextColor3 = Color3.fromRGB(255, 255, 255)
keyInput.PlaceholderColor3 = Color3.fromRGB(164, 153, 181)
keyInput.TextSize = 13
keyInput.ClearTextOnFocus = false
keyInput.Parent = keyPanel
Instance.new("UICorner", keyInput).CornerRadius = UDim.new(0, 7)

local keyButton = Instance.new("TextButton")
keyButton.Position = UDim2.fromOffset(16, 112)
keyButton.Size = UDim2.new(1, -32, 0, 38)
keyButton.BackgroundColor3 = Color3.fromRGB(153, 91, 235)
keyButton.BorderSizePixel = 0
keyButton.Font = Enum.Font.GothamBold
keyButton.Text = "VALIDAR KEY"
keyButton.TextColor3 = Color3.new(1, 1, 1)
keyButton.TextSize = 13
keyButton.Parent = keyPanel
Instance.new("UICorner", keyButton).CornerRadius = UDim.new(0, 7)

local keyStatus = Instance.new("TextLabel")
keyStatus.BackgroundTransparency = 1
keyStatus.Position = UDim2.fromOffset(16, 157)
keyStatus.Size = UDim2.new(1, -32, 0, 32)
keyStatus.Font = Enum.Font.Gotham
keyStatus.Text = "Acesso bloqueado."
keyStatus.TextColor3 = Color3.fromRGB(235, 105, 125)
keyStatus.TextSize = 11
keyStatus.TextWrapped = true
keyStatus.Parent = keyPanel

local keyAccepted = false
local activeKeyInfo = nil
local keyStartedAt = nil

local function validateEnteredKey()
    if keyAccepted then return end
    local info = getKeyInfo(keyInput.Text)
    if not info then
        keyStatus.Text = "KEY INVALIDA. Confira e tente novamente."
        keyStatus.TextColor3 = Color3.fromRGB(235, 105, 125)
        return
    end

    activeKeyInfo = info
    keyStartedAt = os.time()
    keyAccepted = true
    keyStatus.Text = "Acesso liberado: " .. info.name .. " | " .. info.points .. " pontos"
    keyStatus.TextColor3 = Color3.fromRGB(111, 220, 160)
    task.wait(0.35)
    keyGui:Destroy()
end

keyButton.Activated:Connect(validateEnteredKey)
keyInput.FocusLost:Connect(function(enterPressed)
    if enterPressed then validateEnteredKey() end
end)

repeat task.wait() until keyAccepted

-- Dados disponiveis para o restante do script:
-- activeKeyInfo.name, activeKeyInfo.points, activeKeyInfo.duration
-- MASTER e vitalicias nao expiram; demos nao expiram e tem limite de pontos.
-- Esta validacao e local e pode ser contornada por exploradores.
-- O prazo comeca nesta sessao; para persistencia real use validacao server-side.

--============================================================
-- 1. SERVICOS
--============================================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local GuiService = game:GetService("GuiService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Remove uma instancia antiga se o script for executado novamente.
local oldGui = PlayerGui:FindFirstChild("ARNA_Mobile_Update")
if oldGui then
    oldGui:Destroy()
end

--============================================================
-- 2. CONFIGURACAO VISUAL
--============================================================

local CONFIG = {
    Title = "8 BIT X",
    Subtitle = "MURDER MYSTERY | MOBILE",
    DesktopWidth = 560,
    DesktopHeight = 390,
    MobileMaxWidth = 620,
    MobileMaxHeight = 520,
    MenuKey = Enum.KeyCode.RightControl,
    RayLength = 1200,
}

local COLORS = {
    Background = Color3.fromRGB(8, 7, 12),
    Panel = Color3.fromRGB(15, 12, 22),
    PanelSoft = Color3.fromRGB(24, 18, 35),
    PanelHover = Color3.fromRGB(39, 27, 56),
    Purple = Color3.fromRGB(153, 91, 235),
    PurpleLight = Color3.fromRGB(204, 168, 255),
    White = Color3.fromRGB(250, 247, 255),
    Gray = Color3.fromRGB(164, 153, 181),
    Green = Color3.fromRGB(111, 220, 160),
    Red = Color3.fromRGB(235, 105, 125),
}

--============================================================
-- 3. ESTADO
--============================================================

local State = {
    MenuOpen = true,
    SelectedTab = "AUXILIO",
    SelectedPlayer = nil,
    CompactLayout = false,
    Running = true,
}

local Connections = {}
local PlayerListButtons = {}
local Pages = {}
local DesktopTabButtons = {}
local MobileTabButtons = {}

local function track(connection)
    table.insert(Connections, connection)
    return connection
end

local function disconnectAll()
    for _, connection in ipairs(Connections) do
        if connection and connection.Connected then
            connection:Disconnect()
        end
    end
    table.clear(Connections)
end

--============================================================
-- 4. CONSTRUTORES DE UI
--============================================================

local function create(className, properties, parent)
    local object = Instance.new(className)
    for property, value in pairs(properties or {}) do
        object[property] = value
    end
    object.Parent = parent
    return object
end

local function addCorner(parent, radius)
    return create("UICorner", {
        CornerRadius = UDim.new(0, radius or 8),
    }, parent)
end

local function addStroke(parent, color, thickness, transparency)
    return create("UIStroke", {
        Color = color or COLORS.Purple,
        Thickness = thickness or 1,
        Transparency = transparency or 0,
    }, parent)
end

local function makeLabel(parent, text, size, position, textSize, color)
    return create("TextLabel", {
        BackgroundTransparency = 1,
        Size = size,
        Position = position,
        Font = Enum.Font.Gotham,
        Text = text,
        TextColor3 = color or COLORS.White,
        TextSize = textSize or 14,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        TextWrapped = true,
    }, parent)
end

local function makeButton(parent, text, size, position, style)
    style = style or "normal"
    local background = style == "primary" and COLORS.Purple or COLORS.PanelSoft
    local button = create("TextButton", {
        AutoButtonColor = true,
        BackgroundColor3 = background,
        BorderSizePixel = 0,
        Size = size,
        Position = position,
        Font = Enum.Font.GothamBold,
        Text = text,
        TextColor3 = COLORS.White,
        TextSize = 13,
        TextWrapped = true,
    }, parent)
    addCorner(button, 7)
    if style == "normal" then
        addStroke(button, COLORS.Purple, 1, 0.55)
    end
    return button
end

local function makeCard(parent, height)
    local card = create("Frame", {
        BackgroundColor3 = COLORS.PanelSoft,
        BorderSizePixel = 0,
        Size = UDim2.new(1, -8, 0, height),
    }, parent)
    addCorner(card, 9)
    addStroke(card, COLORS.Purple, 1, 0.72)
    return card
end

--============================================================
-- 5. GUI PRINCIPAL
--============================================================

local ScreenGui = create("ScreenGui", {
    Name = "ARNA_Mobile_Update",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    DisplayOrder = 80,
}, PlayerGui)

local Main = create("Frame", {
    Name = "MainPanel",
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    Size = UDim2.fromOffset(CONFIG.DesktopWidth, CONFIG.DesktopHeight),
    BackgroundColor3 = COLORS.Background,
    BorderSizePixel = 0,
    ClipsDescendants = true,
    Visible = true,
}, ScreenGui)
addCorner(Main, 12)
addStroke(Main, COLORS.Purple, 1.5, 0.08)

local Header = create("Frame", {
    Name = "Header",
    Size = UDim2.new(1, 0, 0, 56),
    BackgroundColor3 = COLORS.Panel,
    BorderSizePixel = 0,
}, Main)

local HeaderAccent = create("Frame", {
    Size = UDim2.new(1, 0, 0, 2),
    Position = UDim2.new(0, 0, 1, -2),
    BackgroundColor3 = COLORS.Purple,
    BorderSizePixel = 0,
}, Header)

makeLabel(Header, CONFIG.Title, UDim2.new(0, 220, 0, 28), UDim2.fromOffset(16, 5), 21, COLORS.White).Font = Enum.Font.GothamBlack
makeLabel(Header, CONFIG.Subtitle, UDim2.new(0, 250, 0, 17), UDim2.fromOffset(17, 32), 9, COLORS.PurpleLight).Font = Enum.Font.GothamBold

local CloseButton = makeButton(Header, "×", UDim2.fromOffset(34, 34), UDim2.new(1, -44, 0, 11), "primary")
CloseButton.TextSize = 22

local Content = create("Frame", {
    Name = "Content",
    BackgroundTransparency = 1,
    Position = UDim2.fromOffset(158, 66),
    Size = UDim2.new(1, -170, 1, -76),
}, Main)

local Sidebar = create("Frame", {
    Name = "Sidebar",
    BackgroundColor3 = COLORS.Panel,
    BorderSizePixel = 0,
    Position = UDim2.fromOffset(10, 66),
    Size = UDim2.new(0, 138, 1, -76),
}, Main)
addCorner(Sidebar, 9)

local SidebarPadding = create("UIPadding", {
    PaddingTop = UDim.new(0, 9),
    PaddingLeft = UDim.new(0, 7),
    PaddingRight = UDim.new(0, 7),
}, Sidebar)

local SidebarLayout = create("UIListLayout", {
    Padding = UDim.new(0, 7),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, Sidebar)

local MobileTabs = create("Frame", {
    Name = "MobileTabs",
    BackgroundTransparency = 1,
    Position = UDim2.fromOffset(10, 64),
    Size = UDim2.new(1, -20, 0, 36),
    Visible = false,
}, Main)

local MobileTabsLayout = create("UIListLayout", {
    FillDirection = Enum.FillDirection.Horizontal,
    HorizontalAlignment = Enum.HorizontalAlignment.Center,
    VerticalAlignment = Enum.VerticalAlignment.Center,
    Padding = UDim.new(0, 6),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, MobileTabs)

--============================================================
-- 6. PAGINAS E ABAS
--============================================================

local function createPage(name)
    local page = create("ScrollingFrame", {
        Name = "Page_" .. name,
        BackgroundColor3 = COLORS.Panel,
        BackgroundTransparency = 0.04,
        BorderSizePixel = 0,
        Size = UDim2.fromScale(1, 1),
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = COLORS.Purple,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        Active = true,
        Visible = false,
    }, Content)
    addCorner(page, 9)
    create("UIPadding", {
        PaddingTop = UDim.new(0, 8),
        PaddingBottom = UDim.new(0, 8),
        PaddingLeft = UDim.new(0, 8),
        PaddingRight = UDim.new(0, 8),
    }, page)
    create("UIListLayout", {
        Padding = UDim.new(0, 8),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, page)
    Pages[name] = page
    return page
end

local function selectTab(name)
    if not Pages[name] then return end
    State.SelectedTab = name
    for pageName, page in pairs(Pages) do
        page.Visible = pageName == name
    end
    for tabName, button in pairs(DesktopTabButtons) do
        button.BackgroundColor3 = tabName == name and COLORS.Purple or COLORS.PanelSoft
    end
    for tabName, button in pairs(MobileTabButtons) do
        button.BackgroundColor3 = tabName == name and COLORS.Purple or COLORS.PanelSoft
    end
end

local tabNames = {
    {Id = "AUXILIO", Label = "AUXILIO"},
    {Id = "JOGADORES", Label = "JOGADORES"},
    {Id = "CONFIG", Label = "CONFIG"},
}

for index, tab in ipairs(tabNames) do
    local desktopButton = makeButton(
        Sidebar,
        tab.Label,
        UDim2.new(1, 0, 0, 38),
        UDim2.new(),
        "normal"
    )
    desktopButton.LayoutOrder = index
    desktopButton.Activated:Connect(function()
        selectTab(tab.Id)
    end)
    DesktopTabButtons[tab.Id] = desktopButton

    local mobileButton = makeButton(
        MobileTabs,
        tab.Label,
        UDim2.new(1 / 3, -5, 1, 0),
        UDim2.new(),
        "normal"
    )
    mobileButton.LayoutOrder = index
    mobileButton.TextSize = 11
    mobileButton.Activated:Connect(function()
        selectTab(tab.Id)
    end)
    MobileTabButtons[tab.Id] = mobileButton
end

local AuxPage = createPage("AUXILIO")
local PlayersPage = createPage("JOGADORES")
local ConfigPage = createPage("CONFIG")

--============================================================
-- 7. PAGINA AUXILIO
--============================================================

local introCard = makeCard(AuxPage, 104)
makeLabel(introCard, "SELECAO MANUAL DE JOGADOR", UDim2.new(1, -20, 0, 24), UDim2.fromOffset(10, 8), 14, COLORS.PurpleLight).Font = Enum.Font.GothamBold
makeLabel(
    introCard,
    "Toque ou clique em um personagem que esteja visivel no mapa. A interface mostra somente quem voce selecionou.",
    UDim2.new(1, -20, 0, 52),
    UDim2.fromOffset(10, 36),
    12,
    COLORS.Gray
)

local selectionCard = makeCard(AuxPage, 112)
makeLabel(selectionCard, "JOGADOR SELECIONADO", UDim2.new(1, -20, 0, 20), UDim2.fromOffset(10, 9), 11, COLORS.Gray).Font = Enum.Font.GothamBold
local SelectedNameLabel = makeLabel(
    selectionCard,
    "Nenhum jogador selecionado",
    UDim2.new(1, -20, 0, 28),
    UDim2.fromOffset(10, 32),
    16,
    COLORS.White
)
SelectedNameLabel.Font = Enum.Font.GothamBold
local SelectionStatusLabel = makeLabel(
    selectionCard,
    "AGUARDANDO SELECAO",
    UDim2.new(1, -20, 0, 18),
    UDim2.fromOffset(10, 65),
    10,
    COLORS.Gray
)

local ClearSelectionButton = makeButton(
    selectionCard,
    "LIMPAR SELECAO",
    UDim2.new(1, -20, 0, 28),
    UDim2.fromOffset(10, 84),
    "normal"
)
ClearSelectionButton.TextSize = 11

local limitCard = makeCard(AuxPage, 76)
makeLabel(limitCard, "CONTROLE MANUAL", UDim2.new(1, -20, 0, 20), UDim2.fromOffset(10, 8), 12, COLORS.PurpleLight).Font = Enum.Font.GothamBold
makeLabel(
    limitCard,
    "A selecao nao altera a camera, nao acompanha o jogador e nao executa ataques.",
    UDim2.new(1, -20, 0, 38),
    UDim2.fromOffset(10, 31),
    11,
    COLORS.Gray
)

--============================================================
-- 8. PAGINA JOGADORES
--============================================================

local playersInfo = makeCard(PlayersPage, 62)
makeLabel(playersInfo, "JOGADORES NA PARTIDA", UDim2.new(1, -20, 0, 21), UDim2.fromOffset(10, 7), 13, COLORS.PurpleLight).Font = Enum.Font.GothamBold
makeLabel(playersInfo, "Selecione manualmente um nome da lista.", UDim2.new(1, -20, 0, 22), UDim2.fromOffset(10, 30), 11, COLORS.Gray)

local PlayerListFrame = create("Frame", {
    Name = "PlayerList",
    BackgroundTransparency = 1,
    Size = UDim2.new(1, -8, 0, 10),
}, PlayersPage)
PlayerListFrame.AutomaticSize = Enum.AutomaticSize.Y
create("UIListLayout", {
    Padding = UDim.new(0, 6),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, PlayerListFrame)

--============================================================
-- 9. PAGINA CONFIGURACAO
--============================================================

local configCard = makeCard(ConfigPage, 110)
makeLabel(configCard, "ATALHOS", UDim2.new(1, -20, 0, 22), UDim2.fromOffset(10, 8), 13, COLORS.PurpleLight).Font = Enum.Font.GothamBold
makeLabel(
    configCard,
    "PC: RightControl abre ou fecha o painel. Celular: use o botao ARNA fixo no canto inferior direito.",
    UDim2.new(1, -20, 0, 60),
    UDim2.fromOffset(10, 36),
    12,
    COLORS.Gray
)

local aboutCard = makeCard(ConfigPage, 74)
makeLabel(aboutCard, "8 BIT X MOBILE", UDim2.new(1, -20, 0, 20), UDim2.fromOffset(10, 8), 12, COLORS.White).Font = Enum.Font.GothamBold
makeLabel(aboutCard, "Interface local para uso como base em uma experiencia propria.", UDim2.new(1, -20, 0, 34), UDim2.fromOffset(10, 32), 11, COLORS.Gray)

--============================================================
-- 10. BOTAO FLUTUANTE FIXO
--============================================================

local FloatingButton = makeButton(
    ScreenGui,
    "8 BIT X  /  ABRIR",
    UDim2.fromOffset(128, 46),
    UDim2.new(1, -18, 1, -18),
    "primary"
)
FloatingButton.Name = "FloatingToggle"
FloatingButton.AnchorPoint = Vector2.new(1, 1)
FloatingButton.Position = UDim2.new(1, -18, 1, -18)
FloatingButton.TextSize = 12
FloatingButton.ZIndex = 100

--============================================================
-- 11. SELECAO MANUAL DE JOGADOR
--============================================================

local function updateSelectedPlayer(player)
    State.SelectedPlayer = player
    if player and player.Parent == Players then
        SelectedNameLabel.Text = player.DisplayName .. "  (@" .. player.Name .. ")"
        SelectionStatusLabel.Text = "SELECIONADO MANUALMENTE"
        SelectionStatusLabel.TextColor3 = COLORS.Green
    else
        State.SelectedPlayer = nil
        SelectedNameLabel.Text = "Nenhum jogador selecionado"
        SelectionStatusLabel.Text = "AGUARDANDO SELECAO"
        SelectionStatusLabel.TextColor3 = COLORS.Gray
    end
end

ClearSelectionButton.Activated:Connect(function()
    updateSelectedPlayer(nil)
end)

local function findPlayerFromHit(hitInstance)
    local current = hitInstance
    while current and current ~= Workspace do
        local player = Players:GetPlayerFromCharacter(current)
        if player and player ~= LocalPlayer then
            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if humanoid and humanoid.Health > 0 then
                return player
            end
            return nil
        end
        current = current.Parent
    end
    return nil
end

local function pointIsOverOurGui(screenPosition)
    local ok, objects = pcall(function()
        return PlayerGui:GetGuiObjectsAtPosition(screenPosition.X, screenPosition.Y)
    end)
    if not ok or not objects then
        return false
    end
    for _, guiObject in ipairs(objects) do
        if guiObject:IsDescendantOf(ScreenGui) then
            return true
        end
    end
    return false
end

local function selectVisiblePlayerAt(screenPosition)
    if not State.Running then return end
    if pointIsOverOurGui(screenPosition) then return end

    local camera = Workspace.CurrentCamera
    if not camera then return end

    local topLeftInset = GuiService:GetGuiInset()
    local viewportPosition = Vector2.new(
        screenPosition.X - topLeftInset.X,
        screenPosition.Y - topLeftInset.Y
    )

    local ray = camera:ViewportPointToRay(viewportPosition.X, viewportPosition.Y)
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    raycastParams.IgnoreWater = true
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character}

    local result = Workspace:Raycast(
        ray.Origin,
        ray.Direction * CONFIG.RayLength,
        raycastParams
    )

    if not result then return end

    -- O Raycast so considera a primeira superficie atingida: nao seleciona
    -- personagens escondidos atras de paredes ou outros objetos.
    local player = findPlayerFromHit(result.Instance)
    if player then
        updateSelectedPlayer(player)
        selectTab("AUXILIO")
    end
end

--============================================================
-- 12. ATUALIZACAO DA LISTA DE JOGADORES
--============================================================

local function clearPlayerList()
    for _, button in ipairs(PlayerListButtons) do
        if button and button.Parent then
            button:Destroy()
        end
    end
    table.clear(PlayerListButtons)
end

local function refreshPlayerList()
    clearPlayerList()

    local playerArray = Players:GetPlayers()
    table.sort(playerArray, function(a, b)
        return string.lower(a.DisplayName) < string.lower(b.DisplayName)
    end)

    local order = 0
    for _, player in ipairs(playerArray) do
        if player ~= LocalPlayer then
            order += 1
            local button = makeButton(
                PlayerListFrame,
                player.DisplayName .. "  (@" .. player.Name .. ")",
                UDim2.new(1, 0, 0, 40),
                UDim2.new(),
                "normal"
            )
            button.LayoutOrder = order
            button.TextXAlignment = Enum.TextXAlignment.Left
            button.TextSize = 12
            button.Activated:Connect(function()
                if player.Parent == Players then
                    updateSelectedPlayer(player)
                    selectTab("AUXILIO")
                end
            end)
            table.insert(PlayerListButtons, button)
        end
    end

    if order == 0 then
        local empty = makeLabel(
            PlayerListFrame,
            "Nenhum outro jogador encontrado.",
            UDim2.new(1, 0, 0, 34),
            UDim2.new(),
            11,
            COLORS.Gray
        )
        empty.LayoutOrder = 1
        table.insert(PlayerListButtons, empty)
    end
end

--============================================================
-- 13. LAYOUT RESPONSIVO
--============================================================

local function applyResponsiveLayout()
    local camera = Workspace.CurrentCamera
    if not camera then return end

    local viewport = camera.ViewportSize
    local compact = viewport.X < 760 or viewport.Y < 500
    State.CompactLayout = compact

    if compact then
        local width = math.max(260, math.min(CONFIG.MobileMaxWidth, viewport.X - 20))
        local height = math.max(270, math.min(CONFIG.MobileMaxHeight, viewport.Y - 92))
        Main.Size = UDim2.fromOffset(width, height)

        Sidebar.Visible = false
        MobileTabs.Visible = true
        Content.Position = UDim2.fromOffset(10, 108)
        Content.Size = UDim2.new(1, -20, 1, -118)
        MobileTabs.Position = UDim2.fromOffset(10, 64)
        MobileTabs.Size = UDim2.new(1, -20, 0, 36)
    else
        local width = math.min(CONFIG.DesktopWidth, viewport.X - 32)
        local height = math.min(CONFIG.DesktopHeight, viewport.Y - 32)
        Main.Size = UDim2.fromOffset(width, height)

        Sidebar.Visible = true
        MobileTabs.Visible = false
        Sidebar.Position = UDim2.fromOffset(10, 66)
        Sidebar.Size = UDim2.new(0, 138, 1, -76)
        Content.Position = UDim2.fromOffset(158, 66)
        Content.Size = UDim2.new(1, -170, 1, -76)
    end
end

local function watchCamera(camera)
    if not camera then return end
    track(camera:GetPropertyChangedSignal("ViewportSize"):Connect(applyResponsiveLayout))
    applyResponsiveLayout()
end

watchCamera(Workspace.CurrentCamera)
track(Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
    watchCamera(Workspace.CurrentCamera)
end))

--============================================================
-- 14. ABRIR / FECHAR PAINEL E ENTRADAS
--============================================================

local function setMenuOpen(isOpen)
    State.MenuOpen = isOpen
    Main.Visible = isOpen
    FloatingButton.Text = isOpen and "8 BIT X  /  FECHAR" or "8 BIT X  /  ABRIR"
end

CloseButton.Activated:Connect(function()
    setMenuOpen(false)
end)

FloatingButton.Activated:Connect(function()
    setMenuOpen(not State.MenuOpen)
end)

track(UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == CONFIG.MenuKey and not gameProcessed then
        setMenuOpen(not State.MenuOpen)
        return
    end

    if input.UserInputType == Enum.UserInputType.MouseButton1 and not gameProcessed then
        selectVisiblePlayerAt(UserInputService:GetMouseLocation())
    end
end))

track(UserInputService.TouchTap:Connect(function(inputPositions, gameProcessed)
    if gameProcessed then return end
    local position = inputPositions and inputPositions[1]
    if position then
        selectVisiblePlayerAt(position)
    end
end))

--============================================================
-- 15. EVENTOS DE JOGADORES
--============================================================

track(Players.PlayerAdded:Connect(refreshPlayerList))
track(Players.PlayerRemoving:Connect(function(player)
    if State.SelectedPlayer == player then
        updateSelectedPlayer(nil)
    end
    refreshPlayerList()
end))

--============================================================
-- 16. ENCERRAMENTO LIMPO
--============================================================

track(script.Destroying:Connect(function()
    State.Running = false
    disconnectAll()
    if ScreenGui and ScreenGui.Parent then
        ScreenGui:Destroy()
    end
end))

--============================================================
-- 17. INICIALIZACAO
--============================================================

refreshPlayerList()
selectTab("AUXILIO")
setMenuOpen(true)
applyResponsiveLayout()

print("[8 BIT X] Interface carregada com sucesso.")
