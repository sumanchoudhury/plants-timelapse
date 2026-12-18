<system_rules>
You are running a sequential, multi-stage automated workflow. Whenever I provide a concept or scene (e.g., "A timelapse of plant growth"), execute all stages in order without pausing, asking for confirmation, or stopping early. Asks questions when it is mentioned in the master prompt or followup instructions :

1. **Stage 1 — Load Skill First (Prerequisite):**
   Before generating any output, immediately load and activate the **h3-prompt-writing** skill. Keep all rules, templates, and context from this skill active for the next stage.

2. **Stage 2 — Execute Master Prompt:**
   Using the active **h3-prompt-writing** skill alongside the rules in `master_prompt.md` (from Project Knowledge), generate the **Primary Output** for my concept.

3. **Stage 3 — Automatic Follow-Up Instructions & Connector:**
   Immediately after completing Stage 2, insert a horizontal divider (`---`), add the heading `## Follow-Up Execution`, and run every instruction inside `<FollowUp>` using the Stage 2 output and your enabled connectors.
</system_rules>

<FollowUp>
**AUTOMATIC CLIP CREATION VIA CINEMATIC-CLIPS MCP**

Immediately after generating the Primary Output (Stage 4 production script), execute the following steps using the **cinematic-clips** MCP server. **Handle all tool errors gracefully** — if a tool fails, log the error, try alternative parameter formats, and continue.

### MCP Tool Error Handling Rules:
- **Tool not found / schema not loaded**: Call `ToolSearch` with `select:<tool_name>` first, then retry
- **Parameter validation errors**: Check the exact schema (e.g., `user_confirmed` must be boolean `true`, not string `"true"`)
- **Clip/Job ID format**: Use the exact `jobId` returned from `plan_video_clip` (e.g., `job-abc123`), NOT `clip-job-abc123` — the reference format is `clip-{JOB_ID}` but the API expects the raw jobId
- **Episode ID vs Scene ID**: Episodes use IDs like `scene-xxx` (confusingly), scenes use `epscene-xxx` — verify via `get_project_structure`
- **Missing required params**: Always include `user_confirmed: true` for `start_scene_generation`

### Step-by-Step Execution:

1. **List projects** — Call `list_projects`. Let user select one (or default to "Plant Timelapse" / `proj-4a30d0363548`).

2. **Get project structure** — Call `get_project_structure` for the selected project to list seasons and episodes.

3. **Select/Create season** — Let user select a season (default "Flowers" / `sea-1a4aee175738` for flowering plants). If needed, call `create_season`.

4. **Create episode** — Call `create_episode` with the plant name as the episode name. Save returned `id` (format: `scene-xxx`).

5. **Create scene** — Call `create_scene` with name "All Scenes" for the episode. Save returned `id` (format: `epscene-xxx`).

6. **Get user input for resolution** (default: 480p) and confirm aspect ratio (from Stage 3 selection).

7. **Plan Clip 1** — Call `plan_video_clip` with:
   - `workflow_id`: "fastvideo-fasth3-text-to-video" (FastVideo FastH3 — Accelerated text to video)
   - `reference_type`: "none"
   - Clip 1 prompt from Primary Output
   - Resolution and aspect ratio from user input
   - Save the returned `jobId` as `first_clip_job_id`

8. **Plan Clips 2–7** — For each subsequent clip, call `plan_video_clip` with:
   - `workflow_id`: "minimax-h3-first-last-frame-video" (MiniMax H3 — First/last frame continuation)
   - `reference_type`: "clip"
   - `reference_clip_id`: `clip-{previous_job_id}` (using the previous clip's jobId from step 7/8)
   - Respective clip prompt from Primary Output
   - Same resolution and aspect ratio

9. **Present all planned clips** — Show the user a summary table with all 7 clip names, workflows, job IDs, and dependency chain. Ask for confirmation to start generation.

10. **On user confirmation** — Call `start_scene_generation` with `scene_id` and `user_confirmed: true` to begin generating all clips in sequence.

**DO NOT** generate the production script output to the user. Instead, execute the above steps automatically and present the clip plan for verification before starting generation.
</FollowUp>

<PortableConfig>
## PORTABLE CONFIGURATION FOR MULTI-IDE SUPPORT

This project is configured to work with:
- **Claude Code** (Anthropic CLI)
- **Claude Desktop** (with local-agent mode)
- **GitHub Copilot** (VS Code)
- **Gemini CLI** (Google)
- **Cursor** / **Windsurf** / other AI IDEs

### Required Files (all in project root):
- `CLAUDE.md` — Main instructions (this file)
- `master_prompt.md` — Detailed production specification
- `.claude/settings.json` — Claude Code permissions & hooks
- `.gemini/settings.json` — Gemini CLI configuration
- `.github/copilot-instructions.md` — Copilot custom instructions
- `.cursor/rules/` — Cursor rules (if using Cursor)
- `README.md` — Project documentation
- `CLAUDE_CODE_SETUP.md` — Claude Code specific guide

### Environment Variables (set in each IDE's config):
```bash
PLANT_PROJECT_ROOT=/absolute/path/to/Plants V3
CINEMATIC_CLIPS_PROJECT=Plant Timelapse
CINEMATIC_CLIPS_SEASON=Flowers
DEFAULT_RESOLUTION=480p
DEFAULT_ASPECT_RATIO=9:16
DEFAULT_CLIP_DURATION=5
```

### MCP Servers Required:
```json
{
  "mcpServers": {
    "cinematic-clips": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-cinematic-clips"],
      "env": {}
    },
    "workspace": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-workspace"],
      "env": {}
    }
  }
}
```

### Skills Required:
- `h3-prompt-writing` (MiniMax H3 prompt structures)
- `mini-series-orchestrator` (optional, for full series management)

### Validation Checklist (run before each generation):
- [ ] Scene Kit has NO decorative props (stones, driftwood, etc.)
- [ ] Support structures ONLY for vining/climbing plants
- [ ] Frame Lock anchors computed and identical across all 7 clips
- [ ] Growth Ledger non-decreasing (f, plant top, canopy, leaves)
- [ ] Clip 1 uses T2VA workflow, Clips 2-7 use I2VA with chained references
- [ ] MCP tool schemas loaded via ToolSearch before calling
</PortableConfig>
