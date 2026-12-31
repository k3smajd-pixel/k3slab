# Operations

## Shell setup after a reboot

The root filesystem is in RAM, so the shell PATH and `~/.kube/config` are lost on reboot. Until step 20 automates it, run:

```bash
export PATH=/srv/k3s/bin:$PATH KUBECONFIG=~/.kube/config
alias kubectl='k3s kubectl'
[ -r ~/.kube/config ] || { mkdir -p ~/.kube && sudo install -m 600 -o "$USER" -g "$USER" /etc/rancher/k3s/k3s.yaml ~/.kube/config; }
```

`/etc/rancher/k3s/k3s.yaml` stays root-only; `~/.kube/config` is a private copy (mode 600).

After a wake from sleep, Flux controllers often show a few restarts (lost leader-election leases). That is expected.

## Changing the cluster (GitOps)

```bash
cd /srv/k3s/git
git pull --ff-only
# edit files
git diff && git diff --check
kubectl diff -k <changed kustomize dir>      # optional preview
git add <files> && git commit -m "..." && git push
flux reconcile kustomization flux-system --with-source   # or wait ~1 minute
flux get kustomizations
```

Never fix a Flux-managed resource by hand; change Git instead.

## Changing the host (Ansible)

```bash
cd /srv/k3s/git/ansible
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff -K    # dry run; should end changed=0 on a healthy host
ansible-playbook site.yml -K
```

Read-only checks (mount, K3s version, Cilium presence) also run in `--check`, so a dry run shows real values. A second real run must report `changed=0`.

## Health checks

```bash
# host
systemctl is-active srv-k3s.mount k3s ssh-hdd
findmnt /srv/k3s

# cluster
kubectl get nodes -o wide
kubectl get pods -A | grep -v -E 'Running|Completed'     # should list only the header

# Flux
flux get sources git
flux get kustomizations
flux get helmreleases -A

# Cilium / Gateway
cilium status --wait
kubectl get gatewayclass,gateway -A
kubectl get httproute -A
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' -H 'Host: hubble.lab' http://192.168.1.106/   # HTTP 200

# Helm history (a new revision means Flux upgraded Cilium)
helm history cilium -n kube-system | tail -3

# storage
kubectl get pvc -A

# firewall
sudo ufw status numbered
```

## Notes

- Deleting a PVC deletes its data (`local-path`, reclaim `Delete`). The storage test stays until backups exist.
- Gateway API CRDs are never pruned by Flux (`prune: false`). To remove one, delete it by hand on purpose.
- Upgrading Gateway API: see the comment in `cluster/infrastructure/gateway-api/kustomization.yaml` (download, check the checksum, replace the file, check Cilium supports it).
