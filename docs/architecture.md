# Architecture

[← Back to README](../README.md)

Voxident is one API application, two kinds of inference worker and a small set of state services. Every service is defined as a Docker Compose service. A host-based setup (API and workers as local processes, with the databases in containers) is also supported for development workstations.

<p align="center"><img src="../assets/architecture.png" alt="Voxident reference deployment diagram" width="100%"></p>

## Components

| Component | Responsibility |
| --- | --- |
| **FastAPI application** (`/api/v1`) | Validates uploads, manages patients and studies, persists jobs before dispatching them, and serves authorized results, artifacts, reviews and reports. It also serves the browser review application as static files, so no separate frontend service or build step is needed. |
| **xray2d worker** | Runs the 2D pipeline (tooth numbering and condition detection) for panoramic and intraoral images. |
| **cbct3d worker** | Runs the CBCT pipeline (tooth and anatomy segmentation, fusion, volumes, STL export). It always runs locally, even when an inference server is configured. |
| **PostgreSQL** | Patients, studies, source metadata, job state, raw and reviewed results, findings, report snapshots, review events, clinic memberships and grants, and audit records. |
| **Redis** | Celery broker and result store. |
| **Shared job storage** | Retained originals, attempt-specific outputs (masks, previews, meshes) and generated reports. API and workers must see identical paths. |
| **Keycloak** | Staff and patient identity (OIDC), realm roles and the browser PKCE client. |
| **Traefik** *(optional edge)* | Reverse proxy and TLS termination for the public entry point. |
| **Orthanc** *(optional)* | DICOM reception and DICOMweb. A token-checked webhook notifies the API of new series. |
| **OHIF** *(optional)* | Standard DICOM viewer configuration. The dental review itself happens in Voxident's own workspace. |
| **MinIO** *(optional)* | Object-storage utilities. The default upload-to-report path uses shared job storage. |
| **Triton** *(optional profile)* | Model-serving path for 2D models. Disabled by default. |

## Job lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    participant D as Database
    participant Q as Queue
    participant W as Worker
    participant S as Job storage
    B->>A: Upload image / CBCT (clinic + study)
    A->>A: Validate size, format, geometry
    A->>S: Retain original + SHA-256
    A->>D: Create job (pending) with dispatch snapshot
    A->>Q: Dispatch to xray2d or cbct3d queue
    W->>D: Atomically claim job, new attempt token
    W->>S: Write outputs to attempt folder
    W->>D: Store raw result + coverage (gated by token)
    B->>A: Poll status, open review
    A->>D: Read result, review revision
```

- **States.** Processing moves through `pending → running → completed | failed`. A separate `pipeline_stage` field reports the stage the worker is actually in, rather than a made-up percentage. *Manual review* mode prepares a reviewable job without running any model.
- **Attempts.** Each claim creates an `attempt-<token>` output folder, and status updates are accepted only from the active token. If a queue message is delivered twice, the duplicate cannot republish a completed result, and an obsolete attempt cannot overwrite the current one.
- **Retry.** Failed or stalled jobs can be retried. A retry replays the saved dispatch snapshot, not settings edited since. To apply a new configuration, submit a new job.
- **Downloads.** Originals can be downloaded while a job is processing. Generated masks, previews and STLs become available only after completion, and only from the current attempt. Path containment is enforced on the server.
- **Timeouts.** Six hours by default. Queue visibility is set slightly longer, so a lost worker's job becomes recoverable.

## Separation of independent states

Voxident deliberately keeps three statuses independent, so one never implies another:

| Status | Values | Meaning |
| --- | --- | --- |
| Processing | `pending`, `running`, `completed`, `failed` | Did the job run? |
| Analysis | `completed`, `partial` | Did every required model stage supply output? |
| Review | `pending`, `reviewed`, `approved`, `rejected` | What did the clinician decide? |

## Deployment profile

- The container image is built on CUDA 11.8 / cuDNN 8 (Ubuntu 22.04, Python 3.10). GPU workers need the NVIDIA container runtime.
- The 2D and CBCT workers consume separate queues with low concurrency. CBCT runs one job per worker because full-volume processing is memory-heavy.
- The database schema is managed with Alembic migrations. Services refuse to start against an incomplete schema rather than creating tables implicitly.
- An environment checker validates secrets, encryption keys, clinic-isolation settings and identity-realm settings before deployment.

### Ports and exposure

The Compose definition publishes the reverse proxy on 80/443 and keeps internal consoles (proxy dashboard, PACS REST, object storage, inference server) bound to loopback. The database and broker are not published at all. Before any real deployment, operators replace the development identity mode, placeholder hostnames and default credentials, and configure TLS at the proxy.

> The Compose file is a reference deployment, not an accepted production installation. See [Security & privacy](security-privacy.md) and [Roadmap](roadmap.md).
