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
  table | table with file path or file ID and tex coords for transforming the image (left, right, top, bottom) using [SetTexCoord](https://warcraft.wiki.gg/wiki/API_TextureBase_SetTexCoord)  | { "Interface\\TargetingFrame\\UI-RaidTargetingIcons", 0, 0.25, 0, 0.25 }
  function | function returning the file path or file ID to a texture and optional tex coords for transforming the image | ``
  
## Details 

Setting icon textures should normally be done in the function `OnEnable` of a script. Here's an example of such a function that sets several icon textures.

```lua
function()
  local api = ThreatPlates.API.v1
  api.SetTextureForIcon("Class.DRUID", "Interface\\ICONS\\ability_druid_catform")
  api.SetTextureForIcon("Class.SHAMAN", 8921)
  api.SetTextureForIcon("TargetMarker.SKULL", { "Interface\\TargetingFrame\\UI-RaidTargetingIcons", 0, 0.25, 0, 0.25 })
  api.SetTextureForIcon("TargetMarker.CIRCLE", { "interface/levelup/bossbanner", 0.86, 0.95, 0.22, 0.31 })
  api.SetTextureForIcon("UnitClassification.Boss", { "interface/minimap/objecticonsatlas", 0.2548828125, 0.3798828125, 0.0009765625, 0.1259765625 } )
  -- ThreatPlates.v1.Icons.Totems[192077] = "136012"
  -- ThreatPlates.v1.Icons.Totems[2484] = "136012"
end
```

Here's the import string for this custom style script:

> 