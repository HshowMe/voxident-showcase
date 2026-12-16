# Security & privacy

[← Back to README](../README.md)

Voxident is clinical decision **support**, not an autonomous diagnostic service. This page describes the controls the software implements. It is not a compliance statement.

## Identity and roles

- **OIDC via Keycloak.** RS256 JWTs are verified for signature, audience, issuer and expiry. Invalid tokens return 401. If the identity service is unreachable the API returns 503 and never bypasses authentication.
- **Browser sign-in** uses a public client with PKCE.
- **Roles:** `admin` (inherits the clinical roles), `dentist`, `radiologist`, `assistant` and `patient`. Staff can upload and read; **approval requires** `admin`, `dentist` or `radiologist`.

## Clinic tenancy

- In strict mode (the deployment default), every request carries a clinic header and must match an active **clinic membership** (owner, admin, dentist, radiologist or assistant).
- There is no implicit clinic selection and no global-admin bypass in clinic-scoped resources.
- Patient, study and job authorization follows the owning patient's clinic.
- A compatibility mode without a clinic exists for development. It is explicitly **not tenant isolation**, and the environment checker flags it as a deployment error.

## Patient data protection

- **Field encryption.** Patient name, date of birth and medical record number are encrypted with Fernet (authenticated symmetric encryption). With no key or an invalid key, patient operations fail with 503. There is **no plaintext fallback on write**.
- **Scope.** Field encryption does not cover images, reports, other metadata or volumes. Deployments need encrypted disks, database storage and job storage, plus encrypted backups.
- **Original evidence.** Retained originals carry SHA-256 hashes, and evidence-bearing actions re-verify them.
- **Path boundaries.** Server-side file references must resolve inside allow-listed roots. Downloads go through authorized artifact endpoints, never raw filesystem paths.
- **PACS webhook.** Requires a non-empty shared token, compared in constant time. If the token is not configured, every request is rejected.

## Audit

Application audit records store the server timestamp, subject, role, action, resource, client IP and context. An admin-restricted, clinic-scoped audit endpoint exposes them. Historical events without trusted clinic scope are kept out of clinic feeds. Append-only behaviour at the application level is not immutability against a database administrator, so deployments should arrange protected retention and export.

## Operations tooling

| Tool | What it does |
| --- | --- |
| **Encrypted backup** | Bundles the database and managed job files into a GPG-encrypted archive. Includes verification and freshness status for monitoring, and restore into a *new* database and job root (archives are never overwritten). |
| **Patient erasure** | Plan, then erase, then recover. Erasure requires an authorized operator, the inventory digest from the plan, and maintenance confirmation. Active jobs and external-store references block it. Owned files are quarantined before records are deleted, and a receipt allows interrupted runs to be reconciled. |
| **Key rotation** | Re-encrypts protected fields from an old key to a new one, with a dry run. Old keys are retained for historical backups. |
| **Environment check** | Flags placeholders, weak or missing secrets, invalid encryption keys, disabled clinic isolation and identity-realm misconfiguration. |
| **De-identification** | DICOM tag clearing, UID replacement, salted pseudonyms and date shifting for permitted research datasets. |

## Optional language-model wording

The supported report route uses **deterministic template wording**. Optional LLM-generated patient explanations are off by default. They require explicit opt-in, an approved and complete analysis, and payloads that exclude demographic and image fields. If the call fails, the templates are used. Whether an LLM was used is recorded on each report. Prompt constraints are not formal output guarantees, and any third-party endpoint needs an appropriate data-processing agreement.

## Known limits (stated plainly)

- Decrypting an older record with a wrong key can return the stored value unchanged (a legacy-development compatibility path). It is listed as open work.
- The reference Compose deployment uses a development identity mode and placeholder hostnames and certificates. TLS and network exposure must be configured per deployment.
- The container currently runs as root, and one optional image tag is unpinned. Both are tracked as hardening work.
- De-identification does not remove burned-in pixel text and is not a validated, complete DICOM confidentiality profile.
- `DATA_RESIDENCY` is a documentation label, not a technical control.

## Compliance

These controls do **not** establish GDPR or HIPAA compliance, certification or regulatory clearance. A real deployment needs a lawful basis, a DPIA, retention policies, processor agreements (DPA/BAA), incident procedures and a jurisdiction-specific legal, security and regulatory review.
