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