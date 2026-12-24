# SpriteAI.io MCP Server

**AI sprite generator MCP server for Claude Code, Cursor, Codex and any MCP client.** Ask your coding agent for true pixel art (16–128 px grid), multi-direction animated sprite sheets, tilesets, items and UI kits. It checks the credit cost first, generates the assets and writes the import files for Godot 4, Unity, Phaser, GameMaker or RPG Maker MZ.

- **Endpoint:** `https://spriteai.io/api/mcp` (remote, Streamable HTTP, nothing to install)
- **Sign-in:** browser OAuth, or `Authorization: Bearer <key>` with a read-only or generate key from [spriteai.io/account/api](https://spriteai.io/account/api)
- **Plans:** works on every plan, Free included. Same characters, credits and exports as the web studio.
- **No surprise spend:** `estimate_cost` and `dry_run: true` price any job for free before anything runs. A retried request with the same `operation_id` is never charged twice, and failed runs refund their credits.

[Setup guide](https://spriteai.io/agents) · [Tool schemas](https://spriteai.io/api/v1/tools) · [Live prices](https://spriteai.io/api/v1/options) · [REST API](https://spriteai.io/developers) · [Engine import guides](https://spriteai.io/docs/engines) · [Pricing](https://spriteai.io/pricing)

## Quick setup

### Install the [SpriteAI.io skill](https://github.com/spriteai-org/spriteai-skill)

```bash
npx skills add spriteai-org/spriteai-skill
```

The [skills.sh](https://skills.sh/docs) installer supports Claude Code, Codex, Cursor, Windsurf and Antigravity.

For a manual Claude Code installation, clone the repository into your personal skills directory.

```bash
git clone https://github.com/spriteai-org/spriteai-skill ~/.claude/skills/spriteai-skill
```

The skill helps your agent estimate costs and import assets. Follow the instructions for your client below to connect the hosted MCP server.

### Claude Code

Set `SPRITEAI_API_KEY` in your local environment before starting Claude Code. Add this to the project’s `.mcp.json`, then approve `spriteai` in Claude Code.

```json
{
  "mcpServers": {
    "spriteai": {
      "type": "http",
      "url": "https://spriteai.io/api/mcp",
      "headers": { "Authorization": "Bearer ${SPRITEAI_API_KEY}" }
    }
  }
}
```

### Claude app (web, desktop, mobile)

Settings → Connectors → **Add custom connector**. Name it `SpriteAI.io`, paste `https://spriteai.io/api/mcp`, then connect and sign in.

### Cursor

`.cursor/mcp.json` (or `~/.cursor/mcp.json` for every project). Set `SPRITEAI_API_KEY` in Cursor’s environment before starting the editor.

```json
{
  "mcpServers": {
    "spriteai": {
      "url": "https://spriteai.io/api/mcp",
      "headers": { "Authorization": "Bearer ${env:SPRITEAI_API_KEY}" }
    }
  }
}
```

### Codex

Set `SPRITEAI_API_KEY` in your local environment before starting Codex.

```bash
codex mcp add spriteai --url https://spriteai.io/api/mcp --bearer-token-env-var SPRITEAI_API_KEY
```

### VS Code (Copilot agent mode)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "spriteai": { "type": "http", "url": "https://spriteai.io/api/mcp" }
  }
}
```

For other clients and API-key setups, see [connection guide](https://spriteai.io/agents). Clients without remote server support can use the `mcp-remote` bridge.

## Get a quote before you spend anything

Four levels. Only the last one spends credits.

| Level | Sign-in | What you get |
|---|---|---|
| Public | none | Every tool's input schema at [`/api/v1/tools`](https://spriteai.io/api/v1/tools) and current credit prices at [`/api/v1/options`](https://spriteai.io/api/v1/options) |
| Read-only | OAuth or a read-only key | `get_account` (plan and balance), `list_characters`, `get_character`, `list_options` |
| Quote | OAuth or a read-only key | `estimate_cost` prices any paid call with the exact arguments you would send. `estimate_batch` prices a whole cast. Nothing runs. |
| Generate | OAuth or a generate key | The paid tools. Pass `dry_run: true` first to get the same quote from the tool itself. |

Example prompt for your agent:

> Call get_account, then price a 32×32 pixel hero with a 4-direction walk and idle for Godot 4 using estimate_cost. Don't generate anything yet.

Failed runs refund their credits, and a retried request with the same `operation_id` is never charged twice.

## What you can ask for

| You ask your agent | What it does |
|---|---|
| "I have a Godot 4 top-down RPG with gray boxes. Make a 32×32 pixel hero with a 4-direction walk and idle, and wire it into `AnimatedSprite2D`." | `create_character` → `make_views` → `animate` → `export_sheet` with the Godot 4 preset (`SpriteFrames .tres`) |
| "Turn `hero.png` into an 8-direction walk and attack sheet with atlas JSON for Unity." | Uploads your image for free, draws the missing directions, animates both moves and exports a sliced sheet. Left-facing directions are mirrored at no cost. |
| "Make an RPG Maker MZ walk sheet, face set and side-view battler for this character." | Exports the `$`-prefixed 3×4 48×48 walk sheet, 4×2 144×144 face set and 9×6 64×64 SV battler |
| "Give the same 25 NPCs a walk and idle." | `estimate_batch` prices characters × moves × directions for free. Starting a batch requires a paid plan or a one-time pack of $5 or more. |
| "A 16×16 grass-and-dirt autotile set for Godot 4 and Tiled." | `create_tileset` and `export_world_asset` (47-tile blob or 16-tile corner sets, TileSet `.tres`, Tiled `.tsx`) |
| "24 inventory icons in the same style as my hero." | `create_items` draws up to 24 items in one look, or one 3×3 sheet of 9 |
| "Matching 9-slice dialogue panels and a looping parallax sky." | `create_ui_kit`, `create_background` |
| "How much will a Pro 8-direction run cost before I start?" | `estimate_cost` (free) |

Character consistency: each character keeps its looks, approved direction views and finished animations, so new moves reuse the same hero instead of redrawing it.

## Tools

The hosted server exposes **33 tools**. If a frame repair changes a pose you wanted to keep, call `use_version` to switch the clip back before previewing or exporting it. This is a free write that preserves the other versions.

**Free (no credits):** `list_options`, `list_styles`, `estimate_cost`, `estimate_batch`, `get_account`, `list_characters`, `get_character`, `upload_character`, `request_upload_url`, `approve_view`, `list_motions`, `create_motion`, `get_animation`, `use_version`, `export_sheet`, `save_to_project`, `list_items`, `export_world_asset`, `get_job`, `list_jobs`, `get_batch`

**Credits (quote first):** `create_character`, `add_look`, `make_views`, `animate`, `fix_frame`, `create_items`, `create_tileset`, `create_texture`, `create_background`, `create_ui_kit`, `start_batch`, `resume_batch`

Recommended call order: `list_options` → `list_characters` (reuse before you create) → `estimate_cost` → `make_views` and `approve_view` → `animate` (wait with `wait_seconds` or poll `get_job`) → `export_sheet` for your engine.

## Prices (credits)

| Job | Fast | Pro |
|---|---:|---:|
| Character design (1 image), item, tileset, texture or background | 3 | 6 |
| Character design pack (4 options in one run) | 6 | 8 |
| Single direction view, outfit or single-frame fix | 4 | 8 |
| UI kit | 4 | 6 |
| Animation, per drawn direction (2–12 illustrated frames or 2–16 pixel frames) | 5 | 8 |
| Mirrored direction, re-export, uploaded sprite | 0 | 0 |

Direction view packs from your base character: 4 views for 8 credits, or 8 views for 10 credits. Synced WAV sound effects add 3 credits per move. Live tool schemas and current prices are always published at [`/api/v1/tools`](https://spriteai.io/api/v1/tools) and [`/api/v1/options`](https://spriteai.io/api/v1/options).

Free includes **15 welcome credits once**, including the 5 you can try before signing in. Daily check-ins add up to 20 credits each week. Each check-in award lasts seven days. Use `get_account` to see your remaining balance before quoting a job.

All plans include a private workspace by default and permanent, royalty-free commercial use without attribution. A one-time pack of **$5 or more** gives you credits that never expire and permanently unlocks Pro quality, longer animations (up to 12 frames for illustrations or 16 for pixel art), and multi-character Batch. It also removes the 10-second Free wait for good. See [pricing](https://spriteai.io/pricing) and the [terms](https://spriteai.io/terms).

## Exports

Transparent PNG sprite sheets, strips and frames, GIF, TexturePacker-style atlas JSON, native Aseprite JSON with animation tags in `meta.frameTags`, Sparrow XML (FNF / HaxeFlixel), Unity `.spriteai` + PNG with the [Unity importer](https://github.com/spriteai-org/spriteai-unity-importer), Godot 4 `SpriteFrames` / TileSet / Theme `.tres` and Parallax2D `.tscn`, RPG Maker MZ/MV/VX Ace/XP sheets, and Tiled `.tsx` / `.tmj`. Pixel cells: 16, 32, 48, 64, 96 or 128 px.

To test your importer before spending credits, download an animation from [Honeybell Seaside Farm](https://spriteai.io/free-sprite-sheets). The three CC0 kits have 237 gallery entries, including 17 WAV effects you can audition in the browser.

## Which SpriteAI is this?

This server is **SpriteAI.io**, which runs only at [spriteai.io](https://spriteai.io). Other products with similar names have different plans, prices and license terms. Check the prices and terms on spriteai.io itself.

## Privacy

SpriteAI.io does not train AI models on your uploads or generated art and never publishes your runs to a public gallery.

## Links

- Website: https://spriteai.io
- MCP & agents guide: https://spriteai.io/agents
- Skill for coding agents: https://github.com/spriteai-org/spriteai-skill
- Godot 4 starter project: https://github.com/spriteai-org/godot-4-sprite-sheet-starter
- Unity importer: https://github.com/spriteai-org/spriteai-unity-importer

## License

This repository (docs and config examples) is MIT licensed. The SpriteAI.io service is hosted; usage follows the [terms](https://spriteai.io/terms).
