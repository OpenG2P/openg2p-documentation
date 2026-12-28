---
description: >-
  Deployment guide for the ID Generator service — Helm chart installation,
  configuration, and Docker setup.
---

# Deployment

## Helm chart (Kubernetes)

The `openg2p-id-generator` Helm chart deploys the service on Kubernetes, following OpenG2P conventions.

### Prerequisites

* Kubernetes 1.24+
* Helm 3.x
* PostgreSQL (typically `commons-postgresql` in the OpenG2P cluster)
* Istio (optional, for VirtualService routing)

The chart installs two dependencies from the OpenG2P Helm repository: `common` (shared templates) and `postgres-init` (creates the database and its user).

### Quick install

```bash
helm repo add openg2p https://openg2p.github.io/openg2p-helm
helm repo update

helm install id-generator openg2p/openg2p-id-generator \
  -n <namespace> --create-namespace
```

### Install with custom ID types

```bash
helm install id-generator openg2p/openg2p-id-generator \
  -n trial --create-namespace \
  -f my-values.yaml
```

Example `my-values.yaml`:

```yaml
global:
  idGeneratorHostname: idgenerator.production.openg2p.org
  postgresqlHost: my-postgresql

idGenerator:
  replicaCount: 3
  appConfig:
    idTypes:
      farmer:
        idLength: 12
      household:
        idLength: 10
      national_id:
        idLength: 12
    poolMinThreshold: 5000
    poolGenerationBatchSize: 10000
```

To see the resulting Kubernetes resources without installing them, add `--dry-run --debug`.

### Install from Rancher

The chart has an installation form with the most common settings: hostname, PostgreSQL host, pool sizes, image and number of replicas. ID types cannot be set in the form. Choose **Edit YAML** and change `idGenerator.appConfig.idTypes`.

### Upgrade

```bash
helm upgrade id-generator openg2p/openg2p-id-generator -n trial -f my-values.yaml
```

To add or remove ID types, update `appConfig.idTypes` and run `helm upgrade`. The pods restart automatically when `appConfig` changes.

{% hint style="info" %}
Chart versions up to 1.1.3 do not restart the pods when only `appConfig` changes. With those versions, also run `kubectl rollout restart deployment/id-generator -n trial`.
{% endhint %}

Tables for new ID types are created at startup. Tables of removed ID types are kept in the database.

### Uninstall

```bash
helm uninstall id-generator -n trial
```

{% hint style="info" %}
The database and its data are preserved after uninstall. The postgres-init Job uses `resource-policy: keep`.
{% endhint %}

### Helm values reference

#### Global parameters

| Parameter                             | Description                             | Default                                              |
| ------------------------------------- | --------------------------------------- | ---------------------------------------------------- |
| `global.idGeneratorHostname`          | Hostname for the Istio VirtualService   | `idgenerator.trial.openg2p.org`                      |
| `global.postgresqlHost`               | PostgreSQL server host                  | `commons-postgresql`                                 |
| `global.idGeneratorDBPort`            | PostgreSQL port                         | `5432`                                               |
| `global.idGeneratorDB`                | Database name                           | Release name, with `-` replaced by `_`               |
| `global.idGeneratorDBUser`            | Database user                           | Release name, with `-` replaced by `_`, plus `_user` |
| `global.idGeneratorDBSecret`          | Secret that holds the database password | Release name                                         |
| `global.idGeneratorDBUserPasswordKey` | Key of the password in that secret      | Release name plus `-db-user`                         |

#### Service parameters

| Parameter                      | Description                                  | Default                        |
| ------------------------------ | -------------------------------------------- | ------------------------------ |
| `idGenerator.enabled`          | Deploy the ID Generator                      | `true`                         |
| `idGenerator.image.repository` | Docker image                                 | `openg2p/openg2p-id-generator` |
| `idGenerator.image.tag`        | Docker image tag                             | Same as the chart version      |
| `idGenerator.image.pullPolicy` | Image pull policy                            | `Always`                       |
| `idGenerator.service.type`     | Kubernetes service type                      | `ClusterIP`                    |
| `idGenerator.service.port`     | Service port                                 | `80`                           |
| `idGenerator.containerPort`    | Port the service listens on in the container | `8000`                         |

#### ID types

| Parameter                                       | Description                                                             | Default   |
| ----------------------------------------------- | ----------------------------------------------------------------------- | --------- |
| `idGenerator.appConfig.idTypes`                 | Map of ID type names to their settings. Each ID type gets its own table | See below |
| `idGenerator.appConfig.idTypes.<name>.idLength` | Number of digits, including the checksum digit (2–32)                   | —         |

Default ID types:

```yaml
idTypes:
  farmer:
    idLength: 12
  household:
    idLength: 10
```

#### Filter rules

These rules decide which IDs are allowed, and they strongly affect how many IDs exist. See [Filters](functional-specifications.md#filters) and [ID space by length](functional-specifications.md#id-space-by-length-after-filters) before you change them.

| Parameter                                          | Description                                                                                       | Default      |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------ |
| `idGenerator.appConfig.sequenceLimit`              | Shortest ascending or descending run that is rejected (3: `123` is rejected)                      | `3`          |
| `idGenerator.appConfig.repeatingLimit`             | How many positions apart the same digit must be, at least (2: `11` is rejected, `1x1` is allowed) | `2`          |
| `idGenerator.appConfig.repeatingBlockLimit`        | Length of a block of digits that may not occur twice (2: `48xx48` is rejected)                    | `2`          |
| `idGenerator.appConfig.conjugativeEvenDigitsLimit` | Shortest run of even digits that is rejected                                                      | `3`          |
| `idGenerator.appConfig.digitsGroupLimit`           | The first N digits must differ from the last N digits                                             | `5`          |
| `idGenerator.appConfig.reverseDigitsGroupLimit`    | The first N digits must differ from the last N digits reversed                                    | `5`          |
| `idGenerator.appConfig.notStartWith`               | Digits that an ID may not start with                                                              | `["0", "1"]` |
| `idGenerator.appConfig.restrictedNumbers`          | Numbers that may not occur anywhere in an ID                                                      | `[]`         |

#### Pool

| Parameter                                        | Description                                                                     | Default |
| ------------------------------------------------ | ------------------------------------------------------------------------------- | ------- |
| `idGenerator.appConfig.poolMinThreshold`         | Minimum available IDs before more are generated                                 | `10000` |
| `idGenerator.appConfig.poolGenerationBatchSize`  | IDs generated each time                                                         | `20000` |
| `idGenerator.appConfig.poolCheckIntervalSeconds` | Seconds between pool checks                                                     | `30`    |
| `idGenerator.appConfig.exhaustionMaxAttempts`    | Valid IDs in a row that already exist before the ID space is declared exhausted | `1000`  |
| `idGenerator.appConfig.subBatchSize`             | Most IDs generated in one step                                                  | `10000` |

#### Scaling

| Parameter                                                   | Description                            | Default |
| ----------------------------------------------------------- | -------------------------------------- | ------- |
| `idGenerator.replicaCount`                                  | Number of pods                         | `1`     |
| `idGenerator.autoscaling.enabled`                           | Scale the number of pods automatically | `false` |
| `idGenerator.autoscaling.minReplicas`                       | Fewest pods                            | `1`     |
| `idGenerator.autoscaling.maxReplicas`                       | Most pods                              | `5`     |
| `idGenerator.autoscaling.targetCPUUtilizationPercentage`    | CPU use at which pods are added        | `80`    |
| `idGenerator.autoscaling.targetMemoryUtilizationPercentage` | Memory use at which pods are added     | `80`    |

#### Istio

| Parameter                                  | Description             | Default            |
| ------------------------------------------ | ----------------------- | ------------------ |
| `idGenerator.istio.enabled`                | Create Istio resources  | `true`             |
| `idGenerator.istio.virtualservice.enabled` | Create a VirtualService | `true`             |
| `idGenerator.istio.virtualservice.gateway` | Istio gateway name      | `internal`         |
| `idGenerator.istio.virtualservice.prefix`  | URL prefix to match     | `/v1/idgenerator/` |
| `idGenerator.istio.gateway.enabled`        | Create an Istio Gateway | `false`            |

#### Database setup (postgres-init)

| Parameter                                 | Description                                            | Default                          |
| ----------------------------------------- | ------------------------------------------------------ | -------------------------------- |
| `postgres-init.enabled`                   | Create the database and user before the service starts | `true`                           |
| `postgres-init.postgresql.host`           | PostgreSQL server host                                 | Value of `global.postgresqlHost` |
| `postgres-init.postgresql.existingSecret` | Secret that holds the PostgreSQL admin password        | `commons-postgresql`             |

#### Other environment variables

The chart sets the database connection and the config file path. To set other [environment variables](#environment-variables), such as `UVICORN_WORKERS`, add them under `idGenerator.envVars`. Variables that start with `ID_GENERATOR__` [override `appConfig`](functional-specifications.md#configuration).

### Startup sequence

1. **postgres-init Job** — creates the database and user in PostgreSQL
2. **Init container** — waits until the database is accessible with the correct credentials
3. **Main container** — starts the service, creates tables, fills the initial pool
4. **Startup probe** — waits up to 5 minutes for the service to be ready

### Kubernetes resources created

| Resource       | Purpose                                                |
| -------------- | ------------------------------------------------------ |
| ConfigMap      | Application config YAML (ID types, filters, pool)      |
| Deployment     | ID Generator pods                                      |
| Service        | ClusterIP service (port 80 → 8000)                     |
| Secret         | Auto-generated DB user password                        |
| Job            | postgres-init (creates database and user)              |
| VirtualService | Istio routing (if enabled)                             |
| HPA            | Horizontal Pod Autoscaler (if enabled)                 |

---

## Docker

### Docker Compose (recommended for local)

Start both PostgreSQL and the service with a single command:

```bash
docker compose up --build
```

This will:

1. Start PostgreSQL 16 with a persistent volume
2. Wait for PostgreSQL to be healthy
3. Build the ID Generator image and start it on port 8000

```bash
docker compose down          # Stop (data preserved)
docker compose down -v       # Stop and delete data
```

### Docker run (with existing database)

```bash
# Build
docker build -t id-generator:latest \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ") .

# Run
docker run -p 8000:8000 \
  -e DB_HOST=host.docker.internal \
  -e DB_PORT=5432 \
  -e DB_NAME=idgenerator \
  -e DB_USER=postgres \
  -e DB_PASSWORD=postgres \
  id-generator:latest
```

To use your own config file, add `-v /path/to/my-config.yaml:/app/config/default.yaml:ro`. With Docker Compose, add the same mapping under `volumes` of the `id-generator` service in `docker-compose.yaml`.

{% hint style="info" %}
`host.docker.internal` allows the container to reach PostgreSQL on the host (macOS/Windows). On Linux, use `--network=host` or the host's IP address.
{% endhint %}

### Building multi-architecture images

The official image supports both `linux/amd64` (Intel/AMD servers) and `linux/arm64` (Apple Silicon, ARM servers). Use Docker `buildx` for multi-arch builds.

**One-time setup** — create a builder that supports multi-arch:

```bash
docker buildx create --name multiarch --use --bootstrap
```

**Build for a single platform (load locally):**

```bash
# For Apple Silicon (arm64)
docker buildx build --platform linux/arm64 --load \
  -t id-generator:latest .

# For Intel/AMD64
docker buildx build --platform linux/amd64 --load \
  -t id-generator:latest .
```

**Build for both architectures simultaneously:**

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
  -t openg2p/openg2p-id-generator:develop \
  --load .
```

{% hint style="warning" %}
`--load` only works with single-platform builds. For multi-arch, Docker cannot store a manifest list locally — you must push to a registry (see below).
{% endhint %}

### Publishing to Docker Hub

Normally, images are built and pushed to Docker Hub automatically by the [GitHub Actions workflow](https://github.com/OpenG2P/id-generator/blob/develop/.github/workflows/build-publish.yml) on every push. This is a thin stub that delegates to the central reusable workflow in [`openg2p-packaging`](https://github.com/OpenG2P/openg2p-packaging), which handles versioning, Helm chart publishing, and changelog generation. See the [CI onboarding guide](https://docs.openg2p.org/operations/deployment/helm-docker-versioning-and-ci/onboarding-a-new-repo) for details.

For manual multi-arch publishing (e.g., hotfix releases):

```bash
# Login to Docker Hub first
docker login

# Build both architectures and push in one command
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
  -t openg2p/openg2p-id-generator:<tag> \
  --push .
```

Replace `<tag>` with the intended version (e.g., `develop`, `v0.1.0`).

---

## Local development (without Docker)

See [Local Setup](local-setup.md).

## Environment variables

| Variable                   | Default                                                                                           | Description                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `DB_HOST`                  | `localhost`                                                                                       | PostgreSQL host                                                       |
| `DB_PORT`                  | `5432`                                                                                            | PostgreSQL port                                                       |
| `DB_NAME`                  | `idgenerator`                                                                                     | Database name. The database must exist                                |
| `DB_USER`                  | `postgres`                                                                                        | Database user                                                         |
| `DB_PASSWORD`              | `postgres`                                                                                        | Database password                                                     |
| `CONFIG_PATH`              | [`config/default.yaml`](https://github.com/OpenG2P/id-generator/blob/develop/config/default.yaml) | Path to the YAML config file                                          |
| `UVICORN_PORT`             | `8000`                                                                                            | Port to listen on (Docker image only)                                 |
| `UVICORN_WORKERS`          | `1`                                                                                               | Worker processes (Docker image only)                                  |
| `UVICORN_LOG_LEVEL`        | `info`                                                                                            | `debug`, `info`, `warning`, `error` or `critical` (Docker image only) |
| `GIT_COMMIT`, `BUILD_TIME` | `dev`                                                                                             | Shown by the version endpoint. Set when the image is built            |
