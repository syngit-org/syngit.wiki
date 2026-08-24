This installation page explains the configuration of each way of the syngit installation. It is based on the latest version. The old version of this page can be found [here](#old-versions).

## Helm

### Prerequisites

cert-manager must be installed on the cluster.

### Install the chart

1. Add this github repository to your helm repos.
```sh
helm repo add syngit https://syngit-org.github.io/syngit
helm repo update syngit
```

2. Install the operator
You can customize the values before installing the Helm chart. The template can be found under `chart/x.x.x/values.yaml` and add the `-f values.yaml` flag. The `SYNGIT_NAMESPACE` variable can be any namespace on the cluster.
```sh
helm install syngit syngit/syngit --version 0.9.1 -n <SYNGIT_NAMESPACE>
```

syngit is now installed on your cluster!

### Upgrade the chart

To upgrade syngit operator, execute the following command:
```sh
helm repo update syngit
helm upgrade -n <SYNGIT_NAMESPACE> --version 0.9.1 syngit syngit/syngit
```

The upgrade is full automated. If there is a new `apiVersion` of the CRDs, then the old objects will be converted to the new `apiVersion` using conversion webhooks.

### Customize values

The configuration values can be found in the [values.yaml](https://github.com/syngit-org/syngit/blob/main/charts/0.2.0/values.yaml) file. The following array explains in details the role of each entry of the values file.

#### Webhook
This section is aimed to configure the resource catcher webhook. The entries are prefixed by `webhook:`

| Entry                          | Default value         | Role    |
|--------------------------------|-----------------------|----------------------------|
| certmanager.enabled            | `true`                | Use certmanager to create self-signed CA and inject it in the webhook. `false` results with a webhook without any caBundle. If `false`, the caBundle must be manually specified in each webhook and in the CRD for the conversion webhook. |
| certmanager.certificate.name   | `webhook-cert`        | The name of the self-signed CA.        |
| certmanager.certificate.secret | `webhook-server-cert` | The name of the secret where the CA is stored.   |

#### Controller
This section is aimed to configure the controller. The entries are prefixed by `controller:`
| Entry           | Default value      | Role                                     |
|-----------------|--------------|------------------------------------------------|
| featureGates | `ResourceFinder=true` | The feature gates to enable or disable. Add a new feature gate after a comma in the same value (eg. `featureGates: ResourceFinder=true,MyFeatureGate=true` or `--set controller.featureGates=ResourceFinder=true\,MyFeatureGate=true`). |
| image.prefix    | `ghcr.io/syngit-org`          | The repository where the image is stored.      |
| image.name      | `syngit`                   | The name of the image.                         |
| image.tag       | `v0.9.1`                    | The tag of the image.                          |
| image.imagePullSecrets       | `{}`            | A list of secret reference              |
| image.imagePullPolicy       | ` `            | The image pull policy              |
| replicas | `1`                           | The number of controller replicas. |
| securityContext | The recommended values provided by [Kubernetes](https://kubernetes.io/docs/concepts/security/pod-security-standards/#restricted) for a restricted cluster. | The security context. |
| resources   | Default Kubebuilder resources. | The requests and limits for CPU and memory.   |
| tolerations | `[]`                           | The toleration of the pods of the controller. |

#### CRDs
Choose to install the CRDs with Helm of to manually add them. At the root of the yaml file.
| Entry           | Default value  | Role                                                               |
|-----------------|----------------|--------------------------------------------------------------------|
| crds.enabled      | `true`         | Install the CRDs / Update the CRDs without losing the current data |

#### Providers

##### Git providers

Choose which git providers default configuration are installed. The entries are prefixed by `providers:`. Each provider runs in a unique `Pod`. The `providers.controller` values apply to all of the pods of the providers.
| Entry       | Default value | Role                                          |
|-------------|---------------|-----------------------------------------------|
| gitlab.enabled      | `false`       | Install the gitlab provider deployment.     |
| gitlab.image.prefix    | `ghcr.io/syngit-org`      | The repository where the image is stored.      |
| gitlab.image.name      | `syngit-provider-gitlab-controller`  | The name of the image.     |
| gitlab.image.tag       | `v0.3.0`                    | The tag of the image.              |
| github.enabled      | `false`       | Install the github provider deployment.     |
| github.image.prefix    | `ghcr.io/syngit-org`      | The repository where the image is stored.      |
| github.image.name      | `syngit-provider-github-controller`  | The name of the image.     |
| github.image.tag       | `v0.2.0`                    | The tag of the image.              |
| controller.securityContext | The recommended values provided by [Kubernetes](https://kubernetes.io/docs/concepts/security/pod-security-standards/#restricted) for a restricted cluster. | The security context. |
| controller.resources   | Default Kubebuilder resources. | The requests and limits for CPU and memory.   |
| controller.tolerations | `[]`                           | The toleration of the pods of the providers controllers. |

##### Mutator providers

The mutator providers can be enabled using the feature gates `controller.featureGates`. List of the mutator providers:
- Helm Values: `HelmValuesMutation=true`.
- Flux HelmRelease: `FluxHelmRelease=true`.
- SopsEncryption: `SopsEncryption=true`. 

To enable multiple of them using the raw `helm` command, please do:
```
helm install syngit syngit/syngit --set-string 'controller.featureGates=FirstFeature=true\,SecondFeature=true'
```

#### End-user roles

Syngit provides default roles for the end-users. They are installed by default. It can be disabled by switching the `installEndUserRoles` value to `false`.

#### Default configuration

Syngit provides default configuration to increase the user-friendliness of the operator. They are all provided under the `config` entry.

| Entry       | Default value | Role                                          |
|-------------|---------------|-----------------------------------------------|
| defaultExcludedFields.enabled | `true` | Provide a ConfigMap to exclude unwanted fields from every intercepted objects (`.status`, `.metadata.generation`, etc...). |

### Old versions

- [0.8.x](💾-Installation-v0.8)
- [0.7.x](💾-Installation-v0.7)
- [0.6.x](💾-Installation-v0.6)
- [0.5.x](💾-Installation-v0.5)
- [0.4.x](💾-Installation-v0.4)
- [0.3.x](💾-Installation-v0.3)
- [0.2.x](💾-Installation-v0.2)
- [0.1.x](💾-Installation-v0.1)