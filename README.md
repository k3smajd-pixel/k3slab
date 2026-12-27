# MX1 K3s Lab

A single-node Kubernetes laboratory built on MX Linux, using K3s, Cilium, Gateway API, Hubble, Flux CD, Ansible and Git.

The project aims to make the lab reproducible and maintainable through version-controlled configuration. Host data, application data, backups and runtime secrets are kept on the HDD rather than committed to Git.

**Current priority:** complete the GitOps and host-automation audit, then implement reliable backup and recovery procedures.

---

## 1. Architecture

| Component | Implementation | Version / Details |
|---|---|---|
| Host | MX Linux | 25.3 |
| Base system | Debian | Debian 13 |
| Kernel | Linux | 6.12.107+deb13-amd64 |
| Hostname | `mx1` | Single node |
| Kubernetes | K3s | v1.36.8+k3s1 |
| Container runtime | containerd | Provided by K3s |
| CNI | Cilium | 1.20.6 |
| CNI tunneling | VXLAN | Cilium |
| kube-proxy | Disabled | Replaced by Cilium |
| Gateway | Cilium Gateway API | HTTP listener |
| Observability | Hubble | Enabled |
| GitOps | Flux CD | v2.10.2 |
| Host automation | Ansible | 2.19.11 |
| Source control | Git | GitHub |

### Hardware

| Resource | Specification |
|---|---|
| CPU | Intel Core i5-7200U, 2 cores / 4 threads |
| Memory | 19 GiB RAM |
| Swap | None |
| Integrated GPU | Intel HD Graphics 620 |
| Additional GPU | AMD Radeon mobile GPU |
| Persistent data disk | Approximately 465.8 GB |

This is a resource-constrained, single-node lab. Additional workloads should be introduced carefully.

---

## 2. Host Storage

Persistent lab data is stored on a dedicated HDD partition.

| Property | Value |
|---|---|
| Mount point | `/srv/k3s` |
| Device | `/dev/sda1` |
| Filesystem | XFS |
| Label | `K3S-DATA` |
| UUID | `1083db85-5187-430c-9efe-5552305a699b` |
| Mount mode | Read/write |

The mount is managed through `/etc/fstab` and `srv-k3s.mount`.

### Directory layout

The HDD contains the following principal directories:

```text
/srv/k3s/
├── agent/
├── backups/
├── bin/
├── config/
├── downloads/
├── git/
├── images/
├── server/
└── volumes/
```

Their intended responsibilities:

| Directory | Purpose |
|---|---|
| `agent/` | K3s agent data and air-gap image assets |
| `backups/` | Backup storage |
| `bin/` | K3s binary |
| `config/` | K3s server configuration |
| `downloads/` | Offline installation assets |
| `git/` | Git working tree |
| `images/` | Container image assets |
| `server/` | K3s server data |
| `volumes/` | Local persistent application storage |

### Root filesystem

The MX Linux live environment uses an overlay filesystem. The root filesystem and persistent HDD storage have different responsibilities.

The HDD is the durable location for lab additions and data. Host configuration persistence remains a separate area of investigation.

Do not assume that every change made to the live root filesystem will survive a reboot.

---

## 3. Network Architecture

### Kubernetes network ranges

| Purpose | CIDR |
|---|---|
| Pod network | `10.42.0.0/16` |
| Service network | `10.43.0.0/16` |

Cilium uses cluster-pool IPAM with `/24` pod CIDR allocation.

### Host networking

| Interface / Address | Purpose |
|---|---|
| `wlan0` | Local network connectivity |
| `192.168.1.106` | Host LAN address |
| `tun0` | OpenVPN tunnel |
| `10.8.0.3/25` | VPN address observed after reboot |

### Cilium networking

Cilium is configured with:

- VXLAN tunneling.
- Cluster-pool IPAM.
- kube-proxy replacement.
- Envoy enabled.
- Envoy configuration enabled.
- Gateway API enabled.
- Hubble enabled.
- Cilium ingress controller disabled.
- Cilium node initialization disabled.

K3s Flannel and its network policy implementation are disabled because Cilium provides the cluster networking.

---

## 4. K3s Configuration

K3s is installed outside the standard system filesystem.

| Property | Value |
|---|---|
| Binary | `/srv/k3s/bin/k3s` |
| Configuration | `/srv/k3s/config/config.yaml` |
| Data directory | `/srv/k3s` |
| systemd unit | `/etc/systemd/system/k3s.service` |
| Default local storage | `/srv/k3s/volumes` |

Important configuration:

```yaml
data-dir: /srv/k3s

flannel-backend: "none"
disable-network-policy: true
disable-kube-proxy: true

cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"

default-local-storage-path: "/srv/k3s/volumes"

disable:
  - traefik
  - servicelb
```

The K3s systemd service requires the HDD mount and waits for network availability.

The unit is managed through the Ansible `k3s_server` role.

### Offline assets

The repository's Ansible defaults define the expected locations and SHA-256 checksums for:

- K3s binary.
- K3s air-gap image archive.

The role verifies these assets before installation or replacement.

Replacing an installed K3s binary requires the service to be confirmed inactive.

---

## 5. Host Automation with Ansible

Ansible manages host preparation and K3s configuration.

Repository location:

```text
ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── roles/
│   ├── host_prepare/
│   └── k3s_server/
└── site.yml
```

### Inventory

The lab currently uses a local Ansible connection:

```yaml
all:
  children:
    k3s_servers:
      hosts:
        mx1:
          ansible_connection: local
          ansible_python_interpreter: /usr/bin/python3
```

### `host_prepare` role

Responsibilities:

- Verify that `/srv/k3s` is mounted read/write using XFS.
- Configure persistent kernel module loading.
- Load required kernel modules.
- Configure K3s networking sysctls.
- Ensure required UFW rules are present.

Kernel modules:

```text
overlay
br_netfilter
vxlan
```

Sysctls:

```text
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
```

The role currently verifies the existing storage mount; it does not provision or format the disk.

### `k3s_server` role

Responsibilities:

- Verify offline installation assets.
- Validate SHA-256 checksums.
- Manage the K3s binary.
- Render the K3s server configuration.
- Render the K3s systemd unit.

Configuration is rendered from Jinja2 templates.

### Ansible commands

Run from the Ansible directory:

```bash
cd /srv/k3s/git/ansible
```

Syntax validation:

```bash
ansible-playbook site.yml --syntax-check
```

Simulation:

```bash
ansible-playbook site.yml --check --diff --ask-become-pass
```

Apply configuration:

```bash
ansible-playbook site.yml --ask-become-pass
```

Check mode is a simulation. Some operations, such as commands and system-level changes, cannot be fully verified through check mode alone.

**Important:** Ansible automation is partially verified. Do not consider every host service, including SSH and OpenVPN, fully managed by Ansible yet.

---

## 6. Cilium Infrastructure

Cilium is deployed through Flux using a HelmRelease.

Repository location:

```text
cluster/infrastructure/cilium/
├── helmrepository.yaml
├── helmrelease.yaml
├── kustomization.yaml
└── values.yaml
```

### Helm deployment

- Helm repository: `https://helm.cilium.io/`
- Chart: `cilium`
- Version: `1.20.6`
- Release name: `cilium`
- Target namespace: `kube-system`
- HelmRelease namespace: `flux-system`

The Helm values are generated from `values.yaml` through a ConfigMap named `cilium-values`.

### Envoy

Envoy is enabled with the capabilities required by the current Gateway implementation:

```yaml
envoy:
  enabled: true
  securityContext:
    capabilities:
      envoy:
        - NET_ADMIN
        - SYS_ADMIN
        - NET_BIND_SERVICE
      keepCapNetBindService: true
```

These settings resolved the earlier issue with Envoy binding privileged HTTP listener ports.

---

## 7. Gateway API

Gateway API CRDs are managed through Git.

Repository location:

```text
cluster/infrastructure/gateway-api/
```

Cilium provides the Gateway API implementation.

### Gateway

The deployed Gateway is:

| Property | Value |
|---|---|
| Name | `cilium-gateway` |
| Namespace | `default` |
| Gateway class | `cilium` |
| Listener | HTTP |
| Port | 80 |
| Address | `192.168.1.106` |

The listener currently allows routes from all namespaces.

### Hubble HTTPRoute

The Hubble UI route is:

| Property | Value |
|---|---|
| Name | `hubble-ui` |
| Namespace | `kube-system` |
| Hostname | `hubble.lab` |
| Backend service | `hubble-ui` |
| Backend port | 80 |

The route forwards requests to the Hubble UI ClusterIP service.

### Access

```text
http://hubble.lab/
```

The hostname must resolve to the host address:

```text
192.168.1.106
```

The Gateway is currently configured for HTTP only. TLS has not yet been implemented.

### Hubble exposure

The Hubble UI Service is configured as:

```yaml
hubble:
  enabled: true
  relay:
    enabled: true
  ui:
    enabled: true
    service:
      type: ClusterIP
```

The UI is not exposed through a NodePort.

The previous NodePort `31235` was removed from both the Kubernetes Service configuration and the host UFW rules.

**Verified result:** requests to `http://192.168.1.106/` with the hostname `hubble.lab` returned HTTP 200 after the migration.

---

## 8. Hubble Observability

Hubble is enabled as part of Cilium.

Components:

- Hubble server.
- Hubble Relay.
- Hubble UI.

The UI is accessed through the Cilium Gateway API.

Hubble provides network flow visibility for the Kubernetes cluster.

Current status:

- [x] Hubble enabled.
- [x] Hubble Relay enabled.
- [x] Hubble UI enabled.
- [x] Gateway API integration.
- [x] HTTPRoute accepted.
- [x] ClusterIP service.
- [x] HTTP access verified.
- [x] Obsolete NodePort firewall rule removed.

Dedicated long-term monitoring, metrics dashboards and alerting are not yet implemented.

---

## 9. GitOps with Flux CD

Flux continuously reconciles Kubernetes resources from the Git repository.

Repository:

```text
git@github.com:k3smajd-pixel/k3slab.git
```

Branch:

```text
main
```

GitRepository URL:

```text
ssh://git@github.com/k3smajd-pixel/k3slab
```

Source reconciliation interval:

```text
1 minute
```

### Flux repository structure

```text
cluster/
├── clusters/
│   └── mx1/
├── flux-system/
├── infrastructure/
└── apps/
```

### Reconciliation graph

```text
Flux GitRepository
       |
       v
flux-system
       |
       v
clusters/mx1
       |
       +----------------------+
       |                      |
       v                      v
 infrastructure              apps
       |                      |
       v                      |
 gateway-api                  |
       |                      |
       v                      |
     cilium                   |
       |                      |
       v                      |
    gateway                   |
       |                      |
       +----------------------+
```

More precisely:

- `gateway-api` installs the Gateway API CRDs.
- `cilium` depends on `gateway-api`.
- `gateway` depends on `cilium`.
- `apps` depends on `infrastructure`.

This ensures that the Gateway API CRDs and Cilium are available before Gateway resources and applications are reconciled.

### Flux Kustomizations

| Kustomization | Path | Dependency |
|---|---|---|
| `flux-system` | `./cluster/clusters/mx1` | None |
| `infrastructure` | `./cluster/infrastructure` | None |
| `gateway-api` | `./cluster/infrastructure/gateway-api` | None |
| `cilium` | `./cluster/infrastructure/cilium` | `gateway-api` |
| `gateway` | `./cluster/infrastructure/gateway` | `cilium` |
| `apps` | `./cluster/apps` | `infrastructure` |

All current Kustomizations were verified Ready after the latest Hubble migration.

### GitOps operating principle

The Git repository is the source of truth for Kubernetes configuration.

Changes should follow this workflow:

1. Edit the relevant YAML file.
2. Review the diff.
3. Validate the configuration.
4. Commit the change.
5. Push to GitHub.
6. Wait for Flux reconciliation.
7. Verify the resulting Kubernetes resources.

Example:

```bash
cd /srv/k3s/git

git status
git diff
git diff --check

git add <files>
git commit -m "Describe the change"
git push origin main
```

Do not rely on manual Kubernetes changes for resources managed by Flux. Flux may revert them or recreate deleted resources.

---

## 10. Applications and Persistent Storage

Current application:

```text
cluster/apps/storage-test/
├── kustomization.yaml
├── pvc.yaml
└── pod.yaml
```

### Storage test

The test uses:

- BusyBox `1.37`.
- A 1 GiB PersistentVolumeClaim.
- `local-path` storage class.
- ReadWriteOnce access mode.

The Pod writes:

```text
/data/test.txt
```

The file content is:

```text
K3s persistent storage works
```

The PVC is managed by Flux.

### Verification history

The following tests have succeeded:

- [x] PVC created.
- [x] PVC bound.
- [x] Pod started.
- [x] Application wrote data.
- [x] Data read successfully.
- [x] Pod deletion caused Flux to recreate it.
- [x] Data survived Pod recreation.
- [x] Pod and persistent data survived a host reboot.

The storage test should remain deployed until the backup and recovery milestone is complete.

**Warning:** deleting the PVC can also delete its associated persistent volume and data, depending on the reclaim policy. Do not delete it as routine cleanup.

---

## 11. Host Services

### K3s systemd service

K3s runs as:

```text
k3s.service
```

Its unit requires:

```text
srv-k3s.mount
network-online.target
```

### SSH

The lab uses an HDD-based SSH server.

Runtime location:

```text
/srv/k3s/ssh/
```

Systemd service:

```text
ssh-hdd.service
```

The service starts the HDD-based SSH server through a private mount namespace.

Security configuration includes:

- Public-key authentication.
- Password authentication disabled.
- Root login disabled.
- Only the `demo` account allowed.
- SSH host keys stored on the HDD.
- SSH configuration stored on the HDD.

SSH startup also installs a narrow iptables rule allowing SSH from the local LAN through `wlan0` to the host's LAN address.

The SSH server has been reboot-tested successfully.

**SSH runtime files, private keys, authorized keys and account database files must remain outside Git.**

Ansible management of the SSH service is a future task.

### OpenVPN

The OpenVPN client service is:

```text
openvpn-client@techno-visions.service
```

After the reboot test:

- The service was active.
- The VPN tunnel was established.
- `tun0` was present.

OpenVPN configuration and credential management are not yet part of the documented Ansible roles.

---

## 12. Firewall and Security

UFW is active.

Default policy:

- Incoming: deny.
- Routed: deny.
- Outgoing: allow.

### Current UFW rules

| Port | Source | Purpose |
|---|---|---|
| TCP 6443 | `10.42.0.0/16` | K3s API from pods |
| TCP 10250 | `10.42.0.0/16` | Kubelet API from pods |
| TCP 4244 | `10.42.0.0/16` | Hubble peer traffic |

SSH is handled separately by the HDD-based SSH startup script using a restricted iptables rule.

The old Hubble NodePort rule for TCP `31235` has been removed.

### Security principles

1. Do not expose Kubernetes services unnecessarily.
2. Prefer ClusterIP services behind Gateway API.
3. Keep private keys outside Git.
4. Do not commit credentials or plaintext secrets.
5. Restrict SSH to the local LAN.
6. Preserve the narrow SSH interface and destination restrictions.
7. Review firewall changes before applying them.
8. Keep persistent data and backups on the HDD.

The repository `.gitignore` excludes common credential extensions, environment files, Ansible temporary files and Terraform state.

`.gitignore` is not a substitute for secret management. Never add private keys or credentials to Git.

---

## 13. Repository Structure

Current repository layout:

```text
k3slab/
├── .gitignore
├── README.md
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   └── hosts.yml
│   ├── roles/
│   │   ├── host_prepare/
│   │   └── k3s_server/
│   └── site.yml
└── cluster/
    ├── apps/
    │   └── storage-test/
    ├── clusters/
    │   └── mx1/
    ├── flux-system/
    └── infrastructure/
        ├── cilium/
        ├── gateway/
        └── gateway-api/
```

### Repository responsibilities

| Area | Responsibility |
|---|---|
| `ansible/` | Host preparation and K3s configuration |
| `cluster/flux-system/` | Flux installation and Git synchronization |
| `cluster/clusters/mx1/` | Cluster-specific Flux entry point |
| `cluster/infrastructure/` | Cluster infrastructure |
| `cluster/apps/` | Applications deployed through GitOps |

### Files that do not belong in Git

The following remain outside the repository:

- SSH private keys.
- SSH host private keys.
- Authorized key material.
- SSH account database files.
- OpenVPN credentials.
- Kubernetes runtime secrets.
- Backups.
- Persistent application data.
- Other private runtime configuration.

---

## 14. Reboot Verification

A full host reboot was performed on 27 December 2026.

The following were verified afterward:

| Component | Result |
|---|---|
| HDD mount | Active |
| K3s service | Active |
| K3s node | Ready |
| SSH HDD service | Active |
| SSH remote access | Successful |
| OpenVPN service | Active |
| VPN tunnel | Established |
| Cilium | Healthy |
| Flux GitRepository | Ready |
| Flux Kustomizations | Ready |
| Cilium HelmRelease | Ready |
| Application workloads | Running |
| Persistent storage test | Successful |

Transient DNS failures immediately after reboot resolved once CoreDNS became available. Flux subsequently fetched and reconciled the Git repository.

This is a successful reboot validation, but it is not a complete disaster-recovery test.

---

## 15. Current Git State

Latest documented commit:

```text
1749d83 Use ClusterIP for Hubble UI
```

Recent history:

```text
1749d83 Use ClusterIP for Hubble UI
9203731 Add GitOps local storage test
df0d8b9 Manage K3s offline binary and assets
81a2f02 Manage K3s server configuration with Ansible
04e7d68 Manage K3s UFW rules with Ansible
b14354d Allow Cilium Envoy to bind privileged ports
d7eb78e Add Hubble UI HTTPRoute
02fdd49 Add Cilium Gateway API infrastructure
2e711ef Enable Cilium Envoy configuration CRDs
05169b2 Enable Cilium Gateway API reconciliation
```

The latest Hubble change is committed and pushed to `origin/main`.

---

## 16. Current Status

### Host foundation

- [x] HDD mounted at `/srv/k3s`.
- [x] K3s offline binary available.
- [x] K3s air-gap image archive available.
- [x] K3s configuration managed through Ansible.
- [x] K3s systemd unit managed through Ansible.
- [x] Required kernel modules configured.
- [x] Required networking sysctls configured.
- [x] K3s UFW rules managed through Ansible.
- [x] SSH starts automatically after reboot.
- [x] OpenVPN starts automatically after reboot.

### Kubernetes infrastructure

- [x] K3s control plane running.
- [x] Cilium installed.
- [x] VXLAN networking working.
- [x] kube-proxy replacement enabled.
- [x] Envoy enabled.
- [x] Gateway API CRDs installed.
- [x] Cilium Gateway API enabled.
- [x] Hubble enabled.
- [x] Hubble Relay enabled.
- [x] Hubble UI enabled.
- [x] Hubble UI served through Gateway API.
- [x] Hubble UI ClusterIP service verified.
- [x] Obsolete NodePort firewall rule removed.

### GitOps

- [x] Flux controllers installed.
- [x] GitRepository configured.
- [x] Git synchronization enabled.
- [x] GitOps configuration pushed to GitHub.
- [x] Infrastructure reconciliation verified.
- [x] Gateway API dependency ordering configured.
- [x] Cilium HelmRelease reconciled.
- [x] Gateway reconciliation verified.
- [x] Applications deployed through GitOps.

### Storage and reliability

- [x] Local persistent storage provisioned.
- [x] PVC bound.
- [x] Data write/read verified.
- [x] Pod recreation tested.
- [x] Data survived host reboot.
- [ ] Backup automation completed.
- [ ] Backup integrity verified.
- [ ] Full restore test completed.
- [ ] Disaster-recovery procedure documented.

### Automation and documentation

- [x] Ansible syntax validation.
- [x] Ansible check-mode validation.
- [x] K3s host preparation role.
- [x] K3s server role.
- [ ] SSH Ansible role.
- [ ] OpenVPN Ansible management.
- [ ] Full host configuration reproducibility test.
- [ ] Final repository and documentation audit.

---

## 17. Roadmap

The work is organized into phases to keep the lab maintainable.

### Phase 1 — Host foundation

- [x] Persistent HDD storage.
- [x] K3s installation assets.
- [x] K3s systemd service.
- [x] Host networking preparation.
- [x] UFW configuration.
- [x] SSH remote access.
- [x] OpenVPN startup.

### Phase 2 — Kubernetes infrastructure

- [x] K3s.
- [x] Cilium.
- [x] VXLAN.
- [x] Envoy.
- [x] Gateway API.
- [x] Hubble.

### Phase 3 — GitOps

- [x] Flux installation.
- [x] GitHub synchronization.
- [x] Infrastructure reconciliation.
- [x] Dependency ordering.
- [x] Application reconciliation.
- [x] Hubble Gateway migration.

### Phase 4 — Platform services

Planned:

- [ ] Internal DNS management.
- [ ] TLS certificates.
- [ ] Monitoring and dashboards.
- [ ] Metrics collection.
- [ ] Centralized logging.
- [ ] Alerting.
- [ ] Additional applications.

### Phase 5 — Backup and recovery

Planned:

- [ ] Define backup scope.
- [ ] Back up K3s configuration and critical cluster state.
- [ ] Back up persistent application data.
- [ ] Automate backups to HDD.
- [ ] Define backup retention.
- [ ] Verify backup integrity.
- [ ] Test restoration.
- [ ] Document complete recovery from a failed installation.

### Phase 6 — Automation and finalization

Planned:

- [ ] Create an Ansible role for HDD-based SSH.
- [ ] Document and automate OpenVPN where appropriate.
- [ ] Audit host configuration ownership.
- [ ] Separate Ansible and Flux responsibilities clearly.
- [ ] Review all Git-managed resources.
- [ ] Verify a clean deployment/recovery procedure.
- [ ] Complete the final documentation audit.

### Separate investigation — MX Linux persistence

The live root filesystem and its persistence mechanism need a separate investigation.

This work should not interfere with the K3s GitOps project.

All new lab additions should remain on the HDD and in Git where appropriate. The old USB copy is read-only and must not be modified.

---

## 18. Operating Principles

The lab follows these principles:

1. **Git is the source of truth:** infrastructure and application configuration should be version-controlled.
2. **Ansible manages the host:** operating-system preparation, K3s binary/configuration and host-level services.
3. **Flux manages Kubernetes:** cluster infrastructure and applications.
4. **Persistent data belongs on the HDD:** avoid relying on the live root filesystem.
5. **Secrets stay outside Git:** credentials and private keys must never be committed.
6. **Avoid unnecessary exposure:** prefer internal services and Gateway API over NodePorts.
7. **Verify before changing:** inspect current state before applying modifications.
8. **Test after reboot:** a running service is not sufficient proof of startup reliability.
9. **Backups require restore tests:** a successful backup command alone does not prove recoverability.
10. **Document actual state:** distinguish implemented, tested and planned work.

---

## 19. Useful Commands

### K3s status

```bash
sudo systemctl status k3s
sudo /srv/k3s/bin/k3s kubectl get nodes -o wide
sudo /srv/k3s/bin/k3s kubectl get pods -A
```

### Flux status

```bash
sudo /srv/k3s/bin/k3s kubectl get gitrepositories -n flux-system

sudo /srv/k3s/bin/k3s kubectl get kustomizations -n flux-system

sudo /srv/k3s/bin/k3s kubectl get helmreleases -n flux-system
```

### Cilium and Hubble

```bash
sudo /srv/k3s/bin/k3s kubectl get pods -n kube-system

sudo /srv/k3s/bin/k3s kubectl get svc hubble-ui -n kube-system

sudo /srv/k3s/bin/k3s kubectl get gateway -A

sudo /srv/k3s/bin/k3s kubectl get httproute -A
```

### Test Hubble access

```bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  -H 'Host: hubble.lab' \
  http://192.168.1.106/
```

Expected result:

```text
HTTP 200
```

### Storage

```bash
sudo /srv/k3s/bin/k3s kubectl get pvc -A

sudo /srv/k3s/bin/k3s kubectl get pods -A
```

### Host services

```bash
sudo systemctl is-active srv-k3s.mount
sudo systemctl is-active k3s
sudo systemctl is-active ssh-hdd
sudo systemctl is-active openvpn-client@techno-visions
```

### Firewall

```bash
sudo ufw status numbered
```

### Git

```bash
cd /srv/k3s/git

git status --short --branch
git log -10 --oneline
git pull --ff-only
```

---

## Project Goal

The goal is not simply to run Kubernetes on one machine.

The goal is to build a documented, version-controlled, persistent and recoverable Kubernetes laboratory where:

- The host can be prepared through Ansible.
- Kubernetes infrastructure is reconciled through Flux.
- Applications are deployed through Git.
- Data survives ordinary pod and host restarts.
- Network access is deliberately controlled.
- Backups can be restored.
- The system can eventually be rebuilt without depending on undocumented manual steps.
