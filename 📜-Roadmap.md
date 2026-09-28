All the points are listed in the priority order (top is the most important).

## Features that will be implemented

- [ ] Auto-convert [Scale](https://kubernetes.io/docs/reference/kubernetes-api/definitions/scale-v1-autoscaling/) object to replication mutation
- [ ] Add the Flux Kustomize provider
- [ ] Leverage `managedFields` to avoid specifying `excludedFields`

- [ ] Commits aggregation
- [ ] Add the associated `RemoteUserBinding` in the status of the `RemoteUser`
- [ ] Installation : add support for RAW manifest installation & kustomize installation
- [ ] Add HA installation
- [ ] Support for ssh connection
- [ ] Handle dynamic webhook deletion when syngit is uninstalled (add the webhook to the application’s lifecycle)

## Features that needs more discussion

- [ ] Path specifier : centralized config to configure the repoPath with a fine-grained object scope
- [ ] Resources with the `syngit.io/scoped: "true"` are automatically added to a `RemoteSyncer` managed by Syngit.
- [ ] Push the ServiceAccounts mutations to git **as** the user who has initiated the request
- [ ] Commit indexer: save commits in the controller's PVC that can be useful in case of git server disconnection
- [ ] Initiate the `remotesyncer-from-git` project: a cli that get the data from the git repo to output a `RemoteSyncer` that the exact same resources

## Released versions

### [v0.9](https://github.com/syngit-org/syngit/releases/tag/v0.9.1)

- [x] Create ClusterWideRemoteSyncer
- [x] SOPS provider
- [x] Use multiple `excludedFieldsConfigs` in the `RemoteSyncer`
- [x] Let bypass all ServiceAccounts by default field (`.spec.bypassAllServiceAccounts: "true"`)
- [x] Ability to choose the git push error default behavior
- [x] Ability to bind a RemoteUser from another namespace

### [v0.8](https://github.com/syngit-org/syngit/releases/tag/v0.8.0)
- [x] Add the Flux HelmRelease provider
- [x] Scope resource by Kubernetes native object selector

### [v0.7](https://github.com/syngit-org/syngit/releases#release-v0.7.2)
- [x] Add the Helm values provider
- [x] Repositories caching

### [v0.6](https://github.com/syngit-org/syngit/releases#release-v0.6.0)
- [x] Custom CRDs columns

### [v0.5](https://github.com/syngit-org/syngit/releases#release-v0.5.2)

- [x] Add helm dependency to cert-manager
- [x] Path finder : if an object already exists in any form on the remote repo, then replace it

### [v0.4](https://github.com/syngit-org/syngit/releases#release-v0.4.8)

- [x] Support for different targets using the `RemoteTarget` object

### [v0.3](https://github.com/syngit-org/syngit/releases?page=2#release-v0.3.5)

- [x] RBAC checking when referencing a `Secret` in a `RemoteUser`
- [x] RBAC checking when referencing `RemoteUser` in a `RemoteUserBinding`
- [x] Add labels & annotation to the auto-generated `RemoteUserBinding` to inform that it is managed by syngit
- [x] Default `excludedFields` ConfigMaps

### [v0.2](https://github.com/syngit-org/syngit/releases?page=3#release-v0.2.1)

- [x] Setup full environment test (including a dynamic git server)
- [x] `RemoteSyncer` validating webhook RBAC checker
- [x] First implementation of Github platform external provider (to check connection between `RemoteUser` and the remote gh platform)

### [v0.1](https://github.com/syngit-org/syngit/releases?page=3#release-0.1.1)

- [x] Merge helm chart github tag and app release github tag
- [x] Split the specific git provider configurations into modules

### v0.0.5

- [x] Automatic RemoteUserBinding creation on RemoteUser creation
- [x] Centralize default excluded fields in a ConfigMap (like the git server configuration)
- [x] Remove authorizedUsers field from the RemoteSyncer : search for all RemoteUserBinding in the same namespace (error if does not exists or use default user)
- [x] Finalizer to remove the dynamic webhook
