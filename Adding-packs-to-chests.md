The common 3 vanilla packs are found in respective chests in the overworld nether and end, but there are some mods that add more structures, so I could understand if you want to add packs to more loot tables.

The loot tables I'd recommend would be the `end_generic`, `overworld_generic`, and `nether_generic` tables I've put together, as they could have a few things added over time, and this allows me to change rarities over time. You can find these tables here: https://github.com/wildcardgamez/BuddyCards/tree/main/src/main/resources/data/buddycards/loot_tables/inject

You will first need to make the loot modifier JSON, which look like this:
```
{
  "type": "buddycards:loot_injection",
  "injection": "buddycards:inject/INJECTION_TABLE",
  "conditions": [
    {
      "condition": "forge:loot_table_id",
      "loot_table_id": "ID OF THE LOOT TABLE YOU WANT TO ADD PACKS TO"
    }
  ]
}
```
For the `INJECTION_TABLE`, you'd replace it with something like `overworld_generic` if it's in the overworld, etc. For the loot table id, it varies from mod to mod, but it's common for them to look like `modid:chests/type` or `modid:chests/structure/type`
Here's an example of what I use to inject packs into a `simple_dungeon` loot table
```
{
  "type": "buddycards:loot_injection",
  "injection": "buddycards:inject/simple_dungeon",
  "conditions": [
    {
      "condition": "forge:loot_table_id",
      "loot_table_id": "minecraft:chests/simple_dungeon"
    }
  ]
}
```
If you want to add the same injection table to multiple loot tables, you can use the `minecraft:alternative` condition, which is used here:
https://github.com/wildcardgamez/BuddyCards/blob/main/src/main/resources/data/buddycards/loot_modifiers/vanilla/village_house.json

For the location to put your loot modifier JSON, you should start with a folder with the name of the mod id, or `minecraft`, if you are storing them somewhere in there, then in a folder labeled `loot_modifiers`

Lastly, you have to add your loot modifier JSON to forges list of loot modifiers, which can by making a JSON at the location `data/forge/loot_modifiers/global_loot_modifiers.json` in your data pack, and making the JSON like so:
```
{
  "replace": false,
  "entries": [
    "LOCATION OF LOOT MODIFIER JSON",
    "LOCATION OF ANOTHER LOOT MODIFIER JSON"
  ]
}
```
For the locations in this json, start with the name of the first folder the loot modifier was stored in (Either the mod id or `minecraft`), followed by a colon `:`, followed by its location inside the `loot_modifiers` folder. For example, if I have my modifier inside `data/modid/loot_modifiers/buddycardpacks/overworld.json`, I would add to the list `modid:buddycardpacks/overworld`.

Since this is all done in the data folder, any mod can add it in their own data folders, but you should be able to also do this in a data pack.