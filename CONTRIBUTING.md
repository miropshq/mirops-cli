# Contributing to mirops-cli

Thanks for your interest in mirops-cli — `mirops scan`, which checks what a deploy would break before it ships, reading the live Cluster Mirror report the operator publishes. Contributions of all kinds are welcome: bug reports, features, and docs.

By participating you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## The ecosystem

Mirops keeps a live mirror of your Kubernetes cluster — every workload, Service, volume and add-on, what
depends on what, and what is broken right now — so you know what a failure or a change would break
before it happens. It's a few repositories that work together:

| Repo | What it is |
| --- | --- |
| **mirops** | The operator. Keeps the live **ClusterMirror** — the cluster's dependency graph and what's at risk right now — and publishes it as a report; runs upgrade analysis when it's turned on. |
| **mirops-cli** (this repo) | `mirops scan` — checks a change, a namespace's state or a Kubernetes upgrade against those reports, in CI. |
| **mirops-action** | The GitHub Action that installs the CLI and runs `mirops scan` in a workflow. |
| **mirops-headlamp-plugin** | The Headlamp plugin that shows the mirror and the upgrade analyses. |
| **helm-charts** | The Helm chart that installs the operator. |
| **mirops-compat** | The community add-on ↔ Kubernetes compatibility matrix that upgrade analysis checks add-ons against. |

The mirror and the upgrade verdict are computed by the **operator**; the CLI reads its reports and decides what blocks a pipeline. Running it in GitHub Actions is **mirops-action**.

## Getting started

Prerequisites: Go (see `go.mod`). No cluster is needed — a `.mirops` report is enough; the
[Try it locally](https://docs.mirops.com/guides/getting-started/try-it-locally) guide makes one on minikube.

```bash
go build -o mirops .        # the binary
go vet ./...
go test -race ./...
gofmt -l .                  # must print nothing
go mod tidy                 # must leave go.mod / go.sum unchanged
./mirops scan --source default.mirops -f k8s/ -n payments --enforce
```

## Making a change

1. **Fork** and branch from **`beta`** (`feat/…`, `fix/…`, `docs/…`):
   ```bash
   git fetch origin && git checkout -b feat/my-change origin/beta
   ```
2. Keep the change focused. Add or adjust tests for behavior changes.
3. Run `go vet ./... && go test ./... && go build ./...` before pushing — CI also checks `gofmt` and `go mod tidy`.
4. Open a PR **against `beta`** — never against `main` — with a Conventional Commits title.

### Commit & PR conventions

PR titles follow **[Conventional Commits](https://www.conventionalcommits.org/)**. Pull requests are
squash-merged, so the title becomes the commit on `beta`:

```
feat: …      # a new feature
fix: …       # a bug fix
docs: …      # documentation only
ci: …        # CI and release workflows
refactor: …  # no behavior change
test: …      # tests only
chore: …     # tooling, dependencies
```

`feat` cuts a minor release, `fix` (and `perf`) a patch; `docs`, `ci`, `refactor`, `test` and `chore`
cut none. A breaking change adds a `!` (`feat!: …`) or a `BREAKING CHANGE:` footer.

## How releases work

Every change goes **branch → `beta` → `main`**, and both hops are squash-merged.

```text
your branch ──PR (squash)──▶ beta ──PR (squash)──▶ main
                              │                     │
                        vX.Y.Z-beta.N        vX.Y.Z (Latest)

after each stable release: beta is reset to main
```

1. **Merging into `beta`** publishes a pre-release, `vX.Y.Z-beta.N`, when the PR title is a `feat:` or
   `fix:` — try it in a real pipeline before it's stable. Pre-releases never become *Latest*.
2. **A maintainer opens a PR `beta` → `main`** when the betas are ready, titled with the highest change it
   carries (`feat: …` if any feature, else `fix: …`). Merging it publishes the stable `vX.Y.Z` with
   binaries for Linux and macOS (amd64, arm64) and Windows (amd64), and `checksums.txt`.
3. **The release workflow then resets `beta` to `main`.** The squash on `main` already holds everything on
   `beta`, so `beta`'s own commits are dropped — otherwise the next beta would count them again. It does
   so only when both hold the same code; if `beta` took a PR after the release one, the job fails and a
   maintainer resets it by hand.

`beta` and `main` accept changes only through pull requests. The one exception is the
`mirops-cli-release-bot` GitHub App, which performs the reset in step 3.

## Reporting bugs & requesting features

Open an issue with what you expected, what happened, the CLI version (`mirops --version`), the command and `MIROPS_*` variables, and the output (redacted). For security issues, **do not** open a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the project's
[Apache License 2.0](LICENSE).
