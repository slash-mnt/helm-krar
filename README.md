# Kubernetes Resources Auto Rollout (krar) — Helm chart

`helm-krar` is a lightweight Helm chart that installs **krar** (“Kubernetes Resources Auto Rollout”), a simple mechanism to **trigger rollouts on selected Kubernetes workloads** so that images referenced by **floating tags** (e.g., `1.25`, `1`, `latest`) are refreshed regularly.

It can be considered a lightweight alternative to tools like Keel for the specific “refresh floating tags” use case.

For full application behavior and configuration semantics, see the upstream project: [**`slash-mnt/awesome-oci-images/tree/main/krar`**](https://github.com/slash-mnt/awesome-oci-images/tree/main/krar).

## What problem does this solve?

Kubernetes does **not** automatically restart workloads when a tag is re-published in a registry (for example, `nginx:1.25` being updated).  
krar periodically identifies marked resources and triggers a rollout so nodes re-pull images (when configured appropriately), keeping workloads aligned with the tag’s current digest.

## Key warnings and constraints

### Availability impact

> [!WARNING]
> Triggering a restart affects availability if:
>
> - There is only **one replica** of the resource.
> - The image tag is **too permissive** and may introduce breaking changes (e.g., `latest` or major version tags).

### Required: `imagePullPolicy: Always`

> [!IMPORTANT]
> Only workloads with `imagePullPolicy: Always` will behave as expected.

### Current limitations

At the moment, krar:

- Does not log events clearly
- Does not annotate restarted resources

## What’s inside this chart?

No dependencies required. The chart installs:

- Some **ServiceAccounts**
- Wether  **ClusterRole / ClusterRoleBinding** or **Role(s) / RoleBinding(s)** with limited permissions on:
  - core API group `""`, including only **Pods** and **Events**
  - `apps` API group, limited to at max **Deployments**, **DaemonSets**, **StatefulSets** and **ReplicaSets**
- One or more **CronJobs** (as many as you define) used to trigger rollouts

## Installation

### Prerequisites

- Kubernetes cluster with RBAC enabled
- Helm 3.x

### Install from the Helm repository (recommended)

```bash
helm repo add krar https://slash-mnt.github.io/helm-krar
helm repo update

helm upgrade --install krar krar/krar --namespace krar --create-namespace
```

### Install from the OCI registry

```bash
helm upgrade --install krar oci://ghcr.io/slash-mnt/charts/krar --namespace krar --create-namespace
```

### Install with custom values

```bash
helm show values krar/krar > my-values.yaml

helm upgrade --install krar krar/krar --namespace krar --create-namespace -f my-values.yaml
```

### Install from a local clone

```bash
git clone https://github.com/slash-mnt/helm-krar.git
cd helm-krar

helm upgrade --install krar ./ --namespace krar --create-namespace
```

### Versions

| Chart version | krar version (default image tag) |
|---------------|----------------------------------|
| 0.3.0         | 2.0.1                            |
| 0.2.0         | 2.0.1                            |

The krar version can be overridden with `--set image.tag=<version>`.

## How to mark resources for automatic rollout

With default values, add the following label to your **Deployment**, **DaemonSet**, or **StatefulSet**:

```yaml
krar.slash-mnt.com/rollout-policy: once-a-month
```

This label associates the resource with the CronJob named `once-a-month`.

It's also possible to target resources directly instead of adding an annotation on resources.

### Example (Deployment)

Note: requires a ServiceAccount and its ClusterRole/Roles.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
    krar.slash-mnt.com/rollout-policy: once-a-month
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          imagePullPolicy: Always
          ports:
            - containerPort: 80
```

## Configuration

Configuration is managed through `values.yaml`.

The chart supports defining **multiple rollout jobs**, each with its own schedule and selection policy. This enables patterns such as:

- Monthly refresh for low-risk services
- Nightly refresh in non-production namespaces
- Different policies per team or workload class

Customization follows the **krar application documentation** (see upstream repository).

For more information, please see [**`slash-mnt/awesome-oci-images/tree/main/krar`**](https://github.com/slash-mnt/awesome-oci-images/tree/main/krar).

## Security

The chart is hardened by default:

- **Pod and container security context**: runs as the image's non-root `krar` user (UID 100 / GID 101),
  `seccompProfile: RuntimeDefault`, no privilege escalation, all Linux capabilities dropped and a
  read-only root filesystem. A size-limited `emptyDir` is mounted on `/tmp` (with `HOME` and `TMPDIR` pointing to it)
  for krar's working files and the kubectl / skopeo caches. The pods comply with the
  [`restricted` Pod Security Standard](https://kubernetes.io/docs/concepts/security/pod-security-standards/).
- **Least-privilege RBAC**, per job: `get`/`list`/`patch` on the selected workload kinds only,
  `get`/`list` on ReplicaSets and Pods, `create` on Events.
  With `filter.namespaces.all: false`, permissions are granted through namespaced Roles in the listed namespaces only.
- **Service account token** is not automounted by default on the ServiceAccounts; only the krar pods mount it.
- **CronJob guards**: `concurrencyPolicy: Forbid`, `startingDeadlineSeconds`, `backoffLimit`, `activeDeadlineSeconds`,
  `ttlSecondsAfterFinished` and history limits (global `cronJob` values, overridable per job with `jobs[].cronJob`),
  plus CPU and memory requests and limits.
- **Registry credentials** can be read from an existing Secret instead of being written in the values:

```bash
kubectl create secret generic krar-registry -n krar --from-literal=creds='user:password'
```

```yaml
jobs:
  - name: once-a-month
    # ...
    registry:
      mode: creds
      credsSecret:
        name: krar-registry
        key: creds
```

> [!WARNING]
> With `filter.namespaces.all: true` (the default), krar can patch every Deployment, DaemonSet and StatefulSet of the
> cluster. Prefer listing the namespaces in `filter.namespaces.specific` with `filter.namespaces.all: false`.

## Upgrading and uninstalling

### Upgrade

```bash
helm repo update
helm upgrade krar krar/krar --namespace krar -f my-values.yaml
```

### Uninstall

```bash
helm uninstall krar --namespace krar
```

## Releasing a new chart version

1. Change the chart (and/or `image.tag` + `appVersion` in `values.yaml` / `Chart.yaml`).
2. Bump `version` in `Chart.yaml`.
3. Merge into `main`: the `Release chart` workflow packages the chart, creates the `krar-<version>` GitHub release,
   updates the Helm repository index on the `gh-pages` branch and pushes the chart to `oci://ghcr.io/slash-mnt/charts`.

## License

MIT. See `LICENSE`.

## Maintainers

Maintained by **SLASH MNT**.
