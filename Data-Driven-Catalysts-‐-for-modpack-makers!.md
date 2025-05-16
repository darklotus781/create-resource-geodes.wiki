# 📦 Custom Catalyst Configuration (Datapack + Resource Pack Guide)

This guide explains how to override the behavior and appearance of the **12 generic catalyst blocks** provided by the CreateResourceGeodes mod using a **datapack** and an optional **resource pack**.

---

## 🔧 Part 1: Custom Catalyst Behavior via Datapack

Generic catalyst blocks are named:

```
createresourcegeodes:generic_catalyst_1
createresourcegeodes:generic_catalyst_2
...
createresourcegeodes:generic_catalyst_12
```

### 🗂 Folder Structure (Required)

Place this inside a datapack in your world or modpack:
```
📁 datapacks/
└── 📁 yourdatapack/
    ├── pack.mcmeta
    └── 📁 data/
        └── createresourcegeodes/
            └── createresourcegeodes/
                └── catalysts/
                    └── generic_catalyst_1.json
```

### 📄 pack.mcmeta

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Custom Catalyst Behavior"
  }
}
```

### 🧠 JSON Structure

Each catalyst block is defined like this:

```json
{
  "generator": "minecraft:diamond_ore",
  "cooldown": 100,
  "shape": "SPHERE",
  "radius": 3,
  "fill_percentage": 0.75,
  "minimum_tier": 1
}
```

### 📘 Field Explanations

| Field            | Type     | Default | Description |
|------------------|----------|---------|-------------|
| `generator`      | string   | _none_  | The block to generate (must be a valid block ID). |
| `cooldown`       | int      | `120`   | Ticks between activation (1 sec = 20 ticks). |
| `shape`          | string   | `SPHERE`| Shape of generation area: `CUBE` or `SPHERE`. |
| `radius`         | int      | `3`     | Radius of the cube/sphere to generate in. |
| `fill_percentage`| float    | `1.0`   | Chance per block position to place a block (0.0–1.0). |
| `minimum_tier`   | int      | `1`     | Catalyst Agitator Tier Requirement, (1-4)

You can define as few or as many of the generic catalysts as you want.

---

## 🎨 Part 2: Customize Appearance via Resource Pack

To override the names, models, and textures, create a **resource pack** with the following structure:

```
📁 resourcepacks/
└── 📁 catalyst_resources/
    ├── pack.mcmeta
    └── 📁 assets/
        └── createresourcegeodes/
            ├── lang/
            │   └── en_us.json
            ├── models/
            │   ├── block/
            │   │   └── generic_catalyst_1.json
            │   └── item/
            │       └── generic_catalyst_1.json
            ├── blockstates/
            │   └── generic_catalyst_1.json
            └── textures/
                └── block/
                    └── my_custom_catalyst.png
```

### 📄 pack.mcmeta (Resource Pack)

```json
{
  "pack": {
    "pack_format": 34,
    "description": "Custom Catalyst Textures"
  }
}
```

### 🈸 Lang File (`assets/createresourcegeodes/lang/en_us.json`)

```json
{
  "block.createresourcegeodes.generic_catalyst_1": "Diamond Catalyst",
  "item.createresourcegeodes.generic_catalyst_1": "Diamond Catalyst"
}
```

### 🧱 Block Model (`models/block/generic_catalyst_1.json`)

```json
{
  "parent": "block/cube_all",
  "textures": {
    "all": "createresourcegeodes:block/my_custom_catalyst"
  }
}
```

### 🎒 Item Model (`models/item/generic_catalyst_1.json`)

```json
{
  "parent": "createresourcegeodes:block/generic_catalyst_1"
}
```

---

## 🧪 Testing Tips

- Use `/reload` after placing your datapack and resource pack
- Use `/datapack list` to confirm the datapack is active
- Check `latest.log` for `[CatalystDebug]` output if you're using the debug helper

---

## 🙌 You're Done!

Your custom catalyst now:
- Generates the blocks **you choose**
- Uses the **cooldown/shape/radius** you define
- Has its own **name and appearance**

Perfect for modpacks that want different catalysts like:
- `Redstone Catalyst`
- `Obsidian Catalyst`
- `Netherite Catalyst`

Let your creativity shape the overworld!
