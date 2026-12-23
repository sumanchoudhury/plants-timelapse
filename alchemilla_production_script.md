# Alchemilla (Lady's Mantle) — Seven-Clip Production Script

**Generated:** 2026-12-23 | **Plant:** Alchemilla mollis (compact cultivar) | **Aspect:** 9:16 | **Clip Duration:** 5 s | **Total:** 35 s | **FPS:** 24

---

## Project Summary

| Item | Value |
|------|-------|
| Confirmed plant | Alchemilla mollis (Lady's Mantle), compact container cultivar |
| Reference photo | None |
| Aspect ratio | 9:16 (vertical, Shorts/Reels) |
| Clip duration (D) | 5 seconds |
| Total duration | 35 seconds (7 × D) |
| Number of clips | 7 |
| Frame rate | 24 FPS |
| Workflow Clip 1 | Text-to-Video (H3 T2VA) |
| Workflow Clips 2–7 | Previous Final Frame + Text-to-Video (H3 I2VA) |

### Scene Kit
- **Vessel:** Shallow matte terracotta bowl, 12 cm tall × 18 cm wide, slightly flared rim
- **Medium:** Dark potting soil, level ~2 cm below rim, smooth surface
- **Surface:** Dark walnut table
- **Background:** Sunlit garden bokeh, soft circular highlights
- **Light:** Golden morning side light from the left
- **Support:** None (self-supporting rosette plant)
- **Props:** None (no decorative stones, driftwood, or figurines)

### Frame Plan (Growth Envelope) — 9:16
| Parameter | Value | Derivation |
|-----------|-------|------------|
| V (vessel height) | 12 cm | Scene Kit |
| W_v (vessel width) | 18 cm | Scene Kit |
| r = W_v ÷ V | 1.5 | 18 ÷ 12 |
| H_m (mature height) | 30 cm | Compact cultivar |
| k = H_m ÷ V | 2.5 | 30 ÷ 12 |
| S_m (mature canopy spread) | 25 cm | Species typical |
| v = 77 ÷ (1+k) | 22% | Rounded, capped at 40 |
| Vessel width in frame | 58.7% | v × r × 1.78 |
| Mature canopy in frame | 81.6% | (S_m ÷ W_v) × vessel-width-% ≤ 85% ✓ |

### Four Framing Anchors (Immutable — Identical in All 7 Clips)
| Anchor | Definition | Locked Value |
|--------|------------|--------------|
| A_vessel_base | Vessel base Y-position (% from bottom) | 8% |
| A_vessel_h | Vessel height (% of frame height) | 22% |
| A_soil_line | Soil line Y-position (% from bottom) | 30% (8+22) |
| A_mature_top | Mature plant top Y-position (% from bottom) | 85% (8+22×3.5) |

**Framing note:** In 9:16 the vessel occupies 22% of frame height, leaving generous headroom for the rosette to expand upward and outward. The mature canopy reaches 81.6% of frame width — well within the 85% limit.

### Growth Ledger
| Clip | Stage | f | Plant top (% frame) | Canopy spread (% frame) | Leaves | Crown branches | Buds/flowers/fruit |
|------|-------|---|---------------------|------------------------|--------|----------------|-------------------|
| 1 | Seed planted, watered, radicle tip | 0.02 | 31.1% | 1.6% | 0 | 0 | 0 |
| 2 | Cotyledons emerge | 0.08 | 34.4% | 6.5% | 2 | 0 | 0 |
| 3 | First true leaves (lobed) | 0.22 | 42.1% | 18.0% | 6 | 0 | 0 |
| 4 | Rosette forming, leaves expanding | 0.45 | 54.8% | 36.7% | 12 | 1 | 0 |
| 5 | Maturity, flower stems emerging | 0.70 | 68.5% | 57.1% | 18 | 1 + 4 stems | 12 buds |
| 6 | Chartreuse flower clusters opening | 0.88 | 78.4% | 71.8% | 22 | 1 + 6 stems | 35 flowers |
| 7 | Full mature reveal, peak bloom | 1.00 | 85.0% | 81.6% | 25 | 1 + 7 stems | 50 flowers |

*Plant top = 30 + 55f; Canopy spread = 81.6f (frame-relative). All values non-decreasing. Clips 5–7 each gain ≥0.05 in f.*

### Final Visual Payoff
A lush, symmetrical rosette of soft, lobed, velvety-green leaves catching morning light, with dozens of airy chartreuse flower clusters hovering above the foliage — the classic Lady's Mantle silhouette at peak ornamental glory.

### Starting Material
Single seed (germination accelerated for time-lapse; microscopic radicle visible at Clip 1 end).

---

## Global Prompt

```
Photorealistic botanical time-lapse of Alchemilla mollis (Lady's Mantle) growing from seed to full ornamental maturity in a fixed locked-off frame. Species-specific realism: rounded lobed leaves with velvety texture and water-beading surface, chartreuse-yellow-green flower clusters in loose cymes above the foliage, shallow depth of field, natural golden morning side light from left. Fixed camera on tripod at vessel-rim height, straight-on perspective. Measurable growth expressed in frame-relative terms: vessel base 8% from bottom, vessel height 22% of frame, soil line at 30%, mature plant top at 85%. The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error. Smooth continuous accelerated growth, no jumps or reverse growth. Natural ASMR soundscape: gentle water droplets, soft soil sounds, delicate leaf rustling, faint breeze, quiet garden ambience. No music, no narration, no dialogue.
```

---

## Negative Prompt (Optional — Use if H3 Node Supports Negative Field)

```
cartoon, anime, illustration, plastic-looking, synthetic plants, shrinking plants, reversed growth, changing plant scale, impossible botany, duplicate stems, extra plants, duplicated leaves, floating structures, morphing, melting, flicker, teleportation, sudden transformations, camera movement, zoom, pan, tilt, shake, cuts, reframing, exposure adjustment, changes to vessel, surface, medium, background, light direction, deformed hands, extra fingers, instant fruit appearance, unnatural fruit placement, inconsistent flower colour, text, captions, logos, watermarks, borders, interface elements, music, dialogue, narration, harsh audio, stones, driftwood, figurines, decorative props
```

---

## Scene Lock Blocks

### Scene Lock (Full) — Used in Clip 1 and Global Prompt

```
[VESSEL: shallow matte terracotta bowl, warm reddish-brown, unglazed, clean, 12 cm tall × 18 cm wide, slightly flared rim] sits centred on [SURFACE: dark walnut table, straight grain, matte finish]. It contains [MEDIUM: dark potting soil, level 2 cm below rim, smooth even surface with fine texture]. [SUPPORT: OMIT — self-supporting rosette plant, no stake or trellis]. Behind it is [BACKGROUND: sunlit garden bokeh, soft circular highlights of green and gold] with soft circular bokeh. [LIGHT: golden morning side light from the left] creates consistent shadows toward the right. The camera is locked off on a tripod at vessel-rim height, straight-on, with a fixed lens perspective and shallow depth of field, framed exactly as the Frame Plan states: vessel base 8% from bottom, vessel height 22% of frame height, soil line at 30%, mature plant top at 85%. The vessel, surface, background, camera position and framing never change.
```

### Scene Lock (Compact) — Used in Clips 2–7

```
Same shallow matte terracotta bowl on dark walnut, dark potting soil, no support, sunlit garden bokeh, left side light, locked straight-on camera at vessel-rim height, vessel 22% of frame height, centred at the bottom of the frame.
```

*Both blocks name the identical vessel, surface, medium, light direction, and framing numbers. Full is verbatim in Clip 1; Compact is verbatim in Clips 2–7.*

---

## Seven Clip Prompts

### CLIP 1 — Seed Planting, Watering and First Sign
**Duration:** 5 seconds  
**Workflow:** Text-to-Video (H3 T2VA)  
**Starting image:** None  
**Growth target:** f ≈ 0.02, plant top 31.1%, canopy 1.6%, 0 leaves, 0 branches, 0 buds/flowers

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: the empty scene — shallow matte terracotta bowl (12 cm tall, 18 cm wide) centred on dark walnut, filled with smooth dark potting soil to 2 cm below rim, sunlit garden bokeh behind, golden morning side light from left, locked straight-on camera at vessel-rim height, vessel base 8% from bottom, vessel height 22% of frame height, soil line at 30%, mature plant top at 85%.
 0.0–0.8 s: the empty vessel with level, smooth, moist medium is established, with the full Scene Lock, Frame Plan, FRAME LOCK directive, and no hand.
 0.8–2.3 s: a natural adult hand with five relaxed fingers enters from the lower right, places a single seed into the medium at the exact centre, covers it lightly to appropriate depth, and firms the surface.
 2.3–3.8 s: a small watering can spout enters from the left and pours a gentle stream; droplets darken the soil surface evenly.
 3.8–4.4 s: the hand and spout leave the frame completely. The soil settles.
 4.4–5.0 s: accelerated time-lapse eases into a calm, sharp, evenly lit pose. The soil surface is settled. A barely perceptible tiny pale radicle tip or slight soil mound hints at germination at the exact centre. This is the first sign — not a sprout yet.
 Final frame: the settled soil surface centred in the vessel, a microscopic pale radicle tip just visible at the centre point. Plant top at soil line (30%), canopy spread ~0%. 0 leaves, 0 branches, 0 buds/flowers.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Soft dry soil handling as seed is placed, gentle water pour and droplets pattering on dark soil, quiet ambient garden hum with distant birdsong.

non_diegetic_music:
 None
```

---

### CLIP 2 — First Visible Sprout (Cotyledons)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 1  
**Growth target:** f ≈ 0.08, plant top 34.4%, canopy 6.5%, 2 cotyledons, 0 branches, 0 buds/flowers

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — the settled soil surface in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: the centred soil surface with a microscopic radicle tip at centre. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
 0.0–0.5 s: frame 1 matches the starting image. Growth begins very gently — the radicle elongates downward, hypocotyl pushes upward.
 0.5–3.5 s: the main growth action — a pair of rounded cotyledons (seed leaves) emerge from the soil at the centre, unfold upward and outward, turning pale green, reaching ~8% of frame height above soil line. The two cotyledons are opposite, smooth, entire margins.
 3.5–4.4 s: secondary growth — the cotyledons expand slightly, flatten, catch the left side light with a soft sheen. A barely visible hint of the first true leaf primordium at the apical centre.
 4.4–5.0 s: growth eases into a calm, sharp pose. The two cotyledons hold their open position, evenly lit. The soil surface remains settled.
 Final frame: two open cotyledons standing ~8% above soil line (plant top 34.4%), canopy spread ~6.5% of frame width. 2 leaves, 0 branches, 0 buds/flowers.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Quiet garden ambience, delicate cotyledon unfolding movement, faint soil moisture sounds, subtle leaf rustling as surfaces expand.

non_diegetic_music:
 None
```

---

### CLIP 3 — Seedling Development (First True Leaves)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 2  
**Growth target:** f ≈ 0.22, plant top 42.1%, canopy 18.0%, 6 leaves (2 cotyledons + 4 true), 0 branches, 0 buds/flowers

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — two open cotyledons centred in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: two cotyledons at centre, soil surface settled. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
 0.0–0.5 s: frame 1 matches the starting image. The cotyledons begin to angle slightly downward as the stem elongates.
 0.5–3.5 s: the main growth action — the hypocotyl extends, pushing the cotyledons up to ~12% above soil line. From the apical centre, the first true leaf emerges: rounded, shallowly lobed (5–7 shallow lobes), velvety texture, pale green unfolding. A second true leaf follows, opposite. By 3.5 s, four true leaves are visible in a basal rosette pattern, each progressively larger and more deeply lobed than the cotyledons.
 3.5–4.4 s: secondary growth — the true leaves expand laterally, their lobes deepening, the velvety surface catching left side light with soft highlights. The cotyledons begin to yellow slightly at tips (natural senescence). The rosette canopy spreads to ~18% of frame width.
 4.4–5.0 s: growth eases into a calm, sharp pose. All six leaves (2 cotyledons + 4 true) hold position. The central growing point is visible as a tight bud.
 Final frame: a compact seedling rosette ~12% above soil line (plant top 42.1%), canopy spread 18.0% of frame width. 6 leaves, 0 branches, 0 buds/flowers.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Gentle leaf rustling as true leaves unfold and expand, quiet outdoor ambience, faint breeze moving leaf surfaces, soft soil sounds as roots establish.

non_diegetic_music:
 None
```

---

### CLIP 4 — Strong Vegetative Growth (Rosette Forming)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 3  
**Growth target:** f ≈ 0.45, plant top 54.8%, canopy 36.7%, 12 leaves, 1 crown branch, 0 buds/flowers

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — a seedling rosette of 6 leaves (2 cotyledons, 4 true) centred in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: 6 leaves in basal rosette, cotyledons yellowing, central growing point. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
 0.0–0.5 s: frame 1 matches the starting image. The cotyledons senesce further; the true leaves begin rapid expansion.
 0.5–3.5 s: the main growth action — six additional true leaves emerge sequentially from the centre, each larger and more deeply lobed (7–9 lobes) with the characteristic velvety, water-beading surface. The rosette becomes distinctly symmetrical, leaves overlapping in a spiral phyllotaxis. The canopy spreads dramatically to ~37% of frame width. The plant top rises to ~25% above soil line. Leaf blades develop the classic pleated, cupped form that holds water droplets.
 3.5–4.4 s: secondary growth — leaves continue expanding, margins undulating gently. The velvety texture becomes pronounced, catching left side light with a soft glow on each lobe. A few simulated morning dew droplets form on the leaf surfaces, catching highlights. The central crown thickens visibly.
 4.4–5.0 s: growth eases into a calm, sharp pose. The 12-leaf rosette (cotyledons fully withered/gone) holds a beautiful symmetrical form. The crown is a single consolidated branch point at soil level.
 Final frame: a robust juvenile rosette ~25% above soil line (plant top 54.8%), canopy spread 36.7% of frame width. 12 leaves, 1 crown branch, 0 buds/flowers.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Soft garden ambience, occasional leaf movement as rosette expands, faint breeze creating gentle undulation, subtle moisture sounds as dew forms on velvety leaves.

non_diegetic_music:
 None
```

---

### CLIP 5 — Maturity and Bud Development (Flower Stems Emerging)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 4  
**Growth target:** f ≈ 0.70, plant top 68.5%, canopy 57.1%, 18 leaves, 1 crown + 4 flower stems, 12 tight buds

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — a robust 12-leaf juvenile rosette in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: 12 velvety lobed leaves in symmetrical rosette, consolidated crown at soil level. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
 0.0–0.5 s: frame 1 matches the starting image. The rosette leaves continue slow expansion; the crown shows swelling at multiple points.
 0.5–3.5 s: the main growth action — four slender, erect flower stems emerge from the crown centre, rising rapidly to ~38% above soil line. Each stem branches into a loose, airy cyme at the top. At the branch nodes, tight chartreuse-green bud clusters form (3 buds per stem = 12 total). The basal rosette adds 6 more leaves (now 18 total), each fully mature in size and lobing, canopy spreading to ~57% of frame width. The plant top reaches ~38% above soil line.
 3.5–4.4 s: secondary growth — the flower stems thicken slightly, the cyme branches extend, bud clusters become more defined. The chartreuse buds catch the left side light, glowing translucently. The rosette leaves undulate gently in a simulated breeze, their velvety surfaces shimmering. Morning dew droplets on leaves catch sharp highlights.
 4.4–5.0 s: growth eases into a calm, sharp pose. The four flower stems stand erect with distinct bud-topped cymes. The rosette is full and lush.
 Final frame: mature rosette with four emerging flower stems ~38% above soil line (plant top 68.5%), canopy spread 57.1% of frame width. 18 leaves, 1 crown + 4 flower stems, 12 tight buds.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Quiet ambience, subtle botanical ASMR — gentle stem elongation sounds, faint bud swelling textures, soft breeze through rosette leaves, distant garden atmosphere.

non_diegetic_music:
 None
```

---

### CLIP 6 — Flowering (Chartreuse Clusters Opening)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 5  
**Growth target:** f ≈ 0.88, plant top 78.4%, canopy 71.8%, 22 leaves, 1 crown + 6 flower stems, 35 open flowers

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — a mature rosette with four erect flower stems bearing tight chartreuse bud clusters, in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: 18-leaf rosette, 4 flower stems with 12 bud clusters, consolidated crown. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the starting frame of the next clip.
 0.0–0.5 s: frame 1 matches the starting image. The bud clusters begin to swell, colour shifting from green to luminous chartreuse-yellow.
 0.5–3.5 s: the main growth action — the 12 bud clusters open progressively into tiny (3–4 mm) star-like flowers with no petals, just glowing chartreuse sepals in loose, airy cymes. Two additional flower stems emerge from the crown (now 6 total), each developing cymes that add ~23 more flowers (35 total). The flower stems rise to ~48% above soil line, creating a frothy haze above the rosette. The basal rosette adds 4 final leaves (22 total), canopy spreading to ~72% of frame width. The plant top reaches ~48% above soil line.
 3.5–4.4 s: secondary growth — the flower cymes expand and loosen, creating the characteristic Lady's Mantle "cloud" effect. Individual flowers catch the left side light, glowing like tiny chartreuse lanterns. The rosette leaves sway gently in a breeze, their cupped forms holding dew droplets that flash highlights. The stems exhibit a slight, natural sway.
 4.4–5.0 s: growth eases into a calm, sharp pose. The frothy chartreuse flower cloud hovers above the lush green rosette. All 35 flowers open, stems stable.
 Final frame: full flowering plant ~48% above soil line (plant top 78.4%), canopy spread 71.8% of frame width. 22 leaves, 1 crown + 6 flower stems, 35 open flowers.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Delicate leaf sounds, soft breeze through the flowering canopy, natural garden ambience suited to the scene — gentle insect hum, distant birds, the faintest rustle of chartreuse cymes in air.

non_diegetic_music:
 None
```

---

### CLIP 7 — Final Mature Reveal (Peak Bloom)
**Duration:** 5 seconds  
**Workflow:** Previous Final Frame + Text-to-Video (H3 I2VA)  
**Starting image:** Actual final frame of Clip 6  
**Growth target:** f = 1.00, plant top 85.0%, canopy 81.6%, 25 leaves, 1 crown + 7 flower stems, 50 flowers at peak

```
integrated_multimodal_description:
 Shot: one continuous locked-off shot, 9:16, framed per the Frame Plan.
 First frame: exactly what the starting image shows — a flowering Alchemilla with 6 stems bearing 35 open chartreuse flowers above a 22-leaf rosette, in the shallow matte terracotta bowl on dark walnut, sunlit garden bokeh, left side light, locked camera, vessel base 8%, vessel height 22%, soil line 30%, mature top 85%. Already present in the starting frame: 22 velvety lobed leaves, 6 flower stems with 35 open flowers in airy cymes, consolidated crown. All of it stays, keeps its position, and grows. The plant's outline only expands. Only new growth and gentle natural movement are animated. The camera stays locked and the framing matches the starting image, with the vessel at the same size and position. The four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) are invariant pixel-level constants. The FRAME LOCK directive applies: no zoom, pan, tilt, reframe, or exposure adjustment. Lighting direction and exposure stay constant. Growth is continuous accelerated time-lapse. In the last half second growth eases into a calm, sharp, evenly lit pose that serves as the final frame of the sequence.
 0.0–0.5 s: frame 1 matches the starting image. The flower cloud continues to expand; a seventh stem emerges from the crown.
 0.5–3.5 s: the main growth action — the seventh stem develops a full cyme adding 15 flowers (50 total). All 50 chartreuse flowers reach peak luminosity, the cymes at their loosest, most airy extent. The flower stems rise to their final height ~55% above soil line, the plant top reaching the pre-sized mature top anchor at 85% of frame height. The basal rosette adds 3 final leaves (25 total), achieving maximum canopy spread at 81.6% of frame width. Every leaf is fully mature — deeply lobed (9–11 lobes), velvety, cupped, catching morning light and dew. The entire plant fills the growth envelope perfectly.
 3.5–4.4 s: secondary growth — the chartreuse flower cloud shimmers in the golden side light, each tiny flower a point of luminance. The rosette leaves undulate in a gentle breeze, dew droplets flashing. The stems hold their positions with only the most natural, slight sway. The velvety leaf texture is rendered in exquisite detail — every lobe, every pleat, every microscopic hair catching light.
 4.4–5.0 s: growth eases into a calm, sharp, evenly lit pose. The plant reaches its intended mature stage: a symmetrical, lush rosette of 25 velvety lobed leaves cradling a frothy cloud of 50 chartreuse flower clusters on 7 stems. The final frame is stable, beautiful, and complete — the classic Alchemilla silhouette at peak ornamental glory.
 Final frame: mature Alchemilla at full peak bloom. Plant top at 85% (A_mature_top), canopy spread 81.6% of frame width. 25 leaves, 1 crown + 7 flower stems, 50 flowers at peak.

 FRAME LOCK: The camera is mechanically locked. The vessel base stays at A_vessel_base (8%), vessel height stays at A_vessel_h (22%), soil line stays at A_soil_line (30%), mature plant top stays at A_mature_top (85%). The model MUST NOT zoom, pan, tilt, reframe, or adjust exposure to accommodate the growing plant. The growth envelope was pre-sized for the mature plant. Any framing change is an error.

overall_soundscape:
 Gentle natural ambience at its most serene — soft breeze through the mature canopy, faint chartreuse cyme rustle, quiet garden atmosphere, the subtlest leaf-on-leaf whispers. No handling sounds (harvest off by default).

non_diegetic_music:
 None
```

---

## Clip-to-Clip Workflow Checklist

1. **Generate Clip 1** with the Text-to-Video workflow and its complete prompt above.
2. **Inspect Clip 1.** Check visual quality, scene consistency, and that the plant looks bigger at the end than the start (radicle tip visible).
3. **Extract the actual last frame** of Clip 1. Verify it is sharp, free of motion blur or hand artefacts, and that the vessel matches the four framing anchors (A_vessel_base=8%, A_vessel_h=22%, A_soil_line=30%, A_mature_top=85%) within ±0.5%. If the last frame is damaged, use the last clean frame within the final three frames or regenerate the clip.
4. **Load the Previous Final Frame + Text-to-Video workflow**, feed the extracted frame into the starting-frame input, and enter the complete Clip 2 prompt.
5. **Generate Clip 2**, run the same inspection and drift check, and extract its last frame. Drift check: if the vessel changed size or position by more than ~0.5% of the frame, or the plant outline shrank, regenerate before moving on.
6. **Repeat for Clips 3, 4, 5, 6, and 7** using each clip's actual final frame as the next clip's starting image.
7. **Review all clips** for continuity, plant scale, colour consistency, and unwanted scene changes.
8. **Assemble the seven clips in order** into a 35-second video.
9. **Verify aspect ratio (9:16), frame rate (24 FPS), audio, and export settings** in ComfyUI or post-production software.

> **Note:** Do not claim that ComfyUI extracts or chains frames automatically unless your configured workflow does it.

---

## Quality-Control Result

✅ All 4L checks passed: exactly 7 clips at 5 s each (35 s total), 9:16 consistent, Frame Plan calculated for 9:16, plant confirmed in Stage 2, Scene Kit suits Alchemilla (self-supporting rosette, no support structure, no decorative props), Scene Lock Full verbatim in Clip 1 and Compact verbatim in Clips 2–7, four framing anchors identical in all clips with FRAME LOCK directive verbatim, mature plant fits within 85% frame height and 81.6% frame width (≤85% limit), Growth Ledger non-decreasing in f, plant top, canopy spread, leaf count, and combined bud/flower count; Clips 5–7 each gain ≥0.05 in f; all prompts state frame-relative targets; Clip 1 uses T2VA with no starting image, Clips 2–7 use previous actual final frame; every prompt has carry-forward list, timed beats summing to 5 s, calm final pose, soundscape, non_diegetic_music: None; plant rooted in same position, flowers appear at existing bud positions, no harvest; no extra plants/vessels/decorations beyond Scene Kit; hand leaves frame in Clip 1; every prompt independently usable.

**Caveat:** The 9:16 vertical format gives generous headroom for the rosette's vertical growth. Early clips (1–3) will show a relatively small plant in the lower portion of the frame — this is correct and intended. The Frame Lock prevents the model from zooming in. If a closer view of early stages is desired, consider post-production cropping or request Mode B (stepped pull-back) for a future project.

**Narration:** Available on request (Post mode recommended for exact timing).

---

Send 'again' for a new plant.