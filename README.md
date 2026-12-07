# azimuth-apps-operator

This operator installs Helm apps on an existing Kubernetes cluster using Flux.
Azimuth uses it in [standalone mode](https://github.com/azimuth-cloud/azimuth-config/blob/devel/docs/configuration/17-standalone-mode.md).
For the default installation of apps on Azimuth-managed Cluster API clusters, see the [Kubernetes apps guide](https://github.com/azimuth-cloud/azimuth-config/blob/devel/docs/configuration/11-kubernetes-apps.md).

An `AppTemplate` specifies a Helm chart and the versions available to users.
An `App` selects a template version and names the Secret and key containing the target cluster's kubeconfig.
The operator creates a Flux `HelmRepository`, `HelmChart` and `HelmRelease` in the app's namespace on the management cluster.
By default, Flux installs the release on the cluster identified by that kubeconfig.

## Check an app

On the management cluster, select the tenancy namespace and run `kubectl get apps.apps.azimuth-cloud.io`.
The phase is `Deployed` when Flux reports that the repository, chart and release are ready.
If the phase is `Failed`, check `status.failureMessage` on the `App`.

## Services exposed through Zenith

The operator watches Secrets labelled `apps.azimuth-cloud.io/default-kubeconfig` and deploys a Zenith operator to watch each corresponding cluster.
When a reservation from an app's Helm release is ready, the apps operator records its service address in `status.services`.
It also passes the services to the [identity operator](https://github.com/azimuth-cloud/azimuth-identity-operator) in a `Platform` resource so that Zenith can use OIDC for access control.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the test commands.
