# MAGI-2 Prompt & Storyboard Playbook

A practical, open-source prompt engineering and multi-reference workflow playbook for **MAGI-2** (480B MoE single-stream audio-video generation, 1080p 25fps, 4–30 seconds with native synchronized dialogue, foley, and score).

Try the full 480B studio directly in your browser at **[magi-2.online](https://magi-2.online/)**.

---

## Why 30-Second Native Audio-Video Needs Different Prompting

Legacy 4–5 second silent video generators reward single-sentence mood prompts. A 30-second native audio-video model (~750 frames with jointly generated audio tokens) breaks down under vague prompts: camera blocking drifts around second 12, dialogue collides with room tone, and stylized surfaces revert toward generic 3D CG shading.

This playbook organizes MAGI-2 prompting into four repeatable building blocks:

1. **4-Beat Time-Coded Storyboards** (for 15–30s narratives and ads)
2. **20-Slot Multimodal Asset Routing** (`@Image1`..`@Image10`, `@Video1`..`@Video5`, `@Audio1`..`@Audio5`)
3. **Anti-Drift Style Locks** (claymation, ink wash, 2D anime, cel animation)
4. **Native Audio Cue Separation** (dialogue, foley, ambience, score)

---

## 1. Quick Spec Reference

| Capability | Specification |
| :--- | :--- |
| **Architecture** | 480B total parameters MoE (~28B active per step), unified audio-video stream |
| **Resolution & Frame Rate** | Native 1080p, 25 fps |
| **Duration** | 4s – 30s single-pass generation |
| **Aspect Ratios** | `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` |
| **Multimodal References** | Up to 20 assets per render (`@Image1–10`, `@Video1–5`, `@Audio1–5`) |
| **Audio Output** | Synchronized lip-sync dialogue, physical foley, ambience, and score |

Deep dive: [MAGI-2 480B MoE Architecture Explained](https://magi-2.online/blog/magi-2-480b-moe-architecture-explained)

---

## 2. The 4-Beat Storyboard Template (30 Seconds)

Use explicit time windows so camera movement, character blocking, and sound events align cleanly instead of competing:

```text
[STYLE & LENS]
Medium-format 35mm cinema lens, soft overcast daylight, natural film grain, grounded handheld micro-movement.

[CAST & ASSETS]
@Image1 is the lead barista (olive apron, short dark hair).
@Image2 is the ceramic pour-over dripper on a walnut counter.
@Audio1 sets the barista's calm, warm vocal timbre.

[BEAT 1 | 0s–7s | Establishing + Action]
Medium shot across the walnut counter. @Image1 pours a thin spiral of steaming water into @Image2.
Audio: soft kettle pour hiss, quiet morning café room tone, muffled distant street traffic.

[BEAT 2 | 7s–15s | Reaction + Dialogue]
Smooth push-in to chest-up close-up on @Image1 looking slightly off-camera toward a customer.
Dialogue (@Audio1): "First bloom takes thirty seconds—that's where the citrus aroma opens up."
Audio: crisp ceramic clink as the kettle returns to the coaster.

[BEAT 3 | 15s–23s | Cutaway Detail]
Macro top-down insert of dark crema swelling inside @Image2, light steam curling through morning sunbeams.
Audio: subtle liquid drip rhythm, soft acoustic guitar harmonics fading in underneath.

[BEAT 4 | 23s–30s | Resolution]
Pull back to two-shot as @Image1 slides the warmed cup forward with a relaxed smile.
Audio: cup sliding softly across wood, warm final guitar chord resolving cleanly at 29.5s.
```

Full guide: [MAGI-2 30-Second Long Video Storyboarding Guide](https://magi-2.online/blog/magi-2-30-second-long-video-storyboarding)

---

## 3. 20-Slot Multimodal Asset Routing Matrix

Instead of dumping all references into one unindexed folder, assign dedicated slots so continuity holds across angle changes and multi-shot sequences:

| Slot Group | Recommended Allocation | Prompt Binding Example |
| :--- | :--- | :--- |
| `@Image1` – `@Image3` | Primary character turnaround (front, 3/4, profile) | `Keep @Image1 facial structure and jacket stitching consistent` |
| `@Image4` – `@Image6` | Secondary character or hero product angles | `Hero bottle from @Image4 rests on marble table @Image7` |
| `@Image7` – `@Image10` | Environment plates, lighting keys, texture swatches | `Match warm tungsten backlight and rain-wet asphalt from @Image8` |
| `@Video1` – `@Video3` | Camera motion and blocking references | `Follow the slow orbital dolly speed of @Video1` |
| `@Video4` – `@Video5` | Secondary motion or cloth/fluid physics reference | `Match cloak wind cadence from @Video4` |
| `@Audio1` – `@Audio2` | Character voiceprints (speaker A / speaker B) | `@Image1 speaks using the vocal tone of @Audio1` |
| `@Audio3` – `@Audio5` | Music bed, foley stems, ambient room tone | `Layer @Audio3 rain ambience at -18dB under dialogue` |

Workflow walkthrough: [MAGI-2 20-Reference Character Consistency Workflow](https://magi-2.online/blog/magi-2-reference-to-video-20-assets-guide)

---

## 4. Anti-Drift Style Locks (Stop Stylized Footage From Turning Into Generic 3D)

When rendering non-photorealistic mediums (stop-motion clay, Chinese ink wash, hand-painted 2D anime), camera rotations often trigger realism drift after second 4. Lock three layers explicitly:

1. **Surface Imperfection Layer**: Name the physical flaw (`visible thumbprints on matte plasticine clay`, `dry-brush charcoal bleed on rough Xuan paper`, `uneven ink line weight with flat cel shadows`).
2. **Lighting Boundary Layer**: Forbid unwanted shading (`matte clay diffuse light, zero glossy subsurface scattering`, `flat 2D cel shading with hard shadow edges, no volumetric 3D bloom`).
3. **Motion Cadence Layer**: Match frame feel (`stop-motion stepped cadence on twos`, `limited 2D anime smear frames on fast turns`).

### Example: Stop-Motion Claymation Prompt

```text
Tactile stop-motion claymation diorama shot on a miniature tabletop stage.
Matte plasticine characters with subtle thumbprint textures, stitched felt coats, and hand-painted wooden props.
Soft practical studio key light, shallow macro depth of field, zero glossy 3D CG specular highlights.
Stepped stop-motion animation cadence on twos.
A small clay fox carefully balances a brass lantern on a snowy pine branch while tiny cotton-wool snowflakes drift past.
Audio: crisp miniature footsteps on sugar-snow, gentle brass lantern creak, whimsical pizzicato strings.
```

---

## 5. Production Cost-Saving Iteration Loop

Don't burn full 30-second renders on untested prompts:

1. **Stage 1 — 4–6s Look-Dev Test**: Validate character likeness (`@Image1`), surface style lock, and voice tone (`@Audio1`) in a short 4–6s render.
2. **Stage 2 — 12–15s Blocking Test**: Verify camera motion (`@Video1`) and dialogue timing across two beats.
3. **Stage 3 — Full 25–30s Hero Render**: Lock all validated slots and expand the 4-beat script for final 1080p delivery.

---

## Links & Resources

- **Online Studio**: [https://magi-2.online/](https://magi-2.online/)
- **First/Last Frame Transitions**: [MAGI-2 Image-to-Video & Transition Guide](https://magi-2.online/blog/magi-2-image-to-video-first-last-frame)
- **Contact**: `hello@magi-2.online`

---

> *Disclaimer: `magi-2.online` is an independent web studio and community resource for MAGI-2 AI video generation workflows.*
