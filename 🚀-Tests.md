This documentation explains how the tests are made and how to quickly create new ones. Syngit embeds two types of tests: the controllers tests and the end-to-end tests.

## End-to-end tests

Theses tests are located in [`test/e2e/syngit`](https://github.com/syngit-org/syngit/tree/main/test/e2e/syngit). They follow the "behavior driven" paradigm and are aimed to cover the most use cases as possible.

### Environment setup

The e2e tests are configured to automatically create a full production-like environment. The initial setup embeds:
1. `cert-manager`: for syngit webhooks
2. **Two** `gitea` platforms: for testing different multi-tenancy

### Fast e2e check

Please use `make fast-e2e` to quickly run you e2e tests. This command install the prerequisites if they do not exist yet. But it do not uninstall them. Therefore, each time (except the first one) the e2e tests will be launched by skipping the installation part.

### Git platforms

There are two git platforms: *jupyter* & *saturn* which both embeds the *blue* & *green* repositories. These multiple patforms/repos are needed in order to properly test the RBAC and multi-tenancy.

### Personas

- `Sanji`: He does not have any rights on any repositories of any platforms. Aimed to be used when we want to validate that we cannot have any access to a repo.
- `Chopper`: He has access to *blue* repository on *jupyter*
- `Luffy`: He has access to all of the repos in *jupyter* and only the *blue* repo in *saturn*

### Create a new test

#### Impersonation

You can impersonate any Persona to apply, update or delete an object. If you want to use syngit objects, please use the `.As(Persona)` function. If you want to use native k8s objects, please use the `.KAs(Persona)` function.

`.As()` impersonation:
```go
remoteUser := &syngit.RemoteUser{
	ObjectMeta: metav1.ObjectMeta{
		Name:      "remoteuser-luffy",
		Namespace: namespace,
	},
	Spec: syngit.RemoteUserSpec{
		Email:                       "sample@email.com",
		GitBaseDomainFQDN:           "git.example.com",
		SecretRef: corev1.SecretReference{
			Name: "secret-sample,
		},
	},
}
err := client.As(Luffy).CreateOrUpdate(ctx, resource)
```

`.KAs()` impersonation:
```go
cm := &corev1.ConfigMap{
	TypeMeta: metav1.TypeMeta{
		Kind:       "ConfigMap",
		APIVersion: "v1",
	},
	ObjectMeta: metav1.ObjectMeta{Name: "test-cm", Namespace: namespace},
	Data:       map[string]string{"test": "oui"},
}
_, err = client.KAs(Luffy).CoreV1().ConfigMaps(namespace).Create(ctx,
	cm,
	metav1.CreateOptions{},
)
```

#### Git checker

Some functions are provides in the `utils` package in order to easily check if an object is present on a git repository and what is the latest commit made: `IsObjectInRepo(repo, object)`, `AreObjectsUploaded(repo, objects)` & `GetLatestCommit(repo)`.

Example usage of the `IsObjectInRepo()` function:
```go
repo := &Repo{
	Fqdn:  GitP1Fqdn,
	Owner: "syngituser",
	Name:  "blue",
}
exists, err := IsObjectInRepo(*repo, cm)
```

If you want to check if an object is present in a repo, please ensure that the `TypeMeta` is specified (see the `.KAs()` example above).

## Build & deploy tests

Theses tests are located in [`test/e2e/syngit`](https://github.com/syngit-org/syngit/tree/main/test/e2e/build). They are aimed to test the docker build and the deployment using Kustomize. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

## Helm chart install

It creates a full production-like environment. Theses tests are located in [`test/e2e/syngit`](https://github.com/syngit-org/syngit/tree/main/test/e2e/helm/chart-install). They are aimed to test the chart installation. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

This embeds the installation of:
1. `prometheus`
2. `cert-manager`: for syngit webhooks

## Helm chart upgrade

It creates a full production-like environment. Theses tests are located in [`test/e2e/syngit`](https://github.com/syngit-org/syngit/tree/main/test/e2e/helm/chart-upgrade). They are aimed to test the chart upgrade. Then, a check is done by creating a `RemoteSyncer` and an interception test to validate that webhooks work well.

This embeds the installation of:
1. `prometheus`
2. `cert-manager`: for syngit webhooks

## Controller tests

Theses tests are located in [`internal/controller`](https://github.com/syngit-org/syngit/tree/main/internal/controller). They are very basic and aims to only check for good creation of the objects with a default configuration. These tests are not aimed to be developed because we cannot fully use the objects since they are closely related to a remote git server.
