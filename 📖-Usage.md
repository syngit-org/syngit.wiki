## Main concepts

This documentation guide you through the basic default usage of the *syngit* operator. It will show you each objects, what there are useful for and how to use them.

The main purpose of this operator is to intercept the requests made to the `kube-apiserver`, extract the resource as a YAML manifest and make a commit to push it on a remote repository. To do so, there is 3 major components:
1. the k8s/git user;
2. the interception logic;
3. the target repository/branch/path.

For now, the resources can only be intercepted within a namespace. The whole interception logic is made on these predicates:
1. the scoped resources of a `RemoteSyncer` are the same for all of the kubernetes users within a same namespace;
2. all the users that have access to the resources scoped by the `RemoteSyncer` within a namespace must have a `RemoteUser` associated to their git user.

## Summary
- [**The user**](#the-user)
  - [*The classical way*](#the-classical-way)
  - [*The simple way*](#the-simple-way)
- [**Interception logic**](#interception-logic)
- [**Target**](#target)
  - [*What do we commit & push*](#what-do-we-commit--push)
  - [*Who is gonna commit & push*](#who-is-gonna-commit--push)
  - [*Where do we commit & push*](#where-do-we-commit--push)
- [**GitOps integration**](#gitops-integration)

## The user

The RBAC is one of the key component in syngit. A Kubernetes user **must** be bind to its corresponding user on the remote Git server. Since there is no core object representing a git user in Kubernetes, syngit provides `RemoteUser`. The binding is represented by `RemoteUserBinding`.
![remote-user-binding](https://github.com/syngit-org/syngit/blob/v0.4.0/img/wiki/conception/remoteuserbinding.png?raw=true)

In the `RemoteUser`, you will specify a secret that contains the name and the **Personal Access Token** of the Git user (careful: use a **Personal Access Token** and not a simple **Access Token** since we want to connect to a user that can access to many repositories on the git server and not to a single repository).

The secret must be of type: `kubernetes.io/basic-auth`. In a future release, you will be able to use a private ssh key (see [ROADMAP](https://github.com/syngit-org/syngit/wiki/%F0%9F%93%9C-Roadmap#v040---202502)).
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: github.com-user1-auth
type: kubernetes.io/basic-auth
stringData:
  username: user1-github
  password: <PERSONAL_ACCESS_TOKEN>
```

### The classical way

And we have the `RemoteUser`. The email must be specified, it will be used when creating a commit.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteUser
metadata:
  name: user1-github
spec:
  gitBaseDomainFQDN: "github.com"
  email: user1@my-org.com
  secretRef:
    name: github.com-user1-auth
```

Then, we need to bind our Git user (represented by the `RemoteUser` object) to our own Kubernetes user. To do so, we will use a `RemoteUserBinding` object. You will be able to specify many Git users bind to one Kubernetes user. Why many? Because a Kubernetes user can have an account on `github.com`, `gitlab.com`, `my-custom-git-server.com`, ... All of these Git user that are on different platforms must be attached to the same Kubernetes user since they are the same person.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteUserBinding
metadata:
  name: user1
spec:
  subject:
    kind: User
    name: user1-k8s
  remoteUserRefs:
    - name: user1-github
```

### The simple way

syngit provides a way to automatically generate a `RemoteUserBinding` (and automatically adds `remoteRefs` when creating new `RemoteUser` resource) by specifying the `metadata.annotations["syngit.io/remoteuserbinding.managed"]: "true"` in the `RemoteUser`. This option automatically attaches the `RemoteUser` to the Kubernetes user who has just created this same `RemoteUser`.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteUser
metadata:
  name: auto-rub-sample
  annotations:
    syngit.io/remoteuserbinding.managed: "true"
  ...
```
will results as creating this `RemoteUserBinding`:
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteUserBinding
metadata:
  name: associated-rub-user1-k8s
spec:
  subject:
    kind: User
    name: user1-k8s
  remoteUserRefs:
    - name: auto-rub-sample
```

## Interception logic

The resources interception logic is made in the `RemoteSyncer` object. You will specify the resources that you want to catch in the `spec.scopedResources` field. This field take as input a list of [`Rules`](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#matching-requests-rules) (that are used in the native webhooks objects to catch resources) without the `scope` field since it is namespace scoped by design.

In the following example, we want to intercept the creation or update of the ConfigMaps and the Deployments resources of the default namespace.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  scopedResources:
    rules:
    - apiGroups: ["", "apps"]
      apiVersions: ["v1"]
      resources: ["configmaps", "deployments"]
      operations: ["CREATE", "UPDATE"]
  ...
```

This `RemoteSyncer` applies these rules for **any** users that are creating or updating configmaps or deployments only in the **default** namespace.

## Target

In this section, we will see what are we going to commit & push and where are we going to commit & push. The following schema describe the whole interception process.

![overall-operator-architecure](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/syngit-objects-architecture.png?raw=true)

### What do we commit & push

We can think that, *obviously*, the raw YAML manifest of the intercepted resources will be committed & push. But we need to remember that our client tool & Kubernetes can add various fields on the fly to our manifest. For example, a simple `ConfigMap` that has been applied with `kubectl` and containing only one pair of key/value (`my-data=test1`) can looks like this:

<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/usage/demo-configmap-full-fiels.png" width="900" />

Hopefully, Syngit provides three ways to remove these unwanted fields: the `excludedFields` & `excludedFieldsConfig` options of the `RemoteSyncer` and the cluster default excluded fields `ConfigMap`. By default, the chart installation provide a `ConfigMap` (must be created in the syngit's namespace):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: default-excluded-fields
  namespace: syngit
  labels:
    syngit.io/cluster-default-excluded-fields: "true"
data:
  excludedFields: |
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
    - metadata.creationTimestamp
    - metadata.generateName
    - metadata.generation
    - metadata.managedFields
    - metadata.resourceVersion
    - metadata.uid
    - status
```

Thanks to this cluster default `ConfigMap`, this YAML will be committed & pushed:

<img src="https://raw.githubusercontent.com/syngit-org/syngit/refs/heads/main/img/wiki/usage/demo-configmap-excluded-fields.png" width="400" />

There is two other ways of achieving this by using the `excludedFields` option in our `RemoteSyncer`:
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  excludedFields:
    - metadata.managedFields
    - metadata.creationTimestamp
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
    - metadata.uid
    - metadata.resourceVersion
  ...
```

We can also put all of our `excludedFields` in a ConfigMap that should respect [this](https://github.com/syngit-org/syngit/wiki/%F0%9F%94%A7-Resources-Definition#default-excluded-fields-configuration) configuration. And use this ConfigMap in our `RemoteSyncer`.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  excludedFieldsConfig:
    name: default-excluded-fields-config
  ...
```

### Who is gonna commit & push

If a `RemoteUserBinding` that associate the Kubernetes user that have applied the resource on the cluster exists in the same namespace, then syngit will perform some checks. It will check if there is any `RemoteUser` in the `remoteRefs` field. For each of these `RemoteUser`, it will check if the `gitBaseDomainFQDN` is the same as the FQDN of the `RemoteSyncer`'s `remoteRepository`. If the FQDN is the same, then **this** `RemoteUser` will be used to commit & push the resource.

Otherwise, there is 2 options:
1. `defaultUnauthorizedUserMode: Block`: it will deny all the requests that have been made by a Kubernetes user that does not respects the above's conditions;
2. `defaultUnauthorizedUserMode: UseDefaultUser`: if the request has been made by a Kubernetes user that does not respects the above's conditions, then the `defaultUser` will be used. A default user is a `RemoteUser`.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  defaultUnauthorizedUserMode: UseDefaultUser
  defaultRemoteUserRef:
    name: default-remote-user
  ...
```

### Where do we commit & push

We specify the remote repository and the branch with the `remoteRepository` and the `defaultBranch` fields. Also, we can specify the root path for all of the scoped objects (`rootPath`).
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  remoteRepository: github.com
  defaultBranch: main
  rootPath: "intercepted-resources/"
  ...
```

Then, suppose that we want to commit the change on the upstream git repository **AND** apply the resource. Also, all of the users will push on the same branch.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: main
spec:
  ...
  strategy: CommitApply
  targetStrategy: OneTarget
  ...
```

The annotation is necessary to automatically setup the `RemoteTarget` object that will be used to defined the target where the manifest is going to be pushed (please see the [🕹️ Patterns & strategies](🕹️-Patterns-&-strategies) documentation).



## GitOps integration

Our goal is to have a single source of truth: the git repository. syngit pushes the resources on the git repository. You can either choose to commit **&** then apply the resource on the cluster (`strategy: CommitApply`) **OR** commit **only** (`strategy: CommitOnly`). For our purpose, we want to commit only and let our FluxCD/ArgoCD apply the resource on the cluster from the git repository we just pushed on.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  strategy: CommitOnly
  ...
```

Supposed that we already set `defaultUnauthorizedUserMode: Block`. Which means that only the users that have a `RemoteUser` associated can commit & push on the git repository. The FluxCD/ArgoCD service account does not have a `RemoteUser` associated (**and we do not want to!**). It is normal since we do not want them to push on git. Nevertheless, we want them to actually apply the resource on the cluster. To do so, we tell to syngit that these service accounts are allowed to bypass the whole process.
```yaml
apiVersion: syngit.io/v1beta3
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: default
spec:
  ...
  bypassInterceptionSubjects:
  - kind: ServiceAccount
    name: system:serviceaccount:argocd:argocd-application-controller
    namespace: argocd
  ...
```

And we are done 🎉