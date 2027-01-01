# Rebuild runbook

One command rebuilds the platform; this lists the few manual steps around it.

## What you need

- The **age private key** (password manager: "homelab SOPS age key"). It decrypts
  everything: the k3s token, the Tailscale OAuth client, the Flux deploy key and all secrets.
- Access to the **Tailscale admin console**.
- Data (photos, Immich database) is **not** in Git: restore it from backups, or re-upload
  the originals, once the cluster is back.

## 1. Prepare the machines (manual)

**cortado (server)**

1. BIOS: SATA/NVMe = **AHCI**, battery charge **custom 50–80%**, Secure Boot on.
2. Install Fedora KDE, btrfs, **no disk encryption**, hostname `cortado`.
3. Install the tools and the key:

```
sudo dnf install -y git ansible-core age
# sops: install the latest release from github.com/getsops/sops (verify the checksum)
git clone git@github.com:<user>/homelab.git ~/homelab
mkdir -p ~/.config/sops/age && nano ~/.config/sops/age/keys.txt   # paste the age key
chmod 600 ~/.config/sops/age/keys.txt
ansible-galaxy collection install -r ~/homelab/ansible/requirements.yml
```

**affogato (remote VM)**

1. On roastery, recreate the VM from the Debian cloud image and the cloud-init seed
   (`hosts/affogato/`).

**Tailscale:** if a machine was **reinstalled**, delete its old entry in the admin console
first, otherwise the new one registers as `cortado-1` / `affogato-1`.

## 2. Rebuild (one command)

```
cd ~/homelab/ansible
ansible-playbook playbooks/site.yml -K
```

base → tailscale (joins with the OAuth client as `tag:homelab`) → k3s server and agent →
Flux, which then restores infrastructure → configs → apps from Git.

## 3. Verify

- [ ] `kubectl get nodes`: both Ready
- [ ] `flux get kustomizations` and `flux get helmreleases -A`: all Ready
- [ ] A test alert reaches Discord
- [ ] Immich opens; restore or re-upload the photos
- [ ] Update the Immich server URL in the phone apps if the Tailscale Serve address changed

## Routine check (no rebuild)

`ansible-playbook playbooks/site.yml --check --diff -K` should report `changed=0`.
Anything else means a machine drifted from the code.
