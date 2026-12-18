# Plant Timelapse Generation Template — Continuity-Enforced (Permanent Fixes Applied)

**Purpose:** Prevent common errors (starting from grown plant, frame drift, identity breaks, inconsistent growth, overgrowth in early clips, reverse growth) across ALL plant generations.

---

## MANDATORY RULES FOR EVERY GENERATION

### 1. Clip 1 — ALWAYS STARTS FROM EMPTY VESSEL (ABSOLUTE GROWTH CAP: f=0.02)
- **No exceptions:** The first frame shows ONLY the vessel, soil, background, lighting. No plant, no seed, no sprout.
- **Beat 0.0–0.8s:** Establish empty scene with full Scene Lock + Frame Plan + FRAME LOCK directive
- **Beat 0.8–2.3s:** Hand enters, places **exactly one seed** at center, covers lightly, firms soil, hand leaves
- **Beat 2.3–3.8s:** Watering can spout enters, gentle pour, spout leaves
- **Beat 3.8–4.4s:** All transient objects gone, soil settles — **STILL NO PLANT**
- **Beat 4.4–5.0s:** Accelerated time-lapse begins ONLY at central seed point → **radicle tip or tiny mound ONLY (1-2 pixels max)** — NOT a visible green sprout, NOT cotyledons, NOT leaves
- **Final frame:** f=0.02, plant top at soil line, 0 leaves, 0 nodes, 0 buds/flowers
- **ABSOLUTE GROWTH CAP:** Clip 1 growth is CAPPED at f=0.02. The model MUST STOP at microscopic radicle. **NEGATIVE CONSTRAINTS FOR CLIP 1:** cotyledons, true leaves, green leaves, stem elongation, branching, buds, flowers, multiple plants, volunteer seedlings, rim growth, any plant height >2 pixels above soil.

### 2. Clips 2–7 — CHAIN FROM PREVIOUS FINAL FRAME ONLY (PER-CLIP GROWTH CAPS)
- **Workflow:** MiniMax H3 I2VA (Previous Final Frame + Text-to-Video)
- **Starting image:** The EXACT final frame of the immediately preceding clip — **AUTHORITATIVE TRUTH**
- **First frame description:** "exactly the actual final frame of Clip N: [specific state with exact counts]"
- **Carry-forward list:** Explicitly list every existing structure (leaves, nodes, buds, flowers) that must persist
- **Growth rule:** Existing structures STAY, KEEP POSITION, only ENLARGE/UNFOLD. Plant outline ONLY EXPANDS.
- **PER-CLIP GROWTH CAPS (NON-NEGOTIABLE):**
  - Clip 2: f=0.08 — Cotyledons ONLY (2 leaves, 1 node). NO true leaves, NO 3rd node, NO branching, NO buds
  - Clip 3: f=0.22 — First true leaves ONLY (4 leaves total, 3 nodes). NO 3rd+ leaf pairs, NO 4th+ nodes, NO branching, NO buds
  - Clip 4: f=0.45 — Vegetative + first branches ONLY (8 leaves, 6 nodes, 2 side branches). NO buds, NO flowers, NO 9th+ leaves, NO 7th+ nodes
  - Clip 5: f=0.70 — Tight buds ONLY (14 leaves, 10 nodes, 5 tight bud clusters). NO open flowers, NO 15th+ leaves, NO 11th+ nodes, NO 6th+ bud clusters
  - Clip 6: f=0.88 — Panicles blooming ONLY (~12 open flowers across 5 EXISTING panicles, 18 leaves, 14 nodes). NO new panicles, NO 19th+ leaves, NO 15th+ nodes, NO 6th+ bud clusters
  - Clip 7: f=1.00 — Full bloom FINAL (~20 open flowers across 5 EXISTING panicles, 22 leaves, 18 nodes). NO new panicles, NO new stems, NO 23rd+ leaves, NO 19th+ nodes
- **NEGATIVE CONSTRAINTS PER CLIP:** Each clip prompt MUST include a `NEGATIVE CONSTRAINTS` section listing what MUST NOT appear in that clip (see templates below).

### 3. FRAME ANCHORS — IDENTICAL IN ALL 7 CLIPS (PIXEL-LEVEL INVARIANTS — ABSOLUTE)
Compute ONCE per project using Frame Plan (Section 4C of master_prompt.md):
```
A_vessel_base = 8%                          (vessel base from bottom)
A_vessel_h = v%                              (vessel height % of frame) 
A_soil_line = (8 + v)%                       (soil line from bottom)
A_mature_top = (8 + v × (1 + k))% ≤ 88%      (mature plant top from bottom)
```
**Include these exact four numbers in EVERY clip prompt's integrated_multimodal_description.**

### 4. FRAME LOCK DIRECTIVE — VERBATIM IN EVERY CLIP (ABSOLUTE PIXEL LOCK)
```
FRAME LOCK (ABSOLUTE): The camera is mechanically locked. 
Vessel base PIXEL POSITION FIXED. 
Vessel height in PIXELS FIXED. 
Soil line PIXEL POSITION FIXED. 
Mature top PIXEL POSITION FIXED. 
The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. 
The growth envelope was pre-sized for the mature plant. 
Vessel MUST occupy exactly the same pixel coordinates in every frame of every clip — IDENTICAL to Clip 1.
Any framing change is an error.
```

### 5. IDENTITY & CONTINUITY LOCK — IN EVERY CLIP 2–7 (AUTHORITATIVE STARTING IMAGE)
```
AUTHORITATIVE STARTING IMAGE: The supplied starting image (final frame of Clip N) is ABSOLUTE TRUTH. 
Continue EXACTLY ONE [species] plant from the single central root point. 
NO second plant, NO reset, NO replacement, NO duplicate.
Identity and continuity lock: Starting image absolute. Preserve exact single root point at pixel centre. 
All existing structures stay, keep position, only enlarge/unfold. 
No duplicate plant is created. 
No volunteer seedlings. No rim growth. No new stems from soil surface.
```

### 6. GROWTH LEDGER — NON-DECREASING (Validate Before Generation)
| Clip | f | Plant Top % | Canopy % | Leaves | Nodes | Buds/Flowers |
|------|---|-------------|----------|--------|-------|--------------|
| 1 | 0.02 | soil line | 0% | 0 | 0 | 0 |
| 2 | 0.08 | soil + 0.08×k×v | ~5% | 2 | 1 | 0 |
| 3 | 0.22 | soil + 0.22×k×v | ~15% | 4 | 3 | 0 |
| 4 | 0.45 | soil + 0.45×k×v | ~35% | 8 | 6 | 0 |
| 5 | 0.70 | soil + 0.70×k×v | ~55% | 14 | 10 | 5 buds (tight) |
| 6 | 0.88 | soil + 0.88×k×v | ~75% | 18 | 14 | ~12 flowers |
| 7 | 1.00 | mature top | ~70-85% | 22 | 18 | 20 flowers |

**Validation:** f, plant top, canopy, leaves, nodes, buds/flowers NEVER decrease. Clips 5,6,7 each gain ≥0.05 in f.

### 7. SCENE KIT — FIXED ACROSS ALL CLIPS
- Vessel, medium, surface, background, light direction, camera position: **IDENTICAL**
- Support structure: **ONLY for vining/climbing plants** (beans, peas, grapes, hoya, passionflower, morning glory, clematis, jasmine, mandevilla). Self-supporting and bushy plants get NO support.
- No decorative props (stones, driftwood, etc.)

### 8. PROMPT STRUCTURE — H3 FORMAT (Sections in Order)
1. `integrated_multimodal_description` (with Scene Lock, Frame Plan, Frame Lock, Identity Lock, timed beats, final frame, NEGATIVE CONSTRAINTS)
2. `overall_soundscape` (clip-specific, tied to on-screen action)
3. `non_diegetic_music: None`

### 9. SEED FOR REPRODUCIBILITY
Use fixed seeds per clip for consistent regeneration:
- Clip 1: 71101
- Clip 2: 71102
- Clip 3: 71103
- Clip 4: 71104
- Clip 5: 71105
- Clip 6: 71106
- Clip 7: 71107

---

## GENERATION CHECKLIST (Run Before Every start_scene_generation)

- [ ] Clip 1 prompt: empty vessel → seed → water → **radicle ONLY (f=0.02)**, includes NEGATIVE CONSTRAINTS forbidding cotyledons/leaves/buds/flowers
- [ ] Each Clip 2-7 has explicit GROWTH CAP (f value) and NEGATIVE CONSTRAINTS for that stage
- [ ] All 7 clips use identical Frame Plan anchors (A_vessel_base, A_vessel_h, A_soil_line, A_mature_top)
- [ ] FRAME LOCK directive appears verbatim in all 7 clips WITH absolute pixel lock language
- [ ] AUTHORITATIVE STARTING IMAGE + Identity/Continuity lock appears in Clips 2–7
- [ ] Growth Ledger values are non-decreasing across all clips
- [ ] Scene Kit elements (vessel, medium, surface, background, light, camera) identical in all clips
- [ ] Support structure ONLY if plant is vining/climbing
- [ ] No decorative props in Scene Kit
- [ ] Clips 2–7 reference previous clip's jobId as `reference_clip_id`
- [ ] Resolution and aspect ratio consistent across all clips
- [ ] Fixed seeds assigned (71101–71107)

---

## TEMPLATE PROMPT STRUCTURES (Copy & Adapt — INCLUDES PERMANENT FIXES)

### Clip 1 (T2VA) — Seed Planting — GROWTH CAP f=0.02
```
integrated_multimodal_description:
Shot: one continuous locked-off [aspect ratio] shot, photorealistic botanical documentary time-lapse.
ABSOLUTE GROWTH CAP FOR CLIP 1: Growth CAPPED at f=0.02 (radicle only). NOTHING ELSE GROWS. No cotyledons, no true leaves, no stem elongation beyond radicle, no green leaves, no branching, no buds, no flowers. The model MUST STOP at microscopic radicle.
Scene Lock (Full): [vessel, medium, surface, background, light, camera, NO support unless vining].
Frame anchors (IMMUTABLE PIXEL CONSTANTS): vessel base 8%, vessel height v%, soil line (8+v)%, mature top (8+v(1+k))%.
BEAT 0.0–0.8s (EMPTY): ONLY vessel + flat moist soil. No seed, no plant, no hand, no green, no texture break.
BEAT 0.8–2.3s (SEED): Hand enters lower right, places ONE seed at centre, covers lightly (~3mm), firms, exits. Soil flat.
BEAT 2.3–3.8s (WATER): Spout enters left, gentle pour on centre, exits. Wet soil glistens, flat, NO GREEN.
BEAT 3.8–4.4s (SETTLE): All gone. Clean wet soil only. NO PLANT.
BEAT 4.4–5.0s (RADICLE ONLY): Time-lapse at centre. FINAL FRAME: barely visible pale radicle tip (1-2 pixels) or minute mound. NOT a sprout, NOT cotyledons, NOT leaves, NOT stem. REST of soil flat and empty.
Final frame: f=0.02. Plant top at soil line (8+v)%. Canopy 0%. 0 leaves, 0 nodes, 0 buds, 0 flowers. ONE microscopic radicle at dead centre. NO other plant material.
FRAME LOCK (ABSOLUTE): Camera mechanically locked. Vessel base pixel position FIXED. Vessel height in pixels FIXED. Soil line pixel position FIXED. Mature top pixel position FIXED. NO zoom, NO pan, NO tilt, NO reframe, NO exposure adjustment. Vessel MUST occupy exactly the same pixel coordinates in every frame of every clip.
NEGATIVE CONSTRAINTS (MUST NOT APPEAR IN CLIP 1): cotyledons, true leaves, green leaves, stem elongation, branching, buds, flowers, multiple plants, volunteer seedlings, rim growth, any plant height >2 pixels above soil.

overall_soundscape:
[clip-specific beat-by-beat soundscape]

non_diegetic_music:
None
```

### Clips 2–7 (I2VA) — Continuation — PER-CLIP GROWTH CAPS
```
integrated_multimodal_description:
Shot: one continuous locked-off [aspect ratio] shot, photorealistic botanical documentary time-lapse.
ABSOLUTE GROWTH CAP FOR CLIP N: Growth CAPPED at f=[X.XX] ([stage name] ONLY). [List what is FORBIDDEN for this clip]. Model MUST STOP at [exact final frame specs for this clip].
AUTHORITATIVE STARTING IMAGE: The supplied starting image (final frame of Clip N-1, job-[jobId]) is ABSOLUTE TRUTH. Continue EXACTLY ONE [species] from the single central root point. NO second plant, NO reset, NO replacement.
Identity and continuity lock: Starting image absolute. Preserve exact single root point at pixel centre. All existing structures ([exact carry-forward list with counts]) stay, keep position, only enlarge/unfold.
Scene Lock (Compact): [same vessel, medium, surface, background, light, camera, NO support unless vining].
Frame anchors (IMMUTABLE PIXEL CONSTANTS - IDENTICAL TO CLIP 1): Vessel base 8% from bottom. Vessel height v% of frame. Soil line (8+v)%. Mature plant top (8+v(1+k))%. Vessel pixel coordinates IDENTICAL to Clip 1.
First frame: Exact final frame of Clip N-1 — [specific state with exact counts]. Already present: [carry-forward list]. All of it stays.
0.0–0.5s: Hold start, gentle growth ONLY at existing meristems.
0.5–3.5s: [Main growth action for THIS clip's cap — specific new structures from ledger], existing structures preserved.
3.5–4.4s: [Secondary action — unfurling, sway, swelling], no position changes.
4.4–5.0s: Sharp calm pose. Final frame = sole reference for Clip N+1.
Final frame: f=[X.XX]. Plant top [calculated]%. Canopy [calculated]% vessel width. [Exact counts for this clip]. ONE plant, ONE root point. Vessel pixel coordinates UNCHANGED from Clip 1.
FRAME LOCK (ABSOLUTE): Vessel base pixel position FIXED. Vessel height in pixels FIXED. Soil line pixel position FIXED. Mature top pixel position FIXED. NO zoom, NO pan, NO tilt, NO reframe, NO exposure adjustment. Vessel MUST occupy exactly the same pixel coordinates as Clip 1.
NEGATIVE CONSTRAINTS (MUST NOT APPEAR IN CLIP N): [forbidden elements for this clip's growth cap — e.g., for Clip 2: true leaves, 3rd node, stem beyond cotyledon height, branching, buds, flowers, second plant, vessel position change, vessel size change]

overall_soundscape:
[clip-specific]

non_diegetic_music:
None
```

---

## PER-CLIP NEGATIVE CONSTRAINTS QUICK REFERENCE

| Clip | Growth Cap | NEGATIVE CONSTRAINTS (must not appear) |
|------|------------|----------------------------------------|
| 1 | f=0.02 | cotyledons, true leaves, green leaves, stem elongation, branching, buds, flowers, multiple plants, volunteer seedlings, rim growth, plant >2px above soil |
| 2 | f=0.08 | true leaves, 3rd+ node, stem beyond cotyledon height, branching, buds, flowers, second plant, vessel position/size change |
| 3 | f=0.22 | 3rd+ leaf pairs, 4th+ nodes, branching, buds, flowers, vessel position/size change |
| 4 | f=0.45 | buds, flowers, 9th+ leaves, 7th+ nodes, 3rd+ branches, vessel position/size change |
| 5 | f=0.70 | open flowers, 15th+ leaves, 11th+ nodes, 6th+ bud clusters, vessel position/size change |
| 6 | f=0.88 | new panicles, 19th+ leaves, 15th+ nodes, 6th+ bud clusters, vessel position/size change |
| 7 | f=1.00 | new panicles, new stems, 23rd+ leaves, 19th+ nodes, vessel position/size change |

---

## USAGE FOR NEW PLANTS

1. Compute Frame Plan (v, k, anchors) for the species
2. Build Growth Ledger (adjust f values if species-specific — but KEEP per-clip caps)
3. Define Scene Kit (vessel, medium, surface, background, light, support if vining)
4. Generate 7 prompts using templates above — **INCLUDE NEGATIVE CONSTRAINTS IN EVERY CLIP**
5. Plan clips via MCP with correct workflow IDs and chained reference_clip_id
6. Run Generation Checklist
7. Call `start_scene_generation` with `user_confirmed: true`

**This template PERMANENTLY prevents:**
- ❌ Starting from grown plant (Clip 1 empty vessel enforcement)
- ❌ Frame drift/zoom/pan between clips (ABSOLUTE PIXEL LOCK)
- ❌ Plant identity changes (AUTHORITATIVE STARTING IMAGE)
- ❌ Structures appearing/disappearing (CARRY-FORWARD LISTS)
- ❌ Reverse growth/shrinking (NON-DECREASING LEDGER + PIXEL LOCK)
- ❌ Overgrowth in early clips (PER-CLIP GROWTH CAPS + NEGATIVE CONSTRAINTS)
- ❌ Inconsistent Scene Kit (IDENTICAL KIT CHECKLIST)
- ❌ Missing Frame Lock anchors (IMMUTABLE PIXEL CONSTANTS IN EVERY CLIP)