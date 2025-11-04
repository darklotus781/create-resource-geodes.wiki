# Custom Catalyst Configuration (Datapack + Resource Pack Guide)

This guide explains how to override or define the behavior and appearance of the **12 generic catalyst blocks** provided by the CreateResourceGeodes mod using a **datapack**, a **resource pack**, or by editing the **bootstrap configuration file**.

Catalysts are special blocks that generate ores or resources when "agitated" with the correct item. The system supports both:

* **Tier-based Agitators** (custom tools like `catalyst_agitator_tier_1`)
* **Custom Agitators** (any item, including vanilla items like `minecraft:diamond`)

---

## Part 1: Custom Catalyst Behavior via Config Bootstrap

When the mod is first loaded, CreateResourceGeodes automatically generates a bootstrap configuration file at:

`config/createresourcegeodes/catalysts_bootstrap.json`

### Purpose of the Bootstrap File

This file contains all **default catalyst definitions** used by the mod. It serves as a **starting point** for modpack makers to easily customize catalyst generation without needing to extract or reference internal defaults.

- The file is created automatically if missing.
- Editing this file allows you to preview or modify the default catalyst definitions.
- You can use it as a **template** when creating datapack JSONs for your own catalysts.

Example:
```json
[
    "asurine_catalyst",
    "crimsite_catalyst",
    "ochrum_catalyst",
    "veridium_catalyst",
    "sky_stone_catalyst",
    "frozen_catalyst",
    "diamond_catalyst"
]
```

> ⚠️ **Important:** Changes made directly to `catalysts_bootstrap.json` **will not automatically apply in-game**. To make them take effect, you must move or copy those entries into a **datapack** (see below). The config file is informational and acts as a bootstrap reference only.

---

## Part 2: Custom Catalyst Behavior via Datapack

Generic catalyst blocks are named:

    createresourcegeodes:generic_catalyst_1
    createresourcegeodes:generic_catalyst_2
    ...
    createresourcegeodes:generic_catalyst_12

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
### JSON Structure

Each catalyst block is defined like this:

**Example (Tier-Based)**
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
**Example (Custom Item-Based)**
```json
{
    "generator": "minecraft:iron_ore",
    "cooldown": 4000,
    "shape": "CUBE",
    "radius": 2,
    "fill_percentage": 0.25,
    "custom_agitator_item": "minecraft:gunpowder"
}
```
> Note: If `custom_agitator_item` is defined, `minimum_tier` is ignored.

### Field Explanations

| Field | Type | Default | Description |
|-------|------|----------|-------------|
| `generator` | string | _none_ | The block to generate (must be a valid block ID). |
| `cooldown` | int | `120` | Ticks between activation (1 sec = 20 ticks). |
| `shape` | string | `SPHERE` | Shape of generation area: `CUBE` or `SPHERE`. |
| `radius` | int | `3` | Radius of the cube/sphere to generate in. |
| `fill_percentage` | float | `1.0` | Chance per block position to place a block (range: 0.0–1.0). |
| `minimum_tier` | int | `1` | Required Catalyst Agitator Tier (1–4). Ignored if `custom_agitator_item` is present. |
| `custom_agitator_item` | string | _none_ | If defined, this item is required to activate the catalyst (e.g., `minecraft:diamond`). Overrides tier system. |

You can define as few or as many of the generic catalysts as you want within the 1–12 limit.

---

## Part 3: Customize Appearance via Resource Pack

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
### Lang File (`assets/createresourcegeodes/lang/en_us.json`)
```json
{
    "block.createresourcegeodes.generic_catalyst_1": "Diamond Catalyst",
    "item.createresourcegeodes.generic_catalyst_1": "Diamond Catalyst"
}
```
### Block Model (`models/block/generic_catalyst_1.json`)
```json
{
    "parent": "block/cube_all",
    "textures": {
        "all": "createresourcegeodes:block/my_custom_catalyst"
    }
}
```
### Item Model (`models/item/generic_catalyst_1.json`)
```json
{
    "parent": "createresourcegeodes:block/generic_catalyst_1"
}
```
---

## Testing Tips

- Use `/reload` after placing your datapack and resource pack.
- Use `/datapack list` to confirm the datapack is active.
- Check `latest.log` for `[CatalystDebug]` output if you're using the debug helper.

---

## You're Done!

Your custom catalyst now:

- Generates the blocks **you choose**
- Uses the **cooldown/shape/radius** you define
- Has its own **name and appearance**

Perfect for modpacks that want different catalysts like:

- `Redstone Catalyst`
- `Obsidian Catalyst`
- `Netherite Catalyst`

Let your creativity shape the overworld!

# Download Examples:
- AE2 Skystone Catalyst + Worldgen Geode
  - [Data Pack](https://lithiumcraft.com/files/createresourcegeodes/datapack/ae2.zip) / [Resource Pack](https://lithiumcraft.com/files/createresourcegeodes/resourcepack/ae2.zip)
- Create Ore Stone (Asurine, Crimsite, Ochrum, Veridium) Catalysts + Worldgen Geodes
  - [Data Pack](https://lithiumcraft.com/files/createresourcegeodes/datapack/create.zip) / [Resource Pack](https://lithiumcraft.com/files/createresourcegeodes/resourcepack/create.zip)
- Diamond Catalyst, Frozen Catalyst, Radioactive Catalyst + Worldgen Geodes
  - [Data Pack](https://lithiumcraft.com/files/createresourcegeodes/datapack/custom.zip) / [Resource Pack](https://lithiumcraft.com/files/createresourcegeodes/resourcepack/custom.zip)

> Note: If you choose to mix and match or merge multiple datapacks / resource packs together, you need to merge the language files and the worldgen template pools.

* Remember to Enable Resource Packs and Datapacks at Worldgen, use OpenLoader or KubeJs.  Don't drop in a pack and expect the player to enable or worldgen will not work.
