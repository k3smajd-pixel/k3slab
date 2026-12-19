# MX1 K3s Lab

Single-node Kubernetes laboratory running on MX Linux.

## Architecture

- Kubernetes distribution: K3s
- Host: MX Linux 25.3
- Runtime: containerd (provided by K3s)
- CNI: Cilium
- Tunneling: VXLAN
- kube-proxy: Disabled; replaced by Cilium
- Observability: Hubble
- GitOps: Flux CD
- Host automation: Ansible
- Source control: Git

## Network

| Purpose | CIDR |
|---|---|
| Kubernetes Pods | 10.42.0.0/16 |
| Kubernetes Services | 10.43.0.0/16 |

## Storage

Persistent cluster data is stored on the HDD:

`/srv/k3s`

The MX Linux root filesystem runs in RAM. Host configuration changes must be preserved through MX persistence.

## Repository Layout

- `ansible/`: Host provisioning and automation.
- `cluster/`: Kubernetes infrastructure and applications.
- `cluster/infrastructure/cilium/`: Cilium configuration.
- `cluster/infrastructure/hubble/`: Hubble configuration.
- `cluster/infrastructure/monitoring/`: Monitoring components.
- `cluster/clusters/mx1/`: Cluster-specific Flux configuration.
- `cluster/apps/`: Applications deployed through GitOps.

## Deployment Principles

1. Ansible manages the Linux host and K3s installation.
2. Flux CD reconciles Kubernetes resources from Git.
3. Secrets must not be committed in plaintext.
4. Cluster data and backups remain on `/srv/k3s`.
5. Kubernetes services should not be exposed to the LAN unless explicitly configured.

## Current Status

- [x] HDD storage mounted at `/srv/k3s`
- [x] K3s binary downloaded
- [x] K3s air-gap image archive downloaded
- [x] K3s configuration prepared
- [x] Git repository initialized
- [x] Initial directory structure created
- [ ] Ansible installed and verified
- [ ] K3s systemd service configured
- [ ] K3s control plane started
- [ ] Cilium installed
- [ ] Hubble enabled
- [ ] Flux CD bootstrapped
