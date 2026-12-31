# Decisions

Short records of why things are set up the way they are.

## K3s data on the HDD, not the root filesystem

The MX root filesystem is a live overlay in RAM. K3s runs with `data-dir: /srv/k3s`, its binary in `/srv/k3s/bin`, and local volumes in `/srv/k3s/volumes`, so the cluster survives reboots.

## Cilium instead of Flannel and kube-proxy

One component provides networking, service load balancing, Gateway API and network visibility (Hubble). K3s Flannel, network policy, kube-proxy, Traefik and ServiceLB are disabled.

## Envoy capabilities (`b14354d`)

Cilium's Gateway listens on port 80 on the host network. Envoy needed `NET_BIND_SERVICE` (with `keepCapNetBindService`), `NET_ADMIN` and `SYS_ADMIN` to bind it.

## Hubble UI as ClusterIP behind the Gateway (`1749d83`)

The UI used to be a NodePort (31235) with a UFW rule. It is now reached only through the Gateway at `hubble.lab`. Fewer open ports.

## Flux waits for health (`a0d408d`)

Every Flux Kustomization has `wait: true`, a `timeout` and `retryInterval: 1m`. Without `wait`, Ready only meant "applied", so `dependsOn` did not guarantee that Cilium or the Gateway actually worked before the next layer started.

Timeouts nest: HelmRelease cilium 10m < Kustomization cilium 12m < infrastructure 15m (`034a500`). Helm's default 5m was too short once (failed revision 7).

## Gateway API: official standard bundle, never pruned (`b6de852`)

The CRDs were a mix of standard and experimental files. They are now the unmodified official `standard-install.yaml` v1.6.3, with its SHA-256 recorded. Cilium 1.20.6 needs only standard (v1) kinds; this was checked in Cilium's source.

The `gateway-api` Kustomization has `prune: false`: deleting a CRD deletes every object of that kind, so Flux must never do it.

## Flux manages itself (`b09dcb3`)

`flux-system/` moved under `cluster/clusters/mx1/`, the path used by `flux bootstrap`, and is listed in that folder's kustomization. Flux upgrades now happen by changing Git.

## Ansible installs Cilium the first time (`b4a1d61`)

On a fresh cluster there is no CNI, so no pod can start, including Flux. The `cilium_bootstrap` role installs Cilium with Helm from checksummed offline files and the same `values.yaml` Flux uses, but only when the Cilium DaemonSet is missing. On a running cluster it changes nothing and Flux stays in charge.

## Read-only checks run in check mode (`034a500`)

`check_mode: false` on read-only commands (mount check, `k3s --version`, Cilium lookups) so `--check` shows real state. The version check is skipped when K3s is not installed yet, so `site.yml` works on a fresh host.

## kubeconfig stays root-only

`/etc/rancher/k3s/k3s.yaml` keeps K3s's default mode 0600. The `demo` user works from a private copy in `~/.kube/config`, instead of making the admin credential world-readable.
