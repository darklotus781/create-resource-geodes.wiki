## 🧪 Define Recipes for Catalysts and the Agitator

To allow modpack makers to define how the generic catalysts and the catalyst agitator are crafted, you can create **custom crafting recipes** in the same datapack.

---

### 🗂 Folder Structure for Recipes  

Inside the same datapack where you defined catalyst behavior, add the following:  
```yaml
📁 data/
└── 📁 createresourcegeodes/
└── 📁 recipes/
    ├── generic_catalyst_1.json
    └── catalyst_agitator.json
```

---

### 🧱 Example: Crafting Recipe for Generic Catalyst 1  
📄 `generic_catalyst_1.json`

```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "key": {
    "B": {
      "item": "minecraft:infested_stone"
    },
    "W": {
      "item": "createresourcegeodes:catalyst_core"
    }
  },
  "pattern": [
    "BBB",
    "BWB",
    "BBB"
  ],
  "result": {
    "count": 1,
    "id": "createresourcegeodes:generic_catalyst_1"
  }
}
```

### 🔨 Example: Crafting Recipe for Catalyst Agitator  
📄 `catalyst_agitator.json`  

```json
{
  "type": "minecraft:crafting_shapeless",
  "category": "misc",
  "ingredients": [
    {
      "item": "createresourcegeodes:catalyst_activator_wand"
    },
    {
      "item": "minecraft:gunpowder"
    },
    {
      "item": "minecraft:redstone"
    },
    {
      "item": "minecraft:redstone"
    }
  ],
  "result": {
    "count": 8,
    "id": "createresourcegeodes:catalyst_agitator"
  }
}
```

📘 Notes
You can use any recipe type supported by Minecraft: shaped, shapeless, smelting, etc.

These JSON files live under data/createresourcegeodes/recipes/ in your datapack.

You can remove or override the default recipes using a mod like KubeJS or by excluding them from the base mod via config (if supported).