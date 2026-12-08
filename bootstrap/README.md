# Bootstrap

This directory takes newly installed Talos nodes to a cluster that Flux
manages. One command runs the full process:

```sh
mise run //bootstrap:cluster
```

After the command completes, Flux reconciles
[`kubernetes/apps/`](../kubernetes/apps/). You do not use this directory again
until the next rebuild.

## Prerequisites

Before you run the command, do these steps:

- Install these tools on the PATH: `mise`, `talosctl`, `minijinja-cli`, `op`,
  `yq`, `jq`, `kubectl`, `helm`, `helmfile`, `kustomize`, `gum` and `curl`.
- Sign in to the 1Password CLI (`op`).
- Put a valid `talosconfig` file at the root of the repository.

This repository holds no machine secrets. `op inject` resolves each `op://`
reference in the Talos configuration and the bootstrap manifests at apply
time.

mise points `TALOSCONFIG` at the `talosconfig` file. The bootstrap tasks read
the controller endpoint and the node list from `talosctl config info`, so this
directory hardcodes no addresses.

`k8s.jonandlinz.io` points at the Cilium LoadBalancer VIP (virtual IP) of the
`kube-api` `Service` (see
[`kubernetes/apps/kube-system/cilium/app/networking.yaml`](../kubernetes/apps/kube-system/cilium/app/networking.yaml)).
This VIP exists only after the `apps` stage installs Cilium. Until then,
bootstrap connects directly to the first endpoint in `talosconfig`.

## Stages

`mise run //bootstrap:cluster` runs these stages in order (see
[`mise.toml`](mise.toml)):

```mermaid
graph LR
    nodes --> k8s --> kc1[kubeconfig] --> base --> apps --> kc2[kubeconfig]
```

1. The `nodes` stage renders the Talos configuration of each node from the
   templates in [`talos/`](../talos/) and injects the 1Password secrets. It
   applies the configuration with `talosctl apply-config --insecure`. The
   stage skips nodes that already have a configuration.

2. The `k8s` stage runs `talosctl bootstrap` on the first endpoint in
   `talosconfig`. It tries again every 5 seconds until Talos answers
   `AlreadyExists`.

3. The `kubeconfig` stage fetches the kubeconfig with `talosctl kubeconfig`.
   The `--direct` flag then sets the server address to the first endpoint in
   `talosconfig`. The generated address `https://k8s.jonandlinz.io:6443`
   points at the Cilium VIP, and this VIP does not exist until the `apps`
   stage installs Cilium.

4. The `base` stage waits until the apiserver on each node answers `/readyz`.
   It then waits until each node that Kubernetes lists reports a `Ready`
   condition. Nodes stay `Ready=False` until the `apps` stage installs the
   CNI. The stage then applies the bootstrap `Secret` resources and the CRDs.

    [`kustomize/personal/`](kustomize/personal/) holds the bootstrap `Secret`
    resources and their namespaces: the 1Password Connect credentials, the
    1Password Connect token and the Cloudflare tunnel ID. `op inject` fills in
    the secret values. Each `Secret` exists before its controller starts, so
    no controller waits for a `Secret` that is missing.

    [`helmfile/crds.yaml`](helmfile/crds.yaml) lists the charts that supply
    the CRDs: `envoy-gateway`, `grafana-operator`, `kopiur`,
    `prometheus-operator-crds` and `snapshot-controller`. The stage renders the
    CRDs from these charts and applies them with `kubectl`. As a result, Flux
    `Kustomization` resources need no `dependsOn` entry to wait for these
    CRDs.

5. The `apps` stage runs `helmfile sync` on
   [`helmfile/apps.yaml`](helmfile/apps.yaml). These releases are the minimum
   that Flux needs before it can manage the cluster:

    ```text
    cilium → coredns → spegel → cert-manager → external-secrets →
    onepassword-connect → flux-operator → flux-instance
    ```

    After `flux-instance` is healthy, Flux reconciles
    [`kubernetes/apps/`](../kubernetes/apps/) and manages these same releases.

6. The `kubeconfig` stage runs a second time, without `--direct`, and fetches
   the kubeconfig again. The server address is then
   `https://k8s.jonandlinz.io:6443`, because Cilium now serves the VIP.

You can run each stage again safely. If bootstrap fails, correct the cause.
Then run `mise run //bootstrap:cluster` again.

## Single source of truth

The helmfiles define no chart versions and no values of their own. A template
reads the chart and the version of each release from the app's
`ocirepository.yaml`. A second template reads the values from the app's
`helmrelease.yaml`. Both files are under
[`kubernetes/apps/`](../kubernetes/apps/) (see
[`helmfile/templates/`](helmfile/templates/)). As a result, bootstrap installs
the same releases that Flux reconciles later, and Renovate updates only one
place.

Both templates read from `kubernetes/apps/<namespace>/<release>/app`. If the
manifests of a release are in a different directory, the release sets a `path`
label in the helmfile. The value is relative to the namespace directory. For
example, `flux-instance` sets `path: flux-operator/instance`.
