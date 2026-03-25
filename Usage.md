# Commands

## `tungsten init`

Creates a `tungsten.toml` config file in the current directory with sensible defaults.
```
tungsten init
```

> Will fail if a `tungsten.toml` already exists.

---

## `tungsten sync`

Packs and uploads assets to Roblox based on your `tungsten.toml`.
```
tungsten sync --target <roblox|none> [--api-key <KEY>]
```

**Arguments:**
- `--target roblox` — upload assets to Roblox using the Open Cloud API
- `--target none` — dry run, packs spritesheets locally without uploading
- `--api-key` — your Roblox Open Cloud API key (required when target is `roblox`)

**Example:**
```
tungsten sync --target roblox --api-key MY_API_KEY
```

Assets that haven't changed since the last sync are automatically skipped using `tungsten.lock.toml`.

---

## `tungsten test`

Validates your config file, glob patterns and API key without uploading anything.
```
tungsten test [--api-key <KEY>]
```

Useful for checking your setup is correct before running a full sync.

---