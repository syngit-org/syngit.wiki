This documentation aims to walk you through the Syngit's annotations that allows you to configure Syngit's objects.

## What is a pattern?

In Syngit, a pattern is a pre-defined annotation that allows you to automatically configure Syngit's object. It can create, update or delete Syngit's objects. It is very powerful as it can automatically bind objects to an user using `RemoteUserBinding`.

## Why do we need patterns?

There is two main reasons of using patterns.

### RBAC hardening

In a cluster, developers and devops of a team are not supposed to be able to modify `RemoteTargets` or even worse, `RemoteUserBindings` that belongs to another user (as explained in the [🛡️ RBAC management](https://github.com/syngit-org/syngit/wiki/%F0%9F%9B%A1%EF%B8%8F-RBAC-management) documentation).

Therefore, patterns allows these users to configure their **own** `RemoteTargets` & `RemoteUserBinding` (and not the ones that belongs to other users).

### Easy configuration

Even for a cluster admin, configuring `RemoteTargets` and make the bind in the `RemoteUserBinding` object can be very boring. When using patterns annotations, the `RemoteTargets` are automatically updated depending on the `RemoteSyncer` configuration and the binds of the `RemoteUserBinding` object are automatically updated depending on `RemoteTarget` & `RemoteUser` configuration.

## Pattern list

### Managed `RemoteUserBinding` for `RemoteUser`

To ensure that users are not updating `RemoteUserBinding` themselves, they can specify specify this pattern as the annotation of their `RemoteUser`.

```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteUser
metadata:
  name: remoteuser-sample
  annotations:
    syngit.io/remoteuserbinding.managed: "true"
```

When creating the `RemoteUser`, the pattern will create a `RemoteUserBinding` for the user who have applied the `RemoteUser` object (by setting the `spec.subject` to the username). If the `RemoteUserBinding` already exists for this user, then it will add the `RemoteUser` reference in the `spec.remoteUserRefs` list. If the `RemoteUser` with this pattern set as "true" is deleted, then it is remove from the `spec.remoteUserRefs` of the associated `RemoteUserBinding`.

Good to know: suppose than an user "A" set the pattern as "true" on the `RemoteUser` "A". If an user "B" set it as "false", the `RemoteUserBinding` of the user "A" will not be modified since it is not the user "A" that set the pattern as "false". Therefore, if the user "B" try to set it to "true" again (to make the association with its own `RemoteUserBinding`), the webhook will throw an error because the `RemoteUser` is already associated with an existing `RemoteUserBinding`.

### Managed mutual `RemoteTarget` for the same repository

At least one `RemoteTarget` must exists and being associated to the user in the `RemoteUserBinding` to push resources onto git. This pattern is an annotation that is specified in the `RemoteSyncer` object. It creates one or many `RemoteTarget` that target the same repository as the upstream. Concerning the branch, it will target the one(s) specified in the values.

Example 1:
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: main
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
```
In this example, the pattern creates a single `RemoteTarget` targeting the same repository as the upstream repo and the branch "main" (in this case, it is also the same as the upstream branch). Finally, it automatically adds the `RemoteTarget` to each `RemoteUserBinding` (in the `spec.remoteTargetRefs` field) that is managed by Syngit (those who are created using the previous pattern). If a `RemoteUserBinding` is creating afterward using the pattern, it will automatically add the `RemoteTarget` managed by Syngit by default.

Example 2:
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: first-branch,second-branch
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
  targetStrategy: MultipleTarget
```
In this example, the pattern creates two `RemoteTarget`. Both targeting the same repository but one targets the "first-branch" and the second one targets the "second-branch". Also, as you can see, the `targetStrategy` is set to "MultipleTarget". Therefore the resource will be commited and pushed to both of the branch at the same time. If you still want to set the `targetStrategy` to "OneTarget", then you must use the `remoteTargetSelector` field.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: first-branch,second-branch
spec:
  ...
  remoteTargetSelector:
    matchLabels:
      syngit.io/remotetarget.branch: first-branch
      syngit.io/remotetarget.pattern: one-or-many-branches
```

### Managed specific `RemoteTarget` for the same repository

Maybe you want to have one specific branch per user. Hopefully, Syngit provides a pattern for this use case.

```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.user-specific: one-user-one-branch
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
```

In this scenario, one `RemoteTarget` is created for each user that have a `RemoteUserBinding` generated by the first pattern. The `RemoteTarget` targets the same repository as the upstream repository. However, it targets a branch that have the same name as the kubernetes user that have applied the intercepted resource.

For instance, the user "devops-a" creates a `Deployment` that is intercepted by a `RemoteSyncer` that uses this pattern. If it does not already exists, a `RemoteTarget` with these specs will be created:
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteTarget
metadata:
  labels:
    managed-by: syngit.io
    syngit.io/k8s-user: devops-a
  name: rt-...
spec:
  mergeStrategy: TryFastForwardOrHardReset
  targetBranch: devops-a
  targetRepository: https://github.com/my_repo_path.git
  upstreamBranch: main
  upstreamRepository: https://github.com/my_repo_path.git
```
It will be added to the `remoteTargetRefs` list of the `RemoteUserBinding` that belongs to the user "devops-a".

Both of the two "RemoteTarget patterns" can be used as the same time.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: main
    syngit.io/remotetarget.pattern.user-specific: one-user-one-branch
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
  targetStrategy: MultipleTarget
```
In this configuration, if the user "devops-a" creates a resource, the intercepted resource will be pushed to the "dev" & "devops-a" branch. If the user "devops-b" creates a resource, it will be pushed on the "dev" & "devops-b" branch and so on.