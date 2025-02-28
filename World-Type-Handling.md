Core adds a custom recipe condition for world types

To find the world type of a world core logs the captured generator settings and posts the output to the log it will look like this
`[com.benbenlaw.core.Core/]: Captured world type as using generator minecraft:flat`
This is the world_type part of the condition

Example - This recipe will be only loaded in Skyblock world types.
```js
{
    "neoforge:conditions": [
      {
        "type": "bblcore:world_type_condition",
        "world_type": "skyblockbuilder:noise_based"
      }
    ],
    "type": "minecraft:crafting_shaped",
    "category": "misc",
    "key": {
      "S": {
        "item": "minecraft:cobblestone"
      }
    },
    "pattern": [
      "SSS",
      "S S",
      "SSS"
    ],
    "result": {
      "count": 1,
      "id": "minecraft:furnace"
    }
  }
```

It also has loot conditions
```js
      "condition": "bblcore:world_type_condition",
      "world_type": "minecraft:flat"
```

The example below changes grass blocks to drop obsidian when broken in a flat world
```js
{
  "type": "minecraft:block",
  "pools": [
    {
      "bonus_rolls": 0.0,
      "entries": [
        {
          "type": "minecraft:alternatives",
          "children": [
            {
              "type": "minecraft:item",
              "conditions": [
                {
                  "condition": "minecraft:match_tool",
                  "predicate": {
                    "predicates": {
                      "minecraft:enchantments": [
                        {
                          "enchantments": "minecraft:silk_touch",
                          "levels": {
                            "min": 1
                          }
                        }
                      ]
                    }
                  }
                }
              ],
              "name": "minecraft:grass_block"
            },
            {
              "type": "minecraft:item",
              "conditions": [
                {
                  "condition": "minecraft:survives_explosion"
                }
              ],
              "name": "minecraft:dirt"
            },
            {
              "type": "minecraft:item",
              "conditions": [
                {
                    "condition": "bblcore:world_type_condition",
                    "world_type": "minecraft:flat"
                }
              ],
              "name": "minecraft:obsidian"
            },
          ]
        }
      ],
      "rolls": 1.0
    }
  ],
  "random_sequence": "minecraft:blocks/grass_block"
}
```
