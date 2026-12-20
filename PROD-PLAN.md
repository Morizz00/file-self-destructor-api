## Project: self-destruct-share-api — Production Plan

### Concept
- Secure link/file sharing with self-destruct semantics: one-time view or time-based expiry. Hybrid: Go core API, Rust for crypto-heavy paths, Python for content scanning.

### Features
- Create secret: text or file; set expiry (views/time), optional passphrase.
- Retrieve once: burns after read; audit trail writes.
- File storage: S3 with KMS encryption; server-side or client-side crypto.
- Link previews redacted; no indexing headers.
- Admin: abuse report handling, content scanning queue.

### Crypto/Security
- Secret payload encrypted at rest (AES-GCM), keys wrapped (KMS).
- Optional client-side encryption (WebCrypto) to avoid server plaintext.
- Hashing of passphrases (argon2).
- Strict headers: CSP, HSTS, no-store, no-cache.
- Signed short-lived URLs for S3 uploads/downloads.

### Architecture
- Go API (:8083), Redis (view counters and locks), Postgres (metadata).
- Rust crypto module (FFI) or service for envelope operations.
- Python scanner (FastAPI worker) for malware/NSFW heuristics.
- Web: Vite/React minimal UI; link creation and viewing.

### APIs
- POST /secrets {type, payload|fileRef, ttl, maxViews, passphrase?} -> {id, url}
- GET /secrets/:id -> {payload|downloadUrl} (burn-after-read if configured)
- POST /reports
- Admin: GET /audits, GET /stats

### Observability
- Trace create/retrieve flows; alert on abnormal access bursts.
- Redact sensitive fields in logs.

### Deployment (AWS)
- EC2 t3.micro + Docker Compose.
- S3 + KMS (SSE-KMS).
- Route53 + ACM + CloudFront/ALB.
- Optional: move scanner to Lambda for bursty workloads.

### CI/CD
- Unit tests for TTL, burn-after-read races, encryption envelope.
- Integration with S3 signed URLs; e2e Playwright for flows.

### Milestones
- M1: Text secrets with TTL/BAR.
- M2: File secrets via S3 signed URLs.
- M3: Scanner + admin.
- M4: AWS deploy + TLS.

