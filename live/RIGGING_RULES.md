# Lea Monde Living World — Motion & Rigging Ruleset

Every 2.5D character and room pack in `leamonde-assets/live/` follows these five rules so animations transition smoothly across all 8 staff with 100% anatomically connected bodies, zero neck seams, and zero floating limbs.

---

## 1. Keep the Core Head Live, Animate the Connected Body (`seq_*.webp`)

- **Collar-front 3-layer anatomy (`collar_front: true`):** Every character's core rig comes from a single 2K Nano Banana 3 `task="svg_layering"` call producing:
  - `head.webp`: full face + continuous neck extending below the collar/neckerchief line (tucks *behind* `torso.webp` so `±3°` head tilts never show a neck cutout seam).
  - `torso.webp`: neutral resting outfit + collar/neckerchief with an empty neck cutout.
  - `hair_front.webp`: front hair locks draped in front of the shoulders/collar.
- **4-frame connected body action strips (`seq_<name>.webp`, `3072×1024`):**
  - **NEVER** float a detached arm cutout over a resting torso sleeve (causes double-arm/floating-limb artifacts).
  - Instead, every upper-body action (lifting a wine glass/teacup, pouring, holding swatches, gesturing) is generated as a **single 2×2 NB3 progressive motion strip** (`25% → 50% → 75% → 100%`) where the **entire shoulder, sleeve, elbow, hand, and prop** deform naturally as one connected human body.
  - Each frame is rigidly collar-aligned to `torso.webp` and head-cleared cleanly above the collar line so the live 60fps collar-front `head.webp` + `face_atlas.webp` + `hair_front.webp` remain active on top—**zero head snap, continuous blinking and lip-sync, and 12fps *Archer*-style connected body motion (~80–90ms/cel)**.
- **Full-body poses (`pose_*.webp`)** are reserved strictly for genuine torso/head forward leans (e.g. leaning down to write in a notebook) and MUST include a halfway `mid_pose` cel (`write_mid`).

---

## 2. Physical Staging & Foreground Prop Continuity

- **Same-side prop pickup:** Always lift a resting tabletop prop with the hand on the *same side* of the desk/table so props never teleport across the torso.
- **Reach-Before-Swap (`fg_swap_frame: 2`):** Never bury or slice a lifted prop behind `fg_no_cup.webp`!
  - **Frame 1 (`fg.webp` still shows the resting prop):** Character's arm/shoulder reaches naturally toward the prop on the table (no duplicate prop in hand yet).
  - **Frame 2 (`fg_no_cup.webp` swaps here):** Hand lifts the prop **100% above the foreground desk/table silhouette**, directly above its resting spot.
  - **Frames 3–4:** Smooth connected arc to poised hold position, clear of `hair_front.webp`.
- **Prop-aware head erasure:** `avatars.assemble_action_strip()` erases head/hair above `chin_y` cleanly, and below `chin_y` (inside deep V-neck/collar cutouts) preserves any moving foreground prop + ink outline that differs from `head.webp` skin—so a lifted cup/glass never gets clipped by the collar cutout.
- **No back-wall interactive props:** Stage interactive props on the foreground desk/counter or an angled 3/4 side wall—never flat behind the character's head.

---

## 3. One Body, One Path (State-Machine Choreography)

- **Always route through Neutral (frame `0`):** Enter plays forward `0 → 1 → 2 → 3 → 4`; exit plays smoothly in reverse `4 → 3 → 2 → 1 → 0`. Never jump directly between two non-idle actions—any active sequence always unwinds back to Neutral before another sequence or full-body lean starts.
- **Head-level settle before full-body leans:** Smoothly damp `headAngle` / `headNodY` toward `0` before/during full-body poses (`write_mid` → `binder_write`).
- **Calm timing:** Debounce `thinking` prop triggers by `≥ 650ms` and enforce `min_hold_ms` (`1600–2100ms`) so brief pauses never cause frantic twitching.

---

## 4. Visual & Color Continuity

- **Color-locked `face_atlas.webp`:** Assemble all 10 face cels (`blink`, `thinking`, `glance_notes`, `brow_warm`, `speak_soft`, `speak_open`, `speak_wide`, `speak_oo`, `speak_ee`, `speak_fv`) through `avatars.assemble_face_atlas` (`_color_match_face_cel`), which matches only perimeter skin pixels, locks lip color across visemes to `head.webp`, adds eyebrow headroom (`ey - 64`), and pastes un-premultiplied RGBA.
- **Full-bleed canvas whip-pan transitions:** Cross-staff live switches silently preload/cache offscreen and render an edge-to-edge opaque 7-tap horizontal directional motion-blur whip-pan directly on `<canvas>` (zero call-screen peek or fallback circle flash).
- **Consistent lighting:** Every wide 3:2 room ships with pixel-locked `bg_day.webp` and 3000K `bg_evening.webp` plus matching `evening_grade` in `room.json`.

---

## 5. Automated Pre-Ship Validation & Visual QA Critic Gate

Before committing any character or room pack, run the validator and Visual QA Critic from `leamonde-staff`:

```bash
.venv/bin/python -m staff.world validate
.venv/bin/python -m staff.world qa <character> --out-dir /tmp/world_qa [--vision]
```

**Tier 1 (Deterministic Pixel/Mask Critic — runs in `validate` & `pytest`):**
1. `world_manifest.json` integrity — every listed file exists on disk.
2. `collar_front: true` + `head.webp`, `torso.webp`, `hair_front.webp`, `face_atlas.webp` present with true RGBA.
3. Perimeter skin delta `< 10 RGB` across face atlas cels vs. `head.webp`.
4. Every connected `sequence` in `rig.json` has `frames >= 3`, `seq_<name>.webp` on disk with true RGBA, exact width `frames * 768`, and valid room `fg_layer`.
5. Every primary full-body `pose` in `rig.json` declares a `mid_pose` that exists on disk.
6. Every room has `bg_day.webp`, `bg_evening.webp`, `fg.webp`, and every `fg_layer` referenced by character sequences/poses.
7. **Visual Clipping & Detachment Checks (`staff/world_qa.py`):**
   - `prop_head_clip`: blocks any V-neck/collar cutout slicing into a moving prop.
   - `fg_prop_occlusion`: blocks props buried or sliced behind `fg_no_cup.webp` on `fg_swap_frame`.
   - `hair_over_prop`: blocks raised props colliding behind `hair_front.webp`.
   - `detached_limb`: blocks floating/disconnected arm or hand islands in `seq_*.webp`.

**Tier 2 (Multimodal Vision Critic):**
- Renders zoomed runtime-composited contact sheets (`IDLE → F1..F4`, `IDLE → MID → POSE`) in exact `avatar-rig.js` Z-order and audits every frame with a strict skeptical Animation QA Director rubric (`prop_clipping`, `prop_continuity`, `anatomy_detachment`, `color_and_lighting`, `motion_smoothness`).
