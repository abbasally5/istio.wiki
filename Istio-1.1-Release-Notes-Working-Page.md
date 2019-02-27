This Wiki page is here to accumulate release notes for Istio 1.1. Please add significant things in here that we want to communicate to our users.

## Security

* We support Kubernetes HTTP readiness/liveness probers when mTLS is turned on.

- Deprecated `RbacConfig` replacing it with `ClusterRbacConfig` to implement the correct cluster scope.
  Refer to our guide on [Migrating the `RbacConfig` to `ClusterRbacConfig`](/docs/setup/kubernetes/upgrading-istio#migrating-the-rbacconfig-to-clusterrbacconfig)
  for migration instructions.

## `istioctl` and `kubectl`

* Deprecated `istioctl create`, `istioctl replace`, `istioctl get`, and `istioctl delete`. Use `kubectl` instead (see <https://kubernetes.io/docs/tasks/tools/install-kubectl>). The next release (1.2) removes the deprecated commands.
* Deprecated `istioctl gen-deploy`. Use a [`helm template`](/docs/setup/kubernetes/helm-install/#option-1-install-with-helm-via-helm-template) instead. The next release (1.2) removes this command.

* Added [`istioctl validate`](/docs/reference/commands/istioctl/#istioctl-validate) for offline validation of Istio Kubernetes resources. The intent is to replace the existing use of the deprecated `istioctl create` command.

* Added [`istioctl experimental verify-install`](/docs/reference/commands/istioctl/#istioctl-experimental-verify-install). This experimental command verifies the installation status of Istio given a specified install YAML file.

* Short commands for gateways, virtual services, destination rules and service entries are available now via `kubectl`.

## Traffic Control
* Allow all outbound traffic by default now.   To enforce no outbound traffic at mesh wide, configure ```global.outboundTrafficPolicy.mode``` to ```REGISTRY_ONLY```
* Egress gateway is disabled by default now.  To enable it, configure gateways.istio-egressgateway.enabled to ```true```
* TODO: note about sidecar and export_to API.
* Service entry resources are greatly simplified by reducing the need to bind virtual services to them.

## Configuration

- You can now use Galley to serve as the Kubernetes touch point between Kubernetes and the other Istio components: Pilot and Mixer. This feature is in [alpha](https://preliminary.istio.io/about/feature-stages/#feature-phase-definitions). Subsequent Istio releases will make Galley Istio's default configuration management mechanism.
- Update the default monitoring port from 9093 to 15014.

## Policy and Telemetry

_in no particular order_

- **Kiali**. The Service Graph addon has been [deprecated](https://github.com/istio/istio/issues/9066) in favor of [Kiali](https://www.kiali.io). See the [Kiali Task](/docs/tasks/telemetry/kiali/) for more details about Kiali.

* Policy **off** by default for new installs
* Significant reduction in default collection of Envoy-generated statistics (configurable via annotations)
* Route directive support (more details needed here)
* Out-of-process adapter support (more details needed here)
* Improved add-on security features
* Improved tracing support
   * 128-bit trace ids
   * enhanced deployment options for jaeger/zipkin
   * added support for lightstep
   * enabled full disablement of tracing for Mixer-backed services
   * added policy decision-aware tracing to istio-policy
* Numerous performance, scalability, and functional improvements, including:
   * Added load-shedding functionality to Mixer workloads
   * Updates to client libraries to address identified performance bottlenecks
* Added new out-of-the-box metrics for tracking TCP connections

## Multiclusters
* Single Istio control plane multicluster over non routable L3 network is now supported.
* Multiple Istio control plane multicluster is now supported.

## Upgrades
* Various Istio Helm configuration changes, TODO: refer a link here.
* Control plane and data plane requested resource changes