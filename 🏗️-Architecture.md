## Summary
- [**Overall operator architecture**](#overall-operator-architecture)
- [**The operator configuration**](#the-operator-configuration)
  - [*RemoteUser*](#remoteuser)
  - [*RemoteTarget*](#remotetarget)
  - [*RemoteUserBinding*](#remoteuserbinding)
  - [*RemoteSyncer*](#remotesyncer)
- [**The webhooks**](#the-webhooks)
  - [*Validation webhooks*](#validation-webhooks)
  - [*User association webhook*](#user-association-webhook)
  - [*RBAC checker webhook*](#rbac-checker-webhook)
  - [*Catcher webhooks*](#catcher-webhooks)
  - [*Conversion webhooks*](#conversion-webhooks)
- [**The manager (controllers)**](#the-manager-controllers)
- [**Code references**](#code-references)

The syngit operator has 3 main components : the manager, the webhooks and the operator configuration (CRDs + ConfigMaps). This page explains the role of each component.

For now, all of the instances of this operator are only namespace scoped. Thus, it is not possible to catch cluster-wide resources.

## Overall operator architecture

![overall-operator-architecure](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/syngit-objects-architecture.png?raw=true)

## The operator configuration

### CRDs

There is 4 CRDs for now. The RemoteUser is used to connect to a remote git server. The RemoteUserBinding is used to bind the local Kubernetes user to some RemoteUser objects. The RemoteTarget is used to define the upstream and the target where the object will be pushed. And the RemoteSyncer defines the policies of how the operator should catch the objets, which objects to catch and what to do when they are catched.

#### RemoteUser

The [RemoteUser](https://github.com/syngit-org/syngit/wiki/🔧-Resources-definition#remoteuser) stores the credentials and the remote git server information (fqdn and the connection configuration).

The secretRef is a reference to a secret of type basic-auth. The secret stores the credentials to the remote git server. It should contains the exact same username that is used to connect to the remote git server. The password value should be the Personal Access Token.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secret-basic-auth
type: kubernetes.io/basic-auth
stringData:
  username: git-server-username
  password: personal-access-token
```

Why a Personal Access Token instead of an Access Token?

1. It refers to an user and not to a service account.
2. It allows access to all repositories of the user. The goal is to use the same RemoteUser for many repositories.

What are the permissions that must be given to the Personal Access Token?

- read repositories
- write repositories
- read user (if the annotation `github.syngit.io/auth.test: "true"` is defined)

The annotations that starts by `github.syngit.io`, `gitlab.syngit.io`, etc. are managed by external git server providers [🌍 Providers](https://github.com/syngit-org/syngit/wiki/%F0%9F%8C%8D-Providers).

#### RemoteTarget

The [RemoteTarget](https://github.com/syngit-org/syngit/wiki/🔧-Resources-definition#remotetarget) object defines a repo and branch target where the resource is supposed to be pushed. The merge strategy is an algorithm that will try to ensure that the target can be merged to the upstream. For now, there is three strategies:

1. `TryFastForwardOrDie`: Try to pull the changes from the upstream. If it is not a fast forward, the webhook will return an error instead of pushing the resource.
2. `TryHardResetOrDie`: Try to do an hard reset on the latest commit of the upstream.
3. `TryFastForwardOrHardReset`: First try the fast forward strategy, if there is an error, then try the hard reset strategy.

In order to get the commits from the upstream, the upstream repo and branch must be defined as well.

#### RemoteUserBinding

The [RemoteUserBinding](https://github.com/syngit-org/syngit/wiki/🔧-Resources-definition#remoteuserbinding) object makes association between **one** Kubernetes user and **many** remote git user. The RemoteUsers listed in the RemoteUserBinding **must** refers to different remote git server. This object does not execute any logic, it acts as a "configuration object".

Why can we associate many RemoteUsers?

- Because multiple remote git server can be used by the same Kubernetes user. It simplify the process (one RemoteUserBinding referencing only one Kubernetes user instead of multiple RemoteUserBinding referencing the same Kubernetes user).

![remote-user-binding](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/remoteuserbinding.png?raw=true)

The RemoteUserBinding object also makes association between the Kubernetes user and **many** RemoteTargets. A RemoteTarget can only be used by the users that associate it to their own RemoteUserBinding.

Why can we associate many RemoteTargets?

- Because many if the resources pushed by the user can be intercepted by many RemoteSyncers, then we need to have at least one RemoteTarget for each of them.

#### RemoteSyncer

The [RemoteSyncer](https://github.com/syngit-org/syngit/wiki/🔧-Resources-definition#remotesyncer) object contains the scope of the resources that are catched, the logic that is applied to theses resources and the user response.

<br>

*I. The remote git repository configuration*

Set the upstream repository url and the branch using these fields: `remoteRepository` & `defaultBranch`. They represent the upstream where the resources should be finally commited. They are useful for the search algorithm that looks for the RemoteTargets that are the most suitable. The `targetStrategy` field must be set in order to ensure that only one `RemoteTarget` is found if the option is set to 'OneTarget'.

<br>

*II. The scope of the resources*

The resources can be scoped in the same way that [Kubernetes webhooks scopes the resources](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#webhook-configuration) do (supporting the [matching requests rules](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#matching-requests-rules) and the [matching requests object selector](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#matching-requests-objectselector) in the `scopedResources` field.

<br>

*III. The catch logic*

The catch logic is performed by the resources scope (previous section) and the user permissions.

The `strategy` field must be set to 'CommitApply' or 'CommitOnly'. If 'CommitApply', then the scoped resources will be pushed and then updated to the cluster. If 'CommitOnly', then the resources will only be pushed to the remote git repository and will be blocked by the webhook (see as an error for the client).

If the `defaultUnauthorizedUserMode` field is set to 'Block', then any Kubernetes user that are not in the RemoteUserBindings (of the same namespace), will not be able to apply and push the scoped resources. If the `defaultUnauthorizedUserMode` field is set to 'UseDefaultUser', then any Kubernetes user that are not in the RemoteUserBindings (of the same namespace), will push the resource to the git repository AS the user defined in the `defaultUserRef` field.

The the `bypassInterceptionSubjects` is a list of user that will apply the resources without pushing them to the remote git repository. It is often used by the GitOps ServiceAccounts like ArgoCD or Flux.

By default, if a Kubernetes user is not referenced in one of the RemoteUserBinding in the same namespace, then the resource will not be updated and not be pushed to the repository. If there is multiple RemoteUserBinding with the same Kubernetes user, then the first one (in alphabetical order) will be used. If the RemoteUserBinding is not bound with a RemoteUser with the same remote git server, then the resource will not be updated and not be pushed.

<br>

*IV. The git repository resources*

By default, the resources that have been catched are pushed under this path: `namespace/apiGroup/version/resource/name`. For instance, if I apply a ConfigMap 'configmap-sample' in the namespace 'test' on my cluster, then it will be pushed to my remote git repository under this path: `test/v1/configmaps/configmap-sample.yaml` since there is no apiGroup for the native Kubernetes ConfigMap.

However, you can customize the root path for the resources you scope. Example:

```yaml
rootPath: "my_root_path"
scopedResources:
  rules:
  - apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["configmaps"]
    operations: ["CREATE", "UPDATE]
  - apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
    operations: ["CREATE", "UPDATE]
```

This will scope all the ConfigMaps and the Pods in the same namespace as the RemoteSyncer. And it will push them under respectively `/my_root_path/test/v1/configmaps/.` and `/my_root_path/test/v1/pods/.`.

<br>

*V. The user response*

The `defaultBlockAppliedMessage` field is used to define the default webhook's error message if the resource is not pushed to remote git repository.

## The webhooks

In syngit, there is 5 types of webhooks:
- validation webhooks
- RBAC checker webhooks
- patterns webhooks
- catcher webhooks
- conversion webhooks

Two ports needs to be opened on the nodes that are hosting the operator: 9443 & 9444.

![webhooks](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/controller-ports.png?raw=true)

### Validation webhooks

The validation webhooks are aimed to validate the objects schema and some more precise field validation. For instance, in the RemoteSyncer object, if the `defaultUnauthorizedUserMode` is set to 'UseDefaultUserBind', then the `defaultRemoteUserRef` field must be defined.

### Policies webhook

The policies webhook are used with some policies annotations (currently only one).

#### RemoteUser association webhook

In the RemoteUser, if the `syngit.io/remoteuserbinding.managed` annotation is set to 'true', then a RemoteUserBinding will be automatically created and the RemoteUser will be bound to the Kubernetes user who created the RemoteUser. If the RemoteUserBinding already exists, then the RemoteUser will be added to the list of `remoteUserRefs`.

![webhook-owner-remoteuser](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/reconcile-remoteuser.png?raw=true)

### RBAC checker webhook

There is two webhooks that will perform an RBAC checking.

#### RemoteSyncer RBAC checker

This webhook is triggered when creating, updating or deleting a `RemoteSyncer` object. The goal of this webhook is to check if the user who have made the operation has the right permissions to do it. Not clear enough? Let's dive deeper.

The webhook will loop over each resources of the `.scopedResources.rules` field. For each of them, it will create a [`SubjectAccessReview`](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access) and perform a check on the resource using the specified verbs. The subject is the user who have made the operation, the groups associated to the users are also used in the `SubjectAccessReview`.

#### RemoteUserBinding RBAC checker

This webhook is triggered when creating, updating or deleting a `RemoteUserBinding` object. The goal of this webhook is to check if the user who have made the operation can get the `RemoteUser` he want to associate with.

It works in the same way as the previous webhook (using `SubjectAccessReview`).

### Catcher webhooks

In fact, there is only one ValidatingWebhook (`remotesyncer.syngit.io`) object that has a list of webhooks. Each webhook path is constructed like this: `/my-namespace/remote-syncer-object-name`.

For instance, if my RemoteSyncer scope all the ConfigMaps in `my-namespace`, then this webhook will automatically be created by the controller:

```yaml
- name: "remote-syncer-object-name.my-namespace.syngit.io"
  rules:
  - apiGroups:   [""]
    apiVersions: ["v1"]
    operations:  ["CREATE", "UPDATE"]
    resources:   ["configmaps"]
    scope:       "Namespaced"
  clientConfig:
    service:
      namespace: "syngit-operator"
      name: "syngit-remote-syncer-webhook-service"
      path: "/my-namespace/remote-syncer-object-name"
    caBundle: <CA_BUNDLE>
```

![remote-syncer-reconcile](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/reconcile-remotesyncer.png?raw=true)

Why having one webhook path per RemoteSyncer?

- Because the path is built with the namespae and the associated RemoteSyncer's name, it allows the controller to directly get the RemoteSyncer's configuration in order to process the catched resource.

### Conversion webhooks

They are defined at the `CRD` level and the logic is defined in the `internal/webhooks` folder. It uses the [`kubebuilder` conversion implementation](https://book.kubebuilder.io/multiversion-tutorial/conversion).

## The manager (controllers)

The component is responsible of the whole operator logic. It is a Pod running the syngit's container image. It contains the webhooks and reconcile logic.

Each syngit object have an associated reconcile loop that watch for their changes. There is a reconcile loop that watch for the remote git server ConfigMaps changes. And there is also a reconcile loop that watch for the remote git server creds Secrets changes.

The resource catching process is the following:
1. The catcher webhook catches the resources based on the filter set in the `scopedResources`
3. The request is sent to the dynamic webhook handler.
4. The dynamic webhook handler get the associated RemoteSyncer configuration.

![request-process](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/controller-process.png?raw=true)

By default, if any error occurred when committing or pushing the changes, the process prevent the resource to be updated on the cluster (for any operations: CREATE, UPDATE & DELETE).

Example of a RemoteSyncer process that is configure as CommitApply:

![remote-syncer-commitapply](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/handle-configmap-commitapply.png?raw=true)

Example of a RemoteSyncer process that is configure as CommitOnly:

![remote-syncer-commitonly](https://github.com/syngit-org/syngit/blob/main/img/wiki/conception/handle-configmap-commitonly.png?raw=true)

## Code references

- Api references: [`api`](https://github.com/syngit-org/syngit/tree/main/pkg/api)
- Test environment: [`envtest`](https://github.com/syngit-org/syngit/tree/main/pkg/envtest)
- Syngit standard errors: [`errors`](https://github.com/syngit-org/syngit/tree/main/pkg/errors)
- Feature flags: [`feature`](https://github.com/syngit-org/syngit/tree/main/pkg/feature)
- Controllers: [`controller`](https://github.com/syngit-org/syngit/tree/main/internal/controller)
- Webhooks: [`webhook`](https://github.com/syngit-org/syngit/tree/main/internal/webhook)
- Catcher interception related pkg: [`interceptor`](https://github.com/syngit-org/syngit/tree/main/internal/interceptor)
- Provider mutation related pkg: [`mutator`](https://github.com/syngit-org/syngit/tree/main/internal/mutator)
- Filesystem & path builder related pkg: [`walker`](https://github.com/syngit-org/syngit/tree/main/internal/walker)
- Policy related pkg: [`policy`](https://github.com/syngit-org/syngit/tree/main/internal/policy)
- Git related pkg: [`pusher`](https://github.com/syngit-org/syngit/tree/main/internal/pusher)

## Conclusion

This page will change when the architecture of the syngit operator will evolve. Hope that it has been clear for the users of the operator and for the developer who wants to contribute to the project. For any question about the architecture, please open an "Architecture discussion" issue.

