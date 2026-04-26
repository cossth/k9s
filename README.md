# NucOps K9s Configuration

This repository contains the K9s configuration for the `admin@nuc` homelab context.
It is optimized for NucOps day-to-day operations across Flux, workloads, ingress,
storage, PostgreSQL, certificates, networking, and observability.

## Spec

### Runtime

- K9s version used while authoring: `v0.50.18`
- Config directory: `~/.config/k9s`
- Expected tools on PATH: `kubectl`, `flux`, `jq`, `yq`
- Main context used for validation: `admin@nuc`

### Files

| File | Purpose |
| --- | --- |
| `config.yaml` | Global K9s behavior, shell pod, logging, thresholds, default view, and skin selection. |
| `aliases.yaml` | Command aliases for core Kubernetes resources and installed homelab CRDs. |
| `views.yaml` | Custom table columns for Kubernetes and homelab resource views. |
| `hotkeys.yaml` | Native K9s navigation shortcuts for common operational views. |
| `plugins.yaml` | External command integrations for describe, logs, events, Flux, secrets, certificates, Cilium, CNPG, and Longhorn. |
| `skins/nucops.yaml` | NucOps color theme with muted blue/amber/red status colors. |

## Global Behavior

`config.yaml` enables live refresh, uses a compact headless/logoless UI, and starts
K9s in `pods all`.

Operational defaults:

- API timeout: `45s`
- Refresh rate: `2s`
- Max reconnect retries: `12`
- Port-forward bind address: `localhost`
- Log tail: `300`
- Log buffer: `20000`
- Log timestamps: enabled
- CPU warning/critical thresholds: `65` / `85`
- Memory warning/critical thresholds: `70` / `85`

The configured shell pod uses `nicolaka/netshoot:latest` in the `tools` namespace
with `250m` CPU and `256Mi` memory limits.

## Hotkeys

Native K9s hotkeys are defined in `hotkeys.yaml`.

| Shortcut | View |
| --- | --- |
| `Shift-0` | All pods |
| `Shift-1` | Non-ready Flux Kustomizations using `ks /!True` |
| `Shift-2` | Non-ready Flux HelmReleases using `hr /!True` |
| `Shift-3` | All pods |
| `Shift-4` | Services |
| `Shift-5` | Ingresses |
| `Shift-6` | PersistentVolumes |
| `Shift-7` | PersistentVolumeClaims |
| `Shift-8` | Longhorn volumes |
| `Shift-9` | CNPG clusters |
| `Shift-L` | Longhorn volumes |
| `Shift-C` | cert-manager Certificates |
| `Shift-G` | Gateway API HTTPRoutes |
| `Shift-Z` | Broken pods filtered by common failure states |

The `Shift-1` and `Shift-2` filters rely on the Flux `READY` column and the
absence of other `True` columns in those views. The Kustomization view intentionally
does not include `PRUNE`, so prune state does not affect non-ready filtering.

## Aliases

`aliases.yaml` defines short command aliases for frequent NucOps resources.

Namespace-focused pod aliases:

- `fluxp`: pods in `flux-system`
- `netp`: pods in `networking`
- `obsp`: pods in `observability`
- `lhp`: pods in `longhorn-system`

Core aliases include pods, deployments, daemonsets, statefulsets, jobs, services,
ingresses, secrets, configmaps, RBAC, network policies, PVs, PVCs, and storage
classes.

Homelab CRD aliases include:

- Flux: `ks`, `hr`, `gitrepo`, `helmrepo`, `ocirepo`
- cert-manager: `cert`, `issuer`, `cissuer`
- Cilium: `ce`, `cnp`, `cwnp`
- Longhorn: `lhv`, `lhb`, `lhrj`
- CNPG: `cnpg`, `cnpool`
- Monitoring: `smon`, `pmon`, `promrule`
- Kyverno: `cpol`, `pol`, `polr`, `cpolr`
- SealedSecrets: `ss`
- Traefik: `ir`, `mw`
- Gateway API: `gw`, `httpr`

## Views

`views.yaml` customizes table columns for fast scanning.

Core Kubernetes views:

- Nodes show control-plane label, Intel GPU label, Kubernetes version, CPU, memory,
  Intel GPU allocation, NPU allocation, pod capacity, and internal IP.
- Pods show namespace, readiness, status, restarts, CPU, memory, IP, node, app
  label, and age.
- Deployments, StatefulSets, and DaemonSets show rollout readiness and image data.
- Services and Ingresses show addressing, ports, class, and app labels.

Homelab CRD views:

- Flux HelmReleases show ready state, chart revision, chart name, and source.
- Flux Kustomizations show ready state, applied revision, path, and age.
- Flux GitRepositories show ready state, URL, and artifact revision.
- cert-manager Certificates show ready state, secret, issuer, and expiry.
- Gateway API HTTPRoutes show hostnames, parents, and backend refs.
- CiliumEndpoints show state, identity, IPv4, and node.
- Longhorn volumes show state, robustness, size, PV, and node.
- CNPG clusters show phase, instance count, ready count, and primary.

## Plugins

`plugins.yaml` extends K9s with external commands.

Pod plugins:

- `Shift-T`: container metrics for the selected pod. Missing metrics return a
  readable message instead of an error.
- `Shift-E`: Kubernetes events for the selected pod.
- `Ctrl-P`: previous logs for all containers in the selected pod. Missing previous
  logs return a readable message instead of an error.

Generic resource plugins:

- `Shift-D`: describe selected resource.
- `Shift-Y`: print cleaned YAML without managed fields, last-applied annotation,
  and status.

Secret and certificate plugins:

- `Shift-S` on Secrets: decode secret data after confirmation.
- `Shift-C` on Certificates: print the TLS certificate from the referenced secret.

Workload plugins:

- `Shift-R`: rollout restart Deployment, StatefulSet, or DaemonSet after confirmation.
- `Shift-W`: rollout status for Deployment, StatefulSet, or DaemonSet.

Node plugins:

- `Shift-T`: selected node metrics. Missing metrics return a readable message.
- `Shift-P`: list pods scheduled on the selected node.

Flux plugins:

- `Shift-R` on Kustomizations: `flux reconcile kustomization --with-source`
- `Shift-R` on HelmReleases: `flux reconcile helmrelease --with-source`
- `Ctrl-S`: suspend selected Flux Kustomization or HelmRelease after confirmation.
- `Ctrl-U`: resume selected Flux Kustomization or HelmRelease after confirmation.
- `Shift-V` on HelmReleases: show `.spec.values`.

Platform plugins:

- `Shift-H` on CiliumEndpoints: print endpoint YAML.
- `Shift-S` on CNPG clusters: print phase, primary, instance counts, and image.
- `Shift-V` on Longhorn volumes: print Longhorn volume YAML.

## Skin

`skins/nucops.yaml` defines the `nucops` skin selected by `config.yaml`.

Palette intent:

- Transparent/default terminal background
- White foreground for body text
- Light blue and steel blue for structure and healthy changes
- Amber/orange for focus and filtering
- Muted red for errors and destructive actions

Bright green status colors were intentionally removed because they dominated the UI.

## Operations Notes

- Use `Shift-1` and `Shift-2` first during GitOps triage.
- Press `Esc` after a filtered hotkey to return to the unfiltered resource list.
- Use `Shift-Z` for pod failure triage.
- Use `Shift-8` for Longhorn volume health and `Shift-9` for CNPG cluster state.
- Use plugin commands from the matching resource screen; plugin shortcuts are
  scope-specific and may do different things in different views.

## Validation

Basic validation command:

```sh
yq '.' config.yaml >/dev/null
yq '.' aliases.yaml >/dev/null
yq '.' views.yaml >/dev/null
yq '.' hotkeys.yaml >/dev/null
yq '.' plugins.yaml >/dev/null
yq '.' skins/nucops.yaml >/dev/null
```

K9s path inspection:

```sh
k9s info
```

Readonly startup smoke test:

```sh
k9s --readonly --context admin@nuc -c pods
```
