# Homelab Kubernetes GitOps

A sanitized, public GitOps example for a small Kubernetes cluster. It contains no kubeconfig, private key, credentials, cluster IPs, private DNS names, SOPS ciphertext, or environment-specific endpoints. All Ingress hosts use the reserved `.test` suffix and require local DNS or a hosts override.

## Ownership boundaries

| Controller | Reconciles | Does not manage |
|---|---|---|
| Argo CD | `bootstrap/argocd`, `platform/argocd`, dev/prod Applications and observability | `clusters/flux-demo/workload` |
| Flux | `bootstrap/flux` and `clusters/flux-demo/workload` | Argo CD Applications, web overlays and monitoring |

The Flux demo has a separate namespace, workload, service and Ingress. No Kubernetes object is in both controllers' reconciliation paths.

## Versions

- Argo CD: `v3.6.7`, vendored upstream install manifest
- Flux: `v2.10.2`, vendored upstream install manifest
- kube-prometheus-stack Helm chart: `96.9.2`
- Demo containers: `busybox:1.36.1`

## Bootstrap

Apply the pinned Argo CD install, wait for its server and application controller, then create the SOPS-backed Grafana credential Secret in `monitoring` before its Application syncs:

```bash
kubectl apply -k bootstrap/argocd
kubectl -n argocd rollout status deployment/argocd-server --timeout=10m
kubectl apply -k bootstrap/argocd/applications
```

The Grafana password is held outside this public repository in an operator-managed SOPS file; the chart references the `grafana-admin` Secret and does not contain credentials. Keep the Grafana Secret in place across reconciliations.

Install Flux separately and create its public Git source and two Flux Kustomizations:

```bash
kubectl apply -k bootstrap/flux
kubectl -n flux-system rollout status deployment/source-controller --timeout=10m
kubectl apply -k bootstrap/flux/config
```

Argo CD reconciles the web app in both namespaces from the shared Kustomize base, using separate dev/prod overlays. The dev Application also installs Prometheus, Grafana, exporters and dashboards from the pinned Prometheus Community Helm chart. Flux independently reconciles its single demo.

## Access and checks

Ingress names are placeholders: `argocd.homelab.test`, `grafana.homelab.test`, `prometheus.homelab.test`, `web-dev.homelab.test`, `web-prod.homelab.test`, and `flux-demo.homelab.test`. Map them to the cluster ingress from a local DNS resolver or hosts file. Grafana and Prometheus are served through the K3s Traefik ingress, and both require local reachability. The installed lab was verified through the public GitHub repository's manifests and private `.test` ingress on the operator host; no cluster IP is published here. Port-forwarding is also available:

```bash
kubectl -n argocd port-forward service/argocd-server 8080:80
kubectl -n monitoring port-forward service/monitoring-grafana 3000:80
kubectl -n monitoring port-forward service/monitoring-kube-prometheus-prometheus 9090:9090
```

Check controller reconciliation and separate ownership:

```bash
kubectl -n argocd get applications
flux get sources git -A
flux get kustomizations -A
kubectl get deployments,services,ingresses -A
```

No public DNS, TLS certificate, credentials or production infrastructure values are included. Argo CD's example Ingress uses HTTP for private lab access; add TLS and an authenticated identity provider before exposing it beyond a trusted network.
