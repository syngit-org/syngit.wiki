Syngit has been designed to have a proper RBAC management. That is why, all the logic relies on the `RemoteUserBinding` object. By default, every process using Syngit is done "as" the user who has made the operation.

## Quick explanation

The interception logic works with webhooks and the Kubernetes user ID is provided in the request. Thanks to this user ID, Syngit gets the `RemoteUserBindings` associated to this Kubernetes user and do the operation on the remote Git platform using the right `RemoteUser` and `RemoteTarget`.

A check is performed when creating, updating or deleting a `RemoteSyncer` to ensure that the user has the right permissions on the `scopedResources`.

A check is performed when creating, updating or deleting a `RemoteUser` to ensure that the user has the permissions to `get` the referenced `Secret`.

A check is performed when creating, updating or deleting a `RemoteUserBinding` to ensure that the user has the right permissions to `get` the referenced `RemoteUsers` and the referenced `RemoteTargets`.

## The multi-tenancy case

If you role is to manage operators on a cluster, then you can follow these best practices concerning Syngit:
- No permissions needed on the `RemoteUserBinding` object since it can be all managed by annotations on the `RemoteUser` & `RemoteTarget` objects.
- No permissions needed on the `RemoteTarget` object when using external providers. It can be all be managed by annotations on the `RemoteSyncer` object as well.
- The `update,patch` permission can be omitted on `RemoteUser` object. It prevents other users of the same namespace to change the information of another user.

When using `ClusterWideRemoteSyncer`, there is 2 options:
1. Users don't have any access to the `identityStoreNamespace`.

    The cluster admin is responsible for the creation of the `Secret` and the `RemoteUser` of each user.

2. Users are able to manage `RemoteUser` in the `identityStoreNamespace`.

    Users should bind their respective `RemoteUser` to a secret stored in a private namespace. The `syngit.io/remoteuserbinding.managed` annotation prevents users to update `RemoteUser` that does not belong to them. The object is "locked" and bound to the user that has created it.