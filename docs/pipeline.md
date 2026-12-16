# Analysis pipeline

[← Back to README](../README.md)

<p align="center"><img src="../assets/pipeline.png" alt="Voxident analysis pipeline diagram" width="100%"></p>

2D radiographs and CBCT volumes go through separate pipelines because their geometry and validation rules differ. Both pipelines write the same kind of structured result: per-tooth findings, a coverage state for every component, and a list of limitations.

## 1 · Ingest and validation

| Check | 2D | CBCT |
| --- | --- | --- |
| Formats | DICOM, PNG, JPEG, TIFF, BMP | NIfTI; a ZIP/`.CT` archive with one complete regular DICOM series; a folder of loose DICOM slices (packaged and validated on the server) |
| Size limits | Default 64 MiB per upload, configurable pixel cap | Default 512 MiB per upload, configurable voxel cap, archive byte and file-count caps |
| Geometry | Original pixel frame retained | Spacing, origin and direction preserved; slice gaps, duplicates and mixed series rejected |
| Retention | Original bytes kept with SHA-256 | Original archive kept; converted volume stored beside it |

CBCT ingestion assembles an **already reconstructed** DICOM volume. It does not reconstruct raw scanner projections. The modality is declared by the user and the deployment, not inferred from pixels. A deployment whose 2D AI supports panoramic images only rejects periapical and bitewing AI requests before storing them, while manual review of those images stays available.

## 2 · 2D models

```mermaid
flowchart LR
    I[Radiograph] --> P[Preprocess<br>shared with training]
    P --> T[Tooth instance model<br>FDI classes]
    P --> C[Condition model]
    T --> A[Assign findings<br>to overlapping tooth]
    C --> A
    A --> R[Findings + FDI chart<br>+ coverage]
```

**Default backend: Mask R-CNN (Detectron2).**

- *Tooth model:* R101-FPN instance segmentation over 32 permanent FDI positions, or 52 with primary teeth enabled.
- *Condition model:* R50-FPN over a configurable condition catalogue. The shipped configuration lists 30 conditions (caries grades, periapical lesion, bone-loss patterns, restorations, crowns, root-canal filling, implant, impaction and more).
- Both models need trained dental checkpoints. Inference fails closed without them; generic pretrained weights are never used as a substitute. **A catalogue entry is not trained capability.**
- Training and evaluation tooling is included: COCO-format annotations, FDI-aware horizontal flip augmentation that swaps quadrants correctly, and per-class AP, sensitivity and precision.

**Opt-in research backend (panoramic only).**

- Permanent-tooth FDI numbering plus four affected-tooth finding classes: impacted tooth, caries, deep caries and periapical lesion.
- Uncertain numbering is kept explicit (shown as “?” in the [example output](../assets/panoramic-output.png)).
- Model files are verified byte for byte (SHA-256) before loading.
- Results are **always marked partial**, are not releasable to patients, and are licensed for non-commercial research only.

**Assignment rules.** A finding is assigned to the tooth it overlaps most, via mask containment/IoU or box IoU depending on the backend. Unassigned findings remain visible. A tooth that wasn't detected is recorded as `not_detected`, **never as missing**. Confirmed absence is a clinician decision.

## 3 · CBCT models

```mermaid
flowchart LR
    V[CBCT volume] --> PR[Profile:<br>crop / patch size / device]
    PR --> S[Tooth semantic<br>nnU-Net v2]
    PR --> IN[Tooth instances<br>border / core]
    PR --> AN[Jaw anatomy +<br>restorations]
    S --> N[FDI numbering<br>majority or min-cost]
    IN --> N
    N --> F[Physical-grid fusion]
    AN --> F
    F --> O[Label map · mm³ · STL]
```

| Stage | Behaviour |
| --- | --- |
| Tooth segmentation | nnU-Net v2 semantic and border/core instance networks, converted to tooth instances and resampled back to the source geometry. |
| Numbering | Instances mapped to permanent FDI numbers by **majority** voting over semantic masks, or by **minimum-cost** assignment over full probability maps with spatial priors. The two methods can assign different identities, and neither is assumed to be more accurate. |
| Anatomy & restorations | A separate network labels maxilla, mandible, left/right mandibular canal, left/right maxillary sinus, pharynx, bridge, crown and implant. Its own tooth classes are excluded, so teeth always come from the dedicated tooth models. |
| Fusion | Anatomy is resampled with nearest-neighbour interpolation onto the tooth grid whenever **any** physical property differs (not just array shape). Restorations may override tooth voxels; other anatomy fills only background. Label priority is configurable. |
| Measurements | Per-structure volume in mm³ from voxel counts and physical spacing. |
| Surfaces | Marching-cubes STL per structure, with vertices transformed by the full voxel-to-physical transform (spacing, origin, **direction**) into LPS millimetres. Normals and winding are repaired after any reflection. |

### Inference profiles

| Profile | Processed region | Device / patches | Numbering |
| --- | --- | --- | --- |
| `low` | A crop of up to 96³ voxels (a smoke-test region, not whole-scan delivery). Crop coordinates are saved and the original kept. | CPU, 96³ patches | Minimum-cost |
| `mid` | Complete scan | CPU, 96³ sliding-window patches | Majority |
| `high` | Complete scan | CUDA, original network patch sizes | Majority; fails explicitly without a GPU |

All profiles reuse the same checkpoints. A profile is a runtime setting, not another trained model. Queued jobs and retries keep the profile they were submitted with.

### Per-tooth condition classification

The code includes a per-tooth 3D multi-label classifier, which works on regions of interest cropped from the fused segmentation, physically aligned and resampled. It comes with a configurable CBCT condition catalogue. **No validated classifier weights are deployed.** In the shipped profiles condition classification is disabled, and results are marked *segmentation only / partial*.

## 4 · Coverage states and partial analysis

Each model component reports one of four states:

| State | Meaning |
| --- | --- |
| `supplied` | Output produced. A successful zero-detection counts too, but that is not proof of health. |
| `not_run` | Intentionally skipped (profile, manual mode, not requested). |
| `unavailable` | Required model resources are absent. |
| `failed` | The stage failed. Another stage succeeding does not create a negative result. |

The overall `analysis_status` is `completed` only when every required component was supplied over the full input. Otherwise it is `partial`. Partial results can be reviewed, downloaded and summarized in a clinician PDF. Complete-analysis approval, patient release and approved export stay blocked. Adding manual findings does **not** turn partial model coverage into complete coverage.

## 5 · What the example outputs show

The images in the README are real outputs. They include visible errors: a jaw-bone label on the wrong arch, an upper tooth left unsegmented, and several incisors sharing one FDI number. They are shown unedited on purpose. Segmentation and numbering are suggestions, and the review workflow exists to catch exactly these cases. See [Review workflow](review-workflow.md).
