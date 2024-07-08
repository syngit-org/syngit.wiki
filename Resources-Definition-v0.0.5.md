This page explains in details the specification of each syngit Kubernetes objects. If you want to have information about the relation between these objects, please refer to the [architecture](architecture) page. It is based on the 0.0.5 version. This is not the latest version. The latest version can be found [here](https://github.com/syngit-org/syngit/wiki/resource-definition).

## Custom git server configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:

  # If located in the syngit operator namespace,
  # then it must be the fqdn of the remote git server.
  # If located in an user namespace, then it can be anything.
  name: custom-git-server.com

  # The namespace of the syngit operator or the user's namespace.
  namespace: syngit-operator
data:

  # The REST endpoint of the remote git server that returns 200
  # if the Private-Token header is set with Personal Access Token.
  authenticationEndpoint: .../user

  # The no-base64-encoded certificate of the remote git server.
  # Could be only one certificate or the chain certificate.
  caBundle: |
    ...
    ...

  # If set as true, the caBundle will be ommited for any connection to the
  # remote git server and the remote certificate will be automatically trusted.
  insecureSkipTlsVerify: false
```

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

```yaml
apiVersion: syngit.syngit.io/v1alpha4
kind: RemoteUser
metadata:
  name: remoteuser-sample
  namespace: test
spec:

  # The gitBaseDomainFQDN field is used to make the connection with the remote git server.
  gitBaseDomainFQDN: "github.com"

  # The email field is used to make commit using this one.
  email: your@email.com

  # The ownRemoteUserBinding field will create a RemoteUserBinding which is bind
  # between this RemoteUser and the Kubernetes user that have created this RemoteUser.
  # If a RemoteUserBinding owned by this Kubernetes user already exists, then
  # this RemoteUser is added to the list of bindings.
  # Because it is owned by all the RemoteUser objects, if this RemoteUser is being deleted
  # and it is the last one of the binding list, then the RemoteUserBinding is deleted as well.
  ownRemoteUserBinding: true

  # The secretRef field refers to the secret that contains the user and the Personal Access Token
  # in order to interact with the remote git server with this git account.
  secretRef:
    name: git-server-my_git_username-auth

  # [Optional]
  # When set as 'true', the testAuthentication field will make a GET API call
  # to the remote server based on the API endpoint defined in the configmap
  # referenced in the customGitServerConfigRef value.
  # The configmap's entry is 'authenticationEndpoint'.
  testAuthentication: true

  # [Optional]
  # The customGitServerConfigRef field reference the configmap of the
  # git server. It used to specify the API call endpoints, for the
  # CA bundle and to choose to skip TLS verify.
  customGitServerConfigRef:
    name: my-custom-git-remote-server-config

  # [Optional]
  # The insecureSkipTlsVerify field allows you to skip the TLS verification.
  # When set as 'true', the insecureSkipTlsVerify provided by the configmap
  # will not be taken into account. The root configmap (if exists) as well.
  insecureSkipTlsVerify: false

```

## RemoteUserBinding

```yaml
apiVersion: syngit.syngit.io/v1alpha4
kind: RemoteUserBinding
metadata:
  name: remoteuserbinding-sample
  namespace: test
spec:

  # The subject field reference the User that is binded to
  # all of the RemoteUser listed in the remoteRefs field.
  subject:
    kind: User
    name: kubernetes-user

  # The remoteRefs field is a list of reference to RemoteUser objects.
  remoteRefs:
    - name: remoteuser-sample
```

## Default excluded fields configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:

  # It can be anything
  name: default-excluded-fields-config

  # The user's namespace.
  namespace: test
data:

  # A list of field that will be removed from the final YAML file
  # that will be pushed on the remote Git repository.
  # The key MUST be "excludedFields".
  # The value must be an array that can be formatted as YAML.
  excludedFields: |
    - metadata.generation
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
```

## RemoteSyncer

```yaml
apiVersion: syngit.syngit.io/v1alpha4
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  namespace: test
spec:

  # The remote repository where the changes will be pushed
  remoteRepository: https://github.com/my_repo_path.git
  # The branch where the changes will be pushed
  branch: main

  # The commitProcess field specify if the applied Kubernetes object must be
  # commited and applied (CommitApply) OR only commited (CommitOnly) and blocked
  # to the Kubernetes API.
  commitProcess: CommitApply

  # The operations field specify when you want to catch resources to commit them.
  operations:
    - CREATE
    - UPDATE
    - DELETE

  # If set to 'Block', the defaultUnauthorizedUserMode field will block all the
  # resources to the Kubernetes API if the user that have applied the resource
  # does not have an associated RemoteUserBinding in the same namespace.
  # It will be blocked because the controller cannot pushes the resource on the
  # Git repository without the connection configuration.
  # Can be set to 'UseDefaultUser' only if the defaultUser field is specified.
  defaultUnauthorizedUserMode: Block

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

  # The excludedFieldsConfig is a reference to a ConfigMap. The configuration
  # will be loaded from the "excludedFields" key of the ConfigMap.
  # Like the field above, it is a selection of key/entry of the Kubernetes
  # object that will not be pushed on the remote git repository. They will be
  # removed from the final YAML file before pushing to the remote Git repository.
  # It can be used in addition to the "excludedFields" field
  excludedFieldsConfig:
    name: default-excluded-fields-config

  # The rootPath field specify the absolute root path in the remote git repository
  # where the resources scoped by this RemoteSyncer will be pushed.
  # e.g. push the resources to the remote git repository with the path "/my_configmaps"
  rootPath: "/my_configmaps"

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

  # [Optional]
  # The defaultBlockAppliedMessage field represent the message that the webhook will
  # output if the resource is not applied (commitProcess: CommitOnly).
  defaultBlockAppliedMessage: "The resource has correctly been pushed to the Git repo."

  # [Optional]
  # The defaultUser field is a reference to a RemoteUser object.
  # If specified, the RemoteUser associated to the same remote git server
  # will be used by default to push YAMLs on the remote git repository if
  # and ONLY IF the Kubernetes user who have applied the resource does not
  # have an associated RemoteUserBinding in the same namespace
  # AND if the defaultUnauthorizedUserMode is set to 'UseDefaultUser'.
  defaultUser:
    name: default-remote-user-binding

  # [Optional]
  # The bypassInterceptionSubjects field is a list of Kubernetes subjects
  # (ServiceAccount or User) that can apply the resource but must not commit them.
  # e.g. the ServiceAccount of argocd:
  # We don't want it to push the changes to the remote git repository
  bypassInterceptionSubjects:
  - kind: ServiceAccount
    name: system:serviceaccount:argocd:argocd-application-controller
    namespace: argocd

```

## Old versions

- [0.0.2](resources-definition-v0.0.2)
- [0.0.1](resources-definition-v0.0.1)