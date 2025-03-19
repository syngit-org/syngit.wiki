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

## 2025/01

- [x] RBAC checking when referencing a `Secret` in a `RemoteUser`
- [x] RBAC checking when referencing `RemoteUser` in a `RemoteUserBinding`
- [x] Add labels & annotation to the auto-generated `RemoteUserBinding` to inform that it is managed by syngit
- [x] Default `excludedFields` ConfigMaps

</details>

## 2025/03

- [ ] Add helm dependency to cert-manager
- [ ] Ability to choose the git push error default behavior
- [ ] Custom CRDs columns

## 2025/04

- [ ] Use multiple `excludedFieldsConfigs` in the `RemoteSyncer`
- [ ] Path finder : if an object already exists in any form on the remote repo, then replace it
- [ ] Add the associated `RemoteUserBinding` in the status of the `RemoteUser`
- [ ] Installation : add support for RAW manifest installation & kustomize installation
- [ ] Ability to bind a RemoteUser from another namespace
- [ ] Support for ssh connection

## 2025/05

- [ ] Handle dynamic webhook deletion when syngit is uninstalled (add the webhook to the application’s lifecycle)
- [ ] Attach a specific branch to an user (`RemotePushMapping` object)
- [ ] Attach a specific fork to an user (`RemotePushMapping` object)
- [ ] Let bypass all ServiceAccounts by default field (`.spec.bypassAllServiceAccounts: "true"`)

## 2025/06

- [ ] Push the ServiceAccounts mutations to git **as** the user who has initiated the request
- [ ] Create ClusterWideRemoteSyncer (discussion in architecture discussion issue)
- [ ] Initiate the `remotesyncer-from-git` project: a cli that get the data from the git repo to output a `RemoteSyncer` that the exact same resources

## 2025/07

- [ ] Path specifier : centralized config to configure the repoPath with a fine-grained object scope
- [ ] Resources with syngit annotation can be scoped by the controller to be pushed

## 2025/08

- [ ] Commit indexer: save commits in the controller's PVC that can be useful in case of git server disconnection
- [ ] Retry when failed to push because of a locked mutex