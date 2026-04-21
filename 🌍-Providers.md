Syngit is built to welcome external providers extensions. This documentation explains why and how to use them.

## Why do we need external providers?

The core Syngit operator works only by using the [git](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols#The-Git-Protocol) protocol (as the same layer as the http protocol). This protocol provides a way to manage a repository and branches. Nevertheless, nowadays we tend to use forks and merge request/pull request on our git platforms. These new concepts are not handle by the git protocol. The only way to manage these concepts is to interact directly with the git platform (using an HTTP REST API or an SDK API). That is why we need to build specialized providers for each git platforms in order to manage forks and MRs/PRs.

## How can we use the external providers for Syngit?

The external providers  are built in different projects in the [Syngit organization](https://github.com/syngit-org). They are deployed alongside the Syngit controller in a different Pod in the same namespace as the main Syngit controller.

The list of supported providers:
- Github (only `github.com`): https://github.com/syngit-org/syngit-provider-github
- Gitlab (`gitlab.com` and custom servers): https://github.com/syngit-org/syngit-provider-gitlab

### Installation

The [💾 Installation#git-providers](https://github.com/syngit-org/syngit/wiki/💾-Installation#git-providers) documentation explains how to enable and customize the configuration for the providers.

### Usage

You can see the list of supported features and how to use them in the documentation of each provider:
- 📚 Github provider wiki: https://github.com/syngit-org/syngit-provider-github/wiki
- 📚 Gitlab provider wiki: https://github.com/syngit-org/syngit-provider-gitlab/wiki
