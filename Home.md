Welcome to the GuiHaul wiki!

i havent written a comprehensive guide on how to actually write the json files so here's an example:

assets/minecraft/guihaul/inventory.json
```
[
  {
    "conditions": [
      { "type": "builtin:container_name", "args": { "pattern": "Crafting" } }
    ],
    "modifiers": [
      { "type": "builtin:slot", "args": { "slot_id": 8, "x": 12, "y": 4 }},
      { "type": "builtin:slot_range", "args": { "range": "36..44", "y": 16 }},
      { "type": "builtin:recipe_book_button", "args": { "visible": false } }
    ]
  }
]
```