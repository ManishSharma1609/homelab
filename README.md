# homelab

**A two-node, two-site Kubernetes home lab, run entirely through GitOps.**

One laptop with a dead GPU became the control plane; a VM on a second laptop in another
home became a worker. Tailscale stitches them into one k3s cluster, Flux deploys
everything from this repository, SOPS keeps secrets encrypted in Git, and Prometheus,
Grafana and Alertmanager watch it all, with alerts going to Discord. It hosts Immich, a
self-hosted Google Photos replacement.

![k3s](https://img.shields.io/badge/k3s-v1.37-FFC61C?logo=k3s&logoColor=black)
![Flux](https://img.shields.io/badge/GitOps-Flux-5468FF?logo=flux&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-charts-0F1689?logo=helm&logoColor=white)
![Longhorn](https://img.shields.io/badge/storage-Longhorn_1.13-5F224B)
![PostgreSQL](https://img.shields.io/badge/CloudNativePG-PostgreSQL_18-4169E1?logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/monitoring-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/dashboards-Grafana-F46800?logo=grafana&logoColor=white)
![Tailscale](https://img.shields.io/badge/network-Tailscale-242424?logo=tailscale&logoColor=white)
![SOPS](https://img.shields.io/badge/secrets-SOPS_%2B_age-2E7D32)

---

## Highlights

- **Multi-site cluster over WireGuard.** k3s binds to Tailscale IPs and flannel runs over
  `tailscale0`, so two homes behind CGNAT form one cluster with no port-forwarding.
- **Everything is GitOps.** Flux reconciles three dependency-ordered layers from this repo;
  `prune` is on, so Git is the single source of truth.
- **Secrets live in Git, encrypted.** SOPS + age encrypts Kubernetes Secrets; Flux decrypts
  them in-cluster. A gitleaks pre-commit hook blocks plaintext secrets.
- **Stateful data is protected.** The photo library PVC, the database cluster and their
  namespace are excluded from pruning.
- **Observability with sensible alerting.** Custom 90% disk/memory/CPU and temperature rules
  for both nodes; the intermittent remote node's "offline" noise is muted, its resource
  alerts are not. Failed Flux reconciliations are reported to Discord too.
- **Rebuilt from this repo once already.** Every host was renamed by tearing the cluster down
  and recreating it from Git.

---

## Architecture

```mermaid
flowchart LR
  subgraph siteA["Home A"]
    subgraph cortado["cortado · Fedora 45 · k3s server"]
      cp["Control plane<br/>Flux · Longhorn · CNPG<br/>Immich · Prometheus · Grafana"]
      disk[("512 GB NVMe<br/>btrfs + ext4 loop disk")]
      cp --- disk
    end
  end

  subgraph siteB["Home B"]
    subgraph roastery["roastery · Windows host"]
      subgraph affogato["affogato · Debian 13 VM · k3s agent"]
        wk["Worker<br/>taint: location=remote"]
      end
    end
  end

  devices["Phones and laptops"]
  github["GitHub<br/>this repository"]
  discord["Discord #alerts"]

  cp <-->|"Tailscale WireGuard<br/>flannel VXLAN over tailscale0"| wk
  devices -->|"Tailscale<br/>HTTPS via Tailscale Serve"| cp
  github -->|"Flux pulls"| cp
  cp -->|"Alertmanager + Flux alerts"| discord

  classDef node fill:#1f2937,stroke:#60a5fa,color:#f9fafb
  classDef ext fill:#0f172a,stroke:#a78bfa,color:#f9fafb
  class cp,wk node
  class devices,github,discord ext
```

---

## What runs inside the cluster

```mermaid
flowchart LR
  user["Phones and laptops"] -->|"HTTPS · Tailscale Serve"| lb

  subgraph ns_immich["namespace: immich"]
    lb["immich-lb<br/>LoadBalancer :2283"] --> server["immich-server"]
    server --> ml["machine-learning<br/>smart search · faces"]
    server --> valkey["valkey"]
    server --> db[("immich-db<br/>PostgreSQL 18 + VectorChord")]
    server --> lib[("immich-library<br/>Longhorn PVC")]
  end

  subgraph ns_cnpg["namespace: cnpg-system"]
    op["CloudNativePG operator"]
  end

  subgraph ns_lh["namespace: longhorn-system"]
    lhm["Longhorn manager + CSI"]
    lhdisk[("ext4 loop disk<br/>/var/lib/longhorn")]
  end

  subgraph ns_mon["namespace: monitoring"]
    prom["Prometheus"] --> am["Alertmanager"]
    graf["Grafana :3000"] --> prom
    ne["node-exporter<br/>on both nodes"]
  end

  subgraph ns_flux["namespace: flux-system"]
    flux["Flux controllers<br/>source · kustomize · helm · notification"]
  end

  op -. manages .-> db
  lib --> lhm --> lhdisk
  db --> lhm
  prom -. scrapes .-> ne
  prom -. scrapes .-> lhm
  prom -. scrapes .-> db
  am -->|"webhook"| discord["Discord #alerts"]
  flux -->|"errors"| discord
  github["GitHub repo"] -->|"pull"| flux
  flux -. deploys .-> server
  flux -. deploys .-> op
  flux -. deploys .-> lhm
  flux -. deploys .-> prom

  classDef data fill:#064e3b,stroke:#34d399,color:#ecfdf5
  classDef ext fill:#0f172a,stroke:#a78bfa,color:#f9fafb
  class db,lib,lhdisk data
  class user,discord,github ext
```

---

## GitOps with Flux

Flux watches `clusters/cortado/` and reconciles three layers. Each layer waits for the
previous one, so a fresh rebuild never applies a resource before its CRD exists.

```mermaid
flowchart LR
  fs["flux-system<br/>Flux itself"] --> infra["infrastructure<br/>chart sources · Longhorn · CNPG<br/>kube-prometheus-stack · SOPS secrets"]
  infra -->|"dependsOn"| configs["infrastructure-configs<br/>PrometheusRules<br/>Flux → Discord notifications"]
  configs -->|"dependsOn"| apps["apps<br/>Immich: database, PVC, HelmRelease,<br/>LoadBalancer, PodMonitor"]
```

How a change reaches the cluster:

```mermaid
sequenceDiagram
  autonumber
  actor Me as Me (on cortado)
  participant Git as GitHub
  participant Flux as Flux (in cluster)
  participant K8s as k3s API
  participant D as Discord

  Me->>Me: edit YAML · kubectl kustomize · gitleaks pre-commit
  Me->>Git: git push
  Flux->>Git: pull (read-only deploy key)
  Flux->>Flux: decrypt *.sops.yaml with the age key
  Flux->>K8s: apply Kustomizations · upgrade HelmReleases
  alt reconcile fails
    Flux->>D: error notification
  else healthy
    K8s-->>Flux: Ready
  end
```

---

## Nodes

| Node | Role | Platform | Notes |
|---|---|---|---|
| **cortado** | k3s server, all storage and apps | Dell laptop · i5-11300H · 16 GB · 512 GB NVMe · Fedora 45 KDE | Discrete GPU failed; blacklisted and runtime-suspended |
| **affogato** | k3s agent (remote worker) | Debian 13 cloud image in VirtualBox · 4 vCPU · 6 GB | Built headless with cloud-init; starts at logon; tainted `location=remote:NoSchedule` |
| **roastery** | Windows host for affogato | Remote laptop | Managed over OpenSSH through Tailscale; not a cluster node |

## Stack

| Area | Tooling |
|---|---|
| Kubernetes | k3s v1.37 (Traefik, ServiceLB, CoreDNS, local-path) |
| Networking | Tailscale (MagicDNS, Serve), flannel VXLAN over `tailscale0` |
| GitOps | Flux (Kustomizations + HelmReleases), Kustomize |
| Secrets | SOPS + age, gitleaks pre-commit hook |
| Storage | Longhorn 1.13 on an ext4 loop disk (btrfs host) |
| Database | CloudNativePG operator, PostgreSQL 18 + VectorChord |
| Apps | Immich (photos and videos, ML search, face recognition) |
| Observability | kube-prometheus-stack: Prometheus, Grafana, Alertmanager, node-exporter |
| Alerting | Discord (Alertmanager + Flux notification-controller) |

---

## Observability

**Dashboards:** node resources for both nodes, cluster and namespace compute, persistent
volumes, Longhorn, and CloudNativePG.

**Custom alert rules** (in addition to the kube-prometheus-stack defaults):

| Alert | Condition | Severity |
|---|---|---|
| `HostDiskUsageHigh` | filesystem > 90% for 10 min | warning |
| `HostDiskUsageCritical` | filesystem > 95% for 5 min | critical |
| `HostMemoryUsageHigh` | memory > 90% for 10 min | warning |
| `HostCPUUsageHigh` | CPU > 90% for 15 min | warning |
| `HostTemperatureHigh` | sensor > 90 °C for 10 min | warning |

**Routing:** everything goes to Discord, except the always-firing `Watchdog` and the
"unreachable" alerts from the remote node, which goes offline whenever its host laptop
sleeps. Its disk, memory and CPU alerts are still delivered.

---

## Secrets

- No plaintext secrets in Git. Kubernetes Secrets are committed as `*.sops.yaml`, with only
  `data` / `stringData` encrypted, so names and keys stay reviewable.
- Flux decrypts them in-cluster with an age key held in a `sops-age` Secret; the private key
  itself lives only on the admin machine and in a password manager.
- A gitleaks pre-commit hook scans every staged change.
- Database credentials are generated in-cluster by CloudNativePG and never leave it.

---

## Repository layout

```
clusters/cortado/            Flux entry point: flux-system + the three layer Kustomizations
infrastructure/
  sources/                   HelmRepositories (Longhorn, CNPG, prometheus-community, Immich OCI)
  longhorn/                  HelmRelease, values, metrics NetworkPolicy
  cnpg/                      HelmRelease
  monitoring/                HelmRelease, values, SOPS-encrypted Grafana + Discord secrets
  configs/                   PrometheusRules, Flux → Discord notifications
apps/
  immich/                    CNPG cluster, library PVC, HelmRelease, LoadBalancer, PodMonitor
hosts/
  cortado/                   OS config: k3s, systemd drop-ins, udev, NetworkManager
  affogato/                  cloud-init for the remote VM
docs/                        setup log, examples
.sops.yaml                   SOPS creation rules (age recipient)
```

---

## Rebuilding the cluster (current procedure)

1. Install the OS and apply the host config in `hosts/` *(to be replaced by Ansible)*.
2. Install k3s with `hosts/cortado/etc/rancher/k3s/config.yaml`; join the worker.
3. `flux bootstrap github --owner=<user> --repository=homelab --path=clusters/cortado --personal`
4. `kubectl -n flux-system create secret generic sops-age --from-file=age.agekey=<key>`
5. Flux reconciles infrastructure → configs → apps.

---

## Design decisions

- **Storage stays on one node.** Synchronous replication (Longhorn/Ceph) across two homes
  would make every write wait on a home-internet round trip. The remote node is for compute
  and, later, asynchronous backups.
- **Longhorn needs ext4/XFS** but the host uses btrfs, so Longhorn's data lives on a sparse
  ext4 image (loop mount with `discard`) in a no-CoW btrfs subvolume.
- **The remote node is tainted**, so only workloads that explicitly tolerate it run there.
  node-exporter tolerates everything so both nodes are monitored.
- **Versions are pinned** in every HelmRelease, so a rebuild installs exactly what was tested.
- **Longhorn gets a 15-minute Helm timeout** and upgrade retries; the default 5 minutes is too
  short for its rolling upgrade.

## Lessons learned

- **Debugging a dying GPU:** BSOD `0x162` and Code 43/45 on Windows, then
  `nouveau: gsp init failed (-5)` on Linux, across three clean driver installs: hardware fault.
- **Longhorn 1.12+ ships a restrictive NetworkPolicy** (`restrictInternalTraffic`) that also
  blocks Prometheus. An explicit allow policy for the `monitoring` namespace fixes it.
- **Kustomize strategic-merge patches must carry the namespace** of namespaced targets, or they
  silently fail to match (and loudly fail the build).
- **Rendering locally first** (`kubectl kustomize`) catches mistakes before Flux does.
- **Rebuilding from Git exposes what isn't in Git:** two chart versions had never been pinned.
- **Know which machine you're on.** Running the agent installer on the server overwrote its
  config; distinct prompts and SSH aliases prevent it.

---

## Roadmap

- [x] k3s across two sites over Tailscale
- [x] Longhorn + CloudNativePG + Immich
- [x] Full rebuild with renamed hosts
- [x] Monitoring: Prometheus, Grafana, Discord alerts, custom resource rules
- [x] SOPS + age for secrets in Git
- [x] Flux GitOps with prune and failure notifications
- [ ] Ansible for host provisioning, then a one-command rebuild drill
- [ ] CI: lint, kubeconform, gitleaks and `kustomize build` on every push
- [ ] Asynchronous backups to the remote node
- [ ] Dead man's switch (healthchecks.io) once the server runs 24/7
- [ ] cert-manager + Cloudflare Tunnel for public projects
- [ ] Portfolio site on AWS Amplify, deployed by CI

---

### Naming

Machines are named after coffee: **cortado** (server), **affogato** (remote VM),
**roastery** (its Windows host). Future nodes: latte, mocha, americano.
