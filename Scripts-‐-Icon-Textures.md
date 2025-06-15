The scripting API provides a function to change icon textures used in Threat Plates:

## ThreatPlates.API.v1.SetTextureForIcon
Sets a icon texture for a icon used by Threat Plates

## Arguments

- **icon_id**

  string - The ID of the icon for which the texture should be set. Supported values are:

  ID | Description | Example 
  | -- | -- | -- |
  Arena |  orb used as background for arena numbers in Arena widget
  Class.<CLASS_NAME> | class icon used in ClassIcon widget | Class.DRUID
  ComboPoint.<NO>.On | class icon used in ClassIcon widget | ComboPoint.1.On
  ComboPoint.<NO>.Off | class icon used in ClassIcon widget | ComboPoint.1.Off
  HealerTracker | indicator for highlighting healers in HealerTracker widget |
  Quest.Highlight | quest marker used in Quest widget |
  Quest.KillObjective | indicator for kill objectives used in Quest widget |
  Quest.LootObjective | indicator for loot objectives used in Quest widget |
  Social.Alliance | indicator for alliance players in Social widget |
  Social.Horde | indicator for horde players in Social widget |
  Social.Friend | indicator for friends in Social widget |
  Social.BattleNetFriend | indicator  for Battle.net friends in Social widget |
  Social.GuildMember | indicator for guild members in Social widget |
  Stealth |  indicator for mobs that can detect stealth in Stealth widget |
  TargetMarker.<NAME> | icons for target marker like STAR, CIRCLE, DIAMOND,TRIANGLE, MOON, SQUARE, CROSS, SKULL and mentor icons like GREEN_FLAG, MURLOC | TargetMarker.SKULL
  Totem.<SPELL_ID> | icons for Shaman totems | Totem.5394
  UnitClassification.Rare |  indicator for highlighting rare, elite, and rareelite mobs |
  UnitClassification.Boss |  indicator for highlighting boss mobs |

- **icon_source**

  string|number|table|function - The texture that should be used for the icon. You can use a function as `icon_source`, which must then return texture information as a string, number or table. This function is executed in an environment similar to that of any script, providing access to most of the WoW API.

  Type | Description | Example
  | -- | -- | -- |
  string | file path to a texture | "Interface\\ICONS\\ability_druid_catform"
  number | file ID of a texture | 8921
  table | a table with the following keys:<br/><br/> - Texture: file path or file ID to the texture<br/> - TexCoords?: tex coords for transforming the texture using [SetTexCoord](https://warcraft.wiki.gg/wiki/API_TextureBase_SetTexCoord)<br/> - Color?: array with RGB and alpha values for coloring the texture<br/> - Desaturated?: "true" to make the texturegrayscale, "false" for the original colors. | { Texture = 237272, TexCoords = { .10, 1-.07, .12, 1-.12 }, Color = {1, 1, 1, 1}, Desaturated = false }  
  function | function returning an icon source as string, number, or table | `function(...) return 136115 end`
  
## Details 

Setting icon textures should normally be done in the function `OnEnable` of a script. Here's an example of such a function that sets several icon textures.

```lua
function()
  local api = ThreatPlates.API.v1
  
  api.SetTextureForIcon("Class.DRUID", "Interface\\ICONS\\ability_druid_catform")
  api.SetTextureForIcon("Quest.Highlight", "Interface\\ICONS\\Achievement_Quests_Completed_06")  
  api.SetTextureForIcon("TargetMarker.SKULL", { Texture = 237272, TexCoords = { .10, 1-.07, .12, 1-.12 }})  
  api.SetTextureForIcon("Class.HUNTER", function(unitid) 
    local unit_reaction = UnitReaction("player", unitid) or 0
    if unit_reaction > 4  then
      return { Texture = "Interface\\ICONS\\Ability_Hunter_MarkedForDeath", TexCoords = { .10, 1-.07, .12, 1-.12 }}
    else
      return "Interface\\ICONS\\Ability_Hunter_OneWithNature"
    end
  end)
  api.SetTextureForIcon("Totem.5394", 136115)
  api.SetTextureForIcon("Stealth", { Texture = "interface/questframe/worldquest", TexCoords = { 0.193359375, 0.275390625, 0.87890625, 0.9609375 }} )
end
```

Here's the import string for this custom style script:

> nsvyZjUrm0)l8PKz65ddHWXhANJcKIBjMuwt60zYy8ITa22fB3DxNCmDo)BVs7AN7sVgshpyK0k)0tsp7y)4Oy29GslkYJzFSuv8hqQ5Dp6I8Xy2KkTP4iZCscAm3q7dKwiluKHIcW2BVVLUBIz6dfpfKIW9Jo7q(rOuYnafOsdtSpmAlOKybH3V5wHoDZVwbAdw0B5Q)0BRSmMTwdJRWQZnI0weXyrhua38tYINI3gZyyjMd8mPihUxa2yrkX(9GLHt4Ad9FqEzfsUy2y9yLIFcJzi2gDQeqqsvIs0J465YECLI)QNBPYYC5PBrQG0W8mUVoIMVQJCdgK(Cz5bUDMoB3oCDqdEMTFPgQz2Jhh21B0G4WETg9jJ(O7vnRIBuu)Wclq(00P3j(eiBxRTv0YdUeRan8HmAqplNVvAhgRZfMvapLwoKF4S1rRgVGs6MvbZcNU43j75lzrblMHMiylRml3fKRn88uu4GhhcOOI6UG8xeV1jyQTnDLnZMigH54MDVWyGjc(KPsb3uOSccspz1MesfybuImGLYL08)5aJTZtmG2EcnyDlgBfVPk31ASL5nnDRQajwgxLHS6ri3U9MuKzNjlG980tue7rANaOfklUFbTDnHV4Y6FUoPorwG8OoHxkQt((6e32)o6veT347c8E03LN7oMM3305x0zIKR1EtxToyANVRoPtqUbu74PWdpemzzi7Hh4BfsH50MmvLiBtk3SRqDSZLNfv7lHEZf7piXFMxb5XPhe468i25UxB1BMuCSucgiBt3RXA8wSpIR2dgRAt5X(L1lwqL6VRt61FyVH9qBp)U4D)351DO1RNZZVxDYNFB8DtN5RdJMTIq(5vqfkMfzx2(4TxnRe60nQgTUD581I)l6GFh7eOiaFgNcvDs3xcMy33G0puNCfDK5aK)YKPlfGKp))Eu3SeNxrhTX9(j2MtrjZHoNDo9IYasn86f()tPxMd)MWCiKtd6o)l0ZZCbqJZlWIkmWrVb9hDfrE)(x77p48pbZaCPRxr9rhrlpF)FrkVD0N4E)tfkzM1NsRRN)O(9hmQ)WbwVEdX6196EoVpm8dFXz01DP0qnvDcsdK(nFw2Df)pp

## Examples

Here's an example what you can do with combo points:

![image](https://github.com/user-attachments/assets/659b6c3e-b72b-4a29-b128-332f2a15d7aa)

```lua
function()
  local api = ThreatPlates.API.v1
  
  local texture_on = { 
    Texture = "interface/minimap/objecticonsatlas", 
    TexCoords = { 0.0693359375,  0.1318359375, 0.5791015625, 0.6416015625 },
  }
  
  api.SetTextureForIcon("ComboPoint.1.On", texture_on)
  api.SetTextureForIcon("ComboPoint.2.On", texture_on)
  api.SetTextureForIcon("ComboPoint.3.On", texture_on)
  api.SetTextureForIcon("ComboPoint.4.On", texture_on)
  api.SetTextureForIcon("ComboPoint.5.On", texture_on)
  api.SetTextureForIcon("ComboPoint.6.On", texture_on)
  api.SetTextureForIcon("ComboPoint.7.On", texture_on)
  
  local texture_off = { 
    Texture = "interface/minimap/objecticonsatlas", 
    TexCoords = { 0.0693359375,  0.1318359375, 0.5791015625, 0.6416015625 },
  }
  
  api.SetTextureForIcon("ComboPoint.1.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.2.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.3.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.4.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.5.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.6.Off", texture_off)
  api.SetTextureForIcon("ComboPoint.7.Off", texture_off)
end
```



