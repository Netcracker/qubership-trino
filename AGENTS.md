# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Local CI (Helm precheck)

Run the local CI before reporting any change as done. From the repository root:

```sh
act
```

`act` executes the Helm Precheck workflow (`.github/workflows/precheck.yml`), which calls the
`platform-ci-toolkit` Helm precheck: `helm lint`, `helm template` for every profile under
`chart/helm/trino/value-profiles/`, `kubeconform -strict` and the RBAC wildcard check.

- The command must exit with code `0`.
- If it fails because of your change, fix the cause and run it again.
- If it fails for an unrelated reason, or `act` or Docker is unavailable, tell the user what
  failed or was not run. Do not skip it silently.

To run only the precheck without `act`:

```sh
docker run --rm -v "$(pwd):/workspace" -w /workspace ghcr.io/netcracker/helm-precheck:main
```

## Helm chart

- Chart: `chart/helm/trino/`
- Value profiles: `chart/helm/trino/value-profiles/`
  - `values-minimal.yaml` - required parameters only, no resources
  - `values-max.yaml` - maximum set of options that covers most cases
  - `values-saas.yaml` - SaaS-related parameters
