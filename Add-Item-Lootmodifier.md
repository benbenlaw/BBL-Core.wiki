A simple way to add loot to another block using loot modifiers. This needs to be inside the datapack  "name/loot_modifiers" folder

Example adds canola seeds to short grass 
```js
{
    "type": "bblcore:add_item",
    "conditions": [
      {
        "chance": 0.3,
        "condition": "minecraft:random_chance"
      },
      {
        "block": "minecraft:short_grass",
        "condition": "minecraft:block_state_property"
      }
    ],
    "item": "actuallyadditions:canola_seeds",
    "count": 1
  }
```js