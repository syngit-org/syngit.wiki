This documentation explains the commands and the variables used in the project. They are all referenced in the [`Makefile`](https://github.com/syngit-org/syngit/blob/main/Makefile).

## Variables

- `IMG=local/syngit-controller:dev`: The default value used to build & push the docker image of the controller.
- `DEV_CLUSTER=syngit-dev-cluster`: The name of the `kind` cluster used to run the tests.

## Commands

### Run

#### `make run`: Run the reconciling logic
It runs the manager (and the controllers). It can be used to test the reconciling logic. The webhooks will not work.

#### `make install`: Install the manifests in the [`config`](https://github.com/syngit-org/syngit/tree/main/config) directory using kustomize

#### `make uninstall`: Uninstall the manifests in the [`config`](https://github.com/syngit-org/syngit/tree/main/config) directory using kustomize

---
### Deployment

#### `make deploy`: Deploy the reconciling logic
It applies the CRDs, RBAC, Services and Pods manifests. The manager (and controllers) run in a Pod. It can be used to test the reconciling logic. The webhooks will not work.

#### `make deploy-all`: Deploy the reconciling logic and the webhooks logic
It will first create the KinD cluster if it does not exist, build the image and load it in the cluster. Then, it generate the self-signed certificates (placed in `/tmp/k8s-webhook-server/serving-certs/`), set the CA Bundle in the webhooks manifests and run `make deploy`.

#### `make undeploy`: Undeploy the `make deploy`
Delete all the objects from the clusters.

#### `make undeploy-all`: Undeploy the `make deploy-all`
Delete all the objects from the clusters. Remove the custom CA bundle from the webhooks manifests.

#### `make chart-install`: Install the latest local syngit chart
It get the latest version from the [`charts`](https://github.com/syngit-org/syngit/tree/main/charts) folder and install the chart.

#### `make chart-upgrade`: Upgrade to the latest local syngit chart
It get the latest version from the [`charts`](https://github.com/syngit-org/syngit/tree/main/charts) folder and upgrade the chart.

#### `make chart-uninstall`: Uninstall the syngit chart

---
### Tests

#### `make test`: Run the controller's tests
Run the tests (+ coverage) using the `go test` command.

#### `make test-e2e`: Deploy the end-to-end environment & run the e2e tests
It deploy two git platforms (using [gitea](https://about.gitea.com/)), deploy cert-manager, prometheus and syngit. Then, It runs the e2e tests & undeploy the environment. More info can be found here: [🚀 Tests](https://github.com/syngit-org/syngit/wiki/%F0%9F%9A%80-Tests).

#### `make fast-e2e`: Run the e2e tests
If the environment is not yet deployed, it deploys the e2e environment & run the e2e tests. Otherwise, it only runs the e2e tests. It will not undeploy the environment.

---
### Build

#### `make manifests`: Generate the manifests of the objects
Generate the manifests of the objects based on the [kubebuilder markers](https://book.kubebuilder.io/reference/markers).

#### `make generate`: Generate code containing `DeepCopy`, `DeepCopyInto`, and `DeepCopyObject` method implementations for the [api types](https://github.com/syngit-org/syngit/tree/main/pkg/api)

#### `make docker-build`: Build the docker image

#### `make kind-load-image`: Load the local docker image in the kind cluster

---
### Kubebuilder commands

Syngit embeds the commands provided by Kubebuilder. Therefore, you can contribute using the [kubebuilder book](https://https://book.kubebuilder.io/).