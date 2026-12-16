# Status & roadmap

[← Back to README](../README.md)

Here **"Available"** means the capability is implemented in code and exercised by automated or integration checks. It does **not** mean clinical validation, regulatory clearance or acceptance of any particular deployment. Interface completeness, AI accuracy and operational readiness are separate gates.

## Available today

| Area | Implemented | Honest limit |
| --- | --- | --- |
| Core workflow | Patient/study directory and timeline, durable queued jobs with retry, retained originals with hashes, immutable AI results, revisioned reviews, approval-bound reports and exports | Synthetic and integration tests do not establish diagnostic accuracy |
| 2D review | FDI chart and cards, numbering and presence correction, accept/reject, manual findings, notes, evidence annotations | No uncalibrated-mm measurements by design |
| 2D AI | Default Mask R-CNN pipeline (needs dental checkpoints); opt-in research panoramic model with teeth plus four finding classes | Research results are always partial, non-commercial and not patient-releasable |
| CBCT AI | Tooth semantic + instance segmentation, FDI numbering, jaw anatomy and restoration labels, physical fusion, mm³ volumes, STL | Condition classification disabled (segmentation only); full-scan completion not yet demonstrated |
| CBCT viewing | Linked physical planes, manual arch/panorama and oblique sampling, 3D surface preview | Display sampling is not diagnostic resolution |
| Delivery | Clinician and patient PDFs, approved JSON export, FMX board, combined clinician bundles | No verified digital signing |
| Collaboration | Clinic team roles, invitations, notifications, consented and expiring referral grants | In-app delivery only (no email) |
| Operations | Encrypted backup/restore, patient erasure, key rotation, environment checks, clinic-scoped audit | External-store recovery and off-site scheduling not covered |

## Measured evidence (CPU workstation)

These are retained integration measurements, **not** accuracy benchmarks or service-level guarantees.

| Observation | Time | Peak memory |
| --- | ---: | ---: |
| 2D research model, both tasks, one public panorama (whole worker task) | ~24 s | ~1.8 GiB |
| CBCT tooth + anatomy pipeline on a 96³ crop, queued through a real worker | ~60–70 s | ~2.3 GiB |
| CBCT pipeline with minimum-cost numbering on a 96³ crop | ~160–170 s | ~2.7 GiB |

On a workstation with **7.56 GiB RAM and no GPU**, an uncropped ~600³ CBCT run was stopped by the operating system's memory protection before it finished. No full-scan output has been claimed. Full-volume processing is expected to need a dedicated worker with substantially more memory. The 32–64 GiB RAM figure is a planning hypothesis, not a measured minimum. GPU performance and quality are still unverified.

## Roadmap

### Near term: make it trustworthy
- **Qualified 2D models:** permission-cleared data and weights, an explicit modality and dentition scope, patient- and scanner-disjoint external evaluation, and per-condition metrics with clinician-agreed thresholds.
- **Full-volume CBCT:** run on adequately provisioned hardware with measured RAM, VRAM and time, reviewed numbering and boundaries, and worker-loss recovery.
- **CBCT condition findings:** trained per-tooth classifiers with compatible physical ROI metadata and independent per-condition evaluation. Partial status and the approval block stay in place until then.
- **Target-deployment acceptance:** real identity provisioning, strict clinic mode, a full upload → worker → review → report drill on the target services, and backup-restore and revocation drills.
- **Hardening:** fully fail-closed decryption, a non-root container user, pinned images.

### Next: richer 3D review
- **Versioned segmentation corrections:** mask-level FDI renumbering and presence review, with derived meshes. AI originals are never mutated.
- **Calibrated clinical measurements:** reviewed arch geometry, canal distances and bone-loss measurements with explicit label definitions.
- **Standards-based delivery:** DICOM SEG/SR generation in source coordinates, push-back to PACS, and approved results visible in a DICOM viewer.
- **More anatomy:** pulp chamber and root-canal filling segmentation (label slots already reserved).
- **Optical-scan fusion:** intraoral-scan import, reviewed registration initialization and fit quality, persisted transforms and linked views.

### Later: specialist and practice layers
- Intraoral and periodontal analysis with qualified models and validated landmarks.
- Implant planning (library, placement, safety zones, guides) and orthodontic/TMJ/cephalometric workflows. Each needs its own specification and validated geometry.
- Practice-system integration: patient matching, replay-safe approved chart sync, analytics.

## Release gates

Before any clinical use, Voxident would need an external reader and workflow study, subgroup and error analysis, a dataset and checkpoint licence register, a privacy and DPIA review, a quality-management and software-lifecycle process with risk and usability work, deployment security review, and a jurisdiction-specific regulatory assessment. None of these is claimed here.
