syngit uses GitHub to manage reviews of pull requests.

* If you are a new contributor see: [Steps to Contribute](#steps-to-contribute)

* If you have a trivial fix or improvement, go ahead and create a pull request,
  addressing (with `@...`) a suitable maintainer of this repository (see
  [MAINTAINERS](https://github.com/syngit-org/syngit/blob/main/MAINTAINERS)) in the description of the pull request.

* If you plan to do something more involved, please open [Feature request](https://github.com/syngit-org/syngit/issues/new/choose). We will have a discussion in the issue's thread.

* Relevant coding style guidelines are the [Go Code Review
  Comments](https://code.google.com/p/go-wiki/wiki/CodeReviewComments)
  and the *Formatting and style* section of Peter Bourgon's [Go: Best
  Practices for Production
  Environments](https://peter.bourgon.org/go-in-production/#formatting-and-style).

## Summary
- [**Prerequisites**](#Prerequisites)
- [**Steps to Contribute**](#Steps-to-Contribute)
- [**Test your changes**](#Test-your-changes)
  - [*Run the tests*](#Run-the-tests)
  - [*Create new tests*](#Create-new-tests)
- [**Use github actions**](#Use-github-actions)
- [**Switch to a new crd api version**](#Switch-to-a-new-crd-api-version)
  - [*"Disable" the previous version*](#Disable-the-previous-version)
  - [*Conversion webhooks*](#Conversion-webhooks)
  - [*Update the controllers & tests default package*](#Update-the-controllers--tests-default-package)
- [**Helm chart deployment**](#Helm-chart-deployment)
  - [*Create a new helm chart release*](#Create-a-new-helm-chart-release)
  - [*Helm chart installation on a local cluster*](#Helm-chart-installation-on-a-local-cluster)
  - [*Helm chart installation on an external cluster using your fork*](#Helm-chart-installation-on-an-external-cluster-using-your-fork)
- [**Before committing**](#Before-committing)
- [**Pull Request Checklist**](#Pull-Request-Checklist)
- [**Dependency management**](#Dependency-management)

## Prerequisites

1. [`kind`](https://kind.sigs.k8s.io/) v0.21.0+.
2. `go` version 1.22+.
3. [`kubebuilder`](https://github.com/kubernetes-sigs/kubebuilder/releases/tag/v4.3.1) v4 binary.
4. `make` binary.

## Steps to Contribute

### Run dev env

Should you wish to work on an issue, please claim it first by commenting on the GitHub issue that you want to work on it. This is to prevent duplicated efforts from contributors on the same issue.

To quickly run the controller's code, please run the following command:

```bash
make run
```
This command allows you to test the reconciling logic and the webhooks. It launches the controller logic in the shell.

Then, you can watch the controller's pods logs in the `syngit` namespace.

### Cleanup dev env

To fully undeploy this dev environment, run the following command:
```bash
make cleanup-run
```

### Levels of deployment

There a 3 levels of deployment/testing:
1. `make run`: Run the manager in the shell.

Should be used if you only changed the code.

2. `make deploy`: Deploy using Kustomize. Run the manager in a Pod.

Should be used if you changed the api declaration of the objects (in Go) or if you changed resources of the [config/](https://github.com/syngit-org/syngit/tree/main/config) folder.

3. `make chart-install`: Deploy using Helm. Run the manager in a Pod.

Should be used if you changed the template of the chart.

### Syngit architecture

In order to properly add or modify the logic, you can follow the Issue's instructions and look for the [🏗️ Architecture](🏗️-Architecture) documentation.

## Test your changes

### Run the tests

Run `make test` to run all the tests.

- `make test-behavior`: Test the code logic using the "behavior driven tests" paradigm

Deploys 2 sample gitea platforms. Runs all the scenarios by launching the controller using `go test`. A coverage is performed.

- `make test-build-deploy`: Test k8s resources definition

Runs `make deploy` and test basic scenarios involving webhooks.

- `make test-chart-install`: Test the chart installation

Runs `make chart-install` and test basic scenarios involving webhooks.

- `make test-chart-upgrade`: Test the chart upgrade

Install the chart in the version above the latest one. Runs `make chart-upgrade`.

For the tests that need a cluster, it is assumed that the cluster already exists with the name: `syngit-dev-cluster` (`make kind-create-cluster`).

### Create new tests

To create new tests, please refer to this page: [⚗️ Tests](https://github.com/syngit-org/syngit/wiki/⚗️-Tests)

## Use github actions

Some Github actions have been configured for this project. There is 3 actions that requires permissions in order to works correctly. If you want to make use of the github actions, please configure your repository to add the correct permissions: https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication#modifying-the-permissions-for-the-github_token.

1. Build and Publish

This action builds a docker image of the `controller-manager` and pushes it to the container registry of your own fork. It requires the following permissions: `contents: read`, `id-token: write` and `packages: write`.

2. Tests

This action executes the tests. It does not requires any permissions.

3. Release charts

This action packages the chart and publishes it to the local repository github page. In order to test the chart, do not forget to modify the `controller.image.tag` value to make it match with the commit hash of your last commit (eg. `dev-fds53dy`). It requires the `content: write` permissions. And you must set the branch that will be used for the github page in your repository settings. This action is only executed when pushing a new tag (`git tag test-0.2.0` & `git push origin tag test-0.2.0`).

## Switch to a new crd api version

Please use the `kubebuilder` cli to add new api or webhooks.

First generate the api types definitions.
```sh
kubebuilder create api --group syngit --version v1x --kind RemoteUser --controller=false --resource=true
kubebuilder create api --group syngit --version v1x --kind RemoteUserBinding --controller=false --resource=true
kubebuilder create api --group syngit --version v1x --kind RemoteSyncer --controller=false --resource=true
kubebuilder create api --group syngit --version v1x --kind RemoteTarget --controller=false --resource=true
```

And then generate the webhooks.
```sh
kubebuilder create webhook --group syngit --version v1x --kind RemoteUser --conversion --programmatic-validation
kubebuilder create webhook --group syngit --version v1x --kind RemoteUserBinding --conversion --programmatic-validation
kubebuilder create webhook --group syngit --version v1x --kind RemoteSyncer --conversion --programmatic-validation
kubebuilder create webhook --group syngit --version v1x --kind RemoteTarget --conversion --programmatic-validation
```

Move the generated types from the `api/v1x` to `pkg/api/v1x`. Change the path of each object in the `PROJECT` file as well. Finally, change the default import path in each webhook files and in the `main.go` (`syngitv1x "github.com/syngit-org/syngit/api/v1x"` -> `syngitv1x "github.com/syngit-org/syngit/pkg/api/v1x"`).

### "Disable" the previous version

All of the "Change the markers" section has to be done in the api folder (`pkg/api/api_version`) or in the webhook folder (`internal/webhook/api_version`).

Change the markers:
1. Remove the webhook marker (`//+kubebuilder:webhook`) from the (old api) webhooks files (`remotexxx_webhook.go`).

2. The custom webhooks (remoteuser-association & remotesyncer-rbac-checker) have to be changed as well. Copy paste the webhook marker of the previous webhook version into the webhook of the new api. Change the api version inside the marker: **`path=`, `versions=` & `name=`**.
<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/contribute/webhook-version-diff.png" width="500" />

<br /><br />

3. Remove the crd storage version marker (`//+kubebuilder:storageversion`) from the types files (`remotexxx_types.go`).
<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/contribute/storage-version-diff.png" width="275" />

<br /><br />

Change the [`cmd/main.go`](https://github.com/syngit-org/syngit/blob/main/cmd/main.go) file:
1. In the `if os.Getenv("ENABLE_WEBHOOKS") != "false"` statement, change the package used for each webhook with the new api version.
2. Search for `mgr.GetWebhookServer().Register(` and replace the path of the old custom webhook by the new api version.
<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/contribute/main-webhooks-diff.png" width="800" />

### Update the controllers & tests default package

Change the default Syngit package version that will be used for the controllers and the tests (`syngit "syngit.io/syngit/pkg/api/old_api_version"` -> `syngit "syngit.io/syngit/pkg/api/new_api_version"`). Change the package in these files:
- `internal/controller/*`
- `internal/interceptor/*`
- `test/e2e/*`
<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/contribute/syngit-package-diff.png" width="250" />

#### Conversion webhook test tricky part

Concerning the e2e tests, make sure to change the previous version to test the conversion in the `test/e2e/syngit/e2e_suite_test.go` file. In the `setupManager()` function, do not forget to update the scheme registration. Every versions listed in the CRD (even the deprecated ones) must be registred in the scheme:
```go
By("adding syngit to scheme")
// Add the previous apiVersion for conversion
err := syngitv1N-2.AddToScheme(scheme.Scheme)
...
err := syngitv1N-1.AddToScheme(scheme.Scheme)
```

In the chart upgrade test, make sure to update the apiVersion N-2 to N-1 (`test/e2e/helm/upgrade/e2e_suite_test.go`).

In the 15th test of the e2e tests, change the apiVersion N-2 to N-1 (`test/e2e/syngit/15_conversion_webhook_test.go`).

### Update webhooks and patterns

Create a new `v1x` folder in this folder to manage the new api:
- `internal/webhook/*`
- `internal/pattern/*`

### Conversion webhooks

In the new api folder, for each kind, create a conversion file (`remotexxx_conversion.go`). To make the conversion webhook works, we need to open a webhook server for the concerned kind.

Fill the conversion file with the `ConvertFrom` and the `ConvertTo` functions as described [here](https://book.kubebuilder.io/multiversion-tutorial/conversion). It is supposed to translate the api definition to the Hub version which is `v1beta3`. Do not forget to add the `APACHE 2` license on top of the file.

## Helm chart deployment

### Create a new helm chart release

Before creating a new chart, run `make manifests` and be sure to have already cleaned up your dev test (`make cleanup-deploy`).

Then, create the Helm chart:
1. Create a new `vx.x.x` folder under the `charts` directory.
2. Change the `version` and `appVersion` in the `Chart.yaml` file.
3. Change the default `.controller.image.tag` in the `values.yaml` file.
4. Copy the YAML output of each crd (`kustomize build`) and paste them under the `templates/crd` folder. Don't forget to add the cert-manager helm template in the `annotations` and the `spec.conversion` field and keep the conversion webhook service section as before.
5. Copy the generated webhooks from `config/webhook/manifests.yaml` and paste it in the `template/webhook/webhook.yaml`.

### Helm chart installation on a local cluster

To install the chart:
```bash
make docker-build && make kind-load-image && make chart-install
```
To uninstall the chart:
```bash
make chart-uninstall
```

### Helm chart installation on an external cluster using your fork

The following process can be done on an external cluster as well by using the "Chart releaser" github actions.

1. Add your own helm repo
```bash
helm repo add <YOUR_USERNAME>-syngit https://<YOUR_USERNAME>.github.io/syngit
```
2. Upgrade to the new version
```bash
helm install syngit <YOUR_USERNAME>-syngit/syngit --version N -n syngit --set controller.image.prefix="ghcr.io/<YOUR_USERNAME>"
```

## Before committing

### Cleanup dev webhooks

Some commands (`make run`, `make deploy`, `make install-dev-webhooks`, ...) inject a self-signed certificate in all of the webhooks of the `config` folder.

To ensure cleaning up the all dev environment, execute:
```bash
make force-cleanup
```

### Pre commit check

Run:
```bash
make pre-commit-check
```

## Pull Request Checklist

* You ran `make pre-commit-check` and everything passed.

* The pull request should target the `main` branch of the syngit-org repository. Please rebase to the current `main` branch before submitting your pull request. If it doesn't merge cleanly with `main` you may be asked to rebase your changes.

* Single Commit per PR: Each Pull Request (PR) should contain only one commit. This approach simplifies tracking changes and makes the history more readable.

* If your patch is not getting reviewed or you need a specific person to review it, you can @-reply a reviewer asking for a review in the pull request or a comment.

* Add tests relevant to the fixed bug or new feature.

* Sign the commit using [`-S`](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt--Sltkeyidgt) to your git command line (the commit must be marked as "Verified").

* Sign-off the commit using [`--signoff`](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt---signoff) (or `-s`)  to your git command line.

* We require every contributor to certify that they are legally permitted to contribute to our project. A contributor expresses this by consciously signing their commits, and by this act expressing that they comply with the [Syngit Contributor License Agreement](https://gist.githubusercontent.com/damsien/b709332407ab48ad90f7ca9db8b9d737/raw/04e0190c0efccee074afd0a1dc8e353bf438ec88/syngit-cla.txt) and the [Developer Certificate Of Origin (DCO)](https://developercertificate.org/).

## Dependency management

syngit uses Go modules to manage dependencies on external packages.

To add or update a new dependency, use the `go get` command:

```bash
# Pick the latest tagged release.
go get example.com/some/module/pkg@latest

# Pick a specific version.
go get example.com/some/module/pkg@vX.Y.Z
```

You have to commit the changes to `go.mod` and `go.sum` before submitting the pull request.