# RobloxScripts
-- Menu Roblox (LocalScript)
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "Menu"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- Janela principal
local frame = Instance.new("Frame")
frame.Parent = gui
frame.Size = UDim2.new(0, 420, 0, 300)
frame.Position = UDim2.new(0.5, -210, 0.5, -150)
frame.BackgroundColor3 = Color3.fromRGB(35,35,35)
frame.BorderSizePixel = 0

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0,10)

-- Barra superior
local top = Instance.new("Frame")
top.Parent = frame
top.Size = UDim2.new(1,0,0,35)
top.BackgroundColor3 = Color3.fromRGB(25,25,25)
top.BorderSizePixel = 0

Instance.new("UICorner", top).CornerRadius = UDim.new(0,10)

local title = Instance.new("TextLabel")
title.Parent = top
title.Size = UDim2.new(1,0,1,0)
title.BackgroundTransparency = 1
title.Text = "MENU"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 20

-- Menu lateral
local side = Instance.new("Frame")
side.Parent = frame
side.Position = UDim2.new(0,0,0,35)
side.Size = UDim2.new(0,120,1,-35)
side.BackgroundColor3 = Color3.fromRGB(30,30,30)
side.BorderSizePixel = 0

local layout = Instance.new("UIListLayout", side)
layout.Padding = UDim.new(0,5)

local pages = {}

local function CreatePage(name)
	local button = Instance.new("TextButton")
	button.Parent = side
	button.Size = UDim2.new(1,-10,0,40)
	button.Position = UDim2.new(0,5,0,0)
	button.Text = name
	button.BackgroundColor3 = Color3.fromRGB(50,50,50)
	button.TextColor3 = Color3.new(1,1,1)
	button.Font = Enum.Font.GothamBold
	button.TextSize = 16
	Instance.new("UICorner", button)

	local page = Instance.new("Frame")
	page.Parent = frame
	page.Position = UDim2.new(0,125,0,40)
	page.Size = UDim2.new(1,-130,1,-45)
	page.BackgroundTransparency = 1
	page.Visible = false

	pages[name] = page

	button.MouseButton1Click:Connect(function()
		for _,v in pairs(pages) do
			v.Visible = false
		end
		page.Visible = true
	end)

	return page
end

local playerPage = CreatePage("Player")
local visualPage = CreatePage("Visual")
local miscPage = CreatePage("Misc")

pages["Player"].Visible = true

local function AddButton(parent,text,callback)
	local btn = Instance.new("TextButton")
	btn.Parent = parent
	btn.Size = UDim2.new(0,220,0,40)
	btn.Position = UDim2.new(0,10,0,#parent:GetChildren()*45)
	btn.BackgroundColor3 = Color3.fromRGB(60,60,60)
	btn.TextColor3 = Color3.new(1,1,1)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 15
	btn.Text = text
	Instance.new("UICorner", btn)

	btn.MouseButton1Click:Connect(callback)
end

AddButton(playerPage,"Velocidade 32",function()
	game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 32
end)

AddButton(playerPage,"Pulo 100",function()
	game.Players.LocalPlayer.Character.Humanoid.JumpPower = 100
end)

AddButton(visualPage,"Mensagem",function()
	print("Visual ativado!")
end)

AddButton(miscPage,"Olá Mundo",function()
	print("Botão Misc")
end)

-- Arrastar Menu
local dragging = false
local dragStart
local startPos

top.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = frame.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)
