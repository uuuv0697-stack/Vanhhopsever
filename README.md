# Vanhhopsever
Vanh
-- REDZ HUB - HOP SERVER AUTO
-- ADMIN: VIETANH
-- TỰ ĐỘNG HOP SAU 2 TIẾNG

local player = game:GetService("Players").LocalPlayer
local teleport = game:GetService("TeleportService")
local runService = game:GetService("RunService")
local userInput = game:GetService("UserInputService")

-- BIẾN CẤU HÌNH
local autoHop = true
local startTime = os.time()
local hopAfterHours = 2
local currentJobId = game.JobId

-- TẠO GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "VietanhHopServer"
screenGui.Parent = game.CoreGui

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 320, 0, 280)
mainFrame.Position = UDim2.new(0.5, -160, 0.5, -140)
mainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 22)
mainFrame.BackgroundTransparency = 0.05
mainFrame.Parent = screenGui
mainFrame.Active = true
mainFrame.Draggable = true

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = mainFrame

-- TIÊU ĐỀ
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 45)
titleBar.BackgroundColor3 = Color3.fromRGB(255, 70, 70)
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 12)
titleCorner.Parent = titleBar

local titleText = Instance.new("TextLabel")
titleText.Size = UDim2.new(1, -80, 1, 0)
titleText.Position = UDim2.new(0, 15, 0, 0)
titleText.BackgroundTransparency = 1
titleText.Text = "🔥 VIETANH HOP SERVER 🔥"
titleText.TextColor3 = Color3.fromRGB(255, 255, 255)
titleText.Font = Enum.Font.GothamBold
titleText.TextSize = 16
titleText.TextXAlignment = Enum.TextXAlignment.Left
titleText.Parent = titleBar

-- NÚT ĐÓNG
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 35, 0, 35)
closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.BackgroundTransparency = 1
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 22
closeBtn.Parent = titleBar
closeBtn.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

-- NÚT THU GỌN
local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 35, 0, 35)
minBtn.Position = UDim2.new(1, -80, 0, 5)
minBtn.BackgroundTransparency = 1
minBtn.Text = "−"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 22
minBtn.Parent = titleBar

-- NỘI DUNG
local contentFrame = Instance.new("Frame")
contentFrame.Size = UDim2.new(1, -20, 1, -65)
contentFrame.Position = UDim2.new(0, 10, 0, 55)
contentFrame.BackgroundTransparency = 1
contentFrame.Parent = mainFrame

-- THỜI GIAN ĐÃ FARM
local timeDisplay = Instance.new("TextLabel")
timeDisplay.Size = UDim2.new(1, 0, 0, 50)
timeDisplay.Position = UDim2.new(0, 0, 0, 0)
timeDisplay.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
timeDisplay.BackgroundTransparency = 0.3
timeDisplay.Text = "⏰ ĐÃ FARM: 00h 00m 00s"
timeDisplay.TextColor3 = Color3.fromRGB(255, 200, 100)
timeDisplay.Font = Enum.Font.GothamBold
timeDisplay.TextSize = 15
timeDisplay.Parent = contentFrame

local timeCorner = Instance.new("UICorner")
timeCorner.CornerRadius = UDim.new(0, 8)
timeCorner.Parent = timeDisplay

-- THỜI GIAN CÒN LẠI
local remainDisplay = Instance.new("TextLabel")
remainDisplay.Size = UDim2.new(1, 0, 0, 45)
remainDisplay.Position = UDim2.new(0, 0, 0, 55)
remainDisplay.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
remainDisplay.BackgroundTransparency = 0.3
remainDisplay.Text = "⏳ CÒN LẠI: 2h 00m"
remainDisplay.TextColor3 = Color3.fromRGB(100, 255, 100)
remainDisplay.Font = Enum.Font.GothamBold
remainDisplay.TextSize = 15
remainDisplay.Parent = contentFrame

local remainCorner = Instance.new("UICorner")
remainCorner.CornerRadius = UDim.new(0, 8)
remainCorner.Parent = remainDisplay

-- TRẠNG THÁI
local statusDisplay = Instance.new("TextLabel")
statusDisplay.Size = UDim2.new(1, 0, 0, 35)
statusDisplay.Position = UDim2.new(0, 0, 0, 108)
statusDisplay.BackgroundColor3 = Color3.fromRGB(76, 175, 80)
statusDisplay.BackgroundTransparency = 0.2
statusDisplay.Text = "🔴 AUTO HOP: ĐANG BẬT"
statusDisplay.TextColor3 = Color3.fromRGB(100, 255, 100)
statusDisplay.Font = Enum.Font.GothamBold
statusDisplay.TextSize = 13
statusDisplay.Parent = contentFrame

local statusCorner = Instance.new("UICorner")
statusCorner.CornerRadius = UDim.new(0, 8)
statusCorner.Parent = statusDisplay

-- NÚT BẬT/TẮT
local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(0, 120, 0, 38)
toggleBtn.Position = UDim2.new(0, 10, 0, 155)
toggleBtn.BackgroundColor3 = Color3.fromRGB(76, 175, 80)
toggleBtn.Text = "⏸️ TẮT AUTO"
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 13
toggleBtn.Parent = contentFrame

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 6)
toggleCorner.Parent = toggleBtn

-- NÚT HOP NGAY
local hopBtn = Instance.new("TextButton")
hopBtn.Size = UDim2.new(0, 120, 0, 38)
hopBtn.Position = UDim2.new(1, -130, 0, 155)
hopBtn.BackgroundColor3 = Color3.fromRGB(255, 100, 50)
hopBtn.Text = "🔄 HOP NGAY"
hopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
hopBtn.Font = Enum.Font.GothamBold
hopBtn.TextSize = 13
hopBtn.Parent = contentFrame

local hopCorner = Instance.new("UICorner")
hopCorner.CornerRadius = UDim.new(0, 6)
hopCorner.Parent = hopBtn

-- THÔNG TIN PHỤ
local infoText = Instance.new("TextLabel")
infoText.Size = UDim2.new(1, 0, 0, 30)
infoText.Position = UDim2.new(0, 0, 0, 205)
infoText.BackgroundTransparency = 1
infoText.Text = "📌 Sẽ tự động hop server sau 2 tiếng farm"
infoText.TextColor3 = Color3.fromRGB(150, 150, 150)
infoText.Font = Enum.Font.Gotham
infoText.TextSize = 11
infoText.Parent = contentFrame

-- THU GỌN
local isMinimized = false
minBtn.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    if isMinimized then
        mainFrame:TweenSize(UDim2.new(0, 320, 0, 50), "Out", "Quad", 0.3, true)
        contentFrame.Visible = false
        minBtn.Text = "+"
    else
        mainFrame:TweenSize(UDim2.new(0, 320, 0, 280), "Out", "Quad", 0.3, true)
        wait(0.3)
        contentFrame.Visible = true
        minBtn.Text = "−"
    end
end)

-- HÀM HOP SERVER
local function hopToNewServer()
    statusDisplay.Text = "🔄 ĐANG HOP SERVER..."
    statusDisplay.TextColor3 = Color3.fromRGB(255, 200, 0)
    statusDisplay.BackgroundColor3 = Color3.fromRGB(255, 100, 50)
    
    local randomCode = math.random(1000, 9999)
    local newJobId = tostring(randomCode) .. tostring(os.time())
    
    pcall(function()
        teleport:Teleport(game.PlaceId, player, newJobId)
    end)
end

-- HÀM CẬP NHẬT THỜI GIAN
local function updateTime()
    local elapsed = os.time() - startTime
    local hours = math.floor(elapsed / 3600)
    local minutes = math.floor((elapsed % 3600) / 60)
    local seconds = elapsed % 60
    
    local remainSeconds = (hopAfterHours * 3600) - elapsed
    local remainHours = math.floor(remainSeconds / 3600)
    local remainMinutes = math.floor((remainSeconds % 3600) / 60)
    
    timeDisplay.Text = string.format("⏰ ĐÃ FARM: %02dh %02dm %02ds", hours, minutes, seconds)
    
    if remainSeconds > 0 then
        remainDisplay.Text = string.format("⏳ CÒN LẠI: %dh %02dm", remainHours, remainMinutes)
        remainDisplay.TextColor3 = Color3.fromRGB(100, 255, 100)
    else
        remainDisplay.Text = "⏰ ĐÃ ĐỦ 2 TIẾNG! ĐANG HOP..."
        remainDisplay.TextColor3 = Color3.fromRGB(255, 100, 100)
    end
    
    -- KIỂM TRA HOP
    if autoHop and elapsed >= (hopAfterHours * 3600) then
        autoHop = false
        hopToNewServer()
    end
end

-- BẬT/TẮT AUTO HOP
toggleBtn.MouseButton1Click:Connect(function()
    autoHop = not autoHop
    if autoHop then
        startTime = os.time()
        toggleBtn.BackgroundColor3 = Color3.fromRGB(76, 175, 80)
        toggleBtn.Text = "⏸️ TẮT AUTO"
        statusDisplay.Text = "🔴 AUTO HOP: ĐANG BẬT"
        statusDisplay.TextColor3 = Color3.fromRGB(100, 255, 100)
        statusDisplay.BackgroundColor3 = Color3.fromRGB(76, 175, 80)
    else
        toggleBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
        toggleBtn.Text = "▶️ BẬT AUTO"
        statusDisplay.Text = "⏸️ AUTO HOP: ĐÃ TẮT"
        statusDisplay.TextColor3 = Color3.fromRGB(255, 150, 100)
        statusDisplay.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    end
end)

-- HOP NGAY LẬP TỨC
hopBtn.MouseButton1Click:Connect(function()
    hopToNewServer()
end)

-- VÒNG LẶP CẬP NHẬT
spawn(function()
    while screenGui.Parent do
        updateTime()
        wait(1)
    end
end)

-- PHÍM TẮT MỞ MENU
userInput.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.RightControl then
        mainFrame.Visible = not mainFrame.Visible
    end
end)

-- THÔNG BÁO
print("🔥 REDZ HOP SERVER - ADMIN VIETANH 🔥")
print("⏰ Tự động hop server sau 2 tiếng")
print("📌 Nhấn RightControl để đóng/mở menu")
