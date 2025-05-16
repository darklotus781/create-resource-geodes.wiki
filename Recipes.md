## 🧪 Define Recipes for Catalysts and the Agitator

To allow modpack makers to define how the generic catalysts and the catalyst agitator are crafted, you can create **custom crafting recipes** in the same datapack.

---

### 🗂 Folder Structure for Recipes

Inside the same datapack where you defined catalyst behavior, add the following:

📁 data/
└── 📁 createresourcegeodes/
└── 📁 recipes/
├── generic_catalyst_1.json
└── catalyst_agitator.json

yaml
Always show details

Copy

---

### 🧱 Example: Crafting Recipe for Generic Catalyst 1

📄 `generic_catalyst_1.json`
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "GGG",
    "GCG",
    "GGG"
  ],
  "key": {
    "G": { "item": "minecraft:gold_ingot" },
    "C": { "item": "minecraft:diamond" }
  },
  "result": {
    "item": "createresourcegeodes:generic_catalyst_1"
  }
}
🔨 Example: Crafting Recipe for Catalyst Agitator
📄 catalyst_agitator.json

json
Always show details

Copy
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    " I ",
    " S ",
    " R "
  ],
  "key": {
    "I": { "item": "minecraft:iron_ingot" },
    "S": { "item": "minecraft:stick" },
    "R": { "item": "minecraft:redstone" }
  },
  "result": {
    "item": "createresourcegeodes:catalyst_agitator"
  }
}
📘 Notes
You can use any recipe type supported by Minecraft: shaped, shapeless, smelting, etc.

These JSON files live under data/createresourcegeodes/recipes/ in your datapack.

You can remove or override the default recipes using a mod like KubeJS or by excluding them from the base mod via config (if supported).