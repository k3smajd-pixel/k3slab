# Architecture

## Hardware

| Resource | Specification |
|---|---|
| CPU | Intel Core i5-7200U, 2 cores / 4 threads |
| Memory | 19 GiB, no swap |
| GPU | Intel HD Graphics 620, AMD Radeon mobile |
| Data disk | ~465.8 GB HDD |

A small single-node lab: add workloads carefully.

## Host and storage

MX Linux 25.3 (Debian 13), kernel 6.12.107+deb13-amd64, hostname `mx1`.

The root filesystem is a **live overlay in RAM**. Some changes to it have survived reboots (the K3s unit under `/etc`), others have not (the shell setup in `~`); until step 20 explains this, treat it as unreliable. Everything that must last lives on the HDD:

| Property | Value |
|---|---|
| Mount point | `/srv/k3s` (via `/etc/fstab`, unit `srv-k3s.mount`) |
| Device | `/dev/sda1`, XFS, label `K3S-DATA` |
| UUID | `1083db85-5187-430c-9efe-5552305a699b` |

```text
/srv/k3s/
├── agent/       K3s agent data; air-gap images in agent/images/
├── backups/     backup target (empty until step 15)
├── bin/         k3s, helm, flux, cilium
├── config/      K3s config.yaml (rendered by Ansible)
├── downloads/   offline installers: k3s, Helm, Cilium chart
├── git/         this repository's working tree
├── images/      container image assets
├── server/      K3s server state (datastore, manifests, tokens)
├── ssh/         HDD-based SSH server: config, host keys (not in Git)
└── volumes/     local-path PersistentVolumes
```

## K3s

| Property | Value |
|---|---|
| Binary | `/srv/k3s/bin/k3s` |
| Config | `/srv/k3s/config/config.yaml` |
| Data dir | `/srv/k3s` |
| Unit | `/etc/systemd/system/k3s.service` (requires `srv-k3s.mount`, `network-online.target`) |
| Kubeconfig | `/etc/rancher/k3s/k3s.yaml` (root only) |

```yaml
data-dir: /srv/k3s
flannel-backend: "none"          # Cilium is the CNI
disable-network-policy: true
disable-kube-proxy: true         # Cilium replaces kube-proxy
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
default-local-storage-path: "/srv/k3s/volumes"
disable: [traefik, servicelb]
```

Storage class `local-path` (K3s built-in), reclaim policy `Delete`: deleting a PVC deletes its data.

## Network

| | |
|---|---|
| LAN | `wlan0`, host address `192.168.1.106` |
| Pods | `10.42.0.0/16`, Cilium cluster-pool IPAM, `/24` per node |
| Services | `10.43.0.0/16` |

### Cilium 1.20.6

Installed with Helm from `cluster/infrastructure/cilium/values.yaml`:

- VXLAN tunnelling, cluster-pool IPAM, kube-proxy replacement
- Envoy enabled, with `NET_ADMIN`, `SYS_ADMIN`, `NET_BIND_SERVICE` so it can listen on port 80
- Gateway API enabled (host network); Cilium ingress controller disabled
- Hubble, Hubble Relay and Hubble UI enabled; UI service is ClusterIP

The first install is done by Ansible (`cilium_bootstrap`), because without a CNI no pod (including Flux) can start. After that, Flux's HelmRelease owns it.

### Gateway API

CRDs: the official v1.6.3 **standard** bundle, vendored in `cluster/infrastructure/gateway-api/standard-install.yaml`.

| Gateway | Value |
|---|---|
| Name / namespace | `cilium-gateway` / `default` |
| Class | `cilium` |
| Listener | HTTP, port 80, routes from all namespaces |
| Address | `192.168.1.106` |

| HTTPRoute | Value |
|---|---|
| Name / namespace | `hubble-ui` / `kube-system` |
| Hostname | `hubble.lab` |
| Backend | service `hubble-ui`, port 80 |

`hubble.lab` must resolve to `192.168.1.106` on the client (hosts file). HTTP only until step 10.

### Firewall

UFW: deny incoming and routed, allow outgoing. Rules managed by Ansible:

| Port | Source | Purpose |
|---|---|---|
| TCP 6443 | `10.42.0.0/16` | K3s API from pods |
| TCP 10250 | `10.42.0.0/16` | Kubelet from pods |
| TCP 4244 | `10.42.0.0/16` | Hubble peers |

SSH is not a UFW rule: the HDD SSH service adds a narrow iptables rule (LAN, via `wlan0`, to the host address only).

## Host services

| Service | Managed by | Notes |
|---|---|---|
| `srv-k3s.mount` | fstab (manual) | Ansible only verifies it |
| `k3s.service` | Ansible `k3s_server` | enabled and started |
| `ssh-hdd.service` | manual, not in Git yet | sshd from `/srv/k3s/ssh` in a private mount namespace; keys only, no root, only user `demo` |

## Flux

GitRepository `flux-system`: `ssh://git@github.com/k3smajd-pixel/k3slab`, branch `main`, every 1 minute, read with an SSH deploy key (secret `flux-system`).

```text
GitRepository flux-system
└── Kustomization flux-system        ./cluster/clusters/mx1
    ├── flux-system/                 Flux controllers + sync (Flux manages itself)
    ├── Kustomization infrastructure ./cluster/infrastructure      wait, 15m
    │   ├── gateway-api              CRDs, prune: false            wait, 5m
    │   ├── cilium      dependsOn gateway-api, HelmRelease         wait, 12m
    │   └── gateway     dependsOn cilium, Gateway + HTTPRoute      wait, 5m
    └── Kustomization apps           dependsOn infrastructure      wait, 5m
        └── storage-test             PVC + pod
```

Every Kustomization has `wait: true`, so it reports Ready only when what it applied is healthy. Because of that, `dependsOn` really means "after it works", not just "after it was applied".

Controllers: source v1.10.3, kustomize v1.10.3, helm v1.7.3, notification v1.10.2.

## Ansible

```text
ansible/
├── ansible.cfg
├── inventory/hosts.yml     mx1, ansible_connection: local
├── site.yml
└── roles/
    ├── host_prepare/       XFS mount check, kernel modules, sysctls, UFW
    ├── k3s_server/         checksummed offline assets, binary, config, unit, service
    └── cilium_bootstrap/   Helm binary, first Cilium install if missing
```

Kernel modules: `overlay`, `br_netfilter`, `vxlan`. Sysctls: `net.ipv4.ip_forward`, `net.bridge.bridge-nf-call-iptables`, `net.bridge.bridge-nf-call-ip6tables` = 1.

All offline assets are checked against SHA-256 values in the role defaults before use. The K3s binary is only replaced while the service is stopped.
