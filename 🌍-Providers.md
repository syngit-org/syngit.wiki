Syngit is built to welcome provider extensions. This documentation explains why and how to use them.

## Why do we need providers?

### Platform providers

The core Syngit operator works only by using the [git](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols#The-Git-Protocol) protocol (as the same layer as the http protocol). This protocol provides a way to manage a repository and branches. Nevertheless, nowadays we tend to use forks and merge request/pull request on our git platforms. These new concepts are not handle by the git protocol. The only way to manage these concepts is to interact directly with the git platform (using an HTTP REST API or an SDK API). That is why we need to build specialized platform providers for each git platform in order to manage forks and MRs/PRs.

### Mutator providers

Syngit pushes raw manifests to Git. However, some third party tools have their own file structure. Popular examples are Helm and Kustomize. Vanilla syngit cannot reconstruct the desired file structure of these tools from manifests. That is why we need specialized transformer providers. Their role are to transform the file structure right before commit & pushing them to git.

## How can we use the providers for Syngit?

### Platform providers

The platform providers are built in different projects in the [Syngit organization](https://github.com/syngit-org). They are deployed alongside the Syngit controller in a different Pod in the same namespace as the main Syngit controller.

The list of supported providers:
- Github (only `github.com`): https://github.com/syngit-org/syngit-provider-github
- Gitlab (`gitlab.com` and custom servers): https://github.com/syngit-org/syngit-provider-gitlab

You can see the list of supported features and how to use them in the documentation of each provider:
- 📚 Github provider wiki: https://github.com/syngit-org/syngit-provider-github/wiki
- 📚 Gitlab provider wiki: https://github.com/syngit-org/syngit-provider-gitlab/wiki

### Mutator providers

The mutator providers code are in different Syngit project as well. However, they are called during the interception pipeline. Their usage can be found here: [`mutator`](https://github.com/syngit-org/syngit/tree/main/internal/mutator).

For all the Helm related providers, it is recommended to scope the `ResourceSyncer` by the label `owner: helm` such as:
```
kind: RemoteSyncer
...
spec:
  scopedResources:
    objectSelector:
      matchLabels:
        owner: helm
```

#### Helm Values

- Source code: https://github.com/syngit-org/syngit-provider-helm
- Feature gate: `HelmValuesMutation=true`
- Annotation to use in the `RemoteSyncer`: `"helm.syngit.io/helm-values": "enabled"`
- Usage: When running any `helm` command that is interacting with the release's `Secret`, syngit will intercept that secret to extract the user defined values. When `ResourceFinder` is enabled, syngit search for any existing file that starts by `syngit.resource-finder/v1: <namespace>/sh.helm.release.v1.<release-name>.v1`. When `ResourceFinder` is disabled, syngit creates the `values.yaml` file in `<namespace>/chart-values/sh.helm.release.v1.<release-name>.v1.yaml`. DO NOT FORGET to scope `secrets` in the `RemoteSyncer` in order to intercept the Helm release's secret.

#### Flux HelmRelease

- Source code: https://github.com/syngit-org/syngit-provider-flux
- Feature gate: `FluxHelmRelease=true`
- Annotation to use in the `RemoteSyncer`: `"flux.syngit.io/helm-release": "enabled"`
- Usage: When running any `helm` command that is interacting with the release's `Secret`, syngit will intercept that secret to convert it as a Flux `HelmRelease`. When `ResourceFinder` is enabled, syngit search for any existing `HelmRelease` in the git repository that matches the name and namespace of the release. When `ResourceFinder` is disabled, syngit creates the `<namespace>/helm.toolkit.fluxcd.io/v2/helmrelease/<release_name>.yaml` file. DO NOT FORGET to scope `secrets` in the `RemoteSyncer` in order to intercept the Helm release's secret.

#### SOPS

- Source code: https://github.com/syngit-org/syngit-provider-sops
- Feature gate: `SOPSEncryption=true`
- Field to use in the `RemoteSyncer`: `spec.sops.enabled: "true"`
- Usage: When creating or updating a Kubernetes resource, syngit will read `.sops.yaml` file at the root path of the repository and apply the rules. If the resource is subject to a rule, then the encryption happens using the `spec.sops.secretRef` encryption key and the encrypted resource is commited/pushed.

### Installation

The [💾 Installation#providers](https://github.com/syngit-org/syngit/wiki/💾-Installation#providers) documentation explains how to enable and customize the configuration of the providers.

