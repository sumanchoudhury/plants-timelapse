# Plant Growth Timelapse — MiniMax H3 Edition

A structured workflow for creating ultra-realistic plant growth timelapse videos using MiniMax H3 in ComfyUI, orchestrated via the Cinematic Clips MCP server. **Portable across Claude Code, Claude Desktop, Gemini CLI, GitHub Copilot, Cursor, Windsurf.**

## Overview

This project implements a 5-stage automated workflow:

1. **Stage 1** — Select plant category or upload reference photo
2. **Stage 2** — Choose/confirm specific plant (10 options per category)
3. **Stage 3** — Select aspect ratio (9:16 for Shorts/Reels, 16:9 for landscape)
4. **Stage 4** — Generate complete 7-clip production script with H3 prompts
5. **Stage 5** — Auto-create clips via Cinematic Clips MCP and start generation

## Quick Start

### With Claude Desktop (Current Session)

The workflow runs automatically in this chat session. Just say:
- `"A timelapse of [plant name]"` — starts the full workflow
- `"again"` — starts a new plant project

### With Claude Code

```bash
# Navigate to project
cd "D:\Projects\ai\comfy-ui\claude-plant\Plants V3"

# Start Claude Code
claude

# In Claude Code, the CLAUDE.md instructions will be loaded automatically
# You can then use the same natural language commands:
# > "A timelapse of Dianthus"
# > "again"
```

### With Gemini CLI

```bash
cd "D:\Projects\ai\comfy-ui\claude-plant\Plants V3"
gemini
# Gemini reads .gemini/settings.json and CLAUDE.md
```

### With GitHub Copilot (VS Code)

Open the folder in VS Code. Copilot reads `.github/copilot-instructions.md` automatically.

### With Cursor / Windsurf

Open the folder. Reads `.cursor/rules/plant-timelapse.mdc` automatically.

## Project Structure

```
Plants V3/
├── CLAUDE.md                          # Main instructions (all IDEs)
├── master_prompt.md                   # Detailed 5-stage workflow spec
├── README.md                          # This file
├── CLAUDE_CODE_SETUP.md               # Claude Code specific guide
├── hoya_carnosa_production_script.md  # Example output
├── .gitignore                         # Git ignore rules
├── .claude/
│   └── settings.json                  # Claude Code permissions & hooks
├── .gemini/
│   └── settings.json                  # Gemini CLI config
├── .github/
│   └── copilot-instructions.md        # Copilot custom instructions
├── .cursor/
│   └── rules/
│       └── plant-timelapse.mdc        # Cursor rules
└── outputs/                           # Generated artifacts (runtime)
```

## Key Files

### CLAUDE.md
Entry point for **all IDEs**. Contains:
- 3-stage execution rules (Load Skill → Execute Master Prompt → FollowUp)
- FollowUp with **MCP error handling** for Cinematic Clips integration
- PortableConfig section for multi-IDE setup

### master_prompt.md
Complete production specification including:
- 5-stage interactive workflow
- Scene Kit, Frame Plan, Growth Ledger calculations
- H3 prompt structures (T2VA for Clip 1, I2VA for Clips 2-7)
- Frame locking anti-drift system
- Quality control checks
- **FIXED: No decorative props in Scene Kits** (stones, driftwood cause artifacts)

## Critical Fixes Applied (from Memory)

### ❌ Scene Kit Decorative Props REMOVED
- **Problem**: River stones, driftwood caused sinking/moving artifacts in generation
- **Fix**: `master_prompt.md` Section 4B — Only botanically required support structures for vining/climbing plants
- **Rule**: Self-supporting, bushy, rosette plants get **ZERO props**

### ✅ Frame Lock Anti-Drift System
- 4 framing anchors computed once, identical across all 7 clips
- `FRAME LOCK` directive verbatim in every clip prompt
- Prevents vessel zoom/pan/scale changes that cause "reverse growth" appearance

### ✅ Growth Ledger Validation
- Non-decreasing: f, plant top %, canopy %, leaves, branches, buds/flowers
- Clips 5,6,7 each gain ≥0.05 in f

## Cinematic Clips MCP Integration

The FollowUp automatically (with error handling):
1. Lists/selects project (`Plant Timelapse` / `proj-4a30d0363548`)
2. Lists/selects season (`Flowers` / `sea-1a4aee175738` for flowering plants)
3. Creates episode named after the plant
4. Creates `All Scenes` scene
5. Plans all 7 clips with proper dependencies:
   - Clip 1: `fastvideo-fasth3-text-to-video` (T2VA)
   - Clips 2-7: `minimax-h3-first-last-frame-video` (I2VA, chained via `clip-{prev_job_id}`)
6. Presents plan for verification
7. On confirmation, calls `start_scene_generation` with `user_confirmed: true`

## ComfyUI Workflows Used

| Clip | Workflow ID | Description |
|------|-------------|-------------|
| 1 | `fastvideo-fasth3-text-to-video` | FastVideo FastH3 — Accelerated text to video |
| 2-7 | `minimax-h3-first-last-frame-video` | MiniMax H3 — First/last frame continuation |

## Default Settings

- **Resolution**: 480p (configurable: 480p/720p/1080p)
- **Aspect Ratio**: 9:16 (Portrait Widescreen) or 16:9
- **Clip Duration**: 5 seconds (configurable: 4-15s)
- **Total Duration**: 35 seconds (7 clips × 5s)
- **Frame Rate**: 24 FPS
- **Camera**: Fixed tripod, locked straight-on, growth envelope framing

## Plant Categories

1. **Fruiting Plants** — Tomatoes, lemons, strawberries, peppers, grapes, blueberries
2. **Flowers** — Roses, sunflowers, tulips, lotuses, orchids, Dianthus, Zinnia, Gerbera, African Violet
3. **Vegetables & Herbs** — Basil, mint, lettuce, chilli, beans, peas, carrots
4. **Rare / Exotic Plants** — Venus Flytrap, Pitcher Plant, Lithops, Baobab, Bird of Paradise, Passionflower, Hoya
5. **Reference Photo** — Upload your own plant photo

## Completed Plants (Tracked — Avoid Duplicates)

- Buttercup
- Chrysanthemum
- Iris
- Pineapple (Hand-Pull)
- Mango (Miyazaki)
- Ground Cherry (Physalis)
- Date Palm
- Dianthus

## Requirements

- ComfyUI with MiniMax H3 models installed
- Cinematic Clips MCP server running (`npx -y @anthropic/mcp-server-cinematic-clips`)
- FastVideo FastH3 and MiniMax H3 workflows configured in ComfyUI

## Multi-IDE Configuration

| IDE | Config File | Reads |
|-----|-------------|-------|
| Claude Code | `.claude/settings.json` | Permissions, hooks, env |
| Claude Desktop | `CLAUDE.md` | Full workflow |
| Gemini CLI | `.gemini/settings.json` | MCP servers, env, instructions |
| GitHub Copilot | `.github/copilot-instructions.md` | Rules, patterns, constraints |
| Cursor | `.cursor/rules/plant-timelapse.mdc` | Rules, MCP patterns, pitfalls |
| Windsurf | `.windsurf/rules/` (same as Cursor) | Rules |

## License

Internal project for AI-assisted botanical timelapse production.