-- Obfuscated by N1llx Lua Obfuscator
local function _n1llx_s_9pvv(t) local k=37 local b={} for i=1,#t do b[i]=string.char((t[i]~k)%256) end return table.concat(b) end
local _Lb = game:GetService(_n1llx_s_9pvv({117,73,68,92,64,87,86}))
local _Lc = game:GetService(_n1llx_s_9pvv({102,74,75,81,64,75,81,117,87,74,83,76,65,64,87}))
local _Ld = game:GetService(_n1llx_s_9pvv({119,80,75,118,64,87,83,76,70,64}))
local _Le = _Lb.LocalPlayer
local _Lf = _n1llx_s_9pvv({21,20,119,106,125,109,112,103,122,118,77,64,73,73})
local _Lg = (getgenv and getgenv()) or _G
if _Lg.RoxhubAvatarCleanup then pcall(_Lg.RoxhubAvatarCleanup) end
local function _Lh(_Li, _Lj)
local _Lk,_Ll=nil,false
task.spawn(function() local _Lm,_Ln=pcall(_Lj) if _Lm then _Lk=_Ln end _Ll=true end)
local _Lo=os.clock() while not _Ll and os.clock()-_Lo<_Li do task.wait(0.05) end
return _Lk
end
local function _Lp(_Lq)
local _Lr={} for _Ls,_Lt in ipairs(_Lq:GetDescendants()) do if _Lt:IsA(_n1llx_s_9pvv({104,64,86,77,117,68,87,81})) or _Lt:IsA(_n1llx_s_9pvv({118,85,64,70,76,68,73,104,64,86,77})) or _Lt:IsA(_n1llx_s_9pvv({97,64,70,68,73})) or _Lt:IsA(_n1llx_s_9pvv({113,64,93,81,80,87,64})) or _Lt:IsA(_n1llx_s_9pvv({118,80,87,67,68,70,64,100,85,85,64,68,87,68,75,70,64})) or _Lt:IsA(_n1llx_s_9pvv({118,77,76,87,81})) or _Lt:IsA(_n1llx_s_9pvv({117,68,75,81,86})) or _Lt:IsA(_n1llx_s_9pvv({118,77,76,87,81,98,87,68,85,77,76,70})) then _Lr[#_Lr+1]=_Lt end end if #_Lr==0 then return end _Lh((2+13),function() _Lc:PreloadAsync(_Lr) end)
end
local _Lu={LeftFoot=(1==1),RightFoot=true,LeftLowerLeg=true,RightLowerLeg=true,[_n1llx_s_9pvv({105,64,67,81,5,105,64,66})]=true,[_n1llx_s_9pvv({119,76,66,77,81,5,105,64,66})]=true}
local _Lv={template=nil,desc=nil,shell=nil,sRoot=nil,shellParts={},char=nil,conns={},hidden={},pairList={},offset=CFrame.new(),fp=(1==0),lastScan=0,sAnimator=nil,mirror={},animActive=false,c0Dirty=false}
local _Lw={} local _Lx={} local _Ly=(11-7)
local function _Lz(_Lundefined) local _Lundefined local _Lundefined=pcall(function() _Lundefined=game:GetObjects(_n1llx_s_9pvv({87,71,93,68,86,86,64,81,76,65,31,10,10}).._Lundefined)[1] end) if _Lundefined and _Lundefined then return _Lundefined end _Lundefined=pcall(function() _Lundefined=game:GetService(_n1llx_s_9pvv({108,75,86,64,87,81,118,64,87,83,76,70,64})):LoadAsset(_Lundefined) end) if _Lundefined and _Lundefined then return _Lundefined end end
local function _Lundefined(_Lundefined,_Lundefined) if not _Lundefined then return nil end if _Lundefined:IsA(_Lundefined) then return _Lundefined end return _Lundefined:FindFirstChildWhichIsA(_Lundefined,(1==1)) end
local function _Lundefined(_Lundefined) local _Lundefined=Instance.new(_n1llx_s_9pvv({104,74,65,64,73})) _Lundefined.Name=_n1llx_s_9pvv({100,83,68,81,68,87,118,74,80,87,70,64,21,20,119,106,125,109,112,103}) local _Lundefined=0 local function _Lba(_Lbb) _Lundefined=_Lundefined+1 task.spawn(function() pcall(_Lbb) _Lundefined=_Lundefined-1 end) end local _Lbc=Instance.new(_n1llx_s_9pvv({103,74,65,92,102,74,73,74,87,86})) _Lbc.HeadColor3=_Lundefined.HeadColor _Lbc.TorsoColor3=_Lundefined.TorsoColor _Lbc.LeftArmColor3=_Lundefined.LeftArmColor _Lbc.RightArmColor3=_Lundefined.RightArmColor _Lbc.LeftLegColor3=_Lundefined.LeftLegColor _Lbc.RightLegColor3=_Lundefined.RightLegColor _Lbc.Parent=_Lundefined local function _Lbd(_Lbe,_Lbf,_Lbg) if _Lbe and _Lbe>0 then _Lba(function() local _Lbh=_Lundefined(_Lz(_Lbe),_Lbf) if _Lbh then if _Lbg then _Lbh.Name=_Lbg end _Lbh.Parent=_Lundefined end end) end end _Lbd(_Lundefined.Shirt,_n1llx_s_9pvv({118,77,76,87,81})) _Lbd(_Lundefined.Pants,_n1llx_s_9pvv({117,68,75,81,86})) _Lbd(_Lundefined.GraphicTShirt,_n1llx_s_9pvv({118,77,76,87,81,98,87,68,85,77,76,70})) _Lbd(_Lundefined.Face,_n1llx_s_9pvv({97,64,70,68,73}),_n1llx_s_9pvv({67,68,70,64})) local _Lbi,_Lbj=pcall(function() return _Lundefined:GetAccessories((1==1)) end) if _Lbi and type(_Lbj)==_n1llx_s_9pvv({81,68,71,73,64}) then for _Lbk,_Lbl in ipairs(_Lbj) do if _Lbl.AssetId and _Lbl.AssetId>0 then _Lba(function() local _Lbm=_Lundefined(_Lz(_Lbl.AssetId),_n1llx_s_9pvv({100,70,70,64,86,86,74,87,92})) if _Lbm then local _Lbn=_Lbm:FindFirstChildWhichIsA(_n1llx_s_9pvv({114,87,68,85,105,68,92,64,87}),true) if _Lbn then if _Lbl.Order then _Lbn.Order=_Lbl.Order end if _Lbl.Puffiness then _Lbn.Puffiness=_Lbl.Puffiness end end _Lbm.Parent=_Lundefined end end) end end end local _Lbo=os.clock() while _Lundefined>0 and os.clock()-_Lbo<(32-7) do task.wait(0.05) end return _Lundefined end
local function _Lbp(_Lbq,_Lbr) local _Lbs=_Lbr:FindFirstChild(_n1llx_s_9pvv({109,68,75,65,73,64})) if not _Lbs or not _Lbs:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) then _Lbr.Parent=_Lbq return false end for _Lbt,_Lbu in ipairs(_Lbs:GetChildren()) do if _Lbu:IsA(_n1llx_s_9pvv({114,64,73,65})) or _Lbu:IsA(_n1llx_s_9pvv({104,74,81,74,87,19,97})) or _Lbu:IsA(_n1llx_s_9pvv({114,64,73,65,102,74,75,86,81,87,68,76,75,81})) then _Lbu:Destroy() end end for _Lbv,_Lbw in ipairs(_Lbs:GetChildren()) do if _Lbw:IsA(_n1llx_s_9pvv({100,81,81,68,70,77,72,64,75,81})) then local _Lbx for _Lby,_Lbz in ipairs(_Lbq:GetChildren()) do if _Lbz:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) then local _Lbundefined=_Lbz:FindFirstChild(_Lbw.Name) if _Lbundefined and _Lbundefined:IsA(_n1llx_s_9pvv({100,81,81,68,70,77,72,64,75,81})) then _Lbx=_Lbundefined break end end end if _Lbx then local _Lbundefined=Instance.new(_n1llx_s_9pvv({114,64,73,65})) _Lbundefined.Name=_n1llx_s_9pvv({100,70,70,64,86,86,74,87,92,114,64,73,65,21,20,119,106,125,109,112,103}) _Lbundefined.Part0=_Lbs _Lbundefined.Part1=_Lbx.Parent _Lbundefined.C0=_Lbw.CFrame _Lbundefined.C1=_Lbx.CFrame _Lbundefined.Parent=_Lbs _Lbr.Parent=_Lbq return true end end end _Lbr.Parent=_Lbq return false end
local function _Lbundefined(_Lbundefined) for _Lbundefined,_Lbundefined in ipairs(_Lbundefined:GetDescendants()) do if _Lbundefined:IsA(_n1llx_s_9pvv({105,80,68,118,74,80,87,70,64,102,74,75,81,68,76,75,64,87})) or _Lbundefined:IsA(_n1llx_s_9pvv({113,74,74,73})) or _Lbundefined:IsA(_n1llx_s_9pvv({99,74,87,70,64,99,76,64,73,65})) or _Lbundefined:IsA(_n1llx_s_9pvv({118,74,80,75,65})) or _Lbundefined:IsA(_n1llx_s_9pvv({103,76,73,73,71,74,68,87,65,98,80,76})) or _Lbundefined:IsA(_n1llx_s_9pvv({118,80,87,67,68,70,64,98,80,76})) then pcall(function() _Lbundefined:Destroy() end) end end for _Lbundefined,_Lbundefined in ipairs(_Lbundefined:GetDescendants()) do if _Lbundefined:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) then pcall(function() _Lbundefined.Anchored=false _Lbundefined.CanCollide=false _Lbundefined.CanTouch=false _Lbundefined.CanQuery=(1==0) _Lbundefined.Massless=true end) end end local _Lbundefined=_Lbundefined:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if _Lbundefined then _Lbundefined.Anchored=true end local _Lbundefined=_Lbundefined:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) if _Lbundefined then pcall(function() _Lbundefined.DisplayDistanceType=Enum.HumanoidDisplayDistanceType.None end) pcall(function() _Lbundefined.HealthDisplayType=Enum.HumanoidHealthDisplayType.AlwaysOff end) pcall(function() _Lbundefined.BreakJointsOnDeath=(1==0) end) pcall(function() _Lbundefined.RequiresNeck=(1==0) end) pcall(function() _Lbundefined.EvaluateStateMachine=(1==0) end) pcall(function() _Lbundefined.AutoRotate=false end) pcall(function() _Lbundefined.WalkSpeed=0 end) pcall(function() _Lbundefined.PlatformStand=true end) end end
local function _Lca(_Lcb,_Lcc) for _Lcd=1,(2+1) do local _Lce=_Lh((37-7),function() return _Lb:CreateHumanoidModelFromDescription(_Lcb,_Lcc) end) if typeof(_Lce)==_n1llx_s_9pvv({108,75,86,81,68,75,70,64}) then local _Lcf=_Lce:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) if _Lce:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) and _Lcf and _Lcf.RigType==_Lcc then return _Lce end pcall(function() _Lce:Destroy() end) end task.wait(0.3) end return nil end
local function _Lcg(_Lch,_Lci) local _Lcj local _Lck=pcall(function() _Lci.Archivable=(1==1) for _Lcl,_Lcm in ipairs(_Lci:GetDescendants()) do pcall(function() _Lcm.Archivable=true end) end for _Lcn,_Lco in pairs(_Lv.hidden) do if _Lcn.Parent then _Lcn.Transparency=_Lco end end _Lcj=_Lci:Clone() for _Lcp in pairs(_Lv.hidden) do if _Lcp.Parent then _Lcp.Transparency=1 end end end) if not _Lck or not _Lcj then return nil end for _Lcq,_Lcr in ipairs(_Lcj:GetDescendants()) do if _Lcr:IsA(_n1llx_s_9pvv({105,80,68,118,74,80,87,70,64,102,74,75,81,68,76,75,64,87})) or _Lcr:IsA(_n1llx_s_9pvv({113,74,74,73})) or _Lcr:IsA(_n1llx_s_9pvv({100,70,70,74,80,81,87,64,72,64,75,81})) or _Lcr:IsA(_n1llx_s_9pvv({102,77,68,87,68,70,81,64,87,100,85,85,64,68,87,68,75,70,64})) or _Lcr:IsA(_n1llx_s_9pvv({103,76,73,73,71,74,68,87,65,98,80,76})) or _Lcr:IsA(_n1llx_s_9pvv({118,80,87,67,68,70,64,98,80,76})) or _Lcr:IsA(_n1llx_s_9pvv({109,76,66,77,73,76,66,77,81})) or _Lcr:IsA(_n1llx_s_9pvv({99,74,87,70,64,99,76,64,73,65})) then pcall(function() _Lcr:Destroy() end) end end local _Lcs=_Lundefined(_Lch) for _Lct,_Lcu in ipairs(_Lcs:GetChildren()) do if _Lcu:IsA(_n1llx_s_9pvv({102,77,68,87,68,70,81,64,87,100,85,85,64,68,87,68,75,70,64})) then _Lcu.Parent=_Lcj end end local _Lcv=_Lcj:FindFirstChild(_n1llx_s_9pvv({109,64,68,65})) local _Lcw=_Lcs:FindFirstChild(_n1llx_s_9pvv({67,68,70,64})) if _Lcv and _Lcw then for _Lcx,_Lcy in ipairs(_Lcv:GetChildren()) do if _Lcy:IsA(_n1llx_s_9pvv({97,64,70,68,73})) then _Lcy:Destroy() end end _Lcw.Parent=_Lcv end for _Lcz,_Lcundefined in ipairs(_Lcs:GetChildren()) do if _Lcundefined:IsA(_n1llx_s_9pvv({100,70,70,74,80,81,87,64,72,64,75,81})) then _Lbp(_Lcj,_Lcundefined) end end pcall(function() _Lcs:Destroy() end) return _Lcj end
local function _Lcundefined(_Lcundefined) local _Lcundefined=_Lcundefined:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if not _Lcundefined then return nil end local _Lcundefined={[_Lcundefined]=CFrame.identity} local _Lcundefined={} for _Lcundefined,_Lcundefined in ipairs(_Lcundefined:GetDescendants()) do if _Lcundefined:IsA(_n1llx_s_9pvv({104,74,81,74,87,19,97})) and _Lcundefined.Part0 and _Lcundefined.Part1 then _Lcundefined[#_Lcundefined+1]=_Lcundefined end end local _Lcundefined,_Lcundefined=true,0 while _Lcundefined and _Lcundefined<(17+13) do _Lcundefined=false _Lcundefined=_Lcundefined+1 for _Lda,_Ldb in ipairs(_Lcundefined) do local _Ldc,_Ldd=_Ldb.Part0,_Ldb.Part1 if _Lcundefined[_Ldc] and not _Lcundefined[_Ldd] then _Lcundefined[_Ldd]=_Lcundefined[_Ldc]*_Ldb.C0*_Ldb.C1:Inverse() _Lcundefined=(1==1) elseif _Lcundefined[_Ldd] and not _Lcundefined[_Ldc] then _Lcundefined[_Ldc]=_Lcundefined[_Ldd]*_Ldb.C1*_Ldb.C0:Inverse() _Lcundefined=(1==1) end end end local _Lde for _Ldf,_Ldg in pairs(_Lcundefined) do if _Lu[_Ldf.Name] and _Ldf.Parent==_Lcundefined then local _Ldh=_Ldf.Size local _Ldi=0.5*(math.abs(_Ldg.RightVector.Y)*_Ldh.X+math.abs(_Ldg.UpVector.Y)*_Ldh.Y+math.abs(_Ldg.LookVector.Y)*_Ldh.Z) local _Ldj=_Ldg.Position.Y-_Ldi if not _Lde or _Ldj<_Lde then _Lde=_Ldj end end end return _Lde end
local function _Ldk(_Ldl) local function _Ldm(_Ldn) if _Lv.hidden[_Ldn]==nil then _Lv.hidden[_Ldn]=_Ldn.Transparency end if _Ldn.Transparency~=1 then _Ldn.Transparency=1 end end for _Ldo,_Ldp in ipairs(_Ldl:GetChildren()) do if _Ldp:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) and _Ldp.Name~=_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81}) then _Ldm(_Ldp) elseif _Ldp:IsA(_n1llx_s_9pvv({100,70,70,74,80,81,87,64,72,64,75,81})) then for _Ldq,_Ldr in ipairs(_Ldp:GetDescendants()) do if _Ldr:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) then _Ldm(_Ldr) end end end end end
local function _Lds(_Ldt) for _Ldu,_Ldv in ipairs(_Lv.shellParts) do pcall(function() _Ldv.LocalTransparencyModifier=_Ldt end) end end
local function _Ldw() for _Ldx,_Ldy in ipairs(_Lv.conns) do pcall(function() _Ldy:Disconnect() end) end _Lv.conns={} if _Lv.shell then pcall(function() _Lv.shell:Destroy() end) end for _Ldz,_Ldundefined in pairs(_Lv.hidden) do if _Ldz.Parent then pcall(function() _Ldz.Transparency=_Ldundefined end) end end _Lv.shell,_Lv.sRoot,_Lv.char=nil,nil,nil _Lv.shellParts,_Lv.hidden,_Lv.pairList={},{},{} _Lv.mirror,_Lv.sAnimator,_Lv.animActive,_Lv.c0Dirty={},nil,(1==0),(1==0) _Lv.fp=(1==0) end
local function _Ldundefined() for _Ldundefined,_Ldundefined in ipairs(_Lv.shellParts) do if _Ldundefined.CanCollide then _Ldundefined.CanCollide=false end if _Ldundefined.CanTouch then _Ldundefined.CanTouch=(1==0) end if _Ldundefined.CanQuery then _Ldundefined.CanQuery=false end end end
local function _Ldundefined(_Ldundefined) local _Ldundefined,_Ldundefined=_Ldundefined.Part0,_Ldundefined.Part1 if _Ldundefined and _Ldundefined then return (_Ldundefined.CFrame*_Ldundefined.C0):Inverse()*(_Ldundefined.CFrame*_Ldundefined.C1) end return _Ldundefined.Transform end
local function _Ldundefined() for _Ldundefined,_Lea in ipairs(_Lv.pairList) do local _Leb=_Lea[(1+1)] if _Leb.Parent then _Leb.C0=_Lea[(10-7)] end end _Lv.c0Dirty=false end
local function _Lec() local _Led,_Lee=_Lv.shell,_Lv.char if not _Led or not _Lee or not _Lee.Parent then return end if _Lv.animActive then if _Lv.c0Dirty then _Ldundefined() end return end for _Lef,_Leg in ipairs(_Lv.pairList) do local _Leh,_Lei,_Lej=_Leg[1],_Leg[2],_Leg[(1+2)] if _Leh.Parent and _Lei.Parent then local _Lek,_Lel=pcall(_Ldundefined,_Leh) if _Lek and _Lel then _Lei.C0=_Lej*_Lel end end end _Lv.c0Dirty=(1==1) end
local function _Lem() local _Len,_Leo,_Lep=_Lv.char,_Lv.shell,_Lv.sAnimator if not _Len or not _Leo or not _Lep or not _Lep.Parent then _Lv.animActive=(1==0) return end local _Leq=_Len:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) local _Ler=_Leq and _Leq:FindFirstChildOfClass(_n1llx_s_9pvv({100,75,76,72,68,81,74,87})) if not _Ler then _Lv.animActive=false return end local _Les,_Let=pcall(function() return _Ler:GetPlayingAnimationTracks() end) if not _Les or type(_Let)~=_n1llx_s_9pvv({81,68,71,73,64}) then _Lv.animActive=(1==0) return end local _Leu,_Lev={},0 for _Lew,_Lex in ipairs(_Let) do local _Ley=_Lex.Animation if _Ley and _Ley.AnimationId~="" then _Leu[_Lex]=(1==1) local _Lez=_Lv.mirror[_Lex] if not _Lez then local _Leundefined,_Leundefined=pcall(function() return _Lep:LoadAnimation(_Ley) end) if _Leundefined and _Leundefined then _Lez=_Leundefined _Lv.mirror[_Lex]=_Leundefined pcall(function() _Leundefined.Priority=_Lex.Priority _Leundefined.Looped=_Lex.Looped _Leundefined:Play(0.1,math.max(_Lex.WeightCurrent,0.01),_Lex.Speed) end) end end if _Lez then pcall(function() if not _Lez.IsPlaying then _Lez:Play(0.1,math.max(_Lex.WeightCurrent,0.01),_Lex.Speed) end _Lez.Priority=_Lex.Priority _Lez.Looped=_Lex.Looped _Lez:AdjustWeight(math.max(_Lex.WeightCurrent,0.01),0) _Lez:AdjustSpeed(_Lex.Speed) local _Leundefined=_Lex.Length if _Leundefined and _Leundefined>0 then local _Leundefined=math.abs(_Lez.TimePosition-_Lex.TimePosition) if _Lex.Looped then _Leundefined=math.min(_Leundefined,_Leundefined-_Leundefined) end if _Leundefined>0.25 then _Lez.TimePosition=_Lex.TimePosition end end end) _Lev=_Lev+1 end end end for _Leundefined,_Leundefined in pairs(_Lv.mirror) do if not _Leu[_Leundefined] then pcall(function() _Leundefined:Stop(0.1) end) _Lv.mirror[_Leundefined]=nil end end _Lv.animActive=_Lev>0 end
local function _Leundefined() local _Leundefined,_Leundefined,_Leundefined=_Lv.shell,_Lv.char,_Lv.sRoot if not _Leundefined or not _Leundefined or not _Leundefined or not _Leundefined.Parent then return end local _Lfa=_Leundefined:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if not _Lfa then return end local _Lfb=workspace.CurrentCamera or workspace if _Leundefined.Parent~=_Lfb then _Leundefined.Parent=_Lfb end for _Lfc in pairs(_Lv.hidden) do if _Lfc.Parent and _Lfc.Transparency~=1 then _Lfc.Transparency=1 end end _Ldundefined() _Leundefined.CFrame=_Lfa.CFrame*_Lv.offset _Lem() _Lec() local _Lfd=os.clock() if _Lfd-_Lv.lastScan>0.3 then _Lv.lastScan=_Lfd _Ldk(_Leundefined) end local _Lfe=workspace.CurrentCamera local _Lff=_Leundefined:FindFirstChild(_n1llx_s_9pvv({109,64,68,65})) if _Lfe and _Lff then local _Lfg=(_Lfe.CFrame.Position-_Lff.Position).Magnitude<1.6 if _Lfg~=_Lv.fp then _Lv.fp=_Lfg _Lds(_Lfg and 1 or 0) end end end
local function _Lfh(_Lfi,_Lfj,_Lfk) _Ldw() local _Lfl=_Lfi:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if not _Lfl then return false end local _Lfm=_Lfk:Clone() _Lfm.Name=_Lf local _Lfn=_Lfm:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if not _Lfn then _Lfm:Destroy() return (1==0) end local _Lfo=_Lfm:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) local _Lfp if _Lfo then pcall(function() _Lfo.WalkSpeed=0 end) pcall(function() _Lfo.JumpPower=0 end) pcall(function() _Lfo.AutoRotate=false end) pcall(function() _Lfo.PlatformStand=(1==1) end) _Lfp=_Lfo:FindFirstChildOfClass(_n1llx_s_9pvv({100,75,76,72,68,81,74,87})) if not _Lfp then _Lfp=Instance.new(_n1llx_s_9pvv({100,75,76,72,68,81,74,87})) _Lfp.Parent=_Lfo end end local _Lfq={} for _Lfr,_Lfs in ipairs(_Lfi:GetDescendants()) do if _Lfs:IsA(_n1llx_s_9pvv({104,74,81,74,87,19,97})) and _Lfs.Parent and _Lfs.Parent.Parent==_Lfi then local _Lft=_Lfm:FindFirstChild(_Lfs.Parent.Name) local _Lfu=_Lft and _Lft:FindFirstChild(_Lfs.Name) if _Lfu and _Lfu:IsA(_n1llx_s_9pvv({104,74,81,74,87,19,97})) then _Lfq[#_Lfq+1]={_Lfs,_Lfu,_Lfu.C0} end end end local _Lfv=0 local _Lfw,_Lfx=_Lcundefined(_Lfi),_Lcundefined(_Lfm) if _Lfw and _Lfx then _Lfv=math.clamp(_Lfw-_Lfx,-(4+4),8) end _Lv.offset=CFrame.new(0,_Lfv,0) _Lfn.Anchored=true _Lfm.PrimaryPart=_Lfn _Lfm:PivotTo(_Lfl.CFrame*_Lv.offset) local _Lfy={} for _Lfz,_Lfundefined in ipairs(_Lfm:GetDescendants()) do if _Lfundefined:IsA(_n1llx_s_9pvv({103,68,86,64,117,68,87,81})) then pcall(function() _Lfundefined.CanCollide=(1==0) _Lfundefined.CanTouch=(1==0) _Lfundefined.CanQuery=false _Lfundefined.Massless=true end) _Lfy[#_Lfy+1]=_Lfundefined end end _Lv.shell,_Lv.sRoot,_Lv.char=_Lfm,_Lfn,_Lfi _Lv.sAnimator,_Lv.mirror,_Lv.animActive,_Lv.c0Dirty=_Lfp,{},false,(1==0) _Lv.shellParts,_Lv.pairList=_Lfy,_Lfq _Lv.fp=false _Lfm.Parent=workspace.CurrentCamera or workspace _Ldk(_Lfi) _Lv.lastScan=os.clock() _Lv.conns[#_Lv.conns+1]=_Ld.RenderStepped:Connect(_Leundefined) _Lv.conns[#_Lv.conns+1]=_Ld.Stepped:Connect(function() _Ldundefined() _Lec() end) _Lv.conns[#_Lv.conns+1]=_Ld.Heartbeat:Connect(function() _Ldundefined() _Lec() end) return true end
local function _Lfundefined(_Lfundefined,_Lfundefined,_Lfundefined) local _Lfundefined,_Lfundefined=_Lca(_Lfundefined,_Lfundefined),_n1llx_s_9pvv({72,74,65,64,73}) if not _Lfundefined then _Lfundefined,_Lfundefined=_Lcg(_Lfundefined,_Lfundefined),_n1llx_s_9pvv({68,86,86,64,81,86}) end if not _Lfundefined then return nil end _Lbundefined(_Lfundefined) _Lp(_Lfundefined) return _Lfundefined,_Lfundefined end
local function _Lfundefined() while #_Lx>_Ly do local _Lfundefined for _Lfundefined,_Lga in ipairs(_Lx) do local _Lgb=_Lw[_Lga] if _Lgb and _Lgb.state~=_n1llx_s_9pvv({71,80,76,73,65,76,75,66}) and _Lgb.template~=_Lv.template then _Lfundefined=_Lfundefined break end end if not _Lfundefined then return end local _Lgc=table.remove(_Lx,_Lfundefined) local _Lgd=_Lw[_Lgc] _Lw[_Lgc]=nil if _Lgd and _Lgd.template then pcall(function() _Lgd.template:Destroy() end) end end end
local function _Lge(_Lgf) local _Lgg=_Le.Character local _Lgh=_Lgg and _Lgg:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) if not _Lgh then return nil end local _Lgi=_Lgh.RigType local _Lgj=_Lw[_Lgf.id] if _Lgj and _Lgj.rig==_Lgi and _Lgj.state~=_n1llx_s_9pvv({67,68,76,73,64,65}) then return _Lgj end if _Lgj then local _Lgk=table.find(_Lx,_Lgf.id) if _Lgk then table.remove(_Lx,_Lgk) end if _Lgj.template and _Lgj.template~=_Lv.template then pcall(function() _Lgj.template:Destroy() end) end end _Lgj={state=_n1llx_s_9pvv({71,80,76,73,65,76,75,66}),rig=_Lgi} _Lw[_Lgf.id]=_Lgj _Lx[#_Lx+1]=_Lgf.id task.spawn(function() local _Lgl,_Lgm,_Lgn=pcall(_Lfundefined,_Lgf.desc,_Lgi,_Lgg) if _Lgl and _Lgm then _Lgj.template,_Lgj.mode,_Lgj.state=_Lgm,_Lgn,_n1llx_s_9pvv({87,64,68,65,92}) else _Lgj.state=_n1llx_s_9pvv({67,68,76,73,64,65}) end _Lfundefined() end) return _Lgj end
local _Lgo=nil local _Lgp=(1==0) local _Lgq=(1==0)
local function _Lgr(_Lgs) _Lgs=string.match(_Lgs or "",_n1llx_s_9pvv({123,0,86,15,13,11,8,12,0,86,15,1})) if _Lgs=="" then return nil end local _Lgt,_Lgu if _Lgs:match(_n1llx_s_9pvv({123,0,65,14,1})) then _Lgt=tonumber(_Lgs) local _Lgv,_Lgw=pcall(_Lb.GetNameFromUserIdAsync,_Lb,_Lgt) if _Lgv then _Lgu=_Lgw else local _Lgx,_Lgy=pcall(_Lb.GetUserIdFromNameAsync,_Lb,_Lgs) if _Lgx then _Lgt=_Lgy else return nil end end else local _Lgz,_Lgundefined=pcall(_Lb.GetUserIdFromNameAsync,_Lb,_Lgs) if not _Lgz then return nil end _Lgt=_Lgundefined end if not _Lgu then local _Lgundefined,_Lgundefined=pcall(_Lb.GetNameFromUserIdAsync,_Lb,_Lgt) _Lgu=_Lgundefined and _Lgundefined or _Lgs end return _Lgt,_Lgu end
local function _Lgundefined(_Lgundefined) if _Lgp then return (1==0) end _Lgp=true local _Lgundefined,_Lgundefined=_Lgr(_Lgundefined) if not _Lgundefined then _Lgp=false return (1==0) end local _Lgundefined for _Lgundefined=1,3 do local _Lgundefined,_Lha=pcall(_Lb.GetHumanoidDescriptionFromUserId,_Lb,_Lgundefined) if _Lgundefined and _Lha then _Lgundefined=_Lha break end task.wait(0.3) end if not _Lgundefined then _Lgp=(1==0) return false end _Lgo={id=_Lgundefined,name=_Lgundefined,desc=_Lgundefined} _Lge(_Lgo) _Lgp=false return (1==1) end
local function _Lhb(_Lhc) local _Lhd=_Le.Character local _Lhe=_Lhd and _Lhd:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) local _Lhf=_Lhd and _Lhd:FindFirstChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81})) if not _Lhe or not _Lhf then return false end local _Lhg=_Lge(_Lhc) if not _Lhg then return false end if _Lhg.state==_n1llx_s_9pvv({71,80,76,73,65,76,75,66}) then while _Lhg.state==_n1llx_s_9pvv({71,80,76,73,65,76,75,66}) do task.wait(0.1) end end if _Lhg.state~=_n1llx_s_9pvv({87,64,68,65,92}) or not _Lhg.template then _Lw[_Lhc.id]=nil return (1==0) end local _Lhh=_Lhg.template _Lhd=_Le.Character _Lhe=_Lhd and _Lhd:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) if not _Lhe then return (1==0) end _Lv.template=_Lhh _Lv.desc=_Lhc.desc return _Lfh(_Lhd,_Lhe,_Lhh) end
local function _Lhi() if _Lgq then return end if not _Lgo then return end _Lgq=(1==1) local _Lhj=_Lgo local _Lhk,_Lhl=pcall(_Lhb,_Lhj) _Lgq=false return _Lhl end
local function _Lhm() _Ldw() _Lv.template,_Lv.desc=nil,nil end
_Le.CharacterAdded:Connect(function(_Lhn)
_Ldw()
local _Lho=_Lhn:WaitForChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65}),(13+2)) if not _Lho then return end
_Lhn:WaitForChild(_n1llx_s_9pvv({109,80,72,68,75,74,76,65,119,74,74,81,117,68,87,81}),(2+13)) task.wait(0.4)
if _Le.Character~=_Lhn or not _Lv.template then return end
while _Lgq do task.wait(0.2) end
local _Lhp=_Lv.template:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65})) if not _Lhp or _Lhp.RigType~=_Lho.RigType then return end
_Lfh(_Lhn,_Lho,_Lv.template)
end)
local _Lhq = game:GetService(_n1llx_s_9pvv({112,86,64,87,108,75,85,80,81,118,64,87,83,76,70,64}))
local _Lhr = _Le:WaitForChild(_n1llx_s_9pvv({117,73,68,92,64,87,98,80,76}))
local _Lhs = Color3.fromRGB((6+249), 215, 0)
local _Lht = Color3.fromRGB(240, (247-7), (202+38))
local _Lhu = Color3.fromRGB((4+8), 12, (3+12))
local _Lhv = Color3.fromRGB((31-7), (31-7), (21+9))
local _Lhw = _Lhr:FindFirstChild(_n1llx_s_9pvv({21,20,119,106,125,109,112,103,122,100,115,100,113,100,119}))
if _Lhw then _Lhw:Destroy() end
local function _Lhx(_Lhy, _Lhz, _Lhundefined)
local _Lhundefined = Instance.new(_Lhy)
for _Lhundefined, _Lhundefined in pairs(_Lhz) do _Lhundefined[_Lhundefined] = _Lhundefined end
_Lhundefined.Parent = _Lhundefined
return _Lhundefined
end
local function _Lhundefined(_Lhundefined, _Lhundefined)
_Lhx(_n1llx_s_9pvv({112,108,102,74,87,75,64,87}), { CornerRadius = UDim.new(0, _Lhundefined) }, _Lhundefined)
end
local function _Lhundefined(_Lhundefined, _Lhundefined, _Lia, _Lib, _Lic, _Lid)
local _Lie = _Lhx(_n1llx_s_9pvv({113,64,93,81,103,80,81,81,74,75}), {
Position = _Lia, Size = _Lib, Text = _Lhundefined,
BackgroundColor3 = _Lic or _Lhv, TextColor3 = _Lid or _Lht,
Font = Enum.Font.GothamBold, TextSize = (4+9), BorderSizePixel = 0,
}, _Lhundefined)
_Lhundefined(_Lie, 8)
return _Lie
end
local _Lif = _Lhx(_n1llx_s_9pvv({118,70,87,64,64,75,98,80,76}), { Name = _n1llx_s_9pvv({21,20,119,106,125,109,112,103,122,100,115,100,113,100,119}), ResetOnSpawn = (1==0), DisplayOrder = 999 }, _Lhr)
local _Lig = _Lhx(_n1llx_s_9pvv({99,87,68,72,64}), {
Size = UDim2.fromOffset(300, (213+227)), AnchorPoint = Vector2.new(0.5, 0.5),
Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = _Lhu,
BorderSizePixel = 0, Active = true,
}, _Lif)
_Lhundefined(_Lig, (8+6))
_Lhx(_n1llx_s_9pvv({112,108,118,81,87,74,78,64}), { Color = _Lhs, Transparency = 0.4, Thickness = 1.2 }, _Lig)
local _Lih = _Lhx(_n1llx_s_9pvv({112,108,118,70,68,73,64}), {}, _Lig)
local function _Lii()
local _Lij = workspace.CurrentCamera.ViewportSize
_Lih.Scale = math.min(1, (_Lij.X - 20) / (74+226), (_Lij.Y - 60) / (447-7))
end
_Lii()
local _Lik = _Lhx(_n1llx_s_9pvv({99,87,68,72,64}), { Size = UDim2.new(1, 0, 0, (15+25)), BackgroundTransparency = 1, Active = true }, _Lig)
_Lhx(_n1llx_s_9pvv({113,64,93,81,105,68,71,64,73}), {
Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -90, 1, 0), BackgroundTransparency = 1,
Font = Enum.Font.GothamBold, TextSize = (22-7), TextColor3 = _Lht, RichText = true,
TextXAlignment = Enum.TextXAlignment.Left, Text = _n1llx_s_9pvv({21,20,119,106,125,109,112,103,5,25,67,74,75,81,5,70,74,73,74,87,24,2,6,99,99,97,18,21,21,2,27,126,103,96,113,100,120,25,10,67,74,75,81,27}),
}, _Lik)
local _Lil = _Lhundefined(_Lik, _n1llx_s_9pvv({8}), UDim2.new(1, -(67+5), 0, 6), UDim2.fromOffset((35-7), (10+18)))
local _Lim = _Lhundefined(_Lik, _n1llx_s_9pvv({125}), UDim2.new(1, -(45-7), 0, (13-7)), UDim2.fromOffset((35-7), (35-7)))
_Lhundefined(_Lig, _n1llx_s_9pvv({102,106,117,124,5,100,115,100,113,100,119}), UDim2.fromOffset((1+11), (37+3)), UDim2.new(1, -24, 0, (17+11)), _Lhs, _Lhu)
local _Lin = _Lhx(_n1llx_s_9pvv({113,64,93,81,103,74,93}), {
Position = UDim2.fromOffset((19-7), (9+67)), Size = UDim2.new(1, -24, 0, 36),
BackgroundColor3 = _Lhv, TextColor3 = _Lht, Font = Enum.Font.Gotham, TextSize = (3+11),
PlaceholderText = _n1llx_s_9pvv({96,86,70,87,76,71,64,5,64,73,5,75,74,72,71,87,64,5,65,64,5,80,86,80,68,87,76,74,11,11,11}), Text = "",
ClearTextOnFocus = false, BorderSizePixel = 0,
}, _Lig)
_Lhundefined(_Lin, 8)
local _Lio = _Lhx(_n1llx_s_9pvv({115,76,64,82,85,74,87,81,99,87,68,72,64}), {
Position = UDim2.fromOffset((19-7), (27+93)), Size = UDim2.new(1, -24, 0, 220),
BackgroundColor3 = _Lhv, BorderSizePixel = 0,
Ambient = Color3.fromRGB((21+159), (187-7), 180), LightColor = Color3.fromRGB(255, (64+191), (128+127)),
}, _Lig)
_Lhundefined(_Lio, (17-7))
local _Lip = _Lhx(_n1llx_s_9pvv({114,74,87,73,65,104,74,65,64,73}), {}, _Lio)
local _Liq = _Lhx(_n1llx_s_9pvv({102,68,72,64,87,68}), { FieldOfView = 35 }, _Lio)
_Lio.CurrentCamera = _Liq
local _Lir = _Lhundefined(_Lig, _n1llx_s_9pvv({102,106,117,124,5,100,115,100,113,100,119}), UDim2.fromOffset(12, 348), UDim2.new(1, -24, 0, 38), _Lhs, _Lhu)
local _Lis = _Lhundefined(_Lig, _n1llx_s_9pvv({119,96,104,106,115,96,5,100,115,100,113,100,119}), UDim2.fromOffset((2+10), 392), UDim2.new(1, -(18+6), 0, (45-7)))
local _Lit = {
idle = { _n1llx_s_9pvv({16,21,18,18,19,19,22,29,29}), _n1llx_s_9pvv({16,21,18,18,19,19,19,19,19}) }, walk = { _n1llx_s_9pvv({16,21,18,18,18,18,29,23,19}) }, run = { _n1llx_s_9pvv({16,21,18,18,19,18,18,20,17}) },
jump = { _n1llx_s_9pvv({16,21,18,18,19,16,21,21,21}) }, fall = { _n1llx_s_9pvv({16,21,18,18,19,18,28,19,29}) }, climb = { _n1llx_s_9pvv({16,21,18,18,19,16,19,17,17}) },
swim = { _n1llx_s_9pvv({28,20,22,22,29,17,22,29,19}) }, swimidle = { _n1llx_s_9pvv({28,20,22,22,29,28,23,29,16}) },
}
local function _Liu(_Liv)
local _Liw = {}
local _Lix = {
_Liv.IdleAnimation, _Liv.WalkAnimation, _Liv.RunAnimation, _Liv.JumpAnimation,
_Liv.FallAnimation, _Liv.ClimbAnimation, _Liv.SwimAnimation,
}
for _Liy, _Liz in ipairs(_Lix) do
if _Liz and _Liz > 0 then
local _Liundefined = _Lh((5+5), function() return _Lz(_Liz) end)
if _Liundefined then
local _Liundefined = _Liundefined:GetDescendants()
table.insert(_Liundefined, _Liundefined)
table.sort(_Liundefined, function(_Liundefined, _Liundefined) return _Liundefined.Name < _Liundefined.Name end)
local _Liundefined = {}
for _Liundefined, _Liundefined in ipairs(_Liundefined) do
if _Liundefined:IsA(_n1llx_s_9pvv({100,75,76,72,68,81,76,74,75})) and _Liundefined.Parent then
local _Liundefined = string.lower(_Liundefined.Parent.Name)
if _Lit[_Liundefined] then
_Liundefined[_Liundefined] = _Liundefined[_Liundefined] or {}
table.insert(_Liundefined[_Liundefined], _Liundefined.AnimationId)
end
end
end
for _Liundefined, _Liundefined in pairs(_Liundefined) do _Liw[_Liundefined] = _Liundefined end
end
end
end
for _Lja, _Ljb in pairs(_Lit) do
if not _Liw[_Lja] then
_Liw[_Lja] = {}
for _Ljc, _Ljd in ipairs(_Ljb) do _Liw[_Lja][_Ljc] = _n1llx_s_9pvv({87,71,93,68,86,86,64,81,76,65,31,10,10}) .. _Ljd end
end
end
return _Liw
end
local _Lje = {}
local _Ljf = nil
local function _Ljg(_Ljh)
local _Lji = _Ljh:FindFirstChild(_n1llx_s_9pvv({100,75,76,72,68,81,64}))
local _Ljj = _Ljh:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65}))
if not _Lji or not _Ljj then return end
_Lji.Disabled = true
local _Ljk = _Ljj:FindFirstChildOfClass(_n1llx_s_9pvv({100,75,76,72,68,81,74,87}))
if _Ljk then
for _Ljl, _Ljm in ipairs(_Ljk:GetPlayingAnimationTracks()) do _Ljm:Stop(0) end
end
task.wait(0.1)
_Lji.Disabled = (1==0)
_Ljj:ChangeState(Enum.HumanoidStateType.Running)
end
local function _Ljn(_Ljo)
local _Ljp = _Le.Character
local _Ljq = _Ljp and _Ljp:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65}))
local _Ljr = _Ljp and _Ljp:FindFirstChild(_n1llx_s_9pvv({100,75,76,72,68,81,64}))
if not _Ljq or not _Ljr or _Ljq.RigType ~= Enum.HumanoidRigType.R15 then return (1==0) end
local _Ljs = (1==0)
for _Ljt, _Lju in pairs(_Ljo) do
local _Ljv = _Ljr:FindFirstChild(_Ljt)
if _Ljv then
local _Ljw = {}
for _Ljx, _Ljy in ipairs(_Ljv:GetChildren()) do
if _Ljy:IsA(_n1llx_s_9pvv({100,75,76,72,68,81,76,74,75})) then table.insert(_Ljw, _Ljy) end
end
table.sort(_Ljw, function(_Ljz, _Ljundefined) return _Ljz.Name < _Ljundefined.Name end)
for _Ljundefined, _Ljundefined in ipairs(_Ljw) do
if _Lje[_Ljundefined] == nil then _Lje[_Ljundefined] = _Ljundefined.AnimationId end
_Ljundefined.AnimationId = _Lju[_Ljundefined] or _Lju[1]
_Ljs = true
end
end
end
if _Ljs then _Ljg(_Ljp) end
return _Ljs
end
local function _Ljundefined()
_Ljf = nil
for _Ljundefined, _Ljundefined in pairs(_Lje) do
if _Ljundefined.Parent then _Ljundefined.AnimationId = _Ljundefined end
end
_Lje = {}
local _Ljundefined = _Le.Character
if _Ljundefined then _Ljg(_Ljundefined) end
end
local _Ljundefined = _Le.CharacterAdded:Connect(function(_Ljundefined)
_Lje = {}
if not _Ljf then return end
_Ljundefined:WaitForChild(_n1llx_s_9pvv({100,75,76,72,68,81,64}), 10)
task.wait(0.6)
if _Ljf and _Le.Character == _Ljundefined then _Ljn(_Ljf) end
end)
local _Ljundefined, _Lka, _Lkb = nil, Vector3.zero, (7+3)
local function _Lkc(_Lkd)
if _Ljundefined then _Ljundefined:Destroy() end
_Ljundefined = _Lkd
_Lkd.Parent = _Lip
local _Lke, _Lkf = _Lkd:GetBoundingBox()
_Lka = _Lke.Position
_Lkb = math.max(_Lkf.Y, _Lkf.X) * 1.9
end
local function _Lkg()
local _Lkh = Instance.new(_n1llx_s_9pvv({104,74,65,64,73}))
local function _Lki(_Lkj, _Lkk, _Lkl)
local _Lkm = _Lhx(_n1llx_s_9pvv({117,68,87,81}), {
Size = _Lkj, Position = _Lkk, Anchored = (1==1),
Color = Color3.fromRGB((142-7), (115+20), (80+60)), Material = Enum.Material.SmoothPlastic,
}, _Lkh)
if _Lkl then _Lhx(_n1llx_s_9pvv({118,85,64,70,76,68,73,104,64,86,77}), { MeshType = _Lkl, Scale = Vector3.new(1.25, 1.25, 1.25) }, _Lkm) end
end
_Lki(Vector3.new((9-7), 1, 1), Vector3.new(0, 4.5, 0), Enum.MeshType.Head)
_Lki(Vector3.new(2, (1+1), 1), Vector3.new(0, (10-7), 0))
_Lki(Vector3.new(1, 2, 1), Vector3.new(-1.5, 3, 0))
_Lki(Vector3.new(1, (1+1), 1), Vector3.new(1.5, 3, 0))
_Lki(Vector3.new(1, 2, 1), Vector3.new(-0.5, 1, 0))
_Lki(Vector3.new(1, 2, 1), Vector3.new(0.5, 1, 0))
return _Lkh
end
local function _Lkn(_Lko, _Lkp)
local _Lkq = _Lko:FindFirstChildOfClass(_n1llx_s_9pvv({109,80,72,68,75,74,76,65}))
if not _Lkq or _Lkq.RigType ~= Enum.HumanoidRigType.R15 then return end
local _Lkr = _Lkq:FindFirstChildOfClass(_n1llx_s_9pvv({100,75,76,72,68,81,74,87})) or _Lhx(_n1llx_s_9pvv({100,75,76,72,68,81,74,87}), {}, _Lkq)
task.spawn(function()
local _Lks = {}
local _Lkt = {
{ _n1llx_s_9pvv({76,65,73,64}), _n1llx_s_9pvv({116,112,108,96,113,106}), (12-7) }, { _n1llx_s_9pvv({82,68,73,78}), _n1llx_s_9pvv({102,100,104,108,107,100,119}), 3 }, { _n1llx_s_9pvv({87,80,75}), _n1llx_s_9pvv({102,106,119,119,96,119}), 3 },
{ _n1llx_s_9pvv({79,80,72,85}), _n1llx_s_9pvv({118,100,105,113,100,119}), 2 }, { _n1llx_s_9pvv({67,68,73,73}), _n1llx_s_9pvv({102,100,232,97,100}), (1+2) }, { _n1llx_s_9pvv({70,73,76,72,71}), _n1llx_s_9pvv({96,118,102,100,105,100,119}), 3 },
{ _n1llx_s_9pvv({86,82,76,72}), _n1llx_s_9pvv({107,100,97,100,119}), (10-7) }, { _n1llx_s_9pvv({86,82,76,72,76,65,73,64}), _n1llx_s_9pvv({99,105,106,113,100,119,5,96,107,5,96,105,5,100,98,112,100}), (10-7) },
}
for _Lku, _Lkv in ipairs(_Lkt) do
local _Lkw = _Lkv[1]
local _Lkx = Instance.new(_n1llx_s_9pvv({100,75,76,72,68,81,76,74,75}))
_Lkx.AnimationId = _Lkp[_Lkw][1]
local _Lky, _Lkz = pcall(function() return _Lkr:LoadAnimation(_Lkx) end)
if _Lky and _Lkz then
_Lkz.Looped = true
table.insert(_Lks, { _Lkz, _Lkv[3], _Lkv[(9-7)] })
end
end
local _Lkundefined = 1
while _Ljundefined == _Lko and #_Lks > 0 do
local _Lkundefined, _Lkundefined = _Lks[_Lkundefined][1], _Lks[_Lkundefined][(9-7)]
_Lkundefined:Play(0.2)
task.wait(_Lkundefined)
_Lkundefined:Stop(0.2)
_Lkundefined = _Lkundefined % #_Lks + 1
end
end)
end
_Lkc(_Lkg())
local _Lkundefined = 0
local _Lkundefined = {}
table.insert(_Lkundefined, _Ld.RenderStepped:Connect(function(_Lkundefined)
_Lkundefined += _Lkundefined * 0.9
local _Lkundefined = Vector3.new(math.sin(_Lkundefined), 0.1, -math.cos(_Lkundefined)) * _Lkb
_Liq.CFrame = CFrame.lookAt(_Lka + _Lkundefined, _Lka)
end))
local _Lkundefined = 0
local _Lkundefined = nil
local _Lkundefined = nil
local function _Lla(_Llb)
return (_Llb:match(_n1llx_s_9pvv({123,0,86,15,101,26,13,11,8,12,0,86,15,1})))
end
local function _Llc(_Lld)
_Lkundefined += 1
local _Lle = _Lkundefined
_Lkundefined = nil
if _Lld == "" then
_Lkc(_Lkg())
return
end
while _Lgp do task.wait(0.1) end
if _Lle ~= _Lkundefined then return end
local _Llf, _Llg = pcall(_Lgundefined, _Lld)
if not _Llf then _Lgp = false end
if _Lle ~= _Lkundefined then return end
if not _Llf or not _Llg then
_Lkc(_Lkg())
return
end
local _Llh = _Lgo
local _Lli = _Lge(_Llh)
while _Lli and _Lli.state == _n1llx_s_9pvv({71,80,76,73,65,76,75,66}) do task.wait(0.1) end
if _Lle ~= _Lkundefined then return end
if not _Lli or _Lli.state ~= _n1llx_s_9pvv({87,64,68,65,92}) or not _Lli.template then
_Lkc(_Lkg())
return
end
local _Llj = _Liu(_Llh.desc)
if _Lle ~= _Lkundefined then return end
_Lli.template.Archivable = (1==1)
local _Llk = _Lli.template:Clone()
_Lkc(_Llk)
_Lkn(_Llk, _Llj)
_Lkundefined = _Llj
_Lkundefined = _Lld
end
table.insert(_Lkundefined, _Lin:GetPropertyChangedSignal(_n1llx_s_9pvv({113,64,93,81})):Connect(function()
local _Lll = _Lla(_Lin.Text)
_Lkundefined += 1
_Lkundefined = nil
local _Llm = _Lkundefined
task.delay(0.9, function()
if _Llm == _Lkundefined then _Llc(_Lll) end
end)
end))
_Lir.Activated:Connect(function()
if not _Lkundefined or _Lkundefined ~= _Lla(_Lin.Text) then
return
end
local _Lln = _Lkundefined
if not _Lhi() then
return
end
_Ljf = _Lln
_Ljn(_Lln)
end)
_Lis.Activated:Connect(function()
_Lhm()
_Ljundefined()
end)
local _Llo, _Llp, _Llq
_Lik.InputBegan:Connect(function(_Llr)
if _Llr.UserInputType == Enum.UserInputType.MouseButton1 or _Llr.UserInputType == Enum.UserInputType.Touch then
_Llo, _Llp, _Llq = _Llr, _Llr.Position, _Lig.Position
end
end)
table.insert(_Lkundefined, _Lhq.InputChanged:Connect(function(_Lls)
if _Llo and (_Lls == _Llo or (_Llo.UserInputType == Enum.UserInputType.MouseButton1 and _Lls.UserInputType == Enum.UserInputType.MouseMovement)) then
local _Llt = _Lls.Position - _Llp
_Lig.Position = UDim2.new(_Llq.X.Scale, _Llq.X.Offset + _Llt.X, _Llq.Y.Scale, _Llq.Y.Offset + _Llt.Y)
end
end))
table.insert(_Lkundefined, _Lhq.InputEnded:Connect(function(_Llu)
if _Llo and _Llu.UserInputType == _Llo.UserInputType then _Llo = nil end
end))
local _Llv = _Lhundefined(_Lif, _n1llx_s_9pvv({106,117,96,107,5,21,20,119,106,125,109,112,103}), UDim2.new(0.5, -75, 0, (17-7)), UDim2.fromOffset(150, 36), _Lhu)
_Llv.Visible = false
local function _Llw(_Llx)
_Lig.Visible = _Llx
_Llv.Visible = not _Llx
end
_Lil.Activated:Connect(function() _Llw(false) end)
_Llv.Activated:Connect(function() _Llw(true) end)
table.insert(_Lkundefined, _Lhq.InputBegan:Connect(function(_Lly, _Llz)
if not _Llz and _Lly.KeyCode == Enum.KeyCode.X then _Llw(not _Lig.Visible) end
end))
table.insert(_Lkundefined, workspace.CurrentCamera:GetPropertyChangedSignal(_n1llx_s_9pvv({115,76,64,82,85,74,87,81,118,76,95,64})):Connect(_Lii))
local function _Llundefined()
_Lkundefined += 1
for _Llundefined, _Llundefined in ipairs(_Lkundefined) do _Llundefined:Disconnect() end
_Ljundefined:Disconnect()
_Lhm()
_Lif:Destroy()
_Ljundefined()
end
_Lg.RoxhubAvatarCleanup = _Llundefined
_Lim.Activated:Connect(_Llundefined)
