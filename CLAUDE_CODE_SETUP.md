# Claude Code Setup for Plants V3

## Quick Setup

```bash
# 1. Navigate to project
cd "D:\Projects\ai\comfy-ui\claude-plant\Plants V3"

# 2. Verify CLAUDE.md exists (it does)
cat CLAUDE.md

# 3. Start Claude Code
claude
```

## What Works Automatically

When you start Claude Code in this directory:

1. **CLAUDE.md is loaded** — The system instructions are read automatically
2. **h3-prompt-writing skill** — Available via the skills system
3. **master_prompt.md** — Referenced by CLAUDE.md for Stage 2
4. **FollowUp execution** — Cinematic Clips MCP tools called automatically (with error handling)

## Using in Claude Code

### Start a New Plant Timelapse

```
> A timelapse of Dianthus
```

This triggers the full 5-stage workflow:
- Stage 1: Category selection (or it detects "Dianthus" as a flower)
- Stage 2: Plant confirmation (Dianthus)
- Stage 3: Aspect ratio (9:16 for Shorts/Reels)
- Stage 4: Generates 7-clip production script internally
- Stage 5: FollowUp → Creates project/season/episode/scene in Cinematic Clips, plans all clips, asks for confirmation

### Continue Previous Session

```
> again
```

Resets to Stage 1 for a new plant.

### Check Project Status

```
> list projects
> get project structure for Plant Timelapse
```

## Critical Fixes (Applied from Memory)

### ❌ Decorative Props REMOVED from Scene Kits
- **Problem**: River stones, driftwood caused sinking/moving artifacts
- **Fix**: `master_prompt.md` Section 4B updated — Only botanically required support structures for vining/climbing plants
- **Rule**: Self-supporting, bushy, rosette plants get **ZERO props** — not even "for stability"

### ✅ Frame Lock Anti-Drift System
- 4 framing anchors computed once, identical across all 7 clips
- `FRAME LOCK` directive verbatim in every clip prompt

### ✅ Growth Ledger Validation
- Non-decreasing: f, plant top %, canopy %, leaves, branches, buds/flowers
- Clips 5,6,7 each gain ≥0.05 in f

### ✅ MCP Error Handling Added to CLAUDE.md FollowUp
- Tool schema loading via `ToolSearch select:<tool_name>` before first use
- Boolean `user_confirmed: true` (not string)
- Correct `reference_clip_id` format: `clip-{jobId}` from `plan_video_clip` response
- Episode ID (`scene-xxx`) vs Scene ID (`epscene-xxx`) clarification

## Required MCP Servers

Ensure these are connected in your Claude Code config:

1. **cinematic-clips** — For project/season/episode/scene/clip management
2. **workspace** — For file operations (bash, read, write)

## ComfyUI Workflow Prerequisites

The following workflows must be available in your ComfyUI/Cinematic Clips setup:

| Workflow ID | Name | Used For |
|-------------|------|----------|
| `fastvideo-fasth3-text-to-video` | FastVideo FastH3 — Accelerated text to video | Clip 1 (T2VA) |
| `minimax-h3-first-last-frame-video` | MiniMax H3 — First/last frame continuation | Clips 2-7 (I2VA) |

## Troubleshooting

### "Skill not found: h3-prompt-writing"
The skill is installed in the Claude Desktop plugin system. For Claude Code, ensure the skill is available or the master_prompt.md contains sufficient detail (it does).

### "MCP tool not found: cinematic-clips"
Add the cinematic-clips MCP server to your Claude Code configuration:
```json
{
  "mcpServers": {
    "cinematic-clips": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-cinematic-clips"],
      "env": {}
    }
  }
}
```

### Generation Fails
Check:
1. ComfyUI is running with MiniMax H3 models loaded
2. The workflow IDs match exactly (case-sensitive)
3. Cinematic Clips server can reach ComfyUI

### MCP Tool Errors
| Error | Fix |
|-------|-----|
| `user_confirmed` string instead of boolean | Use `true` (boolean) |
| `reference_clip_id` format wrong | Use `clip-{jobId}` from `plan_video_clip` response |
| Tool schema not loaded | Call `ToolSearch select:<tool_name>` first |
| Episode vs Scene ID confusion | Episodes = `scene-xxx`, Scenes = `epscene-xxx` |

## File Permissions

The `.claude/settings.json` configures:
- Allow: git, ls, cat, grep, find, Read, Write, Edit, Glob, Grep
- Deny: rm -rf, sudo
- Hooks: Log file modifications and command execution to `.claude/activity.log`

## Environment Variable

`PLANT_PROJECT_ROOT` is set to the project directory for use in scripts.

## Git Integration

The project is a git repository. Use standard git commands:
```bash
git status
git add .
git commit -m "Add new plant timelapse script"
```

## Output Location

Generated production scripts are saved to the project directory (e.g., `*_production_script.md`).

Clip videos are managed by Cinematic Clips MCP in its configured media directory.

## Portable Across IDEs

This project works with:
- **Claude Code** — reads `CLAUDE.md`, `.claude/settings.json`
- **Claude Desktop** — reads `CLAUDE.md`, uses local-agent mode
- **Gemini CLI** — reads `.gemini/settings.json`, `CLAUDE.md`
- **GitHub Copilot** — reads `.github/copilot-instructions.md`
- **Cursor** — reads `.cursor/rules/plant-timelapse.mdc`
- **Windsurf** — reads `.windsurf/rules/` (same as Cursor)

All configs are in the project root — copy the folder to any computer and it works.