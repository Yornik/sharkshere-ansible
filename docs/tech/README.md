# sharkshere-ansible technical overview

> Moved from the repository root. The root `README.md` is the short operator guide. This file holds the architecture notes and traffic diagram.

This repository hardens the two Debian 13 edge hosts from `jumpingsharks` and deploys HAProxy, Tailscale, fail2ban and the LiveKit SFU.

This is the middle layer of a three-repo platform:

| Repo | Layer | Responsibility |
|---|---|---|
| [`jumpingsharks`](https://github.com/Yornik/jumpingsharks) | infrastructure | Provisions Hetzner edge hosts and DNS/rDNS with OpenTofu |
| `sharkshere-ansible` (this repo) | hosts | Hardens edge hosts; deploys HAProxy, Tailscale, fail2ban and LiveKit SFU |
| [`sharkshere-gitops`](https://github.com/Yornik/sharkshere-gitops) | workloads | Reconciles 71 ArgoCD Applications behind this edge |

For the full four-layer ingress architecture (DNS, edge HAProxy, Tailscale ingress proxies, Traefik, `cert-manager` and DANE), see [`docs/tech/load-balancing.md`](https://github.com/Yornik/sharkshere-gitops/blob/main/docs/tech/load-balancing.md) in `sharkshere-gitops`.

## Managed hosts

| Host | Location | Type | Role |
|---|---|---|---|
| `jump-eu-central` | Nuremberg (`nbg1`) | Hetzner `CX23` | Edge L4 load balancer, Tailscale node, LiveKit SFU |
| `jump-eu-north` | Helsinki (`hel1`) | Hetzner `CX23` | Edge L4 load balancer, Tailscale node |

Both hosts sit behind the `jump.fedishark.eu` round-robin A/AAAA records in two separate Hetzner regions.

## Traffic flow

```mermaid
flowchart LR
  Internet([Internet])
  subgraph Edge["Hetzner edge (2 hosts)"]
    H80["HAProxy :80"]
    H443["HAProxy :443<br/>PROXY v2"]
    H2222["HAProxy :2222<br/>GitLab SSH"]
    HProm["HAProxy :8405<br/>tailnet /metrics"]
  end
  subgraph TS["Tailscale mesh"]
    TS1["traefik<br/>:80 / :443"]
    TS2["traefik-2<br/>:80 / :443"]
    Shell["gitlab-shell<br/>:22"]
  end
  subgraph K8s["Talos cluster"]
    TraefikPods["Traefik (2 replicas)<br/>TLS from cert-manager"]
    ShellPod["gitlab-shell pods"]
    Prom["Prometheus<br/>(egress Services)"]
  end

  Internet --> H80
  Internet --> H443
  Internet --> H2222
  H80 --> TS1
  H80 --> TS2
  H443 -->|"PROXY v2"| TS1
  H443 -->|"PROXY v2"| TS2
  H2222 --> Shell
  TS1 --> TraefikPods
  TS2 --> TraefikPods
  Shell --> ShellPod
  Prom -->|"scrape"| HProm
```

HAProxy runs L4 TCP on all public frontends. TLS terminates inside the cluster at stateless Traefik using ECDSA P-384 Secrets from `cert-manager`. HAProxy injects **PROXY protocol v2** on `:443` so Traefik sees real client IP addresses.

## HAProxy frontends

| Bind | Mode | Backend | Notes |
|---|---|---|---|
| `0.0.0.0:80`, `[::]:80` | TCP | `traefik_http` (`traefik:80`, `traefik-2:80`) | Round-robin HTTP for HTTP-to-HTTPS redirection (TLS certificates renew via Cloudflare DNS-01 in `cert-manager`, not HTTP-01) |
| `0.0.0.0:443`, `[::]:443` | TCP | `traefik_https` (`traefik:443`, `traefik-2:443`) | Round-robin HTTPS with `send-proxy-v2`, `inter 2s fall 2 rise 2`, `on-marked-down shutdown-sessions` |
| `0.0.0.0:2222`, `[::]:2222` | TCP | `gitlab_shell` (`gitlab-shell:22`) | GitLab SSH (`:2222` leaves `:22` for host `sshd`) |
| `{{ tailscale_ip }}:8405` | HTTP | Built-in `prometheus-exporter` | Tailnet-only `/metrics` endpoint scraped by cluster Prometheus through Tailscale egress Services; never bound on public interfaces |

All backends set `init-addr last,libc,none`, so HAProxy starts even when a Tailscale MagicDNS hostname does not resolve yet. A systemd drop-in (`/etc/systemd/system/haproxy.service.d/tailscale.conf`) orders `haproxy.service` after `tailscaled.service` with `RestartSec=5` so the tailnet `:8405` bind comes up cleanly after reboot.

## LiveKit SFU (not behind HAProxy)

HAProxy forwards TCP only, so the SFU does not use it. Clients connect to `jump-eu-central` directly for media. Only the signalling reaches the cluster path.

| Port | Protocol | Bound to | Used for |
|---|---|---|---|
| `7880` | TCP | Tailnet address only | Signalling WebSocket. Traefik in the cluster reaches it through a Tailscale egress Service. |
| `7881` | TCP | All addresses | ICE-TCP, the fallback for clients without UDP. |
| `7882` | UDP | All addresses | Media, one port for all peers (the single-port mux). |

The Hetzner firewall rules for 7881 and 7882 are in `jumpingsharks`. The host advertises its own public IPv4 and IPv6 address (`node_ip`). It does not ask a STUN server (`use_external_ip: false`), so the home IP address does not reach a caller. The key pair is `livekit_api_key` and `livekit_api_secret` in `secrets.sops.yml`. The same pair is in `manifests/livekit/livekit-app.enc.yaml` in `sharkshere-gitops`. Rotate the 2 together. The runbook is `docs/runbooks/livekit.md` in `sharkshere-gitops`.

CAUTION: The unit must allow `AF_NETLINK` in `RestrictAddressFamilies`. Go lists the network interfaces over a netlink socket. Without it the server exits at start with `netlinkrib: address family not supported by protocol`.

## Roles

Run in order from `playbooks/site.yml`:

| Role | Responsibility |
|---|---|
| `base` | Package updates, baseline packages (`python3`, etc.), timezone, unattended-upgrades |
| `ssh_hardening` | Key-only auth, stricter SSH posture, disable root login |
| `fail2ban` | Brute-force protection on host `sshd` (separate from any Traefik-level middleware in the cluster) |
| `tailscale` | Upstream apt repo, tailnet authentication via SOPS-encrypted auth key, Tailscale SSH (`--ssh` on join and `tailscale set --ssh` on existing hosts), and `tailscale_ip` host fact |
| `haproxy` | Installs HAProxy, deploys systemd drop-in for `tailscaled.service`, renders `haproxy.cfg.j2`, validates with `haproxy -c -f %s` before reload |
| `livekit` | LiveKit SFU for Matrix calls (Element Call). Runs on `jump-eu-central` only (`livekit` inventory group), because `rtc.node_ip` takes 1 IPv4 address. Pinned release tarball with checksum, hardened systemd unit, UDP socket buffer sysctls |

## Engineering highlights

- **Idempotent and role-scoped.** Every run is safe to re-execute; roles fail fast on unexpected state rather than hiding drift.
- **Security defaults first.** SSH hardening, fail2ban and unattended-upgrades apply on first boot before edge services handle traffic.
- **PROXY protocol v2 end-to-end.** Preserves real client IP addresses from the edge into Traefik. Rate limits, audit logs and auth flows see the real client IP, not the Tailscale tunnel IP.
- **Dual-backend failover in 4 seconds.** Both `traefik_http` and `traefik_https` balance across `traefik` and `traefik-2` (hosted on distinct Talos nodes). `inter 2s fall 2 rise 2` plus `on-marked-down shutdown-sessions` evicts a draining proxy in 4 seconds without waiting for idle timeouts.
- **Tailnet-only metrics.** The HAProxy 3.0 built-in `prometheus-exporter` (`USE_PROMEX=1`) binds to `{{ tailscale_ip }}:8405` only, so cluster Prometheus detects single-backend or single-jump-host degradation without opening another public port.
- **Config validation before reload.** The HAProxy template task runs `haproxy -c -f <tempfile>` before it installs the file; a syntax error stops the play and keeps the current edge running.
- **Upstream GitHub collection pins.** `requirements.yml` installs collections directly from pinned `ansible-collections` GitHub release tags instead of `galaxy.ansible.com`.
- **PR-gated.** `yamllint`, `ansible-lint` and `ansible-playbook --syntax-check` run on every pull request.

## Prerequisites

- Ansible (`>= 2.19`)
- Collections from `requirements.yml` (`ansible-galaxy collection install -r requirements.yml`)
- SSH key access to jump hosts (`playbooks/bootstrap.yml` creates the `ansible` user on first run as root)
- SOPS and age key at `~/.config/sops/age/keys.txt`

Inventory is generated from OpenTofu outputs in `jumpingsharks`.

## Usage

```bash
# all hosts
ansible-playbook playbooks/site.yml

# single host
ansible-playbook playbooks/site.yml --limit jump-eu-central

# dry run with diff
ansible-playbook playbooks/site.yml --check --diff

# first-time bootstrap (creates the ansible user; subsequent runs use it directly)
ansible-playbook playbooks/bootstrap.yml -e ansible_user=root
```

## Secrets

Edit the SOPS-encrypted vars file (keep the `.sops.yml` extension required by `community.sops`):

```bash
sops inventory/group_vars/jump_hosts/secrets.sops.yml
```

## CI

PR checks:

1. `yamllint`
2. `ansible-lint`
3. `ansible-playbook --syntax-check`

## Homelab constraints

This edge layer removes single points of failure at the public edge and in-cluster ingress path, but it does not remove core homelab constraints:

- Single power source at the home site
- Single residential ISP uplink
- Upstream dependency on shared NAS storage for persistent workloads

A UPS does not fix a neighborhood power outage by itself: the ISP street cabinet usually drops within minutes, leaving the cluster without upstream connectivity. Full site resilience requires a battery-backed secondary uplink (LTE/5G failover). These are accepted tradeoffs for the homelab budget and complexity envelope.
