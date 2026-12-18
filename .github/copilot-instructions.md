# GitHub Copilot Instructions — Plants V3

## Project Overview
Plant Growth Timelapse generator using MiniMax H3 in ComfyUI, orchestrated via Cinematic Clips MCP server. Produces 7-clip botanical timelapse videos (35s default) with mathematically locked framing.

## Key Files to Reference
- `CLAUDE.md` — Main workflow instructions (3-stage: Load Skill → Execute Master Prompt → FollowUp)
- `master_prompt.md` — Complete 5-stage production specification
- `README.md` — Project documentation

## Critical Rules (Enforce in All Generations)

### Scene Kit Rules
- **NO decorative props** — stones, driftwood, figurines cause generation artifacts (sinking, moving)
- **Support structures ONLY** for vining/climbing plants (beans, peas, grapes, passionflower, hoya, clematis, jasmine, mandevilla)
- **Self-supporting/bushy/rosette plants** get NO props — not even "for stability"
- Scene Kit must be botanically justified only

### Frame Lock (Anti-Drift)
- Compute 4 framing anchors once, use identically in all 7 clips:
  - `A_vessel_base` = 8% (vessel base from bottom)
  - `A_vessel_h` = computed % (vessel height)
  - `A_soil_line` = 8 + v%
  - `A_mature_top` = 8 + v(1+k)% ≤ 88%
- Include `FRAME LOCK` directive verbatim in every clip prompt

### Growth Ledger
- 7 clips, non-decreasing values: f, plant top %, canopy spread %, leaf count
- Clips 5, 6, 7 each gain ≥0.05 in f
- Frame-relative targets only (no cm alone)

### Workflow Chain
- Clip 1: `fastvideo-fasth3-text-to-video` (T2VA, no reference)
- Clips 2-7: `minimax-h3-first-last-frame-video` (I2VA, chained via `reference_clip_id: "clip-{prev_job_id}"`)

## MCP Tool Patterns (Use Exact Formats)

### Plan Clip 1
```json
{
  "workflow_id": "fastvideo-fasth3-text-to-video",
  "reference_type": "none",
  "resolution": "480p",
  "aspect_ratio": "9:16 (Portrait Widescreen)"
}
```

### Plan Clips 2-7
```json
{
  "workflow_id": "minimax-h3-first-last-frame-video",
  "reference_type": "clip",
  "reference_clip_id": "clip-job-xxxxxxxxxxxxxxxx",
  "resolution": "480p",
  "aspect_ratio": "9:16 (Portrait Widescreen)"
}
```

### Start Generation
```json
{
  "scene_id": "epscene-xxxxxxxx",
  "user_confirmed": true
}
```

## Common Errors to Avoid
| Error | Fix |
|-------|-----|
| `user_confirmed` string instead of boolean | Use `true` (boolean) |
| `reference_clip_id` format wrong | Use `clip-{jobId}` from `plan_video_clip` response |
| Tool schema not loaded | Call `ToolSearch select:<tool_name>` first |
| Episode vs Scene ID confusion | Episodes = `scene-xxx`, Scenes = `epscene-xxx` |
| Decorative prop in Scene Kit | Remove stones, driftwood — only botanical supports |

## Plant Categories for Suggestions
1. **Fruiting** — Tomato, Lemon, Strawberry, Pepper, Grape, Blueberry
2. **Flowers** — Sunflower, Rose, Tulip, Orchid, Zinnia, Gerbera, African Violet, Dianthus
3. **Vegetables/Herbs** — Basil, Mint, Lettuce, Chili, Beans, Peas, Carrot
4. **Rare/Exotic** — Venus Flytrap, Pitcher Plant, Lithops, Baobab, Bird of Paradise

## Completed Plants (Avoid Duplicates)
Buttercup, Chrysanthemum, Iris, Pineapple, Mango, Ground Cherry, Date Palm, Dianthus

## Default Settings
- Resolution: 480p
- Aspect Ratio: 9:16 (Portrait Widescreen)
- Clip Duration: 5 seconds
- Total: 35 seconds (7 clips)
- Frame Rate: 24 FPS