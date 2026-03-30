-- ============================================================
-- LÓGICA ESP
-- ============================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local ObjetosESP = {}
local CorAtual = Color3.fromRGB(255, 255, 255) -- Definir CorAtual aqui ou passar como parâmetro

local function addESP(player)
    if player == LocalPlayer then return end
    local function setupESP(char)
        if not char then return end
        if ObjetosESP[player] then
            if ObjetosESP[player].Highlight then pcall(function() ObjetosESP[player].Highlight:Destroy() end) end
            if ObjetosESP[player].Billboard then pcall(function() ObjetosESP[player].Billboard:Destroy() end) end
            if ObjetosESP[player].Line then pcall(function() ObjetosESP[player].Line:Remove() end) end
        end
        local highlight = Instance.new("Highlight")
        highlight.FillTransparency = 1; highlight.OutlineColor = CorAtual
        pcall(function() highlight.Parent = char end)
        local billboard = Instance.new("BillboardGui")
        billboard.Size = UDim2.new(0,100,0,20); billboard.StudsOffset = Vector3.new(0,3,0); billboard.AlwaysOnTop = true
        local text = Instance.new("TextLabel", billboard)
        text.Size = UDim2.new(1,0,1,0); text.BackgroundTransparency = 1; text.Text = player.Name
        text.TextColor3 = CorAtual; text.TextSize = getgenv().ESP_TextSize
        local head = char:WaitForChild("Head", 5)
        if head then billboard.Parent = head end
        -- Line for ESP
        local line = Drawing.new("Line")
        line.Color = CorAtual; line.Thickness = 1; line.Visible = false
        ObjetosESP[player] = {Highlight=highlight, Billboard=billboard, Line=line, Label=text}
    end
    player.CharacterAdded:Connect(setupESP)
    if player.Character then setupESP(player.Character) end
end

local function removeESP(player)
    if ObjetosESP[player] then
        if ObjetosESP[player].Highlight then pcall(function() ObjetosESP[player].Highlight:Destroy() end) end
        if ObjetosESP[player].Billboard then pcall(function() ObjetosESP[player].Billboard:Destroy() end) end
        if ObjetosESP[player].Line then pcall(function() ObjetosESP[player].Line:Remove() end) end
        ObjetosESP[player] = nil
    end
end

Players.PlayerAdded:Connect(addESP)
Players.PlayerRemoving:Connect(removeESP)
for _,plr in pairs(Players:GetPlayers()) do if plr ~= LocalPlayer then addESP(plr) end end

RunService.RenderStepped:Connect(function()
    local myChar = LocalPlayer.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return end
    local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local char = p.Character
            local objs = ObjetosESP[p]
            if char and char:FindFirstChild("HumanoidRootPart") and char:FindFirstChild("Humanoid") and char.Humanoid.Health > 0 then
                local root = char.HumanoidRootPart; local head = char:FindFirstChild("Head")
                local enemy = _G.Combat.IsEnemy(p); local dist = (root.Position - myRoot.Position).Magnitude
                local withinDistance = dist <= getgenv().ESP_MaxDistance
                if getgenv().HBE_Enabled and enemy and withinDistance then
                    if not getgenv().WallCheck or _G.Combat.IsVisible(root) then
                        root.Size = Vector3.new(getgenv().HitboxSize, getgenv().HitboxSize, getgenv().HitboxSize)
                        root.Transparency = 1; root.CanCollide = false
                    else root.Size = Vector3.new(2,2,2) end
                else root.Size = Vector3.new(2,2,2) end
                if objs then
                    local showESP = (not getgenv().TeamCheck or enemy) and withinDistance
                    if objs.Billboard then 
                        objs.Billboard.Enabled = getgenv().ESP_Nome and showESP
                        if objs.Billboard.Enabled and objs.Label then objs.Label.TextColor3 = CorAtual; objs.Label.TextSize = getgenv().ESP_TextSize end
                    end
                    if objs.Highlight then
                        objs.Highlight.Enabled = getgenv().ESP_Corpo and showESP
                        if objs.Highlight.Enabled then objs.Highlight.OutlineColor = CorAtual end
                    end
                    if objs.Line and getgenv().ESP_Linha and showESP and head then
                        local headPos, vis = Camera:WorldToViewportPoint(head.Position)
                        if vis then objs.Line.From = Vector2.new(headPos.X, headPos.Y); objs.Line.To = centerScreen; objs.Line.Color = CorAtual; objs.Line.Visible = true
                        else objs.Line.Visible = false end
                    elseif objs.Line then objs.Line.Visible = false end
                end
                local hl = char:FindFirstChild("HRZ_HL")
                if getgenv().ESP_Enabled and enemy and withinDistance then
                    if not hl then hl = Instance.new("Highlight"); hl.Name = "HRZ_HL"; pcall(function() hl.Parent = char end) end
                    hl.FillColor = Color3.fromRGB(220, 240, 255); hl.OutlineColor = Color3.fromRGB(255, 255, 255); hl.FillTransparency = 0.5
                elseif hl then hl:Destroy() end
            elseif objs then if objs.Line then objs.Line.Visible = false end end
        end
    end
end)

return {
    addESP = addESP,
    removeESP = removeESP,
    ObjetosESP = ObjetosESP
}
