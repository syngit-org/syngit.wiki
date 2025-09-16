All the points are listed in the priority order (top is the most important).

<details>
<summary>Old versions</summary>

## v0.0.5 - 2024/08

- [x] Automatic RemoteUserBinding creation on RemoteUser creation
- [x] Centralize default excluded fields in a ConfigMap (like the git server configuration)
- [x] Remove authorizedUsers field from the RemoteSyncer : search for all RemoteUserBinding in the same namespace (error if does not exists or use default user)
- [x] Finalizer to remove the dynamic webhook

## v0.1 - 2024/11

- [x] Merge helm chart github tag and app release github tag
- [x] Split the specific git provider configurations into modules

## v0.2 - 2024/12

- [x] Setup full environment test (including a dynamic git server)
- [x] `RemoteSyncer` validating webhook RBAC checker
- [x] First implementation of Github platform external provider (to check connection between `RemoteUser` and the remote gh platform)

## v0.3 - 2025/01

- [x] RBAC checking when referencing a `Secret` in a `RemoteUser`
- [x] RBAC checking when referencing `RemoteUser` in a `RemoteUserBinding`
- [x] Add labels & annotation to the auto-generated `RemoteUserBinding` to inform that it is managed by syngit
- [x] Default `excludedFields` ConfigMaps

## v0.4 - 2025/02

- [x] Support for different targets using the `RemoteTarget` object

</details>

## 2025/09

- [ ] Path specifier : centralized config to configure the repoPath with a fine-grained object scope
- [ ] Custom CRDs columns

## 2025/10

- [ ] Use multiple `excludedFieldsConfigs` in the `RemoteSyncer`
- [ ] Add the associated `RemoteUserBinding` in the status of the `RemoteUser`

## 2025/11

- [ ] Ability to choose the git push error default behavior
- [ ] Add helm dependency to cert-manager
- [ ] Installation : add support for RAW manifest installation & kustomize installation

## 2025/10

- [ ] Support for ssh connection
- [ ] Path finder : if an object already exists in any form on the remote repo, then replace it

## 2025/11

- [ ] Handle dynamic webhook deletion when syngit is uninstalled (add the webhook to the application’s lifecycle)
- [ ] Ability to bind a RemoteUser from another namespace

## 2025/12

- [ ] Let bypass all ServiceAccounts by default field (`.spec.bypassAllServiceAccounts: "true"`)
- [ ] Retry when failed to push because of a locked mutex
- [ ] Push the ServiceAccounts mutations to git **as** the user who has initiated the request

## 2026

- [ ] Resources with the `syngit.io/scoped: "true"` are automatically added to a `RemoteSyncer` managed by Syngit.
- [ ] Create ClusterWideRemoteSyncer (discussion in architecture discussion issue)
- [ ] Initiate the `remotesyncer-from-git` project: a cli that get the data from the git repo to output a `RemoteSyncer` that the exact same resources
- [ ] Commit indexer: save commits in the controller's PVC that can be useful in case of git server disconnection