This documentation is aimed to quickly handle the operator without spending time to configure objects that can be very basic and common. It will run through different personas and use-cases. Only RemoteSyncer objects and default excluded fields will be given since it is the object that define the scope of the intercepted resources.

## Default excluded fields

The default excluded fields configuration can be common to every kind of profile.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: default-excluded-fields-config
data:
  excludedFields: |
    - metadata.managedFields
    - metadata.creationTimestamp
    - metadata.annotations.[kubectl.kubernetes.io/last-applied-configuration]
    - metadata.uid
    - metadata.resourceVersion
    - metadat.labels.[objectset.rio.cattle.io/hash]
    - metadata.generation
    - status
```

## The application devops

The application devops only manage his own application. All of the resources that concerns the cluster itself is not in his scope.
```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: main
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
  strategy: CommitApply
  targetStrategy: OneTarget
  defaultUnauthorizedUserMode: Block
  excludedFieldsConfigMapsRef:
    - name: default-excluded-fields-config
  scopedResources:
    rules:
    - apiGroups:
        - ""
        - "batch"
        - "apps"
        - "networking.k8s.io"
        - "cert-manager.io"
        - "rbac.authorization.k8s.io"
      apiVersions: ["v1"]
      resources:
        - cronjobs
        - daemonsets
        - deployments
        - statefulsets
        - configmaps
        - secrets
        - services
        - ingresses
        - certificates
        - roles
        - rolebindings
        - serviceaccounts
      operations: ["CREATE", "UPDATE", "DELETE"]
```

## The application developer

Since the DevOps person of the team is responsible of putting the application into production, the application developer has the role to adapt some Kubernetes resources if changes has to be made. It can be useful if the application developer wants to change the environment variables of a Deployment for example.

```yaml
apiVersion: syngit.io/v1beta5
kind: RemoteSyncer
metadata:
  name: remotesyncer-sample
  annotations:
    syngit.io/remotetarget.pattern.one-or-many-branches: main
spec:
  remoteRepository: https://github.com/my_repo_path.git
  defaultBranch: main
  strategy: CommitApply
  targetStrategy: OneTarget
  defaultUnauthorizedUserMode: Block
  excludedFieldsConfigMapsRef:
    - name: default-excluded-fields-config
  scopedResources:
    rules:
    - apiGroups:
        - ""
        - "batch"
        - "apps"
      apiVersions: ["v1"]
      resources:
        - cronjobs
        - daemonsets
        - deployments
        - statefulsets
        - configmaps
      operations: ["UPDATE"]
```

## The cluster manager

The cluster manager needs to scope the resources that can affect the whole cluster when gets updated. The scope depends on how is the cluster provisioned.

Work in progress