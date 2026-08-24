This page explains in details the specification of each syngit Kubernetes objects. If you want to have information about the relation between these objects, please refer to the [architecture](architecture) page.
It is based on the latest version. The old version of this page can be found [here](#old-versions).

## Git credentials

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: git-credentials
  namespace: test
type: kubernetes.io/basic-auth
stringData:

  # The remote git server username
  username: git-server-username

  # The Personal Access Token
  password: personal-access-token
```

## RemoteUser

Required:
- `spec.gitBaseDomainFQDN`
- `spec.email`
- `spec.secretRef`

```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteUser
metadata:
  name: remoteuser-sample
spec:

  # The gitBaseDomainFQDN field is used as a reference to the remote git server
  gitBaseDomainFQDN: "github.com"

  # The email field is used to make commit using this one.
  email: your@email.com

  # The secretRef field refers to the secret that contains the user and the Personal Access Token
  # in order to interact with the remote git server with this git account.
  secretRef:
    name: git-server-my_git_username-auth

```

## RemoteTarget

Required:
- `spec.upstreamRepository`
- `spec.upstreamBranch`
- `spec.targetRepository`
- `spec.targetBranch`

```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteTarget
metadata:
  name: remotetarget-sample
spec:

  # The upstreamRepository field is used to ensure the mapping with
  # the RemoteSyncer(s) that defines it as the default repository.
  # It will also be used for the merge strategies.
  upstreamRepository: github.com/upstream-ns/upstream-repo.git

  # The upstreamBranch field is used to ensure the mapping with
  # the RemoteSyncer(s) that defines it as the default repository.
  # It will also be used for the merge strategies.
  upstreamBranch: main

  # The targetRepository field defines the repository where the
  # resource should be pushed. It can be the same as the upstream
  # repository.
  targetRepository: github.com/my-username/my-fork.git

  # The targetBranch field defines the branch where the
  # resource should be pushed. It can be the same as the upstream
  # branch.
  targetBranch: main

  # [Optional]
  # The mergeStrategy defines the strategy that must be used to get
  # the commits from the upstream. It must be empty if the target
  # repository and branch are the same.
  # TryFastForwardOrDie:       Try to pull the changes from the upstream.
  #                            If it is not a fast forward, the webhook
  #                            will return an error instead of pushing the
  #                            resource.
  # TryHardResetOrDie:         Try to do an hard reset on the latest commit
  #                            of the upstream.
  # TryFastForwardOrHardReset: First try the fast forward strategy,
  #                            if there is an error, then try the hard
  #                            reset strategy.
  mergeStrategy: TryFastForwardOrHardReset

```

## RemoteUserBinding

Required:
- `spec.subject`
- `spec.remoteUserRefs`

```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteUserBinding
metadata:
  name: remoteuserbinding-sample
spec:

  # The subject field reference the User that is bonded to
  # all of the RemoteUser listed in the remoteRefs field.
  subject:
    kind: User
    name: kubernetes-user

  # The remoteUserRefs field is a list of reference to RemoteUser objects.
  remoteUserRefs:
    - name: remoteuser-sample

  # The remoteTargetRefs field is a list of reference to RemoteTarget objects.
  remoteTargetRefs:
    - name: remotetarget-sample
```

## Default excluded fields configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:

  # It can be anything
  name: default-excluded-fields-config

  # The user's namespace or the syngit's namespace
  namespace: test
  labels:

    # The syngit.io/cluster-default-excluded-fields label will only have effects
    # on ConfigMaps who are located in the same namespace where syngit is installed.
    # When set to "true", it forces the excludedFields to be used by all of
    # the RemoteSyncer of the cluster.
    syngit.io/cluster-default-excluded-fields: "true"
data:

  # A list of field that will be removed from the final YAML file
  # that will be pushed on the remote Git repository.
  # The key MUST be "excludedFields".
  # The value must be an array that can be formatted as YAML.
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

## RemoteSyncer

Required:
- `spec.remoteRepository`
- `spec.defaultBranch`
- `spec.scopedResources`
- `spec.strategy`
- `spec.targetStrategy`

```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
spec:

  # The remote repository where the changes will be pushed
  # if the pushMode field is set to "SameBranch" or used for the "defaultUser"
  remoteRepository: https://github.com/my_repo_path.git

  # The branch where the changes will be pushed if the pushMode field
  # is set to "SameBranch" or used for the "defaultUser"
  defaultBranch: main

  # The scopedResources field scope the Kubernetes resources that will be catched.
  # If specified, the objectSelector field reduce the catched scope.
  # If setted, the repoPath specify the absolute path in the remote git repository
  # where the YAML of the resources will be pushed.
  # e.g. include all the configmaps with the label "app: test-config-map"
  scopedResources:
    objectSelector:
      matchLabels:
        app: test-config-map
    rules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      resources: ["configmaps"]
      operations: ["CREATE", "UPDATE"]

  # The strategy field specify if the applied Kubernetes object must be
  # commited and applied (CommitApply) OR only commited (CommitOnly) and blocked
  # to the Kubernetes API.
  strategy: CommitApply

  # The targetStrategy is used to ensure pushing on one or multiple targets.
  # The RemoteTargets are searched based on their upstream repo & branch and
  # their association to the RemoteUserBinding that belongs to the user.
  # "OneTarget":      Use it to ensure pushing on only one target at a time.
  #                   If multiple RemoteTargets are found, then an error
  #                   will be returned from the webhook.
  # "MultipleTarget": Use it to push on all the RemoteTargets found (it can
  #                   be only one or multiple).
  targetStrategy: OneTarget

  # [Optional]
  # The remoteTargetSelector is a label selector that will be used when
  # the search algorithm will try to find the RemoteTarget(s) that have
  # the same upstream repo & branch
  remoteTargetSelector:
    matchLabels:
      "my-label-key": "my-label-value"

  # [Optional]
  # The defaultBlockAppliedMessage field represent the message that the webhook will
  # output if the resource is not applied (commitProcess: CommitOnly).
  defaultBlockAppliedMessage: "The resource has correctly been pushed to the Git repo."

  # [Optional]
  # The excludedFields field is a selection of key/entry of the Kubernetes object
  # that will not be pushed on the remote git repository. They will be removed
  # from the final YAML file before pushing to the remote Git repository.
  # e.g. the fields that will be excluded:
  # metadata:
  #   uid: ""
  #   resourceVersion: ""
  #   managedFields: []
  #   creationTimestamp
  #   annotations:
  #       kubectl.kubernetes.io/last-applied-configuration: ""
  excludedFields:
    - metadata.managedFields
    - metadata.creationTimestamp
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
    - metadata.uid
    - metadata.resourceVersion

  # [Optional]
  # The excludedFieldsConfigMapsRef are references to ConfigMaps. The configuration
  # will be loaded from the "excludedFields" key of each ConfigMaps.
  # Like the field above, it is a selection of key/entry of the Kubernetes
  # object that will not be pushed on the remote git repository. They will be
  # removed from the final YAML file before pushing to the remote Git repository.
  # It can be used in addition to the "excludedFields" field
  excludedFieldsConfigMapsRef:
    - name: default-excluded-fields-config
      namespace: syngit

  # [Optional]
  # The rootPath field specify the absolute root path in the remote git repository
  # where the resources scoped by this RemoteSyncer will be pushed.
  # e.g. push the resources to the remote git repository with the path "/my_configmaps"
  rootPath: "/my_configmaps"

  # The resourceFinder field locates the resource among the files of the repository.
  # When the resource is intercepted, the corresponding manifest replaces the one(s)
  # currently existing in the repository. Default to true
  resourceFinder: true

  # [Optional]
  # The remoteUserBindingSelector is a label selector that will be used when
  # the search algorithm will try to find the RemoteUserBinding that belongs
  # to the Kubernetes user.
  remoteUserBindingSelector:
    matchLabels:
      "my-label-key": "my-label-value"

  # [Optional]
  # The bypassInterceptionSubjects field is a list of Kubernetes subjects
  # (ServiceAccount or User) that can apply the resource but must not commit them.
  # e.g. the ServiceAccount of argocd:
  # We don't want it to push the changes to the remote git repository
  bypassInterceptionSubjects:
  - kind: ServiceAccount
    name: system:serviceaccount:argocd:argocd-application-controller
    namespace: argocd

  # [Optional]
  # When set to true, bypassAllServiceAccounts lets any ServiceAccount
  # do the action on the resource by bypassing the syngit git process.
  bypassAllServiceAccounts: false

  # If set to 'Block', the defaultUnauthorizedUserMode field will block all the
  # resources to the Kubernetes API if the user that have applied the resource
  # does not have an associated RemoteUserBinding in the same namespace.
  # It will be blocked because the controller cannot pushes the resource on the
  # Git repository without the connection configuration.
  # Can be set to 'UseDefaultUser' only if the defaultUser field is specified.
  defaultUnauthorizedUserMode: Block

  # [Optional]
  # The defaultRemoteUserRef field is a reference to a RemoteUser object.
  # If specified, the RemoteUser that references the same remote git server
  # as the RemoteSyncer (with the gitBaseDomainFQDN field)
  # will be used by default to push YAMLs on the remote git repository if
  # and ONLY IF the Kubernetes user who have applied the resource does not
  # have an associated RemoteUserBinding in the same namespace
  # AND if the defaultUnauthorizedUserMode is set to 'UseDefaultUser'.
  # The resource will be pushed to the target specified by the
  # defaultRemoteTargetRef field.
  defaultRemoteUserRef:
    name: default-remote-user

  # [Optional]
  # The defaultRemoteTargetRef field is a reference to a RemoteTarget object.
  # It will be used in the same condition as the defaultRemoteUserRef field.
  # If the defaultRemoteUserRef field is defined, then the defaultRemoteTargetRef
  # must be defined as well.
  defaultRemoteTargetRef:
    name: default-remote-target

  # [Optional]
  # defaultPushErrorBehavior is used to define the default behavior
  # when the commit cannot be push to the git repository. It could be
  # for any reason (eg. connection timeout, push race condition, ...).
  # A push is considered in error state when the .spec.pushErrorRetryNumber
  # is reached. Can be one of these values:
  # - "Block": blocks the action on the kubernetes resource
  # - "Pass": the action on the kubernetes resource is applied
  defaultPushErrorBehavior: Block

  # [Optional]
  # pushErrorRetryNumber is the maximum number of push retry that will
  # be done when a push error happens.
  pushErrorRetryNumber: 0

  # [Optional]
  # The certificate of the remote git server stored in a Secret object
  # of type kubernetes.io/tls and stored in the tls.crt key.
  caBundleSecretRef:
    name: my-ca-bundle

  # [Optional]
  # Git push by skipping the tls verify
  insecureSkipTlsVerify: false

  # [Optional]
  # The sops field is used to configure the SOPS provider for syngit.
  # The referenced secret should contain the key to encrypt the resource.
  # The scoped resources that should be encrypted are directly retrieved
  # from the .sops.yaml of the git repository.
  sops:
    enabled: false
    secretRef:
      name: age-secret
```

## ClusterWideResourceSyncer

The specs are a direct extension of the `RemoteSyncer` specs. A few fields are added.

Required:
- `spec.identityStoreNamespace`

```yaml
apiVersion: syngit.io/v1beta5
kind: ClusterWideRemoteSyncer
metadata:
  name: clusterwideremotesyncer-sample
spec:

  # identityStoreNamespace is the namespace holding the RemoteUserBindings that
  # map Kubernetes users to their git identity for this syncer. It is also where
  # the policy-managed RemoteTargets are created. Creating a ClusterWideRemoteSyncer
  # requires the user to be allowed to list RemoteUserBindings of that namespace.
  identityStoreNamespace: default

  # [Optional]
  # namespaceSelector selects the namespaces whose resources are intercepted.
  # An empty or unset selector matches every namespace. Cluster-scoped resources
  # matching .spec.scopedResources.rules are always intercepted, whatever this
  # selector says.
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values: ["default", "team-a"]
```

## Old versions

- [v1beta4](🔧-Resources-Definition-v1beta4)
- [v1beta3](🔧-Resources-Definition-v1beta3)
- [v1beta2](🔧-Resources-Definition-v1beta2)