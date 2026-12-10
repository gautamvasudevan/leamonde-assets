# Lea Monde Living World — Motion & Rigging Ruleset

Every 2.5D character and room pack in `leamonde-assets/live/` follows these five rules so animations transition smoothly across all 8 staff without neck seams, color pops, or teleporting limbs.

---

## 1. Keep the Core Puppet Alive (Limb Overlays vs. Full-Body Swaps)

- **Collar-front 3-layer anatomy (`collar_front: true`):** Every character's core rig is generated from a single 2K Nano Banana 3 `task="svg_layering"` call producing:
  - `head.webp`: full face + continuous neck extending below the collar/neckerchief line (tucks *behind* `torso.webp` so `±3°` head tilts never show a neck cutout seam).
  - `torso.webp`: outfit + collar/neckerchief with an empty neck cutout.
  - `hair_front.webp`: front hair locks draped in front of the shoulders/collar.
- **Default to pivoted arm overlays (`arm_*.webp`)** for upper-body gestures and tabletop pickups/holds (teacup, wine glass, kettle, swatches, conversational gestures). The live collar-front rig stays running continuously at 60fps—zero head-angle snap and uninterrupted lip-sync, blinking, and nods.
- **Reserve full-body poses (`pose_*.webp`) strictly for genuine torso displacement** (leaning forward to write, turning to an angled side station).

---

## 2. Occluded Entry & Pixel-Matched Prop Handoffs

- **Occluded limb entry/exit:** Draw `arm_*.webp` *behind* the foreground desk/table (`fg.webp`), and extend every sleeve all the way to the bottom frame edge (`y = 100%`) so sliding vertically never reveals a cut-off cuff.
- **Exact tabletop prop handoff:** When an arm lifts a resting prop (`fg.webp` → `fg_no_cup.webp`), measure the exact `(rest_dx, rest_dy)` pixel offset between the resting prop on `fg` and the held prop in `arm_*`. Fade fingers onto the resting prop during `0..fg_swap_at` (~14%), swap `fg_layer` at exact pixel overlap, then glide smoothly along a cubic ease-in-out curve to `1.0`.
- **No back-wall interactive props:** Stage interactive props on the foreground desk/counter or an angled 3/4 side wall—never flat behind the character's head.
- **Same-side prop pickup:** Always lift a foreground prop with the hand on the *same side* of the desk so props never teleport across the character's torso.

---

## 3. One Body, One Path (State-Machine Choreography)

- **Always route through Neutral (`Home`):** Never jump directly between two non-idle actions. Mutually exclusive arms must smoothly lower back behind the desk (`progress < 0.08`) before a different arm rises or a full-body lean begins.
- **Mandatory in-between (`mid_pose`) for every full-body pose:** Every primary full-body pose in `rig.json` (e.g. `binder_write`) MUST declare a halfway `mid_pose` (`write_mid`) so entry and exit run `idle → mid (140–160ms) → pose` and reverse.
- **Head-level settle before full-body leans:** Smoothly damp `headAngle` / `headNodY` toward `0` while preparing to enter a full-body lean so there is no angular snap.
- **Calm timing & secondary life:**
  - Debounce `thinking` prop triggers by `≥ 650ms` so brief conversational pauses never flash props.
  - Enforce `min_hold_ms` (`1500–2100ms`) unless interrupted by an urgent tool beat.
  - Give settled arms subtle low-amplitude secondary motion (`swirl_deg`/`swirl_px`, `voice_bob_px`/`voice_tilt_deg`) so nothing freezes dead.

---

## 4. Visual & Color Continuity

- **Color-locked `face_atlas.webp`:** Assemble all 10 face cels (`blink`, `thinking`, `glance_notes`, `brow_warm`, `speak_soft`, `speak_open`, `speak_wide`, `speak_oo`, `speak_ee`, `speak_fv`) through `avatars.assemble_face_atlas` (`_color_match_face_cel`), which matches only perimeter skin pixels, locks lip color across visemes to `head.webp`, adds eyebrow headroom (`ey - 64`), and pastes un-premultiplied RGBA.
- **Full-bleed canvas whip-pan transitions:** Cross-staff live switches silently preload/cache offscreen and render an edge-to-edge opaque 7-tap horizontal directional motion-blur whip-pan directly on `<canvas>` (zero call-screen peek or fallback circle flash).
- **Consistent lighting:** Every wide 3:2 room ships with pixel-locked `bg_day.webp` and 3000K `bg_evening.webp` plus matching `evening_grade` in `room.json`.

---

## 5. Automated Pre-Ship Validation Gate

Before committing any character or room pack, run the pack validator from `leamonde-staff`:

```bash
.venv/bin/python -m staff.world validate
```

It enforces:
1. `world_manifest.json` integrity — every listed file exists on disk.
2. `collar_front: true` + `head.webp`, `torso.webp`, `hair_front.webp`, `face_atlas.webp` present with true RGBA (`alpha` spanning `0..255`).
3. Perimeter skin delta `< 10 RGB` across face atlas cels vs. `head.webp`.
4. Every `arm` in `rig.json` has `arm_<name>.webp` with true RGBA and sleeve reaching the bottom edge (`y >= height - 8`).
5. Every primary full-body `pose` in `rig.json` declares a `mid_pose` that exists on disk.
6. Every room has `bg_day.webp`, `bg_evening.webp`, `fg.webp`, and every `fg_layer` referenced by character poses/arms.
