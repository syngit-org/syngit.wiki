This documentation explains how the tests are made and how to quickly create new ones. Syngit embeds two types of tests: the unit tests and the end-to-end tests. Run `make test` to run both of them.

## End-to-end tests

Theses tests are located in [`test/e2e/syngit`](https://github.com/syngit-org/syngit/tree/main/test/e2e/syngit). They are aimed to cover the most use cases as possible.

Run `make test-e2e` to run all the end-to-end test suite (~1min). `make test-e2e-focus FOCUS='TEST_NAME'` to run one specific test using its name or `make test-e2e-file FILE=FILE_NAME_WITHOUT_GO_EXT`

### Personas

#### `Admin`
- Git: All access on all the repository of all platforms.
- Kubernetes: Cluster admin.
- For what it should be used for? Any action that are supposed to be done by the cluster operator.

#### `Developer`
- Git: All access on all the repository of all platforms.
- Kubernetes: Admin in the `test` namespace.
- For what it should be used for? Any action that are supposed to be done by the DevOps of the `test` team.

#### `Restricted`
- Git: Does not have any rights on any repositories of any platforms.
- Kubernetes: Can only create a `Secret` for storing its own credentials, a `RemoteUser` for itself. Can get its own `RemoteUserBinding` and all `RemoteSyncers.`
- For what it should be used for? Aimed to be used when we want to validate that we cannot have any access to a repo or to a Kubernetes resource.

### Create a new test

The tests `02_commitonly_cm_test.go` and `20_objects_without_annotations_test.go` are good and simple tests examples to create new ones.

#### Impersonation

You can impersonate any Persona to apply, update or delete an object. If you want to use syngit objects, please use the `.CtrlAs(Persona)` function. It impersonate by using the controller-runtime client. If you want to use native k8s objects, please use the `.KAs(Persona)` function. It impersonate by using the k8s native clientset.

The fixture implements a useful function `CreateOrUpdate(...)` that uses `.CtrlAs()` to apply the object:
```go
By("creating the RemoteUser for Developer")
Expect(fx.Users.CreateOrUpdate(ctx, utils.Developer,
	fx.NewRemoteUser(utils.Developer, "remoteuser-developer", false))).To(Succeed(),
)
```

The `.KAs()` can be use to create a ConfigMap for example:
```go
_, err := fx.Users.KAs(utils.Developer).CoreV1().ConfigMaps(fx.Namespace).
	Create(ctx, cm, metav1.CreateOptions{})
```

#### Helpers

Some functions are provides in the `envtest` package to help you validate the git state. For example, to check if an object is present on a git repository, we can use: `IsObjectInRepo(repo, branch, object)`.

```go
fx.Git.IsObjectInRepo(fx.Repo, branch, configMap)
```

A few other useful commands are provided in the `helpers` package: `ExpectOnBranch(fixture, branch, object)`, `ExpectNotOnBranch(fixture, branch, object)` and `ExpectOnCluster(fixture, branch, object)`.

## Build & deploy tests

Theses tests are located in [`test/e2e/build`](https://github.com/syngit-org/syngit/tree/main/test/e2e/build). They are aimed to test the docker build and the deployment using Kustomize. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

## Helm chart install

It creates a full production-like environment. Theses tests are located in [`test/e2e/helm/install`](https://github.com/syngit-org/syngit/tree/main/test/e2e/helm/install). They are aimed to test the chart installation. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

This embeds the installation of `cert-manager`: for syngit webhooks.

## Helm chart upgrade

It creates a full production-like environment. Theses tests are located in [`test/e2e/helm/upgrade`](https://github.com/syngit-org/syngit/tree/main/test/e2e/helm/upgrade). They are aimed to test the chart upgrade. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

This embeds the installation of `cert-manager`: for syngit webhooks.

## Unit tests

Unit tests should be written for any function that does not involve any external components. If a function needs mocking or an external system running, then no unit tests should be written. Instead, an associated end-to-end test should be written. Run `make test-unit` to run all the unit tests.
