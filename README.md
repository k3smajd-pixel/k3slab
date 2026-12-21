# MX1 K3s Lab

Single-node Kubernetes laboratory running on MX Linux.

## Architecture

- Kubernetes distribution: K3s (`v1.36.8+k3s1`)
- Host: MX Linux 25.3
- Runtime: containerd (provided by K3s)
- CNI: Cilium (`1.20.6`)
- Tunneling: VXLAN
- kube-proxy: Disabled; replaced by Cilium
- Observability: Hubble (planned)
- GitOps: Flux CD (`v2.10.2`)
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
- `cluster/flux-system/`: Flux controller manifests and Git synchronization configuration.
- `cluster/infrastructure/cilium/`: Cilium Helm configuration.
- `cluster/infrastructure/hubble/`: Reserved for Hubble configuration.
- `cluster/infrastructure/monitoring/`: Reserved for monitoring components.
- `cluster/clusters/mx1/`: Cluster-specific Flux configuration.
- `cluster/apps/`: Applications deployed through GitOps.

## Deployment Principles

1. Ansible manages the Linux host and K3s installation.
2. Flux CD reconciles Kubernetes resources from Git when synchronization is enabled.
3. Secrets must not be committed in plaintext.
4. Cluster data and backups remain on `/srv/k3s`.
5. Kubernetes services should not be exposed to the LAN unless explicitly configured.
6. Infrastructure changes must be reviewed before Flux reconciliation is enabled.

## Current Status

- [x] HDD storage mounted at `/srv/k3s`
- [x] K3s binary downloaded
- [x] K3s air-gap image archive downloaded
- [x] K3s configuration prepared
- [x] K3s systemd service configured
- [x] K3s control plane running
- [x] Cilium installed and running
- [x] Flux CLI installed
- [x] Flux controllers installed and healthy
- [x] Flux GitOps manifests created and locally validated
- [x] GitOps configuration committed locally
- [ ] Hubble enabled and verified
- [ ] GitOps commits pushed to GitHub
- [ ] Flux Git synchronization enabled and verified
- [ ] Applications deployed through GitOps
- [ ] Ansible automation fully verified
