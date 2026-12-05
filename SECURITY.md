# Security Policy

mirops-cli runs in your CI pipeline: `mirops scan` reads the reports the Mirops operator publishes and checks a change, a namespace's state or a Kubernetes upgrade against them. It never talks to the cluster. We take its security seriously and appreciate responsible disclosure.

## Supported versions

Security fixes land on the latest stable release. Betas (`vX.Y.Z-beta.N`) are pre-releases for trying
a change before it's stable and aren't supported.

| Version | Supported |
| --- | --- |
| latest release | ✅ |
| older releases | ❌ (please upgrade) |

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Report privately through either channel:

- **GitHub private vulnerability reporting** — *Security → Report a vulnerability* on the repository.
  This opens a private advisory visible only to the maintainers.
- **Email** — [security@mirops.com](mailto:security@mirops.com).

Please include a description of the issue and its impact, steps to reproduce, and the affected version(s), the command and flags or `MIROPS_*` variables you ran, and the OS.

### What to expect

- **Acknowledgement** within a few business days.
- An assessment and, if confirmed, a fix timeline shared with you.
- Credit in the advisory once a fix is released, unless you prefer to remain anonymous.

## Scope & hardening notes

- **It reads reports, never the cluster.** It needs no kubeconfig and no access to the Kubernetes API —
  only read access to the report: a file, an `http(s)://` URL, `s3://` or `azure://`.
- **Credentials.** The CLI has no credential flags: each source uses the pipeline's own credentials for
  its scheme. Grant **read-only** access to the report (`s3:GetObject` on the object, *Storage Blob
  Data Reader* on the blob), preferably through OIDC rather than long-lived keys.
- **Output.** The scan output names workloads, namespaces and volumes from your cluster. On public
  repositories, CI logs are public.
- **Downloads.** Verify a downloaded binary against the release's `checksums.txt`.

Thank you for helping keep Mirops and its users safe.
