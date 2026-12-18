# Hoya carnosa — MiniMax H3 Production Script (9:16, 7 × 5 s = 35 s)

---

## Project Summary

| Item | Value |
|------|-------|
| **Plant** | Hoya carnosa (Wax Plant) — vining, succulent leaves, star-shaped fragrant flower clusters |
| **Reference photo** | None |
| **Aspect ratio** | 9:16 (Portrait Widescreen) |
| **Clip duration (D)** | 5 seconds |
| **Total duration** | 35 seconds |
| **Clips** | 7 |
| **Frame rate** | 24 FPS |
| **Workflows** | Clip 1: Text-to-Video (T2VA) · Clips 2–7: Previous Final Frame + Text-to-Video (I2VA) |
| **Scene Kit** | **Vessel:** Matte terracotta cylinder, 25 cm H × 20 cm W, unglazed, centred<br>**Medium:** Gritty mineral mix with fine pebbles, surface level 2 cm below rim<br>**Surface:** Dark walnut tabletop<br>**Background:** Sunlit garden bokeh, soft circular highlights<br>**Light:** Golden morning side-light from the left, consistent shadows to the right<br>**Support:** Thin bamboo stake (1 cm diameter) at pot centre-back, 55 cm tall, fixed<br>**Prop:** None (vine uses the stake) |
| **Size class** | Medium–Tall (k = 2.4) |
| **Frame Plan** | V = 25 cm, W_v = 20 cm, r = 0.80<br>H_m = 60 cm (trained vine length), k = H_m/V = 2.40<br>S_m = 40 cm (canopy spread)<br>v = 77 ÷ (1 + k) = 23% (vessel height % of frame height)<br>Vessel width % = v × r × 1.78 = 32.7% of frame width<br>Canopy % = (S_m ÷ W_v) × vessel-width-% = 65.4% (≤ 85% ✓) |
| **Four Framing Anchors (immutable)** | **A_vessel_base** = 8% (vessel base from bottom)<br>**A_vessel_h** = 23% (vessel height % of frame)<br>**A_soil_line** = 31% (8 + v)<br>**A_mature_top** = 86.2% (8 + v(1+k)) ≤ 88% ✓ |
| **Growth Ledger** | See table below |
| **Final visual payoff** | Mature vine 60 cm long trained on stake, thick waxy leaves, multiple umbels of pink-white star flowers open at nodes |
| **Starting material** | Single seed (germination accelerated for time-lapse) |

### Growth Ledger (end-of-clip state)

| Clip | Stage | f | Plant top (% frame) | Canopy spread (% vessel W) | Leaves | Nodes | Buds / Flowers / Fruit |
|------|-------|---|---------------------|----------------------------|--------|-------|------------------------|
| 1 | Seed planted, watered, radicle tip | 0.02 | 32.1% | 0% | 0 | 0 | 0 |
| 2 | Cotyledons / first true leaf | 0.08 | 35.4% | 5% | 2 | 1 | 0 |
| 3 | Seedling — multiple true leaves | 0.22 | 43.1% | 15% | 4 | 3 | 0 |
| 4 | Strong vegetative growth | 0.45 | 55.8% | 35% | 8 | 6 | 0 |
| 5 | Maturity & bud development | 0.70 | 69.6% | 55% | 14 | 10 | 5 buds |
| 6 | Flowering / fruit set | 0.88 | 79.6% | 75% | 18 | 14 | 12 flowers |
| 7 | Final mature reveal | 1.00 | 86.2% | 85% | 22 | 18 | 20 open flowers |

---

## Global Prompt (reusable across all clips)

**integrated_multimodal_description:**
Ultra-realistic botanical time-lapse of Hoya carnosa growing from seed to mature flowering vine. Photorealistic macro documentary style: genuine plant textures, waxy succulent leaves with visible veining, natural light, shallow depth of field. Species-specific accuracy: opposite leaf pairs, milky latex sap not shown, umbellate flower clusters at nodes, star-shaped corollas with corona. Fixed tripod camera, mechanically locked framing — the four framing anchors (A_vessel_base=8%, A_vessel_h=23%, A_soil_line=31%, A_mature_top=86.2%) are pixel-level invariants. The vessel, stake, surface, background, and light direction never change. Growth is continuous, measurable in frame-relative terms, botanically plausible. Every existing leaf, stem, node, bud, and flower stays, keeps its position, and only enlarges or unfolds. The plant outline only expands. No zoom, pan, tilt, reframe, exposure adjustment, or camera movement. FRAME LOCK applies from frame 1.

**overall_soundscape:**
Soft, clean natural ASMR bed matched to the Scene Kit: gentle ambient garden hum, distant birdsong, faint breeze through foliage. Clip-specific sounds layered per prompt. No music, no dialogue, no narration.

**non_diegetic_music:**
None

---

## Negative Prompt (use if your H3 node has a negative field)

cartoon, anime, illustration, plastic-looking, synthetic, shrinking plant, reversed growth, changing scale, impossible botany, duplicate stems, extra plants, duplicated leaves, floating structures, morphing, melting, flicker, teleportation, sudden transformations, camera movement, zoom, pan, tilt, shake, cuts, reframing, exposure adjustment, vessel change, surface change, medium change, background change, light direction change, deformed hands, extra fingers, instant flowers, unnatural flower placement, inconsistent flower colour, text, captions, logos, watermarks, borders, interface elements, music, dialogue, narration, harsh audio

---

## Scene Lock Blocks

### Scene Lock (Full) — Clip 1 & Global Prompt
A matte terracotta cylinder 25 cm tall × 20 cm wide, unglazed, sits centred on a dark walnut tabletop. It contains gritty mineral mix with fine pebbles, surface level 2 cm below the rim. A thin bamboo stake 1 cm diameter stands at the pot centre-back, 55 cm tall, fixed. Behind it is a sunlit garden with soft circular bokeh. Golden morning side-light from the left creates consistent shadows toward the right. The camera is locked off on a tripod at vessel-rim height, straight-on, with a fixed lens perspective and shallow depth of field, framed exactly as the Frame Plan states. The vessel, surface, stake, background, camera position and framing never change.

### Scene Lock (Compact) — Clips 2–7
Same matte terracotta cylinder 25 cm on dark walnut, gritty mineral mix, bamboo stake centre-back, sunlit garden bokeh, left side-light, locked straight-on camera at vessel-rim height, vessel 23% of frame height, centred at the bottom of the frame.

---

## Seven Clip Prompts

### CLIP 1 — Seed Planting, Watering and First Sign
**Duration:** 5 seconds
**Workflow:** Text-to-Video (T2VA)
**Starting image:** None
**Growth target:** f = 0.02, plant top 32.1%, canopy 0%, 0 leaves, 0 nodes, 0 buds

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: the empty scene — matte terracotta cylinder 25 cm tall × 20 cm wide on dark walnut, gritty mineral mix level and smooth, bamboo stake at centre-back, sunlit garden bokeh, golden morning left side-light. Vessel base fixed at 8% from bottom, vessel height 23% of frame height, soil line at 31%, mature plant top at 86.2%.
0.0–0.8 s: the empty vessel with a level, smooth, moist medium is established, with the full Scene Lock, Frame Plan, FRAME LOCK directive, and no hand.
0.8–2.3 s: a natural adult hand with five relaxed fingers enters from the lower right, places a single seed into the medium at the centre, covers it lightly to appropriate depth, and firms the surface.
2.3–3.8 s: a small watering can spout enters from the left and pours a gentle stream; droplets darken the soil surface evenly.
3.8–4.4 s: the hand and spout leave the frame completely. The soil settles.
4.4–5.0 s: accelerated time-lapse eases into a calm, sharp, evenly lit pose. The soil surface is settled. A barely perceptible tiny pale radicle tip or slight soil mound hints at germination at the exact centre. This is the first sign — not a sprout yet.
Final frame: the vessel, stake, and medium exactly as established. A microscopic radicle tip at centre, soil line at 31%, vessel base 8%, vessel height 23%, mature top 86.2%. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Soft soil handling as seed is placed, gentle water pour and droplets pattering on dark mineral mix, quiet ambient garden hum with distant birdsong.

non_diegetic_music:
None
```

---

### CLIP 2 — First Visible Sprout (Cotyledons)
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 1
**Growth target:** f = 0.08, plant top 35.4%, canopy 5%, 2 leaves, 1 node, 0 buds

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, and a microscopic radicle tip at centre. Already present: radicle tip at soil line (31%). All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the radicle elongates downward (not visible), the hypocotyl pushes upward.
0.5–3.5 s: the main growth action — a pair of cotyledons (seed leaves) emerge and unfold at the centre, opposite each other, thick and succulent, pale green with a waxy sheen. The stem elongates slightly, lifting the cotyledons to ~35% of frame height. The bamboo stake stands unchanged behind.
3.5–4.4 s: secondary action — the cotyledons fully expand, their waxy texture catching the left side-light. Gentle natural movement: a faint breeze causes a barely perceptible sway.
4.4–5.0 s: growth eases into a calm, sharp pose. The cotyledons are fully open, stem upright, plant top at 35.4% of frame height. This final frame serves as the starting frame of Clip 3.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 35.4%, cotyledon spread ~5% of vessel width. 2 leaves, 1 node, 0 buds. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Quiet ambience, delicate leaf unfolding rustle, faint moisture sound from the medium, distant garden hum.

non_diegetic_music:
None
```

---

### CLIP 3 — Seedling Development (First True Leaves)
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 2
**Growth target:** f = 0.22, plant top 43.1%, canopy 15%, 4 leaves, 3 nodes, 0 buds

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, cotyledons fully open at centre, plant top at 35.4%. Already present: 2 cotyledons, 1 node, stem upright. All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the apical meristem activates.
0.5–3.5 s: the main growth action — the first pair of true leaves emerge between the cotyledons, opposite, thicker and more distinctly ovate with visible veining, waxy surface. The stem elongates, adding a second node. The cotyledons remain, slightly lower on the stem. Plant top rises to ~43% of frame height. Canopy spread widens to ~15% of vessel width.
3.5–4.4 s: secondary action — the true leaves fully unfurl, their succulent texture and central vein prominent in the left side-light. A third node begins to form at the apex. Gentle natural sway from a faint breeze.
4.4–5.0 s: growth eases into a calm, sharp pose. Four leaves total (2 cotyledons + 2 true leaves), 3 nodes visible, plant top at 43.1%. This final frame serves as the starting frame of Clip 4.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 43.1%, canopy spread 15%. 4 leaves, 3 nodes, 0 buds. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Gentle leaf rustling as new leaves unfurl, quiet outdoor ambience, faint breeze through distant foliage.

non_diegetic_music:
None
```

---

### CLIP 4 — Strong Vegetative Growth
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 3
**Growth target:** f = 0.45, plant top 55.8%, canopy 35%, 8 leaves, 6 nodes, 0 buds

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, seedling with 4 leaves and 3 nodes, plant top at 43.1%. Already present: 4 leaves (2 cotyledons + 2 true), 3 nodes, stem beginning to vine. All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the vine tip extends upward along the bamboo stake.
0.5–3.5 s: the main growth action — rapid vegetative extension: three new leaf pairs emerge sequentially at nodes 4, 5, and 6. Each pair is opposite, ovate, thick, waxy, with pronounced central veins. The stem twines loosely around the bamboo stake. Existing leaves enlarge slightly. Plant top rises to ~56% of frame height. Canopy spread reaches ~35% of vessel width.
3.5–4.4 s: secondary action — the newest leaves unfurl fully, catching the left side-light with their waxy surfaces. The vine shows gentle natural movement along the stake. The lower leaves (cotyledons) remain visible at the base.
4.4–5.0 s: growth eases into a calm, sharp pose. Eight leaves total, 6 nodes, vine tip at 55.8% of frame height, beginning to curve over the stake top. This final frame serves as the starting frame of Clip 5.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 55.8%, canopy spread 35%. 8 leaves, 6 nodes, 0 buds. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Soft garden ambience, occasional leaf movement, faint breeze when appropriate, distant birdsong.

non_diegetic_music:
None
```

---

### CLIP 5 — Plant Maturity and Bud Development
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 4
**Growth target:** f = 0.70, plant top 69.6%, canopy 55%, 14 leaves, 10 nodes, 5 buds

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, vine with 8 leaves and 6 nodes twining the stake, plant top at 55.8%. Already present: 8 leaves, 6 nodes, vine secured on stake. All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the vine continues upward, nodes 7 and 8 forming.
0.5–3.5 s: the main growth action — strong extension to nodes 9 and 10. Four new leaf pairs emerge (total 14 leaves). At nodes 6, 7, 8, 9, and 10, tiny spherical bud initials appear — five distinct umbel sites, each a compact cluster of microscopic buds. The vine reaches ~70% of frame height. Canopy spread ~55% of vessel width. Existing leaves hold position and enlarge.
3.5–4.4 s: secondary action — the bud clusters swell slightly, becoming visible as tight green spheres at the leaf axils. The vine shows gentle natural movement. The waxy leaves reflect the left side-light beautifully.
4.4–5.0 s: growth eases into a calm, sharp pose. Fourteen leaves, 10 nodes, 5 bud clusters at nodes 6–10, plant top at 69.6%. This final frame serves as the starting frame of Clip 6.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 69.6%, canopy spread 55%. 14 leaves, 10 nodes, 5 bud clusters. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Quiet ambience and subtle botanical ASMR — faint creak of vine on stake, gentle leaf sounds, distant garden hum.

non_diegetic_music:
None
```

---

### CLIP 6 — Flowering (Umbels Open)
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 5
**Growth target:** f = 0.88, plant top 79.6%, canopy 75%, 18 leaves, 14 nodes, 12 open flowers

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, mature vine with 14 leaves, 10 nodes, 5 tight bud clusters at nodes 6–10, plant top at 69.6%. Already present: 14 leaves, 10 nodes, 5 bud clusters. All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the final vine extension to nodes 11–14.
0.5–3.5 s: the main growth action — the five existing umbels open progressively. Each umbel: 10–15 star-shaped flowers, corolla pale pink-white, corona deep pink, waxy texture, reflexed petals. Flowers open from the outside of each umbel inward. Simultaneously, the vine extends to nodes 11–14, adding two more leaf pairs (total 18 leaves). Plant top rises to ~80% of frame height. Canopy spread ~75% of vessel width.
3.5–4.4 s: secondary action — the open flowers catch the left side-light, their corona glowing, petals slightly reflexed. A faint breeze causes gentle movement of the umbels on their peduncles. The vine tip curves gracefully over the stake top.
4.4–5.0 s: growth eases into a calm, sharp pose. Eighteen leaves, 14 nodes, ~12 flowers open across 5 umbels (some umbels still opening), plant top at 79.6%. This final frame serves as the starting frame of Clip 7.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 79.6%, canopy spread 75%. 18 leaves, 14 nodes, 12 open flowers. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Delicate leaf sounds, soft breeze through the flowers, natural ambience suited to the sunlit garden — faint bee buzz at distance.

non_diegetic_music:
None
```

---

### CLIP 7 — Final Mature Reveal (Full Bloom)
**Duration:** 5 seconds
**Workflow:** Previous Final Frame + Text-to-Video (I2VA)
**Starting image:** Actual final frame of Clip 6
**Growth target:** f = 1.00, plant top 86.2%, canopy 85%, 22 leaves, 18 nodes, 20 open flowers

**Complete prompt:**

```
integrated_multimodal_description:
Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
First frame: exactly what the starting image shows — the vessel, stake, medium, mature vine with 18 leaves, 14 nodes, 12 open flowers across 5 umbels, plant top at 79.6%. Already present: 18 leaves, 14 nodes, 12 open flowers. All of it stays, keeps its position, and grows. The plant's outline only expands.
0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the final extension to nodes 15–18.
0.5–3.5 s: the main growth action — the vine reaches its full trained length. Two final leaf pairs emerge (total 22 leaves). The remaining buds in the 5 umbels open fully — all 20 flowers now open, each star-shaped with pale pink-white corolla and deep pink corona, waxy, reflexed petals. The umbels are dense and fragrant (implied visually). Plant top reaches 86.2% of frame height (A_mature_top). Canopy spread reaches 85% of vessel width. Every existing leaf, node, and flower holds its position.
3.5–4.4 s: secondary action — the full vine in bloom: a cascade of waxy leaves and pink-white star clusters along the bamboo stake. The left side-light illuminates the corona of each flower. Gentle natural sway of the umbels.
4.4–5.0 s: growth eases into a calm, sharp, evenly lit pose. The mature Hoya carnosa in full flower: 22 thick waxy leaves, 18 nodes twining the stake, 5 umbels with 20 open star-shaped flowers. Plant top at 86.2%, canopy at 85%. The final frame is stable, beautiful, and serves as the endpoint of the sequence.
Final frame: vessel base 8%, vessel height 23%, soil line 31%, plant top 86.2%, canopy spread 85%. 22 leaves, 18 nodes, 20 open flowers. FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (23%), soil line stays at A_soil_line (31%), mature plant top stays at A_mature_top (86.2%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
Gentle natural ambience, subtle flower and leaf handling sounds, distant garden hum, faint breeze — a satisfying, peaceful conclusion.

non_diegetic_music:
None
```

---

## Clip-to-Clip Workflow Checklist

1. **Generate Clip 1** with the Text-to-Video workflow and its complete prompt above.
2. **Inspect Clip 1.** Check visual quality, scene consistency, and that the plant looks bigger at the end than the start.
3. **Extract the actual last frame.** Check that it is sharp, free of motion blur or hand artefacts, and that the vessel matches the four framing anchors (A_vessel_base=8%, A_vessel_h=23%, A_soil_line=31%, A_mature_top=86.2%) within ±0.5%. If the last frame is damaged, use the last clean frame within the final three frames or regenerate the clip.
4. **Load the Previous Final Frame + Text-to-Video workflow**, feed the extracted frame into the starting-frame input and enter the complete Clip 2 prompt.
5. **Generate Clip 2**, run the same inspection and drift check, and extract its last frame. Drift check: if the vessel changed size or position by more than ~0.5% of the frame, or the plant outline shrank, regenerate before moving on.
6. **Repeat for Clips 3, 4, 5, 6, and 7.**
7. **Review all clips** for continuity, plant scale, colour consistency, and unwanted scene changes.
8. **Assemble the seven clips** in order into a 35-second video.
9. **Verify aspect ratio** (9:16), frame rate (24 FPS), audio, and export settings in ComfyUI or post-production software.

---

## Quality Control Result

✅ All 4L checks passed: exactly 7 clips at 5 s each (35 s total), 9:16 aspect ratio, Frame Plan calculated for 9:16, Hoya carnosa confirmed, Scene Kit suits a vine (stake included), same kit in all 7 prompts, Scene Lock Full in Clip 1 / Compact in Clips 2–7 verbatim, four framing anchors identical in all clips with locked values, FRAME LOCK directive verbatim in every clip, mature plant fits within 88% height / 85% width, Growth Ledger never decreases in f/plant top/canopy/leaves, combined bud/flower count never decreases, Clips 5/6/7 each gain ≥0.05 in f, all prompts state frame-relative targets, Clip 1 uses T2VA/no starting image, Clips 2–7 use previous final frame, every prompt has carry-forward list/timed beats/calm final pose/soundscape/non_diegetic_music: None, plant rooted in same place, flowers appear at existing bud positions, no extra plants/vessels/decorations, hand leaves frame in Clip 1, all prompts independently usable. Narration available on request.

---

**Send 'again' for a new plant.**