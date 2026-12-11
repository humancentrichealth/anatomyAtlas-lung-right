# Asset status — lung_right

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `lung_right` |
| system | `respiratory` |
| sex | `common` |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/lung_right.vibe` (18609 bytes) |
| working_dir | `working/lung_right/` |
| working_10d_bytes | 54400 |
| teaching_cut | working/lung_right/r10b-retry/  
  stamp `20261202-181723-743381-53616-a6031fbc`  
  HMC SHA-256 `72fc9003840c676936a5b9293cb109d5d45cfa767e7d952c806ea550e9919291` |
| named_parts | superior lobe, middle lobe, inferior lobe, main bronchus, pulmonary artery, pulmonary vein, middle-lobe consolidation |
| recipe | wrap loft remesh CC1; three open-path masses (superior high, middle anterior, inferior posterior-low); hilum tubes; sagittal bisect wrap + masses. No hollow-shell union. compile_emf [6,6,6]. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named three lobes plus hilum tubes so a welfare conversation can point at middle-lobe pneumonia, an obstructed right main bronchus, or a hilar vessel.

## Evidence

Independent supervisor R10B, native stills `working/lung_right/r10b-retry/`. Live front: orange cylinder on the anterior-lateral of the salmon middle lobe; a finger can land on it. Side and 3Q repeat the same distinct colour. Cutaway 3Q shows a small orange sliver. Host three path-masses and hilum stay teaching_cut. Schematic (pelvis-class). **overlay_ok=true**. Visual gate **FAIL**. Not pathology-grade. Not promoted.

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Seat the orange middle-lobe consolidation flush to the anterior middle surface (it is nameable; it still reads as a stub). Close remaining air between the three path-masses. Do not promote.

## History

- 2026-12-02 — Independent supervisor R10B **overlay_ok=true** (HP:0002090 orange middle-lobe nameable on live front/side/3Q). Keep **teaching_cut**. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — r10b-retry produce. stamp `20261202-181723-743381-53616-a6031fbc` HMC SHA-256 `72fc9003840c676936a5b9293cb109d5d45cfa767e7d952c806ea550e9919291` 10d 54400 bytes. Alleged **teaching_cut**. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R10 **overlay_ok=false** (HP:0002090 orange path-mass buried inside salmon middle; not nameable on live or cutaway). Keep **teaching_cut**. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — r10-retry produce. stamp `20261202-181314-349173-42760-32bd5667` HMC SHA-256 `c17feef4e9378141ce30d3eef3b0f652375959aa00186de584ed75583cf09535` 10d 54144 bytes. Alleged **teaching_cut**. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9B **teaching_cut**. Native stills: three path-masses at distinct centres (superior high, middle anterior, inferior posterior-low) plus hilum tubes. Not a snowman. Visual gate **FAIL**. overlay_ok false. Not promoted.
- 2026-12-02 — r9b-retry produce. stamp `20261202-154904-341711-36876-086e120c` HMC SHA-256 `4250b99f01762f9f2985a54cfcc16c9a174bf70ee487fd4e0e0c9a9a700b8b6b` 10d 49408 bytes. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9 **named_block_in**. Front is a stacked snowman (horizontal join, not oblique); middle is a thin disk not a full anterior wedge; superior still a floating cap on the side still. Hilum tubes nameable on cut. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — r9-retry produce draft. stamp `20261202-150800-000850-5704-7b374536` HMC SHA-256 `cce1134696f8a76bde4014a4c342d6c489612a302da93c5d3866c15960b75ea7` 10d 614336 bytes. Alleged unchanged **named_block_in**. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor **downgraded** to **named_block_in**. Front and side stills still read as a floating superior cap / horizontal join. Middle lobe is a small anterior patch. Hilum tubes nameable on the cut. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R1-LUNGS v2: one wrap + oblique D-rings + anterior middle wedge, visible hilum, sagittal cut. Producer alleged teaching_cut. Visual gate **FAIL**. Front view still somewhat cap-on-body.
- 2026-12-02 — Teaching CAD v1 produced and reviewed. Alleged **named_block_in**. Visual gate **FAIL**. Horizontal snowman join.
