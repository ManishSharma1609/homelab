# ☕ homelab — a coffee-themed k3s cluster

A two-node Kubernetes home lab built from a laptop with a dead GPU and a VM on a
remote laptop, connected across two homes with Tailscale. It hosts a self-hosted
Google Photos replacement (Immich) on Longhorn block storage, is fully monitored with
Prometheus, Grafana and Discord alerts, and is being rebuilt as reproducible
Infrastructure as Code.

## Architecture

```mermaid
flowchart LR
  subgraph home1["🏠 Home A"]
    cortado["☕ cortado<br/>Fedora 45 · k3s server<br/>Longhorn · CNPG · Immich<br/>Prometheus · Grafana"]
  end
  subgraph home2["🏠 Home B"]
    subgraph roastery["roastery (Windows host)"]
      affogato["🍨 affogato<br/>Debian 13 VM · k3s agent<br/>tainted: remote"]
    end
  end
  phones["📱 Phones / laptops"]
  discord["💬 Discord #alerts"]
  cortado <-- "Tailscale (WireGuard)<br/>flannel over tailscale0" --> affogato
  phones -- "Tailscale" --> cortado
  cortado -- "Alertmanager" --> discord
```

## Nodes

| Name | Role | Hardware / platform | Notes |
|---|---|---|---|
| **cortado** | k3s control plane + main storage | Dell laptop, i5-11300H, 16 GB, 512 GB NVMe, Fedora 45 KDE | Discrete GPU failed (see below), runs on Intel Iris Xe |
| **affogato** | k3s worker (remote) | Debian 13 cloud image in VirtualBox, 4 vCPU / 6 GB | Provisioned headless with cloud-init, auto-starts at logon |
| **roastery** | Windows host for affogato | Remote laptop | Managed over OpenSSH via Tailscale |
| latte, mocha, americano | future mini PCs | — | — |

## Stack

| Layer | Tooling |
|---|---|
| Networking | Tailscale (MagicDNS, Serve), flannel VXLAN over `tailscale0` |
| Kubernetes | k3s v1.37 (Traefik, ServiceLB, CoreDNS) |
| Storage | Longhorn 1.13 (ext4 loop disk on btrfs), local-path on the remote node |
| Database | CloudNativePG + VectorChord (PostgreSQL 18) |
| Apps | Immich (photos & videos, ML search, faces) |
| Monitoring | kube-prometheus-stack: Prometheus, Grafana, Alertmanager → Discord; node-exporter on both nodes |
| Alerting | Built-in rules + custom rules: 90% disk / memory / CPU, CPU temperature |
| Planned | SOPS + age, Flux GitOps, Ansible, cert-manager, Cloudflare Tunnel |

## Design decisions

- **Storage stays on one node.** Synchronous replication (Longhorn/Ceph) across two homes
  would make every write wait on a home-internet round trip. The remote node is for
  compute and (planned) asynchronous backups instead.
- **The remote node is tainted** (`location=remote:NoSchedule`) so only workloads that
  explicitly tolerate it run there. node-exporter tolerates everything so both nodes are monitored.
- **Everything goes over Tailscale.** k3s binds to the Tailscale IP, so nodes on different
  networks behind CGNAT form one cluster with no port-forwarding.
- **Longhorn needs ext4/XFS**, but Fedora uses btrfs, so Longhorn's data lives on a sparse
  ext4 image (loop mount, `discard`) in a no-CoW btrfs subvolume.
- **Alert routing for an intermittent node.** The remote laptop sleeps often, so
  "unreachable" alerts from affogato are muted, while its disk/memory/CPU alerts still go to Discord.
- **Versions are pinned** (`cluster/*/VERSION`) so a rebuild installs exactly what was tested.

## Lessons learned

- **Debugging a dying GPU:** BSOD `0x162` and Code 43/45 on Windows, then on Linux
  `nouveau: gsp init failed (-5)`, across three clean driver installs: a hardware fault.
  The GPU is now blacklisted and runtime-suspended with a udev rule.
- **Longhorn 1.12+ ships a restrictive NetworkPolicy** (`restrictInternalTraffic`) that also
  blocks Prometheus from scraping the manager. Fixed with an explicit allow policy for the
  `monitoring` namespace.
- **Overlay-on-overlay networking** (VXLAN inside WireGuard) works, but means a smaller MTU
  and makes cross-site latency visible.
- **Rebuilding from the repo** after renaming every host proved which config was really
  captured in Git, and which wasn't (two chart versions had never been pinned).
- **Know which machine you're on.** Running the agent install on the server by mistake
  overwrote its config. Distinct prompts per host and SSH aliases prevent it.

## Repository layout

```
hosts/
  cortado/        OS config for the server (k3s, systemd drop-ins, udev, NetworkManager)
  affogato/       cloud-init for the remote VM
cluster/
  longhorn/       Helm values, pinned version, metrics NetworkPolicy
  cnpg/           pinned operator version
  immich/         database (CNPG), library PVC, Helm values, LoadBalancer, PodMonitor
  monitoring/     kube-prometheus-stack values, custom alert rules
docs/             setup log and notes
```

## Roadmap

- [x] k3s across two sites over Tailscale
- [x] Longhorn + CloudNativePG + Immich
- [x] Full rebuild with renamed hosts
- [x] Monitoring: Prometheus, Grafana, Discord alerts, custom resource rules
- [ ] SOPS + age for secrets in Git
- [ ] Flux GitOps
- [ ] Ansible for host provisioning, then a one-command rebuild
- [ ] Async backups to the remote node
- [ ] Dead man's switch (healthchecks.io) once the server runs 24/7
- [ ] cert-manager + Cloudflare Tunnel for public projects
- [ ] Portfolio site on AWS Amplify, deployed by CI
