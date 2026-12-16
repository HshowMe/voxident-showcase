# Data formats & outputs

[← Back to README](../README.md)

## Inputs

| Modality | Accepted | Notes |
| --- | --- | --- |
| Panoramic, periapical, bitewing | DICOM (`.dcm`), PNG, JPEG, TIFF, BMP | Modality is declared at study level. Intraoral images can be arranged on the FMX board. |
| CBCT | NIfTI (`.nii`, `.nii.gz`) | Physical spacing, origin and direction are honoured. |
| CBCT | ZIP or `.CT` archive with **one** complete regular DICOM slice series | Converted to a volume without altering intensity values; the original archive is retained. |
| CBCT | Folder of loose DICOM slices | Packaged on the server and validated like an archive. Unrelated files and mixed series are rejected, not silently dropped. |
| DICOM network | Optional PACS (Orthanc) webhook | Series arrive through a token-checked webhook and are matched to patient and study records. |

**Limits (defaults, configurable):** 64 MiB per 2D upload, 512 MiB per CBCT upload, a pixel cap for images, a voxel cap for volumes, and byte and file-count caps for archives.

## Conventions

- **Tooth numbering:** FDI (ISO 3950). Permanent quadrants are 11–18 upper right, 21–28 upper left, 31–38 lower left and 41–48 lower right; primary teeth are 51–85. Right and left are the patient's.
- **2D coordinates:** original image pixels (`x, y`). No millimetre calibration is assumed for 2D images.
- **3D coordinates:** patient LPS, in millimetres. Volumes are reported in mm³.
- **Model class indices are not FDI numbers.** The conversion is explicit and validated, and duplicate or unknown final numbering fails rather than overwriting another tooth's evidence.

### CBCT label map

| Label | Structure |
| --- | --- |
| `0` | Background |
| `11–18`, `21–28`, `31–38`, `41–48` | Individual permanent teeth (FDI) |
| `100` / `101` | Maxilla / mandible |
| `102` / `103` | Left / right mandibular canal |
| `104` / `105` | Left / right maxillary sinus |
| `108` | Pharynx |
| `109` / `110` / `111` | Bridge / crown / implant |

The fusion step also reserves `106` / `107` for pulp chamber and root-canal filling material, but the currently deployed models **do not predict them** (see [Roadmap](roadmap.md)).

## Outputs per job

| 2D | CBCT |
| --- | --- |
| Findings JSON (boxes or masks, confidences, assigned tooth) | Findings JSON (structures, volumes, mesh index, coverage) |
| FDI dental chart JSON (presence and numbering status per tooth) | Fused label map (NIfTI, source geometry) |
| Compressed instance masks | One STL per structure (LPS mm, unsmoothed) |
| Overlay preview image | Intermediate model predictions (retained for audit) |

### Result schema (abridged)

```jsonc
{
  "analysis_status": "completed | partial",
  "components": {
    "<component>": { "status": "supplied | not_run | unavailable | failed", "reason": "…" }
  },
  "numbering_scheme": "FDI",
  "coordinate_frame": "original_image_pixels_xy",   // 2D
  "findings": [
    {
      "finding_id": "ai-…",
      "condition": "caries",
      "confidence": 0.97,
      "bbox": [x1, y1, x2, y2],                     // 2D, source pixels
      "assigned_tooth_fdi": 17,
      "geometry_type": "affected_tooth_box"         // when no lesion mask exists
    }
  ],
  "dental_chart": { "17": { "present": true, "presence_status": "detected",
                            "numbering_status": "suggested", "conditions": ["caries"] } },
  "volume_measurements": { "tooth_47": 629.53 },    // CBCT, mm³
  "limitations": ["…"]
}
```

The **reviewed** result keeps the same shape and adds clinician decisions (accepted/rejected findings, manual findings, corrected numbering, presence states, notes, evidence). It is stored alongside the raw result with its revision number, never instead of it.

## Exports & reports

| Output | Available when | Content |
| --- | --- | --- |
| Original download | Any time after upload | Exact retained bytes |
| Masks / STL / previews | After successful processing (current attempt) | Pipeline artifacts |
| Clinician PDF | After a saved review | Revision, reviewer, coverage, findings, evidence, limitations |
| Patient PDF | Current revision **approved** and analysis complete | Plain-language template wording |
| Approved structured export (JSON) | After approval | Reviewed findings with provenance |
| Combined clinician bundle | Saved clinician reports of one patient | Hash-pinned manifest, full-field previews, appendices, PDF |

## Training-data tooling

- **2D:** COCO-format annotations, with separate files for the tooth and condition models. A validator checks category names and order, polygon geometry and image references; a splitter separates combined exports.
- **CBCT:** a dataset writer converts DICOM cases and integer masks into an nnU-Net raw dataset (contiguous label remapping, explicit train/held-out/unlabelled split manifest).
- **De-identification:** DICOM utilities clear configured identifying tags and private tags, replace UIDs consistently, and support salted pseudonyms and date shifting. They can reject images flagged as having burned-in annotations. Burned-in pixels are not removed automatically.

> Splits must keep each patient's images together. The tooling detects duplicate filenames across splits but cannot prove patient-disjointness without patient identity metadata.

## Image credits in this repository

- CBCT figures: real Voxident pipeline outputs (label maps and STL surfaces) rendered for presentation. Case identifiers have been removed.
- Panoramic figure: the source radiograph is from the public DENTEX 2023 dataset (Hamamci et al.), licensed CC BY-NC-SA 4.0. The overlay is Voxident output, and the equipment-label strip was cropped. This figure is shared under the same licence.
