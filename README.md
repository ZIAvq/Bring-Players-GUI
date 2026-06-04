# Bring-Players-GUI
local Ip=game.Players.LocalPlayer local plrs=game.Players:GetPlayers()  for ,p in pairs(plrs)do if p~=Ip and p.Character and Ip.Character then p.Character.HumanoidRootPart.CFrame=Ip.Character.Humanoid RootPart.CFrame+Vector3.new(0,5,0) end end  print(" All players brought!")
