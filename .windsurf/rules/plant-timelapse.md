# Plant Timelapse Rules (Windsurf)

## Workflow: 3-Stage Execution
1. **Load Skill** → `h3-prompt-writing` (MiniMax H3 prompt structures)
2. **Execute Master Prompt** → Follow `master_prompt.md` 5-stage spec
3. **FollowUp** → Auto-create clips via Cinematic Clips MCP

## Critical Constraints (ALWAYS ENFORCE)

### Scene Kit
- ❌ NO decorative props (stones, driftwood, figurines) — cause sinking/moving artifacts
- ✅ Support structures ONLY for vining/climbing plants: beans, peas, grapes, passionflower, hoya, clematis, jasmine, mandevilla
- ❌ Self-supporting/bushy/rosette plants get ZERO props

### Frame Lock (Anti-Drift)
- 4 anchors computed once, identical in all 7 clips:
  - `A_vessel_base` = 8%
  - `A_vessel_h` = v% (computed: 77/(1+k))
  - `A_soil_line` = (8+v)%
  - `A_mature_top` = 8+v(1+k)% ≤ 88%
- `FRAME LOCK` directive verbatim in EVERY clip prompt

### Growth Ledger
- 7 rows, non-decreasing: f, plant top %, canopy %, leaves, branches, buds/flowers
- Clips 5,6,7: f increases ≥0.05 each
- Frame-relative only (no cm alone)

### Clip Workflow Chain
| Clip | Workflow ID | Reference |
|------|-------------|-----------|
| 1 | `fastvideo-fasth3-text-to-video` | none |
| 2-7 | `minimax-h3-first-last-frame-video` | `clip-{prev_job_id}` |

## MCP Tool Calling Patterns

### Before ANY tool call:
```
ToolSearch select:mcp__cinematic-clips__<tool_name>
```

### plan_video_clip (Clip 1)
```json
{
  "workflow_id": "fastvideo-fasth3-text-to-video",
  "reference_type": "none",
  "resolution": "480p",
  "aspect_ratio": "9:16 (Portrait Widescreen)"
}
```

### plan_video_clip (Clips 2-7)
```json
{
  "workflow_id": "minimax-h3-first-last-frame-video",
  "reference_type": "clip",
  "reference_clip_id": "clip-job-xxxxxxxxxxxxxxxx",
  "resolution": "480p",
  "aspect_ratio": "9:16 (Portrait Widescreen)"
}
```

### start_scene_generation
```json
{
  "scene_id": "epscene-xxxxxxxx",
  "user_confirmed": true
}
```

## Common Pitfalls
- `user_confirmed` must be **boolean `true`**, not string
- `reference_clip_id` uses **exact jobId** from `plan_video_clip` response
- Episode IDs = `scene-xxx`, Scene IDs = `epscene-xxx` (verify via `get_project_structure`)
- Load tool schemas via `ToolSearch` before first use

## Default Config
```bash
PROJECT=Plant Timelapse (proj-4a30d0363548)
SEASON=Flowers (sea-1a4aee175738)
RESOLUTION=480p
ASPECT=9:16
DURATION=5s
FPS=24
```