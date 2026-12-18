# k3s-gitops-homelab

My homelab Kubernetes cluster: K3s on three nodes, fully managed from Git with Flux.
Started in September 2026 on a single node during a hands-on Kubernetes course,
then grown to three nodes in December 2026.

Every change goes through a commit, Flux reconciles it, and Renovate opens PRs
for image and chart updates.

## What runs on it

| Layer         | Components                                                            |
| :------------ | :-------------------------------------------------------------------- |
| Cluster       | K3s, 3 server nodes with embedded etcd (`v1.36.3+k3s1`), Ubuntu 26.04 |
| API endpoint  | kube-vip (control-plane mode, ARP, leader election), managed by Flux  |
| GitOps        | Flux (Kustomize controller + Helm controller)                         |
| Secrets       | SOPS + Age, decrypted by Flux at apply time                           |
| Ingress & TLS | Traefik (K3s built-in), cert-manager with Cloudflare DNS-01           |
| Public access | Cloudflare Tunnel (`cloudflared`), outbound-only, no open port        |
| Monitoring    | kube-prometheus-stack (Prometheus, Grafana, Alertmanager)             |
| Updates       | Renovate, self-hosted as a Kubernetes CronJob                         |
| Apps          | linkding, audiobookshelf, homepage                                    |

## Repository layout

```
clusters/staging/        # Flux entry point: one Kustomization per layer
infrastructure/
  controllers/           # cert-manager, Renovate, kube-vip
  configs/               # ClusterIssuers (depends on controllers)
monitoring/              # kube-prometheus-stack HelmRelease
apps/
  base/                  # plain manifests per app
  staging/               # overlay: ingress, tunnels, secrets, patches
```

## Choices

- **Flux**: pull-based, lightweight on small nodes.
- **kube-vip**: one fixed address for the API server, so the kubeconfig does not
  depend on a single node.
- **SOPS + Age**: secrets stay encrypted in Git, no extra controller to run.
  Only `data`/`stringData` are encrypted, so manifests stay readable in diffs.
- **Kustomize for my apps, Helm for third-party stacks**: my manifests stay plain YAML;
  cert-manager and kube-prometheus-stack come from their charts.

## Things I learned the hard way

- `volumes` sits next to `containers`, `volumeMounts` inside the container.
- A ConfigMap mount is read-only: homepage needed an `emptyDir` for its logs.
- To put a ConfigMap and a Secret in the same directory, use a `projected` volume.
- I tested Flux on purpose: deleted a Service from Git to check pruning, pushed
  a broken image tag to check that the rolling update keeps the old pods running.
- Moved from a manually created TLS Secret to cert-manager (DNS-01 through Cloudflare).
- Bootstrapped kube-vip by hand to bring the API address up, then moved its manifests
  into Git so Flux took over the existing objects.

## Not done yet

- No node failure test yet. Next step: shut down one node and check etcd quorum,
  kube-vip failover and pod rescheduling.
- Persistent volumes use the default StorageClass (local-path), so they stay tied
  to one node.
- No backups of persistent volumes yet.
