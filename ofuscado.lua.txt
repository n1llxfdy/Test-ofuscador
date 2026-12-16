-- Obfuscated by N1llx Lua Obfuscator
local function _n1llx_s_f8o8(t) local k=220 local b={} for i=1,#t do b[i]=string.char((t[i]~k)%256) end return table.concat(b) end
local _Lb = game:GetService(_n1llx_s_f8o8({140,176,189,165,185,174,175}))
local _Lc = game:GetService(_n1llx_s_f8o8({137,175,185,174,149,178,172,169,168,143,185,174,170,181,191,185}))
local _Ld = game:GetService(_n1llx_s_f8o8({145,189,174,183,185,168,172,176,189,191,185,143,185,174,170,181,191,185}))
local _Le = game:GetService(_n1llx_s_f8o8({136,171,185,185,178,143,185,174,170,181,191,185}))
local _Lf = _Lb.LocalPlayer
local _Lg = _Lf:WaitForChild(_n1llx_s_f8o8({140,176,189,165,185,174,155,169,181}))
local _Lh = Color3.fromRGB((262-7), 215, 0)
local _Li = Color3.fromRGB(240, 240, 240)
local _Lj = Color3.fromRGB(165, 165, 175)
local _Lk = _Lg:FindFirstChild(_n1llx_s_f8o8({236,237,142,147,132,148,137,158,131,148,147,145,153}))
if _Lk then _Lk:Destroy() end
local function _Ll(_Lm, _Ln, _Lo)
local _Lp = Instance.new(_Lm)
for _Lq, _Lr in pairs(_Ln) do _Lp[_Lq] = _Lr end
_Lp.Parent = _Lo
return _Lp
end
local function _Ls(_Lt, _Lu)
_Ll(_n1llx_s_f8o8({137,149,159,179,174,178,185,174}), { CornerRadius = UDim.new(0, _Lu) }, _Lt)
end
local function _Lv(_Lw, _Lx, _Ly)
_Ll(_n1llx_s_f8o8({137,149,143,168,174,179,183,185}), {
Color = _Lx,
Transparency = _Ly or 0,
Thickness = 1.2,
ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
}, _Lw)
end
local function _Lz(_Lundefined, _Lundefined)
local _Lundefined = {
BackgroundTransparency = 1,
Font = Enum.Font.Gotham,
TextSize = 13,
TextColor3 = _Li,
TextXAlignment = Enum.TextXAlignment.Left,
TextTruncate = Enum.TextTruncate.AtEnd,
}
for _Lundefined, _Lundefined in pairs(_Lundefined) do _Lundefined[_Lundefined] = _Lundefined end
return _Ll(_n1llx_s_f8o8({136,185,164,168,144,189,190,185,176}), _Lundefined, _Lundefined)
end
local _Lundefined = _Ll(_n1llx_s_f8o8({143,191,174,185,185,178,155,169,181}), {
Name = _n1llx_s_f8o8({236,237,142,147,132,148,137,158,131,148,147,145,153}),
ResetOnSpawn = false,
DisplayOrder = (1006-7),
ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, _Lg)
local _Lundefined = _Ll(_n1llx_s_f8o8({154,174,189,177,185}), {
Size = UDim2.fromOffset((254+186), (177-7)),
AnchorPoint = Vector2.new(0.5, 0.5),
Position = UDim2.fromScale(0.5, 0.5),
BackgroundColor3 = Color3.fromRGB(12, (19-7), 15),
BorderSizePixel = 0,
Active = true,
}, _Lundefined)
_Ls(_Lundefined, (21-7))
_Lv(_Lundefined, _Lh, 0.4)
local _Lundefined = _Ll(_n1llx_s_f8o8({137,149,143,191,189,176,185}), {}, _Lundefined)
local _Lundefined = workspace.CurrentCamera
local function _Lundefined()
local _Lba = _Lundefined.ViewportSize
_Lundefined.Scale = math.min(1, (_Lba.X - 20) / (285+155), (_Lba.Y - (67-7)) / 170)
end
_Lundefined()
local _Lbb = _Lundefined:GetPropertyChangedSignal(_n1llx_s_f8o8({138,181,185,171,172,179,174,168,143,181,166,185})):Connect(_Lundefined)
local _Lbc = _Ll(_n1llx_s_f8o8({154,174,189,177,185}), {
Size = UDim2.new(1, 0, 0, 44),
BackgroundTransparency = 1,
Active = (1==1),
}, _Lundefined)
_Lz(_Lbc, {
Size = UDim2.new(1, -100, 1, 0),
Position = UDim2.fromOffset(16, 0),
Font = Enum.Font.GothamBold,
TextSize = 16,
RichText = true,
Text = _n1llx_s_f8o8({236,237,142,147,132,148,137,158,252,160,252,152,137,153,144,143,252,224,186,179,178,168,252,191,179,176,179,174,225,251,255,154,154,152,235,236,236,251,226,135,158,153,136,157,129,224,243,186,179,178,168,226}),
})
local function _Lbd(_Lbe, _Lbf)
local _Lbg = _Ll(_n1llx_s_f8o8({136,185,164,168,158,169,168,168,179,178}), {
Size = UDim2.fromOffset(30, 30),
Position = UDim2.new(1, _Lbf, 0, (14-7)),
BackgroundColor3 = Color3.fromRGB(28, 28, (11+23)),
Font = Enum.Font.GothamBold,
TextSize = 16,
TextColor3 = _Li,
Text = _Lbe,
}, _Lbc)
_Ls(_Lbg, (15-7))
return _Lbg
end
local _Lbh = _Lbd(_n1llx_s_f8o8({241}), -74)
local _Lbi = _Lbd(_n1llx_s_f8o8({132}), -38)
local _Lbj = _Ll(_n1llx_s_f8o8({143,191,174,179,176,176,181,178,187,154,174,189,177,185}), {
Size = UDim2.new(1, -20, 1, -54),
Position = UDim2.fromOffset((17-7), 46),
BackgroundTransparency = 1,
BorderSizePixel = 0,
ScrollBarThickness = 3,
ScrollBarImageColor3 = _Lh,
CanvasSize = UDim2.new(),
AutomaticCanvasSize = Enum.AutomaticSize.Y,
ScrollingDirection = Enum.ScrollingDirection.Y,
}, _Lundefined)
_Ll(_n1llx_s_f8o8({137,149,144,181,175,168,144,189,165,179,169,168}), {
Padding = UDim.new(0, 8),
SortOrder = Enum.SortOrder.LayoutOrder,
}, _Lbj)
_Ll(_n1llx_s_f8o8({137,149,140,189,184,184,181,178,187}), {
PaddingLeft = UDim.new(0, (1+1)),
PaddingRight = UDim.new(0, 8),
PaddingBottom = UDim.new(0, 4),
}, _Lbj)
local _Lbk = 0
local function _Lbl()
_Lbk += 1
return _Lbk
end
local function _Lbm(_Lbn)
_Lz(_Lbj, {
Size = UDim2.new(1, 0, 0, (9+13)),
Font = Enum.Font.GothamBold,
TextColor3 = _Lh,
Text = _Lbn,
LayoutOrder = _Lbl(),
})
end
local function _Lbo(_Lbp, _Lbq, _Lbr)
local _Lbs = _Ll(_n1llx_s_f8o8({154,174,189,177,185}), {
Size = UDim2.new(1, 0, 0, (87-7)),
BackgroundColor3 = Color3.fromRGB((6+16), (29-7), 28),
BorderSizePixel = 0,
LayoutOrder = _Lbl(),
}, _Lbj)
_Ls(_Lbs, 10)
_Lv(_Lbs, Color3.fromRGB((67-7), 60, 70), 0.3)
local _Lbt = (19-7)
if _Lbr then
local _Lbu = _Ll(_n1llx_s_f8o8({149,177,189,187,185,144,189,190,185,176}), {
Size = UDim2.fromOffset((67-7), 60),
Position = UDim2.fromOffset((3+7), (17-7)),
BackgroundColor3 = Color3.fromRGB((22+13), 35, 42),
Image = _Lbr,
}, _Lbs)
_Ls(_Lbu, (17-7))
_Lbt = 82
end
_Lz(_Lbs, {
Size = UDim2.new(1, -_Lbt - 10, 0, 18),
Position = UDim2.fromOffset(_Lbt, (1+7)),
Font = Enum.Font.GothamBold,
TextSize = 14,
Text = _Lbp,
})
return _Lz(_Lbs, {
Size = UDim2.new(1, -_Lbt - (17-7), 0, 46),
Position = UDim2.fromOffset(_Lbt, 28),
TextSize = (19-7),
TextColor3 = _Lj,
TextYAlignment = Enum.TextYAlignment.Top,
Text = _Lbq,
})
end
_Lbm(_n1llx_s_f8o8({149,146,154,147,142,145,157,159,149,15,146,252,152,153,144,252,143,153,142,138,149,152,147,142}))
local _Lbv = _Lbo(
_n1llx_s_f8o8({150,169,185,187,179,252,157,191,168,169,189,176}),
_n1llx_s_f8o8({159,189,174,187,189,178,184,179,242,242,242,214,140,176,189,191,185,252,149,152,230,252}) .. game.PlaceId,
_n1llx_s_f8o8({174,190,164,168,180,169,177,190,230,243,243,168,165,172,185,225,155,189,177,185,149,191,179,178,250,181,184,225}) .. game.GameId .. _n1llx_s_f8o8({250,171,225,237,233,236,250,180,225,237,233,236})
)
task.spawn(function()
local _Lbw, _Lbx = pcall(function()
return _Ld:GetProductInfo(game.PlaceId)
end)
local _Lby = (_Lbw and _Lbx and _Lbx.Name) or _n1llx_s_f8o8({152,185,175,191,179,178,179,191,181,184,179})
_Lbv.Text = _Lby .. _n1llx_s_f8o8({214,140,176,189,191,185,252,149,152,230,252}) .. game.PlaceId
end)
local _Lbz = _Ll(_n1llx_s_f8o8({136,185,164,168,158,169,168,168,179,178}), {
Size = UDim2.fromOffset((157-7), 38),
AnchorPoint = Vector2.new(0.5, 0),
Position = UDim2.new(0.5, 0, 0, (17-7)),
BackgroundColor3 = Color3.fromRGB(12, (19-7), (7+8)),
Font = Enum.Font.GothamBold,
TextSize = 13,
TextColor3 = _Li,
Text = _n1llx_s_f8o8({147,140,153,146,252,236,237,142,147,132,148,137,158}),
Visible = false,
}, _Lundefined)
_Ls(_Lbz, (13+1))
_Lv(_Lbz, _Lh, 0.3)
local _Lbundefined = { _Lbb }
local function _Lbundefined(_Lbundefined, _Lbundefined)
local _Lbundefined, _Lbundefined, _Lbundefined = nil, nil, nil
local _Lbundefined = (1==0)
_Lbundefined.InputBegan:Connect(function(_Lbundefined)
if _Lbundefined.UserInputType == Enum.UserInputType.MouseButton1
or _Lbundefined.UserInputType == Enum.UserInputType.Touch then
_Lbundefined, _Lbundefined, _Lbundefined = _Lbundefined, _Lbundefined.Position, _Lbundefined.Position
_Lbundefined = false
end
end)
table.insert(_Lbundefined, _Lc.InputChanged:Connect(function(_Lbundefined)
if not _Lbundefined then return end
local _Lca = _Lbundefined.UserInputType == Enum.UserInputType.MouseButton1
and _Lbundefined.UserInputType == Enum.UserInputType.MouseMovement
if _Lca or _Lbundefined == _Lbundefined then
local _Lcb = _Lbundefined.Position - _Lbundefined
if _Lcb.Magnitude > 6 then _Lbundefined = true end
_Lbundefined.Position = UDim2.new(
_Lbundefined.X.Scale, _Lbundefined.X.Offset + _Lcb.X,
_Lbundefined.Y.Scale, _Lbundefined.Y.Offset + _Lcb.Y
)
end
end))
table.insert(_Lbundefined, _Lc.InputEnded:Connect(function(_Lcc)
if _Lbundefined and _Lcc.UserInputType == _Lbundefined.UserInputType then
_Lbundefined = nil
end
end))
return function() return _Lbundefined end
end
_Lbundefined(_Lbc, _Lundefined)
local _Lcd = _Lbundefined(_Lbz, _Lbz)
local function _Lce(_Lcf)
_Lundefined.Visible = _Lcf
_Lbz.Visible = not _Lcf
if _Lcf then
_Lundefined.BackgroundTransparency = 1
_Le:Create(_Lundefined, TweenInfo.new(0.2), { BackgroundTransparency = 0 }):Play()
end
end
_Lbh.Activated:Connect(function() _Lce(false) end)
_Lbz.Activated:Connect(function()
if not _Lcd() then _Lce(true) end
end)
_Lbi.Activated:Connect(function()
for _Lcg, _Lch in ipairs(_Lbundefined) do _Lch:Disconnect() end
_Lundefined:Destroy()
end)
table.insert(_Lbundefined, _Lc.InputBegan:Connect(function(_Lci, _Lcj)
if not _Lcj and _Lci.KeyCode == Enum.KeyCode.X then
_Lce(not _Lundefined.Visible)
end
end))
