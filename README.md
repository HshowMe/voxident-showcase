<div align="center">

<img src="assets/hero.png" alt="Voxident: AI dental imaging, organized by tooth, reviewed by clinicians. The banner shows a real 3D segmentation of teeth 25, 27, 47 and 48 from a CBCT scan." width="100%">

<br>

<img alt="Status: research prototype" src="https://img.shields.io/badge/status-research%20prototype-FFC145?style=for-the-badge&labelColor=0B1222">
<img alt="Not a medical device" src="https://img.shields.io/badge/not%20a-medical%20device-FF6B6B?style=for-the-badge&labelColor=0B1222">
<img alt="Modalities: 2D radiographs and 3D CBCT" src="https://img.shields.io/badge/modalities-2D%20%C2%B7%203D%20CBCT-2DE2C4?style=for-the-badge&labelColor=0B1222">
<img alt="Numbering: FDI" src="https://img.shields.io/badge/numbering-FDI-7C8CFF?style=for-the-badge&labelColor=0B1222">

<h3>2D radiographs and 3D CBCT in one workspace.<br>Findings organized by tooth, reviewed by a clinician, delivered as revision-pinned reports and physical-mm 3D models.</h3>

[How it works](#how-it-works) · [Outputs](#real-outputs) · [Review workflow](#clinician-review-workflow) · [Architecture](#architecture--deployment) · [Status & roadmap](#status--roadmap) · [Docs](#documentation)

</div>

> [!IMPORTANT]
> **Voxident is a research prototype. It is not a medical device and is not cleared or approved for clinical use.**
> Every AI output is a suggestion that must be reviewed by a qualified clinician. A missing finding never means a healthy scan.

---

## What Voxident is

Voxident is a dental imaging platform that brings **panoramic, periapical and bitewing radiographs** and **cone-beam CT (CBCT) volumes** into a single clinician workspace. It runs analyses as durable background jobs, arranges the results around the **FDI tooth chart**, and makes the clinician the final authority. Reviewers can edit every suggestion, every save creates a new revision, and reports and exports are pinned to the exact revision that was approved.

It was built around three convictions:

- **Organize everything by tooth.** Findings, masks, surfaces, notes and evidence all attach to an FDI tooth position, so a reviewer always knows which tooth a result refers to.
- **Never hide what the AI did not do.** Each model stage records whether it was `supplied`, `not_run`, `unavailable` or `failed`. Partial coverage stays visible all the way into the report.
- **Keep the original evidence.** Uploaded images and volumes are retained with a SHA-256 hash. The raw AI result is immutable, and clinician edits live in separate, revisioned records.

Project Origin, Development Team & Academic Supervision

Voxident was developed at Saint Petersburg State University (SPbU), Faculty of Mathematics and Mechanics, Saint Petersburg, Russia, as an interdisciplinary research and software development initiative combining artificial intelligence, computer vision, medical image analysis, and clinical dentistry.

Founders & Development Team

**Md Mashrur Islam** — Co-Founder, Technical Lead & AI Researcher.

**Hashem Bin Sumait M.A.** — Co-Founder & Lead Software Developer.

Academic Supervisors

**Yuri Ivanskiy** — Candidate of Physical and Mathematical Sciences, Associate Professor, Department of Economic Cybernetics.

**Lyudmila Yermolaeva** — Doctor of Medical Sciences, Professor, Head of Department.

Related Software Registrations
The development team has also contributed to the development of the following registered software systems:

**Dental X-ray Navigator** — State Registration Certificate No. 2025664428 (2025).

**3D Voyager** — State Registration Certificate No. 2025663637 (2025).

Contact

For academic collaboration, research inquiries, technical discussions, or project-related correspondence:

Md Mashrur Islam

Email: m.mashrur.islam@gmail.com

Institutional affiliation: Saint Petersburg State University, Faculty of Mathematics and Mechanics, Saint Petersburg, Russia.

Voxident is research software. Its presentation here does not imply institutional endorsement or regulatory approval.

## Key capabilities

<table>
<tr>
<td width="33%" valign="top">

### 🦷 2D radiographs
FDI tooth numbering with instance masks and condition detection assigned to individual teeth. Uncertain numbering is flagged rather than guessed, and a tooth that wasn't detected is never reported as missing.

</td>
<td width="33%" valign="top">

### 🧊 3D CBCT
Segmentation of individual teeth with FDI numbers, fused with jaw anatomy (maxilla, mandible, mandibular canals, maxillary sinuses, pharynx) and restorations (crowns, bridges, implants) on one physical grid.

</td>
<td width="33%" valign="top">

### 📐 Physical geometry
Structure volumes in mm³ and STL surfaces that keep scanner spacing, origin and direction (LPS millimetres). Linked axial, coronal and sagittal viewing with crosshairs.

</td>
</tr>
<tr>
<td valign="top">

### 👩‍⚕️ Clinician review
Clinicians can accept or reject findings, renumber teeth, add findings, notes and measured evidence, and mark presence states. Saves are revisioned, and concurrent edits conflict instead of overwriting each other.

</td>
<td valign="top">

### 📄 Reports & exports
Clinician PDFs pinned to a revision, patient PDFs only after approval, an approved structured JSON export, STL/mask/original downloads and combined multi-study clinician bundles.

</td>
<td valign="top">

### 🔐 Clinic-grade plumbing
OIDC sign-in with role-based access, clinic tenancy, encrypted patient demographics, an audit log, encrypted backup/restore, patient erasure tooling and DICOM de-identification utilities.

</td>
</tr>
</table>

## Real outputs

Every image in this section is **real output from the Voxident pipeline**, rendered for presentation without editing the predictions. The labels are shown exactly as the models produced them, before any clinician review.

<p align="center">
  <img src="assets/cbct-3d-molars.png" alt="Real CBCT pipeline output: 3D surfaces of teeth 25, 27, 47 and 48 with maxilla, mandible, maxillary sinus and pharynx, on millimetre axes, with a legend of predicted structures and their volumes." width="100%">
</p>

<p align="center"><sub><b>CBCT → 3D.</b> STL surfaces exported by the CBCT worker from a 24 mm (96³ voxel, 0.25 mm) region, with raw marching-cubes geometry and no smoothing. The legend volumes are the values recorded in the job result.</sub></p>

<p align="center">
  <img src="assets/cbct-slices.png" alt="Real CBCT pipeline output: axial, coronal and sagittal slices through tooth 47 with the fused segmentation overlaid in colour, orientation letters and 5 mm scale bars." width="100%">
</p>

<p align="center"><sub><b>CBCT → label map.</b> The same job's fused segmentation, overlaid voxel for voxel on the scan it came from. Some model errors are visible here (a jaw-bone label on the wrong arch, an upper tooth left unsegmented). That is exactly why every result goes to clinician review.</sub></p>

<p align="center">
  <img src="assets/panoramic-output.png" alt="Real 2D pipeline output on a public panoramic radiograph: 26 teeth outlined and FDI-numbered by quadrant colour, six with uncertain numbering marked with a question mark, and six caries finding boxes with confidence scores." width="100%">
</p>

<p align="center"><sub><b>Panoramic → teeth & findings.</b> Output of the opt-in research panoramic model on a public radiograph: 26 teeth, 6 uncertain numberings (“?”) and 6 affected-tooth caries boxes. Source radiograph: DENTEX 2023 dataset (Hamamci et al.), CC BY-NC-SA 4.0. Overlay added and the equipment-label strip cropped.</sub></p>

<details>
<summary><b>One more CBCT example: restorations</b></summary>
<br>
<p align="center">
  <img src="assets/cbct-3d-restorations.png" alt="Real CBCT pipeline output from an anterior region: tooth surfaces with crown, bridge and implant labels, mandible, maxilla, right maxillary sinus, right mandibular canal and pharynx." width="100%">
</p>
<p align="center"><sub>An anterior region with crown, bridge and implant labels. The tooth labels are unreviewed: several separate incisors share one FDI number here, which is the kind of numbering error clinicians correct during review.</sub></p>
</details>

## How it works

<p align="center">
  <img src="assets/pipeline.png" alt="Voxident analysis pipeline: 01 ingest and validate, 02 durable job queue, 03a 2D models or 03b 3D models, 04 structured result with coverage states, 05 clinician review, 06 reports and exports." width="100%">
</p>

| Stage | What happens |
| --- | --- |
| **1 · Ingest** | Uploads are bounded by size, pixel and voxel limits. Archives and DICOM series are checked for completeness, slice gaps and physical geometry. The original file is kept with its SHA-256 hash. DICOM can also arrive through an optional PACS webhook. |
| **2 · Queue** | The job is persisted *before* dispatch to separate `xray2d` and `cbct3d` worker queues. Each attempt writes to its own folder, and retries replay the saved dispatch settings. |
| **3a · 2D models** | Tooth instance segmentation with FDI numbering, plus condition detection assigned to the overlapping tooth. Default backend: Mask R-CNN (Detectron2). An opt-in research backend is available for panoramic images. |
| **3b · 3D models** | nnU-Net v2 tooth semantic and instance segmentation, FDI numbering (majority or minimum-cost assignment), and a jaw-anatomy and restoration model. The outputs are fused on the scan's physical grid. |
| **4 · Result** | Per-tooth findings and chart, masks, mm³ volumes and STL surfaces, with a coverage state for every component. |
| **5 · Review** | The clinician edits a draft. Every save creates a new revision, and approval is bound to one specific revision. |
| **6 · Deliver** | Clinician and patient PDFs, approved structured export, 3D and mask downloads, and combined clinician bundles. |

More detail: [docs/pipeline.md](docs/pipeline.md).

## Clinician review workflow

```mermaid
flowchart LR
    A[Select clinic,<br>patient & study] --> B[Upload image<br>or CBCT]
    B --> C{Analysis mode}
    C -- AI suggestions --> D[Background job]
    C -- Manual review --> E[Review workspace]
    D --> E
    E --> F[Edit findings,<br>teeth, evidence]
    F --> G[Save review<br>new revision]
    G --> E
    G --> H{Approve?}
    H -- complete analysis --> I[Approved revision]
    H -- partial analysis --> J[Clinician PDF only]
    I --> K[Patient PDF ·<br>approved export]
```

- **2D review:** boxes on the original image, an FDI chart with tooth cards, numbering and presence correction, accept/reject, manual findings, notes and evidence annotations (distance, angle, arrows). The states *uncertain*, *outside field of view* and *confirmed missing* stay distinct.
- **CBCT review:** linked axial/coronal/sagittal planes in patient coordinates with crosshairs and intensity windows, manual arch/panoramic and oblique sampling, a shared tooth selection across slices, chart and 3D surfaces, and on-demand STL preview.
- **FMX board:** an anatomical 18-view layout for intraoral series. The original images and the review are stored separately.
- **Partial results stay honest:** if any required model stage was not supplied, complete-analysis approval, patient release and approved export are blocked. Staff can still review the result and generate a clinician PDF.

More detail: [docs/review-workflow.md](docs/review-workflow.md).

## Architecture & deployment

<p align="center">
  <img src="assets/architecture.png" alt="Voxident reference deployment: clinician browser through Traefik to a FastAPI core with Keycloak identity; PostgreSQL, Redis and shared job storage; separate xray2d and cbct3d workers; optional Orthanc, OHIF viewer, MinIO and Triton." width="100%">
</p>

| Layer | Technology |
| --- | --- |
| API & UI | Python · FastAPI (`/api/v1`) · SQLAlchemy + Alembic migrations · browser review app served by the API (no separate frontend build) |
| Jobs | Celery workers on Redis, with separate 2D and CBCT queues, late acknowledgement and single-task prefetch |
| Data | PostgreSQL (jobs, reviews, reports, audit) · shared job storage for originals, masks, meshes and PDFs |
| Identity | Keycloak (OIDC, browser PKCE client, RS256 JWT, realm roles) |
| AI runtime | PyTorch · Detectron2 (Mask R-CNN) · nnU-Net v2 · MONAI · CPU or CUDA |
| Reports | HTML templates rendered to PDF (WeasyPrint) |
| Optional | Traefik reverse proxy · Orthanc PACS + DICOMweb webhook · OHIF viewer · MinIO object storage · Triton inference server |

The whole stack is described as Docker Compose services, built on a CUDA 11.8 image. More detail: [docs/architecture.md](docs/architecture.md).

## Data formats

| | Input | Output |
| --- | --- | --- |
| **2D** | DICOM (`.dcm`), PNG, JPEG, TIFF, BMP · panoramic, periapical, bitewing, FMX series | Findings JSON (boxes or masks in source pixels), FDI chart, instance masks, overlay preview |
| **CBCT** | NIfTI (`.nii`, `.nii.gz`), a ZIP/`.CT` archive holding one complete DICOM series, or a folder of loose DICOM slices | Fused label map (NIfTI), per-structure STL in LPS mm, volumes in mm³, findings JSON |
| **Reports** | — | Clinician PDF, patient PDF (after approval), approved structured JSON, combined clinician bundles (HTML preview + PDF) |

<details>
<summary><b>Structured result: abridged, in the current result schema, with values from the examples above</b></summary>

```jsonc
// 2D (abridged)
{
  "modality": "panoramic",
  "numbering_scheme": "FDI",
  "coordinate_frame": "original_image_pixels_xy",
  "analysis_status": "partial",                       // completed | partial
  "components": {
    "tooth_detection": { "status": "supplied" },
    "conditions":      { "status": "supplied" }       // supplied | not_run | unavailable | failed
  },
  "findings": [
    { "finding_id": "ai-1", "condition": "caries", "confidence": 0.99,
      "bbox": [336.4, 373.3, 483.3, 485.0], "assigned_tooth_fdi": 47,
      "geometry_type": "affected_tooth_box" }
  ],
  "dental_chart": {
    "11": { "present": true, "presence_status": "detected",
            "numbering_status": "suggested", "conditions": [] }
  },
  "limitations": ["Undetected teeth require clinician review; absence is not confirmed."]
}
```

```jsonc
// CBCT (abridged)
{
  "segmented_structures": ["tooth_25", "tooth_27", "tooth_47", "tooth_48", "maxilla", "mandible", "pharynx"],
  "volume_measurements": { "tooth_47": 629.53, "tooth_48": 558.62 }, // mm³
  "mesh_paths": { "tooth_47": ".../meshes/tooth_47.stl" },
  "components": { "segmentation": { "status": "supplied" }, "conditions": { "status": "not_run" } },
  "analysis_status": "partial",
  "limitations": ["Pathology analysis was not requested; segmentation only."]
}
```

</details>

More detail: [docs/data-and-outputs.md](docs/data-and-outputs.md).

## Security & privacy posture

- **Access control:** Keycloak OIDC tokens are verified for signature, audience, issuer and expiry. Roles are `admin`, `dentist`, `radiologist`, `assistant` and `patient`, and approving requires a clinician role.
- **Clinic tenancy:** strict mode requires a clinic header and a matching membership, and a realm admin gets no bypass. Patients see only their own approved report.
- **Patient data:** name, date of birth and record number are encrypted at rest (Fernet). Without a valid key, patient operations fail and are never written in plaintext.
- **Audit & operations:** an append-only application audit log, encrypted (GPG) backup with verification and restore, planned patient erasure with recovery receipts, and encryption-key rotation.
- **Data minimization:** DICOM de-identification utilities, path allowlists for server-side files and a token-checked PACS webhook. Optional LLM wording is off by default, and the supported report path uses deterministic templates.

These are engineering controls. They do **not** amount to GDPR or HIPAA compliance or certification. More detail: [docs/security-privacy.md](docs/security-privacy.md).

## Status & roadmap

| ✅ Available today | 🧭 Roadmap |
| --- | --- |
| Patient/study directory, durable jobs, retry, retained originals | Qualified, externally evaluated 2D models with clinician-agreed thresholds |
| 2D review with FDI chart, editable findings and evidence | CBCT condition findings (a per-tooth classifier exists in code; no validated weights yet) |
| CBCT tooth + anatomy segmentation, mm³ volumes and STL export | Full-volume CBCT validated on adequately provisioned hardware |
| Linked CBCT planes, manual panoramic and oblique views, 3D preview | Mask-level CBCT renumbering and segmentation corrections |
| Revision-pinned clinician and patient reports, approved export | Calibrated clinical measurements (canal distance, bone loss) |
| FMX board, combined clinician bundles, clinic collaboration | DICOM SEG/SR push-back to PACS and viewer integration |
| Clinic tenancy, encryption, audit, backup/restore, erasure | Intraoral-scan (STL) fusion, pulp/root-filling anatomy |
| | Implant/orthodontic planning, practice-system integration |

Current honest limits: the processed CBCT examples above cover 24 mm crop regions on a CPU workstation. An uncropped full-scan run has **not** completed on the hardware tested so far, and full-volume and GPU performance are still unverified. The research panoramic model is non-commercial and always reports partial analysis. Full list: [docs/roadmap.md](docs/roadmap.md).

## Documentation

| Doc | What's inside |
| --- | --- |
| [Architecture](docs/architecture.md) | Services, job lifecycle, storage, deployment profile |
| [Pipeline](docs/pipeline.md) | 2D and CBCT model stages, numbering, fusion, profiles, coverage states |
| [Review workflow](docs/review-workflow.md) | Review, revisions, approval rules, reports, FMX, collaboration |
| [Data & outputs](docs/data-and-outputs.md) | Input formats, limits, result schema, exports, conventions |
| [Security & privacy](docs/security-privacy.md) | Identity, tenancy, encryption, audit, operations, limits |
| [Roadmap](docs/roadmap.md) | Status, measured evidence, open work |

## Disclaimer

Voxident is research software. It is **not** a medical device, it has **not** been cleared or approved by any regulator, and it is **not** intended for diagnosis or treatment decisions. Its outputs have not been clinically validated. Every AI suggestion requires review by a qualified clinician, and patient-facing material is released only after clinician approval. Reports carry a *NOT DIGITALLY SIGNED* notice, and partial analyses are marked as such.

---

<p align="center"><sub>© Voxident. All rights reserved. This repository is documentation only.</sub></p>
