## Change the Mine & Slash Bars Position
While in-game, enter the pause menu and click the 'Mods' button. Search for "Mine and Slash" and then click 'Config". Select 'mmorpg-client' and then 'General' and click the 'Pick' button next to the text that says "GUI Position". From there, you can choose from one of three options for your Mine and Slash HUD layout.

## Change the Combat Roll Icon Position
While in-game, enter the pause menu and click the 'Mods' button. Search for "Combat Roll" and then click 'Config'. Select 'Move the arrow' and then you can click and drag the Combat Roll Icon anywhere you want it to be on the screen.

## Change Inventory HUD+ GUI Position
While in-game, enter the pause menu and click the 'Mods' button. Search for "Inventory HUD+" and then click 'Config'. Click the rightmost icon at the top and then you will be able to click and drag each part of the Inventory+ HUD anywhere you want it to be on the screen.

*Note: The Inventory HUD+ icons above the hotbar for the Mine & Slash rings and necklace cannot be moved at the moment. However, they should not be in the way of anything with the Mine & Slash HUD in the "Bottom Center" configuration. In the "Over Vanilla" configuration the bars will display over-top these icons, essentially hiding them. You can also disable these icons by disabling the Armor part of the Armor HUD.*

## Revert In-Game Music Back to Vanilla Minecraft Music
In order to revert the in-game music back to vanilla Minecraft music you will need to replace the CtE Resources resource pack that is loaded by the Open Loader mod.

To do this, first download the [vanilla music resource pack](https://cdn.discordapp.com/attachments/733799121772871710/1396948471180820590/resources.zip?ex=687ff125&is=687e9fa5&hm=09d50011779138dc7f481d73cf49babde745e5ea557235fcf527f820f0aa4bf5&). It will be named resources.zip.
**DO NOT CHANGE THE NAME**.

Next, simply move the resources.zip file you downloaded into `.minecraft/config/openloader/resources` and replace the resources.zip folder that is already in there.

## Remove Anti-Cheese Mob Farming Mods
To remove the anti-cheese mods that prevent mob farming, simply delete `Anti_Mob_Farm-1.20.1-1.3.4.jar` and `Temporary-Spawners-1.20.1-1.5.1.jar` (version numbers in names may vary) from the `/mods/` folder in the modpack.

## Modify Mine & Slash Data
Navigate to /configs/openloader/data/cte_mns. The folders within are the datapacks for the M&S stats, items, gear rolls, etc.

## Re-Enable Disabled Items
Navigate to \CrafttoExile2VRSupport\scripts, and open disabled.zs in Notepad and find the item ID or the item you want to disable. Or, simply delete the entire file.

## Important NBT IDs
* ForgeCaps.mmorpg:entity_data.level