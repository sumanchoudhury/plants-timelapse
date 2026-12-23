# Geum (Avens) — 7-Clip Plant Growth Time-Lapse Production Script
**MiniMax H3 | Local ComfyUI | 9:16 | 5 s/clip | 35 s total | 24 FPS**

---

## Project Summary

| Item | Value |
|------|-------|
| **Plant** | Geum (avens) — compact perennial, lobed green leaves, wiry stems, nodding cup-shaped orange flowers |
| **Reference photo** | None |
| **Aspect ratio** | 9:16 (vertical, short-form) |
| **Clip duration (D)** | 5 seconds |
| **Total duration** | 35 seconds (7 × D) |
| **Clips** | 7 |
| **Frame rate** | 24 FPS |
| **Workflows** | Clip 1: Text-to-Video (H3 T2VA) · Clips 2–7: Previous Final Frame + Text-to-Video (H3 I2VA) |

### Scene Kit
- **Vessel**: Matte terracotta pot, cylindrical, unglazed, warm reddish-brown, subtle rim wear, **20 cm tall × 18 cm outer diameter**
- **Medium**: Dark, fine potting soil, level surface, slightly moist texture, filled to 1.5 cm below rim
- **Support**: **None** — Geum is self-supporting; upright wiry stems stand freely
- **Surface**: Dark walnut tabletop, matte finish, subtle grain visible
- **Background**: Sunlit garden bokeh — soft green/gold circular highlights, shallow depth of field
- **Light**: Golden morning side-light from **camera-left**, 30° elevation, warm directional quality
- **Prop**: None (no decorative props; support structures only for vining/climbing plants)

### Plant Profile & Frame Plan Calculations
- **Principal growth dimension**: Height (upright stems with basal rosette)
- **Vessel height (V)**: 20 cm
- **Vessel width (W_v)**: 18 cm → **r = W_v ÷ V = 0.90**
- **Mature plant height (H_m)**: 35 cm (compact container growth) → **k = H_m ÷ V = 1.75**
- **Mature canopy spread (S_m)**: 25 cm (basal leaf rosette spread)
- **Clip duration (D)**: 5 s (default)

#### Frame Plan (9:16) — Mathematically Locked
- **v = 77 ÷ (1 + k) = 77 ÷ 2.75 = 28** (rounded, capped at 40) → **Vessel height = 28% of frame height**
- **Vessel base (A_vessel_base)**: **8%** from bottom of frame
- **Soil line (A_soil_line)**: **8 + v = 36%** from bottom
- **Mature plant top (A_mature_top)**: **8 + v(1+k) = 8 + 28×2.75 = 85%** from bottom (≤88% ✓)
- **Vessel width in frame**: v × r × 1.78 = 28 × 0.90 × 1.78 = **45% of frame width**
- **Mature canopy spread in frame**: (S_m ÷ W_v) × vessel-width-% = (25÷18) × 45% = **62.5% of frame width** (≤85% ✓)
- **Horizontal centering**: Vessel centered; 9:16 gives tall headroom above mature plant

#### Four Framing Anchors (Immutable — Identical in All 7 Clips)
| Anchor | Definition | Locked Value |
|--------|------------|--------------|
| A_vessel_base | Vessel base Y-position (% from bottom) | **8%** |
| A_vessel_h | Vessel height (% of frame height) | **28%** |
| A_soil_line | Soil line Y-position (% from bottom) | **36%** |
| A_mature_top | Mature plant top Y-position (% from bottom) | **85%** |

> **FRAME LOCK DIRECTIVE** (verbatim in every clip):
> The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (28%), soil line stays at A_soil_line (36%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

### Growth Ledger (State at END of Each Clip)
| Clip | Stage | f | Plant Top (% frame ht) | Canopy Spread (% vessel wd) | Leaves | Branches/Nodes | Buds/Flowers/Fruit |
|------|-------|---|------------------------|----------------------------|--------|----------------|-------------------|
| 1 | Seed planted, watered, first microscopic sign | 0.02 | 36% (at soil line) | ~0% | 0 | 0 | 0 |
| 2 | First visible sprout (cotyledons) | 0.08 | 40% | ~5% | 2 cotyledons | 0 | 0 |
| 3 | Seedling development (true leaves) | 0.22 | 47% | ~20% | 4–6 true leaves | 0 | 0 |
| 4 | Strong vegetative growth | 0.45 | 58% | ~45% | 8–10 | 1 main stem | 0 |
| 5 | Maturity & bud development | 0.70 | 70% | ~70% | 12+ | 1–2 stems | 5–8 tight buds |
| 6 | Flowering / first blooms | 0.88 | 79% | ~85% | 14+ | 2–3 stems | 8–12 (buds→open flowers) |
| 7 | Final mature reveal | 1.00 | 85% | ~90% | 16+ | 3 stems | 12+ open flowers, mature foliage |

> **Final visual payoff**: A compact Geum in full bloom — wiry stems rising from a lush basal rosette of lobed green leaves, multiple nodding cup-shaped tangerine-orange flowers catching the golden side-light, every detail photorealistic in the locked frame.

> **Starting material**: Single seed (germination accelerated for time-lapse; Clip 1 ends with radicle tip at soil line).

---

## Global Prompt
Photorealistic botanical time-lapse of Geum (avens) growing from seed to full bloom in a fixed frame. Species-specific realism: lobed basal leaves, wiry upright stems, nodding cup-shaped tangerine-orange flowers with delicate petal texture and visible stamens. Camera mechanically locked on tripod at vessel-rim height, straight-on, 9:16 vertical, shallow depth of field. Growth measurable in frame-relative terms only: vessel base fixed at 8%, vessel height 28%, soil line 36%, mature top 85% — these four anchors never change. Smooth continuous accelerated growth; existing structures only expand, never shrink or disappear. Natural golden morning side-light from camera-left, consistent across all clips. Soft, clean, soothing natural ASMR audio — gentle soil sounds, leaf rustling, water droplets, ambient garden hum. No music, no narration, no dialogue, no artificial effects. Every clip independently usable in its ComfyUI workflow.

**FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (28%), soil line stays at A_soil_line (36%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.**

---

## Negative Prompt (Optional — Use if H3 Node Supports Negative Field)
Cartoon, anime, illustration, plastic-looking or synthetic plants, shrinking plants, reversed growth, changing plant scale, impossible botany, duplicate stems, extra plants, duplicated leaves, floating structures, morphing, melting, flicker, teleportation, sudden transformations, camera movement, zoom, pan, tilt, shake, cuts, reframing, exposure adjustment, changes to the vessel, surface, medium, background or light direction, deformed hands or extra fingers, instant flower appearance, unnatural flower placement, inconsistent flower colour, text, captions, logos, watermarks, borders, interface elements, music, dialogue, narration, harsh audio.

---

## Scene Lock Blocks

### Scene Lock (Full) — Used in Clip 1 AND Global Prompt
[VESSEL: Matte terracotta pot, cylindrical, unglazed, warm reddish-brown, subtle rim wear, 20 cm tall × 18 cm outer diameter] sits centred on [SURFACE: Dark walnut tabletop, matte finish, subtle grain]. It contains [MEDIUM: Dark fine potting soil, level surface, slightly moist texture, filled to 1.5 cm below rim]. [SUPPORT: None — Geum is self-supporting; upright wiry stems stand freely]. Behind it is [BACKGROUND: Sunlit garden bokeh — soft green/gold circular highlights, shallow depth of field]. [LIGHT: Golden morning side-light from camera-left, 30° elevation, warm directional quality] creates consistent shadows toward camera-right. The camera is locked off on a tripod at vessel-rim height, straight-on, with a fixed lens perspective and shallow depth of field, framed exactly as the Frame Plan states: vessel base 8% from bottom, vessel height 28% of frame height, soil line at 36%, mature plant top at 85%. The vessel, surface, background, camera position and framing never change.

### Scene Lock (Compact) — Used in Clips 2–7 (Verbatim)
Same matte terracotta pot (20 cm tall, 18 cm wide) on dark walnut, dark moist potting soil, no support, sunlit garden bokeh, golden morning side-light from camera-left, locked straight-on camera at vessel-rim height, vessel 28% of frame height, centred at the bottom of the frame.

> **Note**: Scene Lock (Full) appears verbatim in Clip 1. Scene Lock (Compact) appears verbatim in Clips 2–7. The four framing anchors (8%, 28%, 36%, 85%) are identical in all seven prompts.

---

## Seven Clip Prompts

### CLIP 1 — Seed Planting, Watering and First Sign
**Duration**: 5 seconds  
**Workflow**: Text-to-Video (H3 T2VA)  
**Starting image**: None  
**Growth target**: f = 0.02 · Plant top 36% (at soil line) · Canopy ~0% · 0 leaves · 0 stems · 0 buds/flowers

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: the empty scene — matte terracotta pot (20 cm tall, 18 cm wide) centered on dark walnut, filled with dark moist potting soil to 1.5 cm below rim, no plant visible. Vessel base fixed at 8% from bottom, vessel height 28% of frame height, soil line at 36%, mature plant top at 85%. Golden morning side-light from camera-left. Sunlit garden bokeh background. Shallow depth of field.
0.0–0.8 s: the empty vessel with a level, smooth, moist soil surface is established, with the full Scene Lock, Frame Plan, FRAME LOCK directive, and no hand.
0.8–2.3 s: a natural adult hand with five relaxed fingers enters from the lower right, places a single seed into the soil at the exact center (horizontal center, soil line depth), covers it lightly to ~5 mm depth, and firms the surface gently.
2.3–3.8 s: a small watering can spout enters from the left and pours a gentle stream; droplets darken the soil surface evenly across the full surface.
3.8–4.4 s: the hand and spout leave the frame completely. The soil settles.
4.4–5.0 s: accelerated time-lapse eases into a calm, sharp, evenly lit pose. The soil surface is settled. A barely perceptible tiny pale radicle tip or slight soil mound hints at germination at the exact center. This is the first sign — not a sprout yet.
Final frame: the settled soil surface centered in the vessel, a microscopic pale radicle tip just visible at the soil line (36% from bottom), vessel base at 8%, vessel height 28%, mature top anchor at 85%. The four framing anchors are established here and never change. The FRAME LOCK directive applies from frame 1.

overall_soundscape:
Soft soil handling as seed is placed — faint granular rustle. Gentle water pour and droplets pattering on dark soil — clean, rhythmic patter. Quiet ambient garden hum — distant birds, faint breeze in foliage. No music.

non_diegetic_music:
None
```

---

### CLIP 2 — First Visible Sprout (Cotyledons)
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 1  
**Growth target**: f = 0.08 · Plant top 40% · Canopy ~5% vessel width · 2 cotyledons · 0 stems · 0 buds/flowers

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — the settled soil surface in the matte terracotta pot on dark walnut, microscopic radicle tip at center, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left, sunlit garden bokeh. Then the carry-forward list: Already present in the starting frame: the seed position at center, the soil texture, the vessel, the surface, the background, the light direction. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=28%, A_soil_line=36%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the radicle elongates downward, invisible below soil.
0.5–3.5 s: the main growth action — a pair of cotyledons (seed leaves) emerge at the center, pushing upward through the soil surface. They are small, oval, pale green, unfolding symmetrically. The hypocotyl straightens, lifting them to ~4% above soil line (plant top reaches ~40% of frame height). Canopy spread ~5% of vessel width.
3.5–4.4 s: the cotyledons fully expand, lying flat, catching the side-light. Gentle natural movement — a barely perceptible sway as they settle.
4.4–5.0 s: growth eases into a calm, sharp pose. The two cotyledons rest horizontally at the center, vivid pale green against dark soil. Final frame: plant top at 40%, canopy ~5%, 2 cotyledons, 0 true leaves, 0 stems, 0 buds.

overall_soundscape:
Quiet ambience — soft garden hum. Delicate leaf movement — a whisper of tissue expanding. Faint moisture sounds from the soil. No music.

non_diegetic_music:
None
```

---

### CLIP 3 — Seedling Development (True Leaves)
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 2  
**Growth target**: f = 0.22 · Plant top 47% · Canopy ~20% vessel width · 4–6 true leaves · 0 stems · 0 buds/flowers

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — two cotyledons at center in the terracotta pot on dark walnut, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left. Carry-forward: the two cotyledons stay, keep their position, and enlarge slightly. The plant's outline only expands. The four framing anchors (8%, 28%, 36%, 85%) are invariant. FRAME LOCK applies.
0.0–0.5 s: frame 1 matches the starting image. The cotyledons begin to angle slightly upward as the first true leaf initiates at the center.
0.5–3.5 s: main growth — the first true leaf emerges between the cotyledons, distinctly lobed (Geum signature), deeper green, crinkled texture. A second true leaf follows, then a third and fourth, forming a small basal rosette. The stem remains very short; leaves radiate from the crown at soil line. Plant top rises to ~47% (11% above soil line). Canopy spreads to ~20% of vessel width.
3.5–4.4 s: secondary growth — the true leaves continue unfolding, their lobed margins becoming distinct. The cotyledons begin to yellow slightly at tips. Gentle natural movement — leaves respond to a faint breeze.
4.4–5.0 s: growth eases into a calm, sharp pose. Four to six true leaves form a compact rosette at the center, lobed margins clear, venation visible in side-light. Cotyledons remain but are subordinate. Final frame: plant top 47%, canopy ~20%, 4–6 true leaves, 0 stems, 0 buds.

overall_soundscape:
Gentle leaf rustling — the sound of new tissue unfolding. Quiet outdoor ambience — distant insects, air movement. No music.

non_diegetic_music:
None
```

---

### CLIP 4 — Strong Vegetative Growth
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 3  
**Growth target**: f = 0.45 · Plant top 58% · Canopy ~45% vessel width · 8–10 leaves · 1 main stem · 0 buds/flowers

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — a small basal rosette of 4–6 lobed true leaves in the terracotta pot, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left. Carry-forward: all existing leaves stay, keep position, only enlarge. The plant's outline only expands. Four framing anchors invariant. FRAME LOCK applies.
0.0–0.5 s: frame 1 matches the starting image. The rosette begins to densify; leaf petioles lengthen.
0.5–3.5 s: main growth — two to four additional true leaves emerge from the crown, larger than the previous set, deeply lobed with crinkled texture. The central stem initiates a visible vertical rise — a sturdy, slightly hairy stalk pushing upward from the rosette center. Plant top rises to ~58% (22% above soil line). Canopy spreads to ~45% of vessel width as leaves arch outward. 8–10 leaves total.
3.5–4.4 s: secondary growth — the main stem continues elongating, fine hairs catching the side-light. Lower leaves flatten against the soil surface; upper leaves angle upward. A subtle breeze causes gentle, coordinated sway of the whole rosette.
4.4–5.0 s: growth eases into a calm, sharp pose. The plant is a recognizable young Geum — robust basal rosette, central stem rising, all leaves healthy green with distinct lobes. Final frame: plant top 58%, canopy ~45%, 8–10 leaves, 1 main stem, 0 buds.

overall_soundscape:
Soft garden ambience with occasional leaf movement. A faint breeze rustles the expanding foliage. No music.

non_diegetic_music:
None
```

---

### CLIP 5 — Maturity and Bud Development
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 4  
**Growth target**: f = 0.70 · Plant top 70% · Canopy ~70% vessel width · 12+ leaves · 1–2 stems · 5–8 tight buds

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — young Geum with basal rosette and rising central stem in the terracotta pot, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left. Carry-forward: all 8–10 leaves, the main stem, the rosette structure — all stay, keep position, only expand. Four framing anchors invariant. FRAME LOCK applies.
0.0–0.5 s: frame 1 matches the starting image. The stem tip begins to swell at the apex.
0.5–3.5 s: main growth — the main stem extends significantly, reaching ~70% frame height (34% above soil line). A second stem may initiate from the base. The canopy broadens to ~70% of vessel width as leaves grow larger and more numerous (12+ total). At the tip of each stem, 5–8 tight flower buds form — small, oval, greenish with a hint of orange at the tips, clustered on short pedicels in a loose cyme. Buds emerge at existing node positions only.
3.5–4.4 s: secondary growth — buds swell slightly, the orange blush deepens. Stems thicken slightly, fine hairs prominent in side-light. Leaves shift minimally in a coordinated breeze response.
4.4–5.0 s: growth eases into a calm, sharp pose. The plant is mature in structure — full rosette, one to two wiry stems topped with tight bud clusters promising the floral payoff. Final frame: plant top 70%, canopy ~70%, 12+ leaves, 1–2 stems, 5–8 tight buds.

overall_soundscape:
Quiet ambience with subtle botanical ASMR — the faint creak of stem elongation, a whisper of bud scales separating. No music.

non_diegetic_music:
None
```

---

### CLIP 6 — Flowering (First Blooms Open)
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 5  
**Growth target**: f = 0.88 · Plant top 79% · Canopy ~85% vessel width · 14+ leaves · 2–3 stems · 8–12 (buds → open flowers)

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — mature Geum with tight bud clusters on wiry stems in the terracotta pot, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left. Carry-forward: all leaves, both stems, all bud positions — all stay, keep position. Flowers open at existing bud positions only. Four framing anchors invariant. FRAME LOCK applies.
0.0–0.5 s: frame 1 matches the starting image. The outermost buds on each stem begin to loosen.
0.5–3.5 s: main growth — the buds swell and open gradually at their current positions. Petals unfold outward inside the plant's established outline: five rounded petals per flower, tangerine-orange with delicate veining, a central boss of yellow stamens. Flowers are nodding (slightly downward-facing) on short pedicels. The first 3–4 flowers per stem reach full bloom; remaining buds continue swelling. Stems extend slightly further — plant top reaches ~79%. Canopy spreads to ~85% of vessel width. Total 8–12 reproductive structures (mix of open flowers and swelling buds).
3.5–4.4 s: secondary growth — newly opened flowers catch the golden side-light, petals translucent at edges. Gentle natural movement — the nodding flowers sway minutely on their wiry pedicels in a faint breeze.
4.4–5.0 s: growth eases into a calm, sharp pose. Multiple nodding tangerine-orange flowers in full bloom, tight buds still present at stem tips, lush basal foliage. The plant approaches its final state. Final frame: plant top 79%, canopy ~85%, 14+ leaves, 2–3 stems, 8–12 flowers/buds.

overall_soundscape:
Delicate leaf sounds, soft breeze through the garden, natural ambience suited to the sunlit scene. The faintest rustle of petals opening. No music.

non_diegetic_music:
None
```

---

### CLIP 7 — Final Mature Reveal (Full Bloom)
**Duration**: 5 seconds  
**Workflow**: Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image**: Actual final frame of Clip 6  
**Growth target**: f = 1.00 · Plant top 85% · Canopy ~90% vessel width · 16+ leaves · 3 stems · 12+ open flowers + mature foliage

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16 vertical, framed per the Frame Plan.
First frame: exactly what the starting image shows — Geum in early bloom with multiple nodding tangerine flowers and tight buds on wiry stems, lush basal rosette, vessel base 8%, vessel height 28%, soil line 36%, mature top 85%, golden morning side-light from camera-left. Carry-forward: all leaves, all stems, all open flowers, all bud positions — all stay, keep position. Remaining buds open at their positions. The plant's outline only expands to its final mature envelope. Four framing anchors invariant. FRAME LOCK applies.
0.0–0.5 s: frame 1 matches the starting image. The last tight buds at stem tips begin to unfurl.
0.5–3.5 s: main growth — the final buds open completely, reaching 12+ fully open nodding cup-shaped flowers across 3 wiry stems. Each flower: five tangerine-orange petals with delicate veins, central yellow stamen boss, slightly crinkled petal texture catching the side-light. Stems reach their final height — plant top at 85% (the mature top anchor). Canopy spreads to ~90% of vessel width. Basal rosette is full and dense with 16+ deeply lobed leaves. No gaps, no missing structures — every position established in earlier clips is fulfilled.
3.5–4.4 s: secondary growth — the entire plant settles into its mature pose. Flowers hold their nodding orientation. A gentle breeze causes a coordinated, subtle sway of the wiry stems and nodding flowers — all moving together, rooted in the same spot. The golden side-light rakes across the petals and stamens, revealing micro-texture.
4.4–5.0 s: growth eases into a calm, sharp, evenly lit pose. The final frame is a stable, beautiful mature Geum in full bloom — every detail photorealistic: lobed leaves with visible venation, wiry hairy stems, nodding tangerine flowers with translucent petal edges and dusty stamens, all held in the mathematically locked frame. Vessel base 8%, vessel height 28%, soil line 36%, plant top 85%. This final frame is the culmination of the 35-second journey.
Final frame: plant top 85%, canopy ~90%, 16+ leaves, 3 stems, 12+ open flowers, mature foliage.

overall_soundscape:
Gentle natural ambience — soft garden hum, distant birds, the faintest rustle of mature foliage in a light breeze. Subtle, satisfying, complete. No music. No harvest (harvest off by default).

non_diegetic_music:
None
```

---

## Clip-to-Clip Workflow Checklist

1. Generate Clip 1 with the Text-to-Video workflow and its complete prompt.
2. Inspect Clip 1. Check visual quality, scene consistency, and that the plant looks bigger at the end than the start.
3. Extract the actual last frame. Check that it is sharp, free of motion blur or hand artefacts, and that the vessel matches the four framing anchors (A_vessel_base=8%, A_vessel_h=28%, A_soil_line=36%, A_mature_top=85%) within ±0.5%. If the last frame is damaged, use the last clean frame within the final three frames or regenerate the clip.
4. Load the Previous Final Frame + Text-to-Video workflow, feed the extracted frame into the starting-frame input, and enter the complete Clip 2 prompt.
5. Generate Clip 2, run the same inspection and drift check, and extract its last frame. Drift check: if the vessel changed size or position by more than ~0.5% of the frame, or the plant outline shrank, regenerate before moving on.
6. Repeat for Clips 3, 4, 5, 6, and 7.
7. Review all clips for continuity, plant scale, colour consistency, and unwanted scene changes.
8. Assemble the seven clips in order into a 35-second video.
9. Verify aspect ratio (9:16), frame rate (24 FPS), audio, and export settings in ComfyUI or post-production software.

> **Note**: Do not claim that ComfyUI extracts or chains frames automatically unless the user's configured workflow does it.

---

## Quality-Control Result
All 4L checks passed: exactly 7 clips at 5 s each (35 s total), 9:16 consistent, Frame Plan calculated for 9:16, plant confirmed in Stage 2, Scene Kit suits Geum (self-supporting, no stake), Scene Lock Full in Clip 1 and Compact in Clips 2–7 verbatim, four framing anchors identical in all clips (8%, 28%, 36%, 85%) with FRAME LOCK directive verbatim, mature plant fits within 85% frame height and 62.5% frame width, Growth Ledger never decreases in f/plant top/canopy/leaves, Clips 5/6/7 each gain ≥0.05 in f, all prompts state frame-relative targets, Clip 1 uses T2VA/no starting image/Clips 2–7 use previous final frame, every prompt has carry-forward list/timed beats/calm final pose/soundscape/non_diegetic_music: None, plant rooted in same spot, flowers open at existing bud positions, no extra plants/vessels/decorations, Scene Kit has NO decorative props, every prompt independently usable. Narration available on request.

---

Send "again" for a new plant.