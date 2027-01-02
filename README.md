# SpriteAI.io MCP Server

SpriteAI.io provides a hosted MCP server for making 2D game assets. A compatible client can request an estimate, generate sprite sheets and download engine files. The client needs your permission to write to your project. This repository contains documentation and client configuration examples.

- **Endpoint:** `https://spriteai.io/api/mcp` (remote, Streamable HTTP, nothing to install)
- **Sign-in:** browser OAuth, or `Authorization: Bearer <key>` with a read-only or generate key from [spriteai.io/account/api](https://spriteai.io/account/api)
- **Access:** Free includes MCP access. Check `get_account` for the current workspace’s credits and features.
- **Costs:** Start with read-only access and `estimate_cost` or `estimate_batch`. A quote does not authorize a run. With generation enabled, set `max_credits` per operation and track the remaining task budget across calls.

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

Run both lines in your terminal. The second opens the SpriteAI.io sign-in in your browser:

```bash
claude mcp add --transport http --scope user spriteai https://spriteai.io/api/mcp
claude mcp login spriteai
```

If you prefer an API key, use the alternative below instead of registering a second server. A key turns browser sign-in off.

Set `SPRITEAI_KEY` in your local environment before starting Claude Code. Add this to the project’s `.mcp.json`, then approve `spriteai` in Claude Code.

```json
{
  "mcpServers": {
    "spriteai": {
      "type": "http",
      "url": "https://spriteai.io/api/mcp",
      "headers": { "Authorization": "Bearer ${SPRITEAI_KEY}" }
    }
  }
}
```

### Claude app (web, desktop, mobile)

Settings → Connectors → **Add custom connector**. Name it `SpriteAI.io`, paste `https://spriteai.io/api/mcp`, then connect and sign in.

### Cursor

`.cursor/mcp.json` (or `~/.cursor/mcp.json` for every project). Then open Cursor Settings → MCP and sign in through your browser.

```json
{
  "mcpServers": {
    "spriteai": {
      "url": "https://spriteai.io/api/mcp"
    }
  }
}
```

If you prefer an API key, set `SPRITEAI_KEY` in Cursor’s environment before starting the editor and add `"headers": { "Authorization": "Bearer ${env:SPRITEAI_KEY}" }` after `url`. A key turns browser sign-in off.

### Codex

Run this in your terminal. The sign-in opens in your browser. If it doesn’t, run `codex mcp login spriteai`.

```bash
codex mcp add spriteai --url https://spriteai.io/api/mcp
```

If you prefer an API key, set `SPRITEAI_KEY` in your local environment before starting Codex and add `--bearer-token-env-var SPRITEAI_KEY` to the command. A key turns browser sign-in off.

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

Public discovery needs no sign-in. Quotes require account access. Generation can spend the same credits as the web studio.

| Level | Sign-in | What you get |
|---|---|---|
| Public | none | Every tool's input schema at [`/api/v1/tools`](https://spriteai.io/api/v1/tools) and current credit prices at [`/api/v1/options`](https://spriteai.io/api/v1/options) |
| Read-only | OAuth or a read-only key | `get_account` (plan and balance), `list_characters`, `get_character`, `list_options` |
| Quote | OAuth with read access or a read-only key | Use `estimate_cost` for a single call or `estimate_batch` for a batch. Check `goal.credits` and quote any missing views in `goal.prepare` before animating. |
| Generate | OAuth with generation access or a generate key | Use `dry_run: true` for a preview. Omitting it can spend credits. Have the user approve the total before starting. |

Example prompt for your agent:

> Call get_account, then price a 32×32 pixel hero with a 4-direction walk and idle for Godot 4 using estimate_cost. Don't generate anything yet.

After a timeout, check the job and reuse the original `operation_id` and arguments for a retry. A different ID can start a new job. Reconcile returned credits and partial deliveries before retrying failed work.

## What you can ask for

| You ask your agent | What it does |
|---|---|
| "Give a Godot 4 hero a four-direction walk and idle." | Quote the design and missing views. After approval, create the character and prepare the views. Review them, quote and run each motion, then use `export_sheet` for Godot 4 (`SpriteFrames .tres`). |
| "Turn `hero.png` into an 8-direction walk and attack sheet with atlas JSON for Unity." | Upload the original for free. Quote missing views and each motion. Mirrored directions are free. For asymmetric gear, set `mirror: false`, review both sides and recheck the price. |
| "Make an RPG Maker MZ walk sheet, face set and side-view battler for this character." | Exports the `$`-prefixed 3×4 48×48 walk sheet, 4×2 144×144 face set and 9×6 64×64 SV battler |
| "Quote a walk and idle for three NPCs, one facing each." | Use `estimate_batch` for 3 × 2 × 1 = 6 combinations. Check `workflow.batch.maxCombinations` in options and `batchAllowed` in `get_account` before starting. See [subscription requirements](https://spriteai.io/pricing). |
| "A 16×16 grass-and-dirt autotile set for Godot 4 and Tiled." | `create_tileset` and `export_world_asset` (47-tile blob or 16-tile corner sets, TileSet `.tres`, Tiled `.tsx`) |
| "24 inventory icons in the same style as my hero." | `create_items` draws up to 24 items in one look, or one 3×3 sheet of 9 |
| "Matching 9-slice dialogue panels and a looping parallax sky." | `create_ui_kit`, `create_background` |
| "How much will a Pro 8-direction run cost before I start?" | `estimate_cost` (free) |

Character consistency: each character keeps its looks, approved direction views and finished animations, so new moves reuse the same hero instead of redrawing it.

## Tools

The hosted server exposes **39 tools**. If a frame repair changes a pose you wanted to keep, call `use_version` to switch the clip back before previewing or exporting it. This is a free write that preserves the other versions.

**Free (no credits):** `list_options`, `list_styles`, `estimate_cost`, `estimate_batch`, `get_account`, `list_characters`, `get_character`, `upload_character`, `request_upload_url`, `approve_view`, `list_motions`, `create_motion`, `get_animation`, `use_version`, `export_sheet`, `save_to_project`, `list_items`, `export_world_asset`, `get_job`, `list_jobs`, `get_batch`, `pixelize`, `slice_sheet`

**Credits (quote first):** `create_character`, `add_look`, `make_views`, `animate`, `fix_frame`, `create_items`, `create_tileset`, `create_texture`, `create_background`, `create_ui_kit`, `start_batch`, `resume_batch`, `generate_freeform`, `edit_image`, `masked_edit`, `remove_bg`

Check `get_account`, `list_options` and `list_characters` first. Quote each paid step, including direction preparation, then use the approved limit for that step. Review new views with `approve_view` and recheck the animation quote. Poll `get_job` before using `export_sheet`. Free writes can still change a project. API and MCP exports have a separate daily allowance.

## Pictures and edits

Start with the original file. For a finished atlas, splitting the existing cells preserves the artist’s exact pixels. For a new design, ask for a quote first.

| Task | MCP tool | Cost |
| --- | --- | --- |
| Convert an image to a pixel grid | `pixelize` | Always free (0 credits) |
| Cut a sheet into PNGs by grid or rectangles | `slice_sheet` | Always free (0 credits) |
| Draw a new picture from a prompt | `generate_freeform` | Quote with `estimate_cost` |
| Edit the first image using optional reference images | `edit_image` | Quote with `estimate_cost` |
| Change an area selected by a PNG mask | `masked_edit` | Quote with `estimate_cost` |
| Isolate the subject on a transparent background | `remove_bg` | Quote with `estimate_cost` |

Even free MCP edits write to the workspace. Get permission to upload or change files, and use a unique `operation_id` for each new write.

## Prices (credits)

Use `estimate_cost` for one job or `estimate_batch` for a group of characters. Both quotes are free. Check `batchAllowed` in `get_account` before starting a batch job.

For an eight-direction walk with three mirrored directions, you pay for five drawn directions. Include any missing reference views and optional sound effects in the quote. See the [tool schemas](https://spriteai.io/api/v1/tools) for inputs.

- **Free** includes MCP access. You can animate one move per run at Fast quality. You get welcome credits once. Daily check-in credits expire after seven days.
- **One-time credit packs** add credits that never expire. Pack credits are spent last. Buying a pack leaves your plan and its limits unchanged, including any wait before a run.
- **An active subscription** is required for Pro quality, longer animations, multiple moves per run and multi-character Batch.

See [SpriteAI.io pricing](https://spriteai.io/pricing) for current prices, credit allowances and plan limits. Check your workspace with `get_account` before starting a job. API and MCP exports share a daily limit. Downloads in the web studio do not count toward it.

You can sell games made with assets generated on any plan, including Free. Under the [SpriteAI.io terms](https://spriteai.io/terms), commercial rights are permanent, worldwide and royalty-free. No attribution is required. You need the rights to any source art you upload.

### Try a cost estimate in Claude

With SpriteAI.io connected through OAuth or a read-only key, ask Claude:

> I have one existing character. Use `list_characters` to find it, then call `estimate_cost` for a single Fast walk animation facing right. Show the input, the credit quote and any plan limits. Do not generate, buy credits or modify anything.

The estimate is free. If you have no saved character, use a demo from the [engine guide](https://spriteai.io/docs/engines) to test import separately. Only start generation after checking the quote and getting approval.

## Exports

Transparent PNG sprite sheets, strips and frames, GIF, TexturePacker-style atlas JSON, native Aseprite JSON with animation tags in `meta.frameTags`, Sparrow XML (FNF / HaxeFlixel), Unity `.spriteai` + PNG with the [Unity importer](https://github.com/spriteai-org/spriteai-unity-importer), Godot 4 `SpriteFrames` / TileSet / Theme `.tres` and Parallax2D `.tscn`, RPG Maker MZ/MV/VX Ace/XP sheets, and Tiled `.tsx` / `.tmj`. Pixel cells: 16, 32, 48, 64, 96 or 128 px.

Try the [CC0 Pixel Wren ZIP](https://spriteai.io/free/packs/pixel-wren.zip) before spending credits. Its walk uses eight 100 ms frames. The [open-source Godot and RPG Maker MZ tests](https://github.com/spriteai-org/godot-rpg-maker-mz-sprite-sheet-examples) use a deliberately different 820 ms Godot loop. The [browser editor](https://spriteai.io/pixel-editor) can open and export the native `.aseprite` fixture.

### Import a walk cycle in Godot 4

Download the [free character sheets](https://spriteai.io/free-sprite-sheets) and open the Pixel Wren pack. Copy the eight-frame walk PNG into your Godot project. Add an `AnimatedSprite2D` node, create a `SpriteFrames` resource, then choose **Add frames from a sprite sheet**. Set 8 columns, 1 row, select the eight cells from left to right and play the loop at 10 fps. You should see an 800 ms walk cycle. This import uses no generation credits.

## 10 free browser tools

These tools run locally without sign-in or watermarks. Choose one to work on a file without sending it to the hosted server.

| Task | Tool | Result |
| --- | --- | --- |
| Draw or animate | [Pixel Art Editor](https://spriteai.io/pixel-editor) | Edit layers and frames, then save a native `.aseprite` file. |
| Split an atlas | [Sprite Sheet Slicer](https://spriteai.io/sprite-sheet-slicer) | Extract frames from a grid, detected cells or atlas data. |
| Pack frames | [Sprite Sheet Maker](https://spriteai.io/sprite-sheet-maker) | Align feet across frames and export a sheet with JSON. |
| Scale a sheet | [Pixel Art Resizer](https://spriteai.io/pixel-art-resizer) | Resize on an integer grid and update atlas coordinates. |
| Convert artwork | [Image to Pixel Art](https://spriteai.io/image-to-pixel-art) | Reduce an image to a pixel grid with a limited palette. |
| Make game text | [Pixel Font Generator](https://spriteai.io/pixel-font-generator) | Export title art or a bitmap font for your engine. |
| Light a sprite | [Normal Map Generator](https://spriteai.io/normal-map-generator) | Generate OpenGL or DirectX normals, height and ambient occlusion maps. |
| Unpack an animation | [GIF to Sprite Sheet](https://spriteai.io/gif-to-sprite) | Extract frames from GIF, WebP or APNG. |
| Sample a clip | [Video to Sprite Sheet](https://spriteai.io/video-to-sprite-sheet) | Select frames from a video and remove a green screen. |
| Match a walk speed | [Walk Cycle Speed Calculator](https://spriteai.io/walk-cycle-speed-calculator) | Find the movement speed that stops foot sliding, then copy the Godot, Unity or Phaser code. |

## Which SpriteAI is this?

This server is **SpriteAI.io**, which runs only at [spriteai.io](https://spriteai.io). Other products with similar names have different plans, prices and license terms. Check the prices and terms on spriteai.io itself.

## Privacy

SpriteAI.io does not use your uploads, prompts or results for model training. Hosted generation sends prompts and reference images to providers for processing. See the [privacy policy](https://spriteai.io/privacy).

## Links

- Website: https://spriteai.io
- MCP & agents guide: https://spriteai.io/agents
- Skill for coding agents: https://github.com/spriteai-org/spriteai-skill
- Godot 4 starter project: https://github.com/spriteai-org/godot-4-sprite-sheet-starter
- Unity importer: https://github.com/spriteai-org/spriteai-unity-importer

## License

This repository (docs and config examples) is MIT licensed. The SpriteAI.io service is hosted; usage follows the [terms](https://spriteai.io/terms).
