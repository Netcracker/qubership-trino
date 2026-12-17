**This guide should be read after [architecture.md](/docs/public/architecture.md) and [installation.md](/docs/public/installation.md)**

## Repository structure

* `chart` - helm charts for trino.
* `docker` - files for platform trino image building.
* `docs` - trino documentation.
* `/` - other files in the root folder.

## How to start

Trino uses community helm charts from https://github.com/trinodb/charts with some minor changes.
Trino platform image is based on community image https://hub.docker.com/r/trinodb/trino. The changes in platform image compared to community image are:

* Custom entrypoint that imports the certificates mounted at `/home/trino/trustcerts` into a writable copy of the Java truststore at `/java-security/cacerts`, then starts Trino through the upstream launcher.
* `nss_wrapper` support, so the container works under the arbitrary UID that OpenShift assigns. The Trino base image has no package manager, so the `nss-wrapper` stage copies the library out of UBI.
* Patched Jackson jars that replace the versions the base image ships. See `JACKSON_VERSION` and the `rm -f` line in the [Dockerfile](/docker/Dockerfile).
* Patched Netty, PostgreSQL JDBC and Brotli4j jars that replace vulnerable versions bundled in the base image. See `NETTY_VERSION`, `POSTGRESQL_JDBC_VERSION`, `BROTLI4J_VERSION` and the patch `RUN` in the [Dockerfile](/docker/Dockerfile).
* The SeaweedFS Hadoop client jar, downloaded once and symlinked into the `hive`, `iceberg`, `delta-lake`, `hudi` and `lakehouse` plugins.
* The `pinot` and `ranger` plugins removed, to drop unused code and its CVEs.
* The bundled Temurin JDK replaced with a pinned newer build to fix CVE-2026-114938 (Java4Shell). See the `jdk-download` stage in the [Dockerfile](/docker/Dockerfile).

### Deploy to k8s

See [installation.md](/docs/public/installation.md)

### How to debug and troubleshoot

Trino authentication is different from most other services, so it's best to be familiar with https://trino.io/docs/current/security/authentication-types.html . In platform, [Password file authentication](https://trino.io/docs/current/security/password-file.html) is used. Note, that for trino password file authentication, enabling TLS on trino itsellf is not necessarily strictly speaking, it is possible to enable TLS on [ load balancer proxy](https://trino.io/docs/current/security/tls.html#approaches), or ingress in our case.

## Evergreen strategy

This is the runbook for bringing the distribution up to a new Trino release. Both people and automated
runs follow it step by step, so keep it accurate: every step names the files to change and the check that
proves the change works.

One update is one pull request, with a commit per concern: the image, the chart sync, the values schema,
the release plumbing, the documentation. Cite a step as `<section>.<step>`, for example `3.4`, when
reporting progress or resuming after an interruption. The pull request title must be a conventional
commit because [pr-conventional-commits.yaml](/.github/workflows/pr-conventional-commits.yaml) checks it;
the recent updates use `feat: Update trino to <version>`.

Three rules hold for the whole procedure:

* The target Trino release is the only input. The chart version and the base image tag follow from it; the
  library pins follow from the new base image and the review in `2.4` to `2.7`.
* `appVersion` and the base image tag always name the same release. They have drifted twice:
  `5f17cef` shipped `trinodb/trino:480` while `appVersion` still said `479`, and `6417da8` shipped
  `trinodb/trino:483` while `appVersion` said `480`. The `app.kubernetes.io/version` label comes from
  `image.tag`, not from `appVersion`, so a stale `appVersion` is invisible at runtime.
* The diff against the upstream chart tag is the inventory of local changes. Markers protect the edits
  made from now on; they do not list the ones already in the tree.

### Local edit markers

Most local edits in this fork are unmarked, so the diff against the upstream chart is the source of
truth and the markers only keep the new edits from being lost. Mark every new local edit, and carry the
markers through a re-sync:

* `# Qubership custom change: <description>` in YAML, the Dockerfile and shell scripts;
* `{{- /* Qubership custom change: <description> */ -}}` inside a Helm template;
* `## Qubership custom template. <description>` at the top of a template that does not exist upstream.

Older edits use variants of the first form (`#--Qubership custom change---`,
`# Qubership customchanges: ...`). Do not normalize them during a version bump: it buries the real diff. A
marker records what the edit is and why; it does not record where upstream stopped.

### Baseline version pins

The table records the state this runbook was last verified against. Read the current values from the files
before changing anything; the numbers move, the locations do not.

| What | Pinned value | Defined in |
| --- | --- | --- |
| Trino release | `484` | `appVersion` in `chart/helm/trino/Chart.yaml`; `image.tag` stays `main` |
| Base image | `trinodb/trino:484` | main `FROM` stage in `docker/Dockerfile` |
| Upstream chart | tag `trino-1.45.0`, chart `1.45.0`, app `484` | `version` in `chart/helm/trino/Chart.yaml` |
| SeaweedFS client | `4.38` | `SEAWEEDFS_VERSION` in `docker/Dockerfile` |
| Jackson override | `2.22.4`, replacing the base image's `2.22.3` | `JACKSON_VERSION` and the `rm -f` line in `docker/Dockerfile` |
| Netty override | `4.2.22.Final`, replacing the base image's `4.2.19.Final` | `NETTY_VERSION` and the patch `RUN` in `docker/Dockerfile` |
| PostgreSQL JDBC override | `42.7.15`, replacing the base image's `42.7.14` | `POSTGRESQL_JDBC_VERSION` and the patch `RUN` in `docker/Dockerfile` |
| Brotli4j override | `1.24.0`, replacing the base image's `1.23.0` | `BROTLI4J_VERSION` and the patch `RUN` in `docker/Dockerfile` |
| JDK override | Temurin `25.0.5.1+2`; the base image ships `25.0.4+7` | `TEMURIN_VERSION`, `TEMURIN_BUILD` and the checksums in `docker/Dockerfile` |
| nss_wrapper | `nss_wrapper-libs` taken from `redhat/ubi10:latest` | `nss-wrapper` stage in `docker/Dockerfile`, `/usr/lib64/libnss_wrapper.so` in `docker/entrypoint.sh` |
| Runtime image | `ghcr.io/netcracker/qubership-trino:main` | `chart/helm/trino/release-images.yaml`, `image` in `values.yaml` |
| Transfer image | `ghcr.io/netcracker/qubership-trino-transfer:main` | `chart/helm/trino/release-images.yaml` |
| Chart version in the release workflow | `1.45.0`, equal to `Chart.yaml` | `chart-version` in `.github/workflows/helm-charts-release.yaml`, see `5.1` |
| QA skill pins | app `484`, chart `1.45.0`, minimum Trino `438` | [qa-trino SKILL.md](/agent-packages/qa-trino/.apm/skills/qa-trino/SKILL.md) |

### 1. Prepare the update

1. Pick the Trino candidate: the newest GA release on the
   [trinodb/trino releases](https://github.com/trinodb/trino/releases) page that has a
   `trinodb/trino:<version>` image for both `linux/amd64` and `linux/arm64`, because this repository
   builds both (`.github/docker-build-config.json`, `.github/workflows/push.yml`). Check the tag before
   committing to it:

   ```sh
   curl -s https://hub.docker.com/v2/repositories/trinodb/trino/tags/<version> | grep -o '"architecture":"[^"]*"'
   ```

2. Pick the chart candidate. The upstream chart tag is `trino-<chart version>` on the
   [trinodb/charts releases](https://github.com/trinodb/charts/releases) page, and its chart version
   becomes this chart's `version`. Take the newest release whose `charts/trino/Chart.yaml` declares the
   Trino candidate as `appVersion`:

   ```sh
   curl -s https://raw.githubusercontent.com/trinodb/charts/trino-<chart version>/charts/trino/Chart.yaml | grep -E '^(version|appVersion):'
   ```

   Upstream cuts a chart release for most, not all, Trino releases, and one `appVersion` can span several
   chart releases: `trino-1.43.0` and `trino-1.44.0` both declare `483`, and `trino-1.45.0` is the only
   one that declares `484`. When no chart release names the candidate, take the newest release before it
   and set `appVersion` locally; `478` was shipped on chart `1.41.0`, which declares `477`, because no
   chart release named `478`. Before doing that, confirm that the chart on `main` differs from that
   release only in the `appVersion` line, so no unreleased chart change is being pulled in with it.
   Do not use `main` as the source: it carries chart changes that are not in any release.

   The recent syncs, and where they departed from an upstream pairing: `475`/`1.39.1`, `476`/`1.40.0`,
   `479`/`1.42.0` and `484`/`1.45.0` are upstream pairs; the initial import shipped `474` on chart
   `1.37.0`, which declares `470`; `478` shipped on `1.41.0`, which declares `477`; `480` first shipped on
   `1.42.1`, which declares `479`, until upstream cut `1.42.2` for it; and `6417da8` moved the base image
   to `trinodb/trino:483` while chart `1.42.2` and `appVersion` both said `480`. These pairs describe what
   `main` declares. What a release publishes is separate, because the release workflow rewrote the chart
   version in all but one `1.x` release; see `5.1`.

3. Read the release notes of every release between the current `appVersion` and the candidate:
   `https://trino.io/docs/current/release/release-<version>.html`. The source is easier to search than the
   page:

   ```sh
   curl -s https://raw.githubusercontent.com/trinodb/trino/<version>/docs/src/main/sphinx/release/release-<version>.md | grep -n "breaking"
   ```

   Record every breaking change that touches the Docker image, the server configuration or a connector
   this distribution documents, and say in the pull request how each one is handled. Release `484`
   removed `run-trino` in favour of `launcher run --etc-dir /etc/trino`, required
   `node.id=${ENV:HOSTNAME}` in `node.properties`, and moved the base to the Red Hat hardened runtime,
   which ships no `grep`, `dnf` or `useradd`. The first two are why the end of
   [docker/entrypoint.sh](/docker/entrypoint.sh) and the `node.id` line in both `configmap-*.yaml` look
   the way they do; the third limits what a new build stage may assume about the base. Release `483`
   removed `s3.use-web-identity-token-credentials-provider` and required `s3.auth-type=IAM_ROLE` when
   `s3.iam-role` is set.

4. Record the current baseline before touching anything. `Chart.yaml#version` is the upstream chart
   version of the last sync, because this fork does not version itself separately, so
   `trino-<that version>` is the tag the current chart came from. Earlier pairs are in
   `git log -p -- chart/helm/trino/Chart.yaml`.

5. Create one branch and one pull request.

**Blocker rule for unattended runs.** Stop, leave the work on the branch without a pull request, and
report the check that failed together with the versions considered, when any of these is true:

* the Trino candidate has no image tag for both `linux/amd64` and `linux/arm64`;
* the needed chart change exists only on `main`, in no chart release;
* a breaking change removes or renames a configuration property this distribution sets in `values.yaml`
  or documents, with no replacement;
* the new base image moves the launcher, `JAVA_HOME`, the cacerts path or bash, so `docker/entrypoint.sh`
  or the JDK override cannot work without a design decision;
* the upstream chart rewrites a template this fork rewrites (the catalog Secret, the deployments, the
  ingress or the HTTPRoute) in a way that cannot be ported mechanically;
* a build fails because the patched-JAR set needs a library family that no existing stage downloads.

Do not work around a blocker: do not sync `main`, do not relax `validation.py`, do not delete a template
guard, do not bump `appVersion` without the matching image tag. In an interactive run, ask instead of
stopping.

### 2. Image and Dockerfile overrides

The base image is rebuilt from a new release each time, so the patch set below the `FROM` line is
re-derived per upgrade, not just re-pointed. Historical examples of how far it moves: `476` added
postgresql, jetty-http2 and netty-codec-http2 patches, and `478` dropped all three when the new base no
longer needed them; `479` added an opensearch-common patch, and the `1.42.2` update dropped it; `484`
added the Jackson override; the follow-up security patches added the Netty, PostgreSQL JDBC and
Brotli4j overrides.

1. Change the main `FROM trinodb/trino:<version>` in [docker/Dockerfile](/docker/Dockerfile). Bump
   `appVersion` in `Chart.yaml` in the same commit, so the image tag and `appVersion` name the same
   release.
2. Re-sync the launch command in [docker/entrypoint.sh](/docker/entrypoint.sh) with the upstream image's
   `CMD` in `core/docker/Dockerfile` at the same tag:

   ```sh
   curl -s https://raw.githubusercontent.com/trinodb/trino/<version>/core/docker/Dockerfile | grep -nE 'CMD|ENTRYPOINT|JAVA_HOME'
   ```

   The local entrypoint must end in the same command:
   `exec /usr/lib/trino/bin/launcher run --etc-dir /etc/trino`. Everything above it is local logic:
   keep it, and revisit it only for the reasons in `2.3` and `2.5`.
3. Check the chart side of the image contract. When a release note changes how the container identifies
   itself or what the image contains, put the matching change in both `configmap-*.yaml` (as
   `node.id=${ENV:HOSTNAME}` did) and in `docker/entrypoint.sh` when a utility it calls is gone.
   `node.id=${ENV:HOSTNAME}` in `configmap-coordinator.yaml` and `configmap-worker.yaml` is a local change
   that exists for this reason.
4. Review the JDK override. Read the expected Temurin release from the Trino source and confirm it in the
   published image:

   ```sh
   curl -s https://raw.githubusercontent.com/trinodb/trino/<version>/pom.xml | grep -m1 temurin.release
   docker run --rm trinodb/trino:<version> java -version
   ```

   If the base ships Temurin `25.0.5.1` or later, delete the `jdk-download` stage and the JDK
   replacement `RUN` from [docker/Dockerfile](/docker/Dockerfile). While the override stays, bump
   `TEMURIN_VERSION`, `TEMURIN_BUILD` and both `TEMURIN_SHA256_*` checksums together: the per-arch
   checksum is what makes a wrong tarball fail the build instead of shipping. The replacement is in
   place because of CVE-2026-114938 (Java4Shell), and the base image's own JDK lags the fixed build.
5. Review the nss_wrapper stage. It copies `nss_wrapper-libs` out of `redhat/ubi10:latest`, because the
   Trino base image ships no package manager. Re-check the library path in
   [docker/entrypoint.sh](/docker/entrypoint.sh) against the package contents
   (`rpm -ql nss_wrapper-libs` inside a UBI container) if the entrypoint stops faking the passwd entry.
6. List what the new base image ships before re-deriving the JAR set:

   ```sh
   docker run --rm trinodb/trino:<version> ls /usr/lib/trino/lib
   docker run --rm trinodb/trino:<version> ls /usr/lib/trino/plugin
   ```

   For every overridden JAR, drop the override when the base ships the same or a newer version,
   otherwise repoint the download at the newest patched version. The `rm -f` line and the downloaded
   files must stay consistent, or the image ends up with two versions of one artifact on the classpath or
   the build fails on a missing file. The Jackson override is the current example: eleven artifacts at
   `JACKSON_VERSION`, plus `rm -f /usr/lib/trino/lib/*jackson*-<base version>.jar`, where the version in
   the glob is the one the new base ships. Change both when the base moves. The Netty and PostgreSQL
   JDBC overrides in the patch `RUN` follow the same pattern: their loops match the old base versions
   (`4.2.19.Final`, `42.7.14`), so update both the old-version glob and the replacement ARG when the base
   moves. The Brotli4j block removes every `com.aayushatharva.brotli4j_*.jar` and downloads the artifact
   set at `BROTLI4J_VERSION`.
7. Review the extra JARs and plugin removals:

   * the SeaweedFS client is downloaded once and symlinked into the `hive`, `iceberg`, `delta-lake`,
     `hudi` and `lakehouse` plugins; the symlink loop must keep matching the plugin directories the base
     ships;
   * `pinot` and `ranger` are deleted for size and CVE reasons; add a plugin to that list only with a
     recorded reason, and remove it when the base stops shipping it.
8. Build the image for both architectures through the normal pipeline (`.github/workflows/push.yml`), or
   locally for one architecture:

   ```sh
   docker build -f docker/Dockerfile -t qubership-trino:test .
   docker run --rm --entrypoint java qubership-trino:test -version
   docker run --rm --user 12345 --tmpfs /java-security qubership-trino:test
   ```

   The last command exercises the arbitrary-UID path that OpenShift takes, with a writable
   `/java-security` in place of the chart's `java-cacerts-dir` volume. Trino then fails on the missing
   configuration, but it must get past the passwd and truststore setup rather than fail inside the
   entrypoint. The `--entrypoint java` form is required because the image starts Trino by default.

### 3. Helm chart sync

The chart is a fork of `charts/trino` at the tag chosen in `1.2`. The sync is a copy of the upstream files
with the local deltas re-applied, not a three-way merge.

1. Separate the two diffs before overwriting anything. The first lists the local deltas, the second lists
   what moved upstream. Clone outside the repository, so no upstream copy is left in the working tree:

   ```sh
   git clone --depth 1 --branch trino-<old chart version> https://github.com/trinodb/charts /tmp/trino-charts-old
   git clone --depth 1 --branch trino-<new chart version> https://github.com/trinodb/charts /tmp/trino-charts-new
   git diff --no-index /tmp/trino-charts-old/charts/trino chart/helm/trino
   git diff --no-index /tmp/trino-charts-old/charts/trino /tmp/trino-charts-new/charts/trino
   ```

2. Copy the upstream files, then re-apply the local deltas from the first diff. What belongs to upstream:

   * copied, then patched: `Chart.yaml`, `README.md.gotmpl`, and everything under `templates/` that exists
     upstream;
   * merged instead of overwritten: `values.yaml`;
   * not copied: `ci/`, `tests/` and `templates/tests/` (this fork has no Helm test hooks), upstream
     `README.md` (the local one is hand-maintained), and `templates/configmap-catalog.yaml` (replaced by
     `templates/secret-catalog.yaml`).

   Files this repository owns must survive the copy: `release-images.yaml`, `values.schema.json`,
   `templates/extra-secrets.yaml`, `templates/pvc-dynamic-catalog.yaml`, `templates/secret-catalog.yaml`,
   `templates/secret-tls.yaml`, `templates/tls-certificate.yaml`, `templates/tls-issuer.yaml`.
3. Delete the local templates that upstream deleted: orphaned templates still render and are easy to miss.
   Compare the two template lists; the only local-only entries must be the ones named in the previous
   step:

   ```sh
   git -C /tmp/trino-charts-new ls-tree -r --name-only trino-<new chart version> charts/trino/templates
   ls chart/helm/trino/templates
   ```

4. Re-apply the local deltas. They group into these areas, and every one of them has to be checked
   against the new upstream file rather than assumed:

   * `_helpers.tpl`: `trino_image`, `trino.ingressEnabled`, `trino.gatewayEnabled`,
     `to_add_to_service_labels`, `to_add_to_deployment_labels`, `cert_manager_label`, `s3.*` and
     `hive.metastore.uri`; the `app.kubernetes.io/version` label taken from the image tag; and the
     removed upstream `trino.image` and `trino.testImage` helpers. Qubership-only templates call upstream
     helpers too, so check every call site against the new helper signatures.
   * `configmap-coordinator.yaml` and `configmap-worker.yaml`: `node.id=${ENV:HOSTNAME}`, and the HTTPS
     block in the worker configuration.
   * `deployment-coordinator.yaml` and `deployment-worker.yaml`: release labels, the OpenShift branch that
     omits `runAsUser`, `runAsGroup` and `fsGroup`, the read-only-root-filesystem volumes and mounts
     (`common-space` at `/tmp` and `/data/trino`, `java-cacerts-dir` at `/java-security`),
     `TRINO_LAUNCHER_LOG_FILE` and `TRINO_HISTORY_FILE`, the TLS secret volumes and mounts, and the
     catalog Secret instead of the upstream ConfigMap.
   * `service-coordinator.yaml` and `service-worker.yaml`: release labels and the NodePort guards.
   * `ingress.yaml` and `httproute.yaml`: the `GATEWAY_SYSTEM_TYPE` switch, merged ingress labels, the
     optional ingress class name, the HTTPS backend port, and the BackendTLSPolicy and redirect route.
5. Know the traps that survive a mechanical copy:

   * `secret-catalog.yaml` must keep the upstream catalog body and change only `kind` (`Secret`) and the
     data key (`stringData`). If the upstream `configmap-catalog.yaml` comes back through the copy, delete
     it: both files render an object named `trino-catalog`, the deployments mount the Secret, and the
     ConfigMap only hides which one is in use. The `checksum/catalog-config` annotations in both
     deployments must point at `secret-catalog.yaml`, or a catalog change no longer rolls the pods.
   * `trino_image` bypasses upstream's `image.registry`, `image.digest` and
     `image.useRepositoryAsSoleImageReference` logic, and defaults the reference to
     `repository:tag`. Those upstream values stay documented but have no effect here. Do not restore the
     upstream helper during a sync; the local behaviour is deliberate.
   * The upstream `-XX:G1NumCollectionsKeepPinned` block in both `configmap-*.yaml` is guarded by
     `image.repository == "trinodb/trino"`, so it never renders for `ghcr.io/netcracker/qubership-trino`.
     That is current behaviour, not a regression introduced by a sync.
   * Do not copy `testImages` into `values.yaml`: nothing renders `templates/tests/`. It was added to the
     schema in `b89cc02` and removed again in `0422d15`.
6. Merge `values.yaml`. Start from the upstream file and re-apply the local deltas from `3.1`, then walk
   these groups, because a lost line here is silent until deployment:

   * `image.repository` and `image.tag`, and no `testImages`;
   * `server.config.http.port`, the HTTPS keystore path, `query.maxMemory`, the `workerExtraConfig` and
     `coordinatorExtraConfig` dynamic-catalog defaults, and the console-logging `additionalNodeProperties`;
   * the custom top-level blocks `s3`, `hive`, `dynamicCatalogPVC`, `tls`, `GATEWAY_SYSTEM_*` and
     `PAAS_PLATFORM`, and `catalogs: {}` with its commented examples;
   * the security contexts: `securityContext.fsGroup`, and `containerSecurityContext.runAsNonRoot`,
     `seccompProfile` and `readOnlyRootFilesystem`;
   * `coordinator`: `priorityClassName`, `strategy` `Recreate` with `rollingUpdate: ~`, the heap sizes, the
     resources, the SeaweedFS `core-site.xml`, `catalog-store.properties`, and the dynamic-catalog volume
     and mount;
   * `worker`: the same minus the catalog store and the PVC;
   * `jmx.exporter.pullPolicy`, `commonLabels`, the ingress labels and annotations, and the gateway
     `parentRefs`, `rules`, `redirectRoute` and `backendTLSPolicy` defaults.
7. Update `Chart.yaml`: `version` to the upstream chart version from `1.2`, `appVersion` to the Trino
   version. Keep the rest of the file as upstream ships it.
8. Update the chart `README.md` table for values that were added or removed. The file is a hand-maintained
   subset of the generated upstream README, already stale in places (`image.tag` still says `464`), so do
   not regenerate it; `values.yaml` and `values.schema.json` are the ground truth.

### 4. Values schema

`values.schema.json` does not exist upstream and is not generated: it is a hand-written mirror that Helm
uses to validate installation parameters and that `validation.py` uses to catch default drift.

1. For every value the sync adds or changes, add the same property under `properties` with the type and
   the `default` taken from `values.yaml`. Reuse the `definitions` `$ref`s for Kubernetes objects
   (`io.k8s.api.core.v1.SecurityContext`, `ResourceRequirements` and so on) rather than inlining them.
   Release `484` needed `opa`, `csiSecretMounts` and the new service fields; the `1.42.2` update needed
   `coordinator.startupProbe`, `worker.startupProbe` and the JVM heap percentage fields.
2. For a default that is impractical to repeat, set `"default": "see the values.yaml file"`;
   `validation.py` skips that key on purpose. Use it sparingly, because the key then stops being checked.
3. Run the validator. It fails on the first scalar default that differs from `values.yaml`
   (`<path> is different!`):

   ```sh
   python docker-transfer/validation.py chart/helm/trino/values.yaml chart/helm/trino/values.schema.json
   ```

   It compares only keys the schema already declares and only scalar values, so it cannot tell you that a
   new upstream value is missing. Cover that by diffing the new upstream `values.yaml` against the local
   one, as in `3.1`, and by walking the `3.6` list of values deltas.
4. Render the chart, which is also what enforces the schema in Helm:
   `helm lint chart/helm/trino` and `helm template trino chart/helm/trino`.
5. Build the transfer image, which runs the validator and the tag sync together; see `7.3`.

### 5. Release plumbing

1. Keep `version` in [Chart.yaml](/chart/helm/trino/Chart.yaml) and `chart-version` in
   [helm-charts-release.yaml](/.github/workflows/helm-charts-release.yaml) equal. The action overwrites
   `Chart.yaml#version` on the release branch with `chart-version`, so a stale input publishes a chart
   whose version contradicts its source. The whole `1.x` series shows it: `1.0.0` to `1.2.0` published
   `1.39.1`, and `1.3.1` to `1.4.1` published `1.42.1`, whatever `main` declared. Only `1.3.0` published the
   version it was cut from. `1.4.0` and `1.4.1` were both cut from a `1.45.0` source and shipped as
   `1.42.1`. When the chart version moves, move the input in the same pull request, and compare the two
   lines before releasing:

   ```sh
   grep -h '^version:' chart/helm/trino/Chart.yaml
   grep -h 'chart-version:' .github/workflows/helm-charts-release.yaml
   ```

2. Keep both entries in [release-images.yaml](/chart/helm/trino/release-images.yaml) on `:main` and do not
   commit release tags. The release workflow rewrites them from the `release` input, and
   `docker-transfer/sync.py` writes the tag of the entry whose repository matches `image.repository` into
   the copy of `values.yaml` inside the transfer image; the transfer entry exists for the release action
   alone.
3. Normally there is nothing else to do. When an image is added, renamed or removed, it has to appear in
   `.github/docker-build-config.json` (the release build matrix), `.github/workflows/push.yml` (the build
   matrix), `.github/workflows/clean.yml` (the GHCR cleanup matrix) and
   `.github/helm-charts-release-config.yaml` (the tags the release action rewrites). A missing entry
   breaks nothing, which is why it drifts: the image still builds, but its tag is never rewritten or its
   package versions are never cleaned up.

### 6. Documentation and agent packages

1. Search for the previous version and repeat until only intentional occurrences remain:
   `git grep -n "<old version>"`. Historical notes, such as the examples in sections 1 and 2, are the only
   acceptable leftovers.
2. Update this section: the baseline table, the recent-sync paragraph in `1.2`, and the `How to start`
   bullets that list how the image differs from the community one. The Temurin bullet goes away with the
   JDK stage.
3. Update the `Helm Chart Customizations` section of [README.md](/README.md). It is a curated snapshot of
   the local `values.yaml`, `_helpers.tpl` and template deltas, so add or remove a block when the sync
   adds or removes a local edit. It also repeats the default JMX exporter image and the empty `catalogs`.
4. Update the parameter table and the feature sections of
   [installation.md](/docs/public/installation.md) for values added or removed by the sync: read-only root
   filesystem, TLS and the writable truststore, HTTPRoute, dynamic catalogs, SeaweedFS. Several rows are
   already stale and are worth fixing while there: `image.repository` says `"trinodb/trino"`, `image.tag`
   says `"392"`, `imagePullSecrets` says `[{"name": "registry-credentials"}]` while `values.yaml` ships
   `[]`, and `server.workerExtraConfig` says `""` while `values.yaml` ships the dynamic-catalog block.
5. Leave [user-guide.md](/docs/public/user-guide.md), [architecture.md](/docs/public/architecture.md) and
   [security.md](/docs/public/security.md) alone unless the connector list or a breaking change moves
   them; none of them carries a Trino version.
6. Update the pinned versions in the QA skill
   [qa-trino SKILL.md](/agent-packages/qa-trino/.apm/skills/qa-trino/SKILL.md): the "The component"
   paragraph repeats the upstream chart `appVersion` and chart version, and the template-guard table names
   a minimum Trino version (`438`). Grep the skill for the old version to be sure nothing else drifted.

### 7. Verification (definition of done)

1. All pipeline checks pass: the two image builds in `.github/workflows/push.yml` for `linux/amd64` and
   `linux/arm64`, and the conventional-commit check on the pull request title.
2. The chart renders with defaults and with the branches the defaults leave out. This list renders the
   local chart; `7.3` renders the chart that actually ships:

   ```sh
   helm lint chart/helm/trino
   helm template trino chart/helm/trino
   helm template trino chart/helm/trino --set ingress.enabled=true
   helm template trino chart/helm/trino --api-versions gateway.networking.k8s.io/v1 --set gateway.enabled=true
   helm template trino chart/helm/trino --api-versions cert-manager.io/v1 \
     --set server.config.https.enabled=true --set tls.enabled=true --set tls.generateCerts.enabled=true
   helm template trino chart/helm/trino --set PAAS_PLATFORM=OPENSHIFT
   ```

   The OpenShift render must drop `runAsUser`, `runAsGroup` and `fsGroup` from both deployments. The
   template guards must still fail, so run two of them and expect a non-zero exit:

   ```sh
   helm template trino chart/helm/trino --set opa.enabled=true
   helm template trino chart/helm/trino --set server.keda.enabled=true --set server.autoscaling.enabled=true
   ```

3. Build the transfer image and render the chart out of it, because that is the artifact users install:

   ```sh
   docker build -f docker-transfer/Dockerfile -t qubership-trino-transfer:test .
   docker create --name transfer qubership-trino-transfer:test /none
   rm -rf ./target/chart && mkdir -p ./target/chart
   docker cp transfer:/chart/. ./target/chart && docker rm transfer
   helm template trino ./target/chart/helm/trino
   ```

   The image is `FROM scratch`, so `docker create` needs the `/none` argument even though the container
   never starts. The chart lands under `target/chart/helm/trino` because the image copies the repository's
   `chart/` directory to `/chart`; the trailing `/.` in the `docker cp` source copies its contents rather
   than the directory itself, which would nest the tree one level deeper.
4. There is no automated test suite in this repository. Verify by deployment in a disposable namespace:

   * the coordinator reaches `ACTIVE` and every worker joins (`/v1/info`, `system.runtime.nodes`);
   * a query that uses a worker (a join or an aggregation over a table, not `SELECT 1`) succeeds;
   * each configured catalog is queryable; for Hive and SeaweedFS, create and read a table;
   * a catalog created at runtime with `CREATE CATALOG` is visible to the workers, which proves the
     dynamic catalog configuration survived the upgrade;
   * TLS and password authentication work over the configured scheme through the ingress;
   * autoscaling or KEDA scales out and back without a coordinator conflict;
   * on OpenShift, the pods start under the restricted SCC.
5. Sweep the old values once more: `git grep -n "<old Trino version>"`, `git grep -n "<old chart version>"`,
   and the library versions from `2.6` and `2.7`. Decide on every hit and record the decision in the pull
   request.
6. Refresh the baseline table at the top of this section. It records what was verified, and a stale row
   turns the next run into guesswork.

## Useful links:

* https://github.com/trinodb/trino - trino github page
* https://github.com/trinodb/trino/releases - trino releases, source of the target version
* https://github.com/trinodb/trino/tree/master/core/docker - trino docker image sources, including the launcher and the base image
* https://github.com/trinodb/charts - trino helm charts location
* https://github.com/trinodb/charts/releases - trino helm chart releases, source of the target chart version
* https://hub.docker.com/r/trinodb/trino - trino docker image
* https://trino.io/docs/current/ - trino documentation
* https://trino.io/docs/current/release.html - release notes index, one page per release under `release/release-<version>.html`
* https://trino.io/docs/current/connector.html - trino connector documentation
* https://trino.io/docs/current/security/authentication-types.html - trino password authentication
* https://github.com/adoptium/temurin25-binaries/releases - Temurin builds used by the JDK override
* https://repo1.maven.org/maven2/ - Maven Central, source of the patched JARs
