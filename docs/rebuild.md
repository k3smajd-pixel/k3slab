# Rebuilding the cluster

> **Status: draft, not yet tested.** It will be proven in step 18 (full recovery) and corrected then.

This covers a fresh or broken K3s installation **with the HDD intact**. Recovering from a lost HDD also needs backups (steps 15–16).

## What must already exist

| Item | Where | In Git? |
|---|---|---|
| MX Linux running, with `ansible-playbook`, `git`, `python3` | host | no |
| HDD mounted read/write at `/srv/k3s` (fstab, `srv-k3s.mount`) | host | no |
| K3s binary `downloads/k3s` and air-gap images `agent/images/k3s-airgap-images-amd64.tar.zst` | HDD | checksums only |
| Helm archive `downloads/helm-v4.2.4-linux-amd64.tar.gz` | HDD | checksum only |
| Cilium chart `downloads/cilium-1.20.6.tgz` | HDD | checksum only |
| `flux` CLI v2.10.2 in `/srv/k3s/bin` | HDD | no |
| Flux deploy key (private key with read access to the repo) | kept outside Git | **never** |
| Internet access (images from quay.io, ghcr.io, registry.k8s.io) | network | |

## Steps

### 1. Get the repository

```bash
cd /srv/k3s/git && git pull --ff-only
# or, on an empty disk: git clone git@github.com:k3smajd-pixel/k3slab.git /srv/k3s/git
```

### 2. Host, K3s and Cilium (Ansible)

```bash
cd /srv/k3s/git/ansible
ansible-playbook site.yml --check --diff -K
ansible-playbook site.yml -K
```

This checks the mount, loads modules and sysctls, sets UFW rules, installs and starts K3s, then, because no Cilium DaemonSet exists, applies the Gateway API CRDs and installs Cilium with Helm using `cluster/infrastructure/cilium/values.yaml`.

Check:

```bash
export PATH=/srv/k3s/bin:$PATH
mkdir -p ~/.kube && sudo install -m 600 -o "$USER" -g "$USER" /etc/rancher/k3s/k3s.yaml ~/.kube/config
export KUBECONFIG=~/.kube/config
k3s kubectl get nodes        # Ready
cilium status --wait
```

### 3. Flux

```bash
flux check --pre
flux bootstrap git \
  --url=ssh://git@github.com/k3smajd-pixel/k3slab \
  --branch=main \
  --path=cluster/clusters/mx1 \
  --private-key-file=<path to deploy key>
```

Use the same `flux` version as `cluster/clusters/mx1/flux-system/gotk-components.yaml` (v2.10.2), so bootstrap does not commit a changed component file.

Flux then applies `gateway-api` (already present, no change), adopts the `cilium` Helm release, then `gateway`, then `apps`.

### 4. Verify

```bash
flux get kustomizations          # all True
flux get helmreleases -A         # cilium True
kubectl get gateway -A           # Programmed, 192.168.1.106
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' -H 'Host: hubble.lab' http://192.168.1.106/
kubectl get pvc -A               # storage-test Bound
```

## Not covered yet

- `ssh-hdd.service` and its script (not in Git).
- Formatting or mounting a new disk (`host_prepare` only checks the mount).
- Restoring application data (needs backups).
- Making the PATH and kubeconfig survive reboots (step 20).
