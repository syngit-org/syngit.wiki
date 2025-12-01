This page explains in details the specification of each syngit Kubernetes objects. If you want to have information about the relation between these objects, please refer to the [architecture](architecture) page.
It is based on the **0.0.1** version. This is **not** the latest version. The latest version can be found [here](resource-definition).

## Custom git server configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:

  # If located in the syngit operator namespace,
  # then it must be the fqdn of the remote git server.
  # If located in an user namespace, the it can be anything.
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
apiVersion: syngit.syngit.io/v1alpha1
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
apiVersion: syngit.syngit.io/v1alpha1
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

## RemoteSyncer

```yaml
apiVersion: syngit.syngit.io/v1alpha1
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

  # The authorizedUsers field is a list of RemoteUserBinding that are allowed to
  # do a commit process on the concerned resources.
  authorizedUsers:
    - name: remoteuserbinding-sample

  # If set to 'Block', the defaultUnauthorizedUserMode field will block all the
  # resources to the Kubernetes API if the user that have applied the resource
  # is not listed in the authorizedUsers.
  # Can be set to 'UseDefaultUserBind' only if the defaultUserBind field is specified.
  defaultUnauthorizedUserMode: Block

  # The excludedFields field is a selection of key/entry of the Kubernetes object
  # that will not be pushed on the remote git repository.
  # e.g. the fields that will be excluded:
  # metadata:
  #   uid: ""
  #   resrouceVersion: ""
  #   managedFields: []
  #   creationTimestamp
  #   annotations:
  #     - kubectl.kubernetes.io/last-applied-configuration: ""
  excludedFields:
    - metadata.managedFields
    - metadata.creationTimestamp
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
    - metadata.uid
    - metadata.resourceVersion

  # [Optional]
  # The includedResources field scope the Kubernetes resources that will be catched.
  # If specified, the names reduce the scope to only catch the resources that are
  # named by one of the name listed.
  # If setted, the repoPath specify the absolute path in the remote git repository
  # where the YAML of the resources will be pushed.
  # e.g. include all the configmaps with the name "test-config-map" and "another-configmap"
  # and push them to the remote git repository with the path "/my_configmaps"
  includedResources:
    - apiGroups: [""]
      apiVersions: ["v1"]
      resources: ["configmaps"]
      names: ["test-config-map", "another-configmap"]
      repotPath: "my_configmaps"

  # [Optional]
  # The excludedResources field reduce the scope of the includedResources.
  # It cannot be used alone, it is only meant to be used with the includedResources field.
  # e.g. excluded the configmap with the name "another-configmap";
  # therefore, include all the configmaps with the names "test-config-map"
  # and push them to the remote git repository with the path "/my_configmaps"
  excludedResources:
    - apiGroups: [""]
      apiVersions: ["v1"]
      resources: ["configmaps"]
      names: ["another-configmap"]

  # [Optional]
  # The defaultUserBind field is a reference to a RemoteUserBinding object.
  # If specified, the RemoteUser associated to the same remote git server
  # will be used by default to push YAMLs on the remote git repository if
  # and ONLY IF the Kubernetes user who has applied the resource is not part
  # of the authorizedUsers list AND if the defaultUnauthorizedUserMode is
  # set to 'UseDefaultUserBind'.
  defaultUserBind:
    name: default-remote-user-binding

  # [Optional]
  # The bypassInterceptionSubjects field is a list of Kubernetes subjects
  # (ServiceAccount or User) that can apply the resource but must not commit them.
  # e.g. the ServiceAccount of argocd:
  # We don't want it to push the changes to the remote git repository
  bypassInterceptionSubjects:
  - kind: ServiceAccount
    name: argocd
    namespace: argocd

```

## Old versions

- [0.0.1](usage-v0.0.1)