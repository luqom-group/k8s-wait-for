# CLAUDE.md

This file provides guidance to when working with code in this repository.

## Project Overview

`k8s-wait-for` is a lightweight Kubernetes init-container utility. Its single shell script (`wait_for.sh`) polls `kubectl` until a pod, job, or service reaches a desired state. It is deployed as a multi-platform Docker image (amd64, arm64) published to Docker Hub and ghcr.io in both root and non-root variants.

## Build Commands

```bash
make images          # Build both root and non-root Docker images locally
make image-root      # Build root image only
make image-non-root  # Build non-root image only (auto-generates DockerfileNonRoot)
make push            # Build + push multi-platform images (requires registry login)
make clean           # Remove generated files and docker buildx builder
```

The non-root `DockerfileNonRoot` is generated at build time from `Dockerfile` + `DockerfileNonRoot.snipset` via `make generate-non-root-dockerfile`. Never edit the generated file directly.

## Linting

The scripts are validated with two tools:

```bash
shellcheck wait_for.sh evaluate_platform.sh   # static analysis
bashate wait_for.sh evaluate_platform.sh      # style
```

Both tools must pass without warnings. `wait_for.sh` is written to be POSIX-compliant — avoid Bash-specific syntax.

## Architecture

### wait_for.sh

The script is invoked either via its filename suffixes (`wait_for_pod`, `wait_for_job`, etc.) or via `$0` aliasing in the container's entrypoint. Argument parsing in `main()` checks `$0` and the first positional argument to determine the resource type and error-handling mode.

Error-handling modes are controlled by the `TREAT_ERRORS_AS_READY` environment variable and exposed via command suffixes:

- `pod` / `job` / `service` — default: block until fully ready
- `pod-we` / `job-we` — treat pod/job failures as ready (don't block)
- `pod-wr` / `job-wr` — require at least one success; other failures are tolerated

Key functions:

- `get_pod_state()` — uses `kubectl get pod ... -o go-template` to read the `Ready` condition
- `get_service_state()` — extracts the service's label selector, then delegates to `get_pod_state()` for matching pods
- `get_job_state()` — parses `kubectl describe jobs` output (active/succeeded/failed counts)
- `wait_for_resource()` — polling loop; sleeps `$WAIT_TIME` (default 2 s) between checks

Runtime knobs passed as environment variables: `WAIT_TIME`, `DEBUG` (0–2), `TREAT_ERRORS_AS_READY`, `KUBECTL_ARGS`.

### Docker build

`Dockerfile` is the canonical source. It pins Alpine, package versions, and a specific `kubectl` version (`KUBE_LATEST_VERSION`) to minimise CVE exposure. `evaluate_platform.sh` maps `uname -m` output to Docker's `linux/<arch>` format for `docker buildx`.

### CI/CD

- `.github/workflows/build-and-publish.yml` — builds images on every push/PR; deploys only on GitHub release events (`make push`).
- `.github/workflows/trivy.yml` — weekly Trivy scan of the published image; fails on CRITICAL/HIGH findings.
- The `kubectl` binary is explicitly excluded from Trivy scans (it frequently triggers false positives).

## Release Process

Images are tagged from git — both from semver tags and from the short commit hash. To cut a release, create a GitHub Release; the deploy job in the CI workflow handles the rest.
