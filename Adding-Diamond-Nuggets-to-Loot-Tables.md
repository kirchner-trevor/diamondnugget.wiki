## Using the Additional Loot Tables mod
* Install the mod [Additional Loot Tables](https://minecraft.curseforge.com/projects/additional-loot-tables).
* Use https://tutorials.darkhax.net/pages/loot_table_data/ to figure out which files to create.
* Use http://minecraft.tools/en/loots.php to generate the loot table file.
  * The drop down won't contain the Diamond Nugget so you will meed to replace whichever material you chose (e.g. minecraft:cobblestone) with diamondnugget:diamond_nugget.

For example you can create a file called simple_dungeon.json in the folder /config/additional-loot-tables/diamondnugget/chests and paste in the following information to make all dungeon chests spawn with 0 to 5 Diamond Nuggets.

```javascript
{
    "pools": [{
        "rolls": {
            "min": 1,
            "max": 5
        },
        "entries": [{
            "type": "item",
            "name": "diamondnugget:diamond_nugget",
            "weight": 5,
            "functions": [{
                "function": "set_data",
                "data": 0
            }]
        }]
    }]
}
```