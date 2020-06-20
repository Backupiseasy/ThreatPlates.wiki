To understand how filtering in the Auras widget works, it's important to understand that there are three factors that determine wether an aura is shown or not. It is the same for buffs, debuffs, and crowd-control auras.

* **Aura Types**: These are slightly different for buffs, debuffs, and crowd-control auras as well as for friendly and enemy units.
* **Filter Mode**: The filter mode defines how the filter list is applied to all auras that pass the aura type filter.  
* **Filter List**: The filter list allows a fine-grained control of what auras to show, i.e., selecting only specifc auras of not showing one specific aura only. With certain keywords, you also can bypass aura type filters and the filter mode to show auras that would normally be blocked by these filters.

### Aura Types
* **All:** Show all auras (e.g., all buffs for friendly units). Besides "Hide Unlimited" all other aura type filters are disabled if you select All.
* **Mine:** Show auras that were applied by the player.
* **Can Apply**: Show buffs that the player can apply.
* **Dispellable**: Show auras that the player can dispell or steal.
All On NPCs: Show all auras on NPCs.
* **Hide Unlimited**: Hide buffs with unlimited duration. This aura type filter is applied after all other aura type filters, e.g., enabling "All on NPCs" and "Hide Unlimited" for buffs on enemy units will show all buffs with a duration.

### Filter Modes
There are three different filter modes:
* **None:** No auras will be filtered. All auras that pass the previous filters will be shown. The filter list is ignored with this setting.
* **Block**: All auras that pass the previous filters will be shown unless they are added to the filter list (which will block them). There are exceptions to that when you use special keywords in the filter list (see below).
* **Allow**: All auras that pass the previous filters will be blocked here unless they are added to the filter list (which will allow them to pass). There are exceptions to that when you use special keywords in the filter list (see below).

### Filter List
Every line represents a aura that should be filtered.
Auras can be specified using the aura name (according to your lcoalization) or by using the aura id.
Comments can be added with "--" after the aura - everything behind "--" (until the line break) is considered a comment.

Auras can be prefixed by a keyword which will change how the filter mode interprets the aura:

| Filter Mode | Keyword | Effect
| ----------- | ------- | ------- 
|All        | All  | Filter list is ignored with this filter mode.
|           | My   | Filter list is ignored with this filter mode.
|           | Not  | Filter list is ignored with this filter mode.
|Black-List | All  | Same effect as using no keyword. Aura is always blocked.
|           | My   | Only blocks your auras, but not the same auras of other players.
|           | Not  | Always shows this aura, even if previous filters blocked it.
|White-List | All  | Same effect as using no keyword. Aura is shown or hidden depending on previous filters.
|           | My   | Only shows the aura if casted by the player (and previous filters are passed).
|           | Not  | Never show this aura.

### Examples for Valid Filter List Entries
    Rake
    All Moonfire -- Show Moonfire debuff from all casters
    77758 -- Spell ID of Thrash
    My Rip -- Show only my Rip

Another example: Here's a solution to show all dispellable buffs as well as the buff "Symbiote of G'huun" (Infested afflix) which is not dispellable (and, therefore, not shown initially):
* Enable buffs on enemy units
* Enable only "Dispellable". "Symbiote of G'huun" now will not be shown at it is not dispellable.
* Set filter mode to Blacklist.
* Add "Not Symbiote of G'huun" to the filter list. With the Not keyword, the aura "Symbiote of G'huun" will not be blocked by the Blacklist filter, but instead will pass it and will be shown because of that.