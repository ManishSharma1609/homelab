# homelab

A two-node Kubernetes home lab spanning two homes, run entirely through GitOps.
A laptop with a dead GPU is the control plane, a VM on a second laptop is a remote
worker, and Tailscale joins them into one k3s cluster. Flux deploys everything from
this repo, SOPS keeps secrets encrypted in Git, and Prometheus, Grafana and Alertmanager
monitor it all. It hosts Immich, a self-hosted Google Photos replacement.

![k3s](https://img.shields.io/badge/k3s-v1.37-FFC61C?logo=k3s&logoColor=black)
![Flux](https://img.shields.io/badge/GitOps-Flux-5468FF?logo=flux&logoColor=white)
![Longhorn](https://img.shields.io/badge/storage-Longhorn-5F224B)
![PostgreSQL](https://img.shields.io/badge/CloudNativePG-PostgreSQL_18-4169E1?logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/monitoring-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Tailscale](https://img.shields.io/badge/network-Tailscale-242424?logo=tailscale&logoColor=white)
![SOPS](https://img.shields.io/badge/secrets-SOPS_%2B_age-2E7D32)

## Architecture

```mermaid
flowchart LR
  subgraph siteA["Home A"]
    cortado["cortado · Fedora 45<br/>k3s server<br/>Flux · Longhorn · CNPG<br/>Immich · monitoring"]
  end
  subgraph siteB["Home B"]
    affogato["affogato · Debian 13 VM<br/>k3s agent (remote worker)"]
  end
  devices["Phones and laptops"]
  github["GitHub (this repo)"]
  discord["Discord alerts"]

  cortado <-->|"Tailscale / WireGuard"| affogato
  devices -->|"Tailscale"| cortado
  github -->|"Flux pulls"| cortado
  cortado -->|"alerts"| discord
```

## Highlights

- **Multi-site cluster over WireGuard:** k3s and flannel run over Tailscale, so two homes behind CGNAT form one cluster with no port-forwarding.
- **GitOps with Flux:** three dependency-ordered layers (infrastructure → configs → apps), prune enabled, failures reported to Discord.
- **Encrypted secrets in Git:** SOPS + age, decrypted in-cluster by Flux; a gitleaks pre-commit hook blocks plaintext secrets.
- **Monitoring and alerting:** custom 90% disk/memory/CPU and temperature alerts for both nodes, delivered to Discord.
- **One-command rebuild:** Ansible (`site.yml`) provisions the OS, Tailscale, k3s and Flux; Flux restores every app. Verified idempotent on the live cluster.
- **Rebuilt from Git:** the whole cluster was torn down and recreated from this repo when the hosts were renamed.

## Stack

| Area | Tooling |
|---|---|
| Kubernetes | k3s, Traefik, ServiceLB |
| Networking | Tailscale (MagicDNS, Serve), flannel over `tailscale0` |
| Provisioning | Ansible (roles: base, tailscale, k3s_server, k3s_agent, flux) |
| GitOps & secrets | Flux, Kustomize, Helm, SOPS + age, gitleaks |
| Storage & data | Longhorn, CloudNativePG (PostgreSQL 18 + VectorChord) |
| Observability | Prometheus, Grafana, Alertmanager → Discord |
| Apps | Immich |

## Repository layout

```
clusters/cortado/   Flux entry point and layer definitions
infrastructure/     Longhorn, CNPG, monitoring, alert rules, chart sources
apps/               Immich
ansible/            inventory, roles and playbooks (site.yml rebuilds everything)
hosts/              per-host OS config and cloud-init
docs/               details, setup log
```

## Roadmap

- [x] Multi-site k3s over Tailscale
- [x] Longhorn + CloudNativePG + Immich
- [x] Monitoring and Discord alerts
- [x] SOPS + Flux GitOps
- [x] Ansible host provisioning and a one-command rebuild
- [ ] CI checks on every push
- [ ] Backups to the remote node
- [ ] Public projects via Cloudflare Tunnel, portfolio on AWS Amplify

More detail, including diagrams, alert rules, design decisions and lessons learned, is in [docs/details.md](docs/details.md).
