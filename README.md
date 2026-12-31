# ☕ homelab — a coffee-themed k3s cluster

A two-node Kubernetes home lab built from a laptop with a dead GPU and a VM on a
remote laptop, connected across two homes with Tailscale. It hosts a self-hosted
Google Photos replacement (Immich) on Longhorn block storage and is being rebuilt
as fully reproducible Infrastructure as Code.

## Architecture

```mermaid
flowchart LR
  subgraph home1["🏠 Home A"]
    cortado["☕ cortado<br/>Fedora 45 · k3s server<br/>Longhorn · Immich · CNPG"]
  end
  subgraph home2["🏠 Home B"]
    subgraph roastery["roastery (Windows host)"]
      affogato["🍨 affogato<br/>Debian 13 VM · k3s agent<br/>tainted: remote"]
    end
  end
  phones["📱 Phones / laptops"]
  cortado <-- "Tailscale (WireGuard)<br/>flannel over tailscale0" --> affogato
  phones -- "Tailscale" --> cortado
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
| Storage | Longhorn (ext4 loop disk on btrfs), local-path on the remote node |
| Database | CloudNativePG + VectorChord (PostgreSQL 18) |
| Apps | Immich (photos & videos, ML search, faces) |
| Planned | Prometheus/Grafana, SOPS + age, Flux GitOps, Ansible, cert-manager, Cloudflare Tunnel |

## Design decisions

- **Storage stays on one node.** Synchronous replication (Longhorn/Ceph) across two homes
  would make every write wait on a home-internet round trip. The remote node is for
  compute and (planned) asynchronous backups instead.
- **The remote node is tainted** (`location=remote:NoSchedule`) so only workloads that
  explicitly tolerate it run there.
- **Everything goes over Tailscale.** k3s binds to the Tailscale IP, so nodes on different
  networks behind CGNAT form one cluster with no port-forwarding.
- **Longhorn needs ext4/XFS**, but Fedora uses btrfs, so Longhorn's data lives on a sparse
  ext4 image (loop mount, `discard`) in a no-CoW btrfs subvolume.

## Lessons learned

- **Debugging a dying GPU:** BSOD `0x162` and Code 43/45 on Windows, then on Linux
  `nouveau: gsp init failed (-5)`, across three clean driver installs: a hardware fault.
  The GPU is now blacklisted and runtime-suspended with a udev rule.
- **Overlay-on-overlay networking** (VXLAN inside WireGuard) works, but means a smaller MTU
  and makes cross-site latency visible.
- **Rebuilding from the repo** after renaming every host proved which config was really
  captured in Git, and which wasn't.

## Repository layout

```
hosts/          per-host OS config (k3s, systemd drop-ins, udev, NetworkManager, cloud-init)
cluster/        Helm values and manifests (Longhorn, CNPG, Immich)
docs/           setup log and notes
```

## Roadmap

- [x] k3s across two sites over Tailscale
- [x] Longhorn + CloudNativePG + Immich
- [x] Full rebuild with renamed hosts
- [ ] Monitoring: Prometheus, Grafana, Alertmanager
- [ ] SOPS + age for secrets in Git
- [ ] Flux GitOps
- [ ] Ansible for host provisioning, then a one-command rebuild
- [ ] Async backups to the remote node
- [ ] cert-manager + Cloudflare Tunnel for public projects
