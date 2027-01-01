# Rebuild runbook

Steps to rebuild one or both nodes. Ansible and Flux do most of the work; this lists
what has to happen by hand, in order.

## Before you start

- [ ] The **age private key** is available (password manager, "homelab SOPS age key").
      Without it nothing in the repo can be decrypted.
- [ ] You can log in to the **Tailscale admin console** and to **GitHub**.
- [ ] Data: photos and the Immich database are **not** in Git. Restore them from backups,
      or re-upload the originals, after the cluster is back.

## Tailscale: remove the old machine entry first

If a machine is **reinstalled** (new OS or new VM), delete its old entry in the
**Tailscale admin console → Machines** *before* it rejoins. Otherwise the new install
registers as `affogato-1` / `cortado-1`, and MagicDNS names, SSH shortcuts and
Tailscale Serve URLs no longer match.

Fresh machines join with the Tailscale **OAuth client** (in the SOPS-encrypted Ansible
vars) as `tag:homelab`, so no new auth key is needed.

## cortado (server), reinstalled from scratch

1. BIOS: SATA/NVMe operation = **AHCI**, battery charge **custom 50–80%**, Secure Boot on.
2. Install Fedora (KDE), btrfs, **no disk encryption**, hostname `cortado`.
3. Remove the old `cortado` entry in the Tailscale admin console.
4. Install git, ansible-core and sops; clone this repo; restore the age key to
   `~/.config/sops/age/keys.txt`.
5. Run Ansible (base → tailscale → k3s server → Flux).
6. Flux reconciles infrastructure → configs → apps.
7. Restore Immich data (backup) or re-upload originals.
8. Update the Immich server URL in phone apps if the Tailscale Serve address changed.

## affogato (remote VM), recreated

1. On roastery: recreate the VM from the Debian cloud image and the cloud-init seed
   (see `hosts/affogato/` and `hosts/roastery/`).
2. Remove the old `affogato` entry in the Tailscale admin console.
3. Run Ansible (base → tailscale → k3s agent). The label and taint are reapplied automatically.

## After any rebuild

- [ ] `kubectl get nodes` shows both nodes Ready.
- [ ] `flux get kustomizations` and `flux get helmreleases -A` are all Ready.
- [ ] A test alert reaches Discord.
- [ ] Immich opens, and photos are visible.
