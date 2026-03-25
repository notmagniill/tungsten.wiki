Tungsten is configured using a `tungsten.toml` file in your project root. You can generate one automatically with `tungsten init`.

> [!CAUTION]
> Tungsten currently only supports **image assets (PNG)**, any other asset types will cause the app to fail.

---

## Full Example
```toml
[creator]
type = "user"
id = 12345678

[codegen]
style = "flat"
strip_extension = true

[inputs.packed_assets]
path = "assets/packed/**/*.png"
output_path = "shared/Assets/Packed.luau"
packable = true

[inputs.individual_assets]
path = "assets/individual/**/*.png"
output_path = "shared/Assets/Individual.luau"
packable = false
```

---

## `[creator]`

Defines who the assets will be uploaded under.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `type` | `"user"` or `"group"` | Whether to upload under a user or a group |
| `id` | number | Your Roblox user ID or group ID |

**Finding your user ID:** Go to your Roblox profile page — the number in the URL is your user ID.

**Finding your group ID:** Go to your group page — the number in the URL is your group ID.

---

## `[codegen]`

Optional. Controls how Tungsten generates the Luau output file.

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `style` | `"flat"` or `"nested"` | `"flat"` | The structure of the generated Luau table |
| `strip_extension` | boolean | `false` | Whether to strip `.png` from asset keys |

### `flat` vs `nested`

**Flat** — all assets are in a single table, keyed by their full relative path:
```luau
local Icons = {
    ["48/arrow-up"] = {
        Image = "rbxassetid://12345678",
        ImageRectOffset = Vector2.new(0, 0),
        ImageRectSize = Vector2.new(48, 48),
    },
}
```

**Nested** — assets are grouped by their subfolder structure:
```luau
local Icons = {
    ["48"] = {
        ["arrow-up"] = {
            Image = "rbxassetid://12345678",
            ImageRectOffset = Vector2.new(0, 0),
            ImageRectSize = Vector2.new(48, 48),
        },
    },
}
```

---

## `[inputs.<name>]`

Defines a group of assets to upload. You can have as many input groups as you want.

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `path` | glob string | ✓ | Glob pattern to match PNG files |
| `output_path` | string | ✓ | Path to write the generated Luau file |
| `packable` | boolean | | Whether to pack images into a spritesheet. Defaults to `false` |

### Glob patterns

Tungsten uses standard glob syntax for matching files:

| Pattern | Description |
| ------- | ----------- |
| `*` | Matches any file in a single directory |
| `**` | Matches files across any number of directories |
| `*.png` | Matches all PNG files |

**Example patterns:**
```toml
path = "assets/**/*.png"        # all PNGs recursively
path = "assets/icons/*.png"     # PNGs in one specific folder
path = "assets/ui/**/*.png"     # PNGs under a specific subfolder
```

### Spritesheet packing

When `packable` is set to `true`, Tungsten packs all matched images into one or more
1024x1024 spritesheets before uploading. This reduces the number of assets
uploaded and improves performance in game.

The generated Luau file will include `ImageRectOffset` and `ImageRectSize`
values so you can slice the spritesheet correctly at runtime.

---

## `tungsten.lock.toml`

After a successful sync, Tungsten writes a `tungsten.lock.toml` lockfile. This
tracks which assets have already been uploaded by storing a hash of each image
mapped to its Roblox asset ID.

On subsequent syncs, unchanged assets are automatically skipped — only new or
modified assets are uploaded.

> [!TIP]
> Commit `tungsten.lock.toml` to version control so your whole team shares the same asset IDs and doesn't re-upload unnecessarily.