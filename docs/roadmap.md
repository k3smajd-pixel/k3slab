# Roadmap

> The priority is not to install more software yet. It is to finish the foundation we already built, make it reproducible, and then build the platform on top of it.

## Execution order

| # | Step | Status |
|---|---|---|
| 1 | PVC test | done |
| 2 | Inspect storage | done |
| 3 | Keep the storage test until backups exist | done (kept) |
| 4 | Audit Flux configuration | done |
| 5 | Audit infrastructure manifests | done |
| 6 | Verify clean GitOps reconciliation | done |
| 7 | README and docs | **in progress** |
| 8 | Storage conventions | |
| 9 | cert-manager | |
| 10 | HTTPS Gateway | |
| 11 | Prometheus and Grafana | |
| 12 | Logging | |
| 13 | Alerting | |
| 14 | Applications | |
| 15 | Backups | |
| 16 | Restore test | |
| 17 | Repository audit | |
| 18 | Full recovery (proves [rebuild.md](rebuild.md)) | |
| 19 | Host boot automation | |
| 20 | MX persistence | |

Steps 4–6 produced commits `a0d408d`, `b6de852`, `b09dcb3`, `b4a1d61` and `034a500`; see [decisions.md](decisions.md).

## Known limitations

- **No backups yet.** Losing the HDD loses all cluster state and volume data.
- **Rebuild procedure untested** until step 18.
- **Shell setup lost on reboot:** PATH and `~/.kube/config` (step 20).
- **HTTP only**, no TLS (steps 9–10).
- **No metrics, logs or alerts** beyond Hubble (steps 11–13).
- `ssh-hdd.service` and its script are not in Git or Ansible.
- Files Ansible writes under `/etc` (K3s unit, sysctl, modules) survived the 27 Dec reboot, but how MX persists the root filesystem is not yet understood, while the shell setup in `~` did not survive (step 20).
- The disk mount (fstab) is manual; `host_prepare` only verifies it and does not use its `k3s_data_device` / `k3s_data_fstype` variables.
- `host_prepare` hardcodes the sysctl file instead of using `k3s_sysctl_settings`.
- The UFW task only adds rules; a rule removed from Git stays on the host until deleted by hand.
- Single node: any host outage is a full outage.

## Verified so far

- PVC bound, data written and read, survived pod recreation and a host reboot (27 Dec 2026).
- After that reboot: HDD mount, K3s, SSH, Cilium, Flux and the storage test all came back without help. Transient DNS errors cleared once CoreDNS started.
- All Flux Kustomizations and the Cilium HelmRelease Ready at `034a500`; Hubble returns HTTP 200 through the Gateway.
- Ansible: dry run and second real run both `changed=0`.

A reboot test is not a disaster-recovery test: that is step 18.
