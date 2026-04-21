Syngit is built to welcome provider extensions. This documentation explains why and how to use them.

## Why do we need providers?

### Platform providers

The core Syngit operator works only by using the [git](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols#The-Git-Protocol) protocol (as the same layer as the http protocol). This protocol provides a way to manage a repository and branches. Nevertheless, nowadays we tend to use forks and merge request/pull request on our git platforms. These new concepts are not handle by the git protocol. The only way to manage these concepts is to interact directly with the git platform (using an HTTP REST API or an SDK API). That is why we need to build specialized platform providers for each git platform in order to manage forks and MRs/PRs.

### Transformer providers

Syngit pushes raw manifests to Git. However, some third party tools have their own file structure. Popular examples are Helm and Kustomize. Vanilla syngit cannot reconstruct the desired file structure of these tools from manifests. That is why we need specialized transformer providers. Their role are to transform the file structure right before commit & pushing them to git.

## How can we use the providers for Syngit?

### Platform providers

The platform providers are built in different projects in the [Syngit organization](https://github.com/syngit-org). They are deployed alongside the Syngit controller in a different Pod in the same namespace as the main Syngit controller.

The list of supported providers:
- Github (only `github.com`): https://github.com/syngit-org/syngit-provider-github
- Gitlab (`gitlab.com` and custom servers): https://github.com/syngit-org/syngit-provider-gitlab

### Transformer providers

The transformer providers code are in different Syngit project as well. However, they are called during the interception pipeline. Their usage can be found here: [`transformer`](https://github.com/syngit-org/syngit/tree/main/internal/transformer).

### Installation

The [💾 Installation#git-providers](https://github.com/syngit-org/syngit/wiki/💾-Installation#git-providers) documentation explains how to enable and customize the configuration of the platform providers. Transformer providers can simply being enabled with feature flags.

### Usage

You can see the list of supported features and how to use them in the documentation of each provider:
- 📚 Github provider wiki: https://github.com/syngit-org/syngit-provider-github/wiki
- 📚 Gitlab provider wiki: https://github.com/syngit-org/syngit-provider-gitlab/wiki
