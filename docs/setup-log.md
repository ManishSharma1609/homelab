# Homelab setup log

## cortado (Dell Inspiron 15 5518, i5-11300H, 16 GB, 512 GB NVMe)
- NVIDIA MX450 failed (Windows Code 43/45, BSOD 0x162; nouveau "gsp init failed -5") -> GPU powered down
- BIOS: SATA/NVMe = AHCI, battery custom charge 50-80%, Secure Boot on
- OS: Fedora 45 KDE Plasma, btrfs, no encryption (unattended reboots)
- nouveau blacklisted (grubby), udev rule puts the NVIDIA GPU in runtime suspend
- Wi-Fi power saving off, lid close ignored, sleep/hibernate masked, sshd enabled
- Tailscale: cortado = 100.102.154.47, key expiry disabled
- firewalld: tailscale0 + 10.42.0.0/16 + 10.43.0.0/16 in trusted zone
- k3s server (v1.37) on the Tailscale IP, flannel over tailscale0, starts after tailscaled

## roastery (remote Windows laptop, Windows 11 Home)
- Tailscale (roastery = 100.72.7.42), OpenSSH server (key auth, Tailscale-only firewall rule, PowerShell default shell)
- VirtualBox, VMs stored in D:\VMs

## affogato (VirtualBox VM on roastery)
- Debian 13 generic cloud image, 4 vCPU, 6 GB RAM, 160 GB dynamic VDI (TRIM on)
- Configured via a cloud-init seed ISO (user barista, SSH key, Tailscale)
- Headless autostart via a Scheduled Task at the user's logon (runs on battery too)
- Tailscale: affogato = 100.122.194.48
- k3s agent, label location=remote, taint location=remote:NoSchedule
- Cross-node DNS and service networking tested OK

## Next
- Longhorn (cortado only), Immich, Nextcloud
- MinIO on affogato as the Longhorn backup target
- Domain + Cloudflare + cert-manager + Cloudflare Tunnel
- Convert hosts/ into Ansible roles, GitOps (Argo CD/Flux), SOPS for secrets
