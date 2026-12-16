# Clinician review workflow

[← Back to README](../README.md)

Voxident treats AI output as a draft. The clinician reviews it in the browser workspace, every save is a numbered revision, and anything that leaves the system (reports, exports, referrals) is pinned to a specific approved revision.

## End-to-end flow

| Step | What the clinician does | What the system guarantees |
| --- | --- | --- |
| **1. Context** | Sign in, choose a clinic, then create or select a patient and study (modality, acquisition date, scanner) | Every job belongs to a patient and study in that clinic. Switching context clears pending files and guards unsaved drafts. |
| **2. Upload** | Upload an image or CBCT and choose *AI suggestions* or *Manual review* | The upload is validated and the original retained before anything is queued. The processing stage and any errors are shown. |
| **3. Review** | Inspect evidence, correct teeth, accept or reject findings, add findings and notes | The raw AI result is never modified. Edits form a separate reviewed result. |
| **4. Save** | Save the review | A new revision is stored with reviewer, time and result snapshot. A save against an outdated revision returns a conflict instead of overwriting. |
| **5. Approve** | Approve the reviewed findings (clinician roles only) | Approval is bound to that revision. It is blocked for partial analyses. |
| **6. Deliver** | Generate reports, download artifacts, export, share | Each output records the revision it came from. A newer review invalidates release of older outputs. |

## Review surfaces

### 2D radiographs
- Finding boxes and masks drawn on the **original image** (source pixel coordinates).
- FDI tooth chart with per-tooth cards: numbering correction, presence status, findings and notes.
- Presence states stay distinct: *detected*, *not detected*, *uncertain*, *outside field of view* and clinician-*confirmed missing*. A tooth that wasn't detected is never shown as missing.
- Evidence tools: distance, angle and arrow annotations. Distances on uncalibrated 2D images stay in pixels; millimetres are never invented.

### CBCT
- Linked axial, coronal and sagittal planes in patient (LPS) coordinates, with crosshairs, slice sliders, keyboard navigation, intensity windows and label filtering.
- Manual arch and panoramic sampling, plus manual oblique planes.
- A shared tooth selection across slices, the chart and the 3D surfaces.
- On-demand 3D preview of fused or individual STL surfaces with label visibility, rotation and zoom. Downloads of STL files, masks and the original are always available.
- Display sampling is capped for responsiveness (512 px per axis for slices, three million triangles for the 3D preview). This is **not diagnostic resolution**, and full-resolution files remain downloadable.

### FMX (full-mouth series)
- An anatomical 18-view board for periapical and bitewing images. Each image keeps its real subtype and its own original and review.
- Placing or clearing a slot never deletes an image. An empty slot does not imply missing teeth or adequate coverage.

## Revisions, approval and reports

```mermaid
stateDiagram-v2
    [*] --> pending: AI or manual result ready
    pending --> reviewed: Save review (rev n+1)
    reviewed --> reviewed: Save again (rev n+1)
    reviewed --> approved: Approve (complete analysis only)
    reviewed --> rejected: Reject
    approved --> reviewed: New edit invalidates release
    rejected --> reviewed: Edit and save
```

- **Immutable AI result.** The original inference result is preserved for audit. Reviewed results live in a separate field with an incrementing `review_revision`, and every save appends a review action with the reviewer, time and full result snapshot.
- **Optimistic concurrency.** Saves carry the expected revision. If someone else saved first, the server returns a conflict and the browser keeps the draft until the user reloads.
- **Report snapshots.** A report pins the saved revision, reviewer profile, study and source, coverage, findings and evidence. The revision is checked again before the report is registered. Report preview always shows a saved artifact, never unsaved canvas state.
- **Release rules.**
  - *Clinician PDF*: available for saved reviews, including partial analyses (clearly marked).
  - *Patient PDF*: only for the **current approved** revision of a complete analysis.
  - *Approved structured export*: only after approval.
  - Historical clinician reports remain immutable and inspectable.
- **Notices.** Reports carry **NOT DIGITALLY SIGNED**. Partial analyses also carry **PARTIAL ANALYSIS: NOT FOR PATIENT RELEASE**. A stored signature image is neither approval nor a cryptographic signature.
- **Evidence integrity.** Saves and renders that carry evidence re-verify the retained original's SHA-256. A replaced or missing original is never silently accepted as evidence.

## Combined clinician bundles

Clinicians can combine saved clinician reports from several studies of the **same patient** into one bundle. The bundle manifest pins report and review revisions, hashes and FMX positions. Grouping observations is presentation only and never fuses lesions. Rejected findings are excluded, and conflicts point back to their exact source observations. The output is a sandboxed HTML preview plus a PDF. It is unsigned, for clinicians only, and never released to patients.

## Clinic collaboration

- Clinic settings, team roles (owner, admin, dentist, radiologist, assistant) and in-app invitations and notifications.
- **Referral grants** share exactly one current approved report revision with one enrolled recipient. They require explicit consent and an expiry date, and can be revoked. A grant never exposes images or general study access, and it lapses when a newer review supersedes the approval.

## Patient access

A patient account bound to a patient record can download only that patient's **current approved** report. Supplying another identifier grants nothing.
