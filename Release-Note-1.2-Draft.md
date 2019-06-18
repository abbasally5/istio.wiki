We’re proud to release Istio 1.2!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from the Istio community. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

This release note describes what’s different between Istio 1.1.9 and Istio 1.2.

**Installation**:

1. Added `global.proxy.resources.limits.memory` to limit the memory of sidecar proxies.
1. Added pod AntiAffinity and toleration support to all of our control plane components.
1. Added `sidecarInjectorWebhook.neverInjectSelector` and `sidecarInjectorWebhook.alwaysInjectSelector` to further define workloads that have automatic sidecar injected or not based on label selectors.
1. Added `global.logging.level` and `global.proxy.logLevel` to configure logs for control plane and data plane components globally.
1. Added support to configure the Datadog location via `global.tracer.datadog.address`

Refer to the [installation option change page](https://preliminary.istio.io/docs/reference/config/installation-options-changes/) to view the complete list of changes.

**Upgrades**:
1. **Removed** deprecated Adapter and Template CRDs. Use `mixer.templates.useTemplateCRDs=true` and `mixer.adapters.useAdapterCRDs=true` to re-enable them.

**Istioctl and Kubectl**:

1. **Graduated** `istioctl verify-install` out of experimental.  verify-install now also checks if a given Kubernetes environment meets Istio prerequisites.
1. **Added** auto-completion support to istioctl.
1. **Added** `istioctl experimental dashboard` to allow users to easily open the web UI of your Istio add-ons.
1. **Added** `istioctl x` alias to quickly run `istioctl experimental` command.
1. **Improved** `istioctl verify-install` to validate if a given Kubernetes environment meets Istio prerequisites.
1. **Improved** `istioctl version` to report both Istio control plane and istioctl version info by default.
1. **Improved** `istioctl validate` to validate Mixer config and supports deep validation with referential integrity.

**Traffic Management**:

There are no major features in Istio 1.2. Istio 1.2 stabilizes the features delivered in 1.1 with assorted bug fixes and performance improvements across the board. The following are some salient changes in this release:
1. **Improved** locality based routing in multicluster environments.
1. **Improved** outbound traffic policy in ALLOW_ANY mode. Traffic for unknown HTTP/HTTPS hosts on an existing port will be forwarded as is. Unknown traffic will be logged in Envoy access logs.
1. **Added** support for sending traces to Datadog.
1. **Added** support for setting HTTP idle timeouts to upstream services.
1. **Improved** Sidecar support for NONE mode (without iptables).
1. **Added** support for configuring the paths for Istio mTLS certificates. 
1. **Added** ability to configure the DNS refresh rate for sidecar Envoys, to reduce the load on the DNS servers. 
1. **Added** traffic.sidecar.istio.io/includeInboundPorts annotation to eliminate the need for service owner to declare containerPort in the deployment yaml.
**Security**:

Istio 1.2 provides improved  feature stability, bug fixes and performance improvements of security features. The following are the salient security related changes in this release:
1. **Added** Support for PKCS#8 private keys for workloads, enabled by the field `pkcs8-keys` on Citadel.
1. **Fixed** SAN field in workload certificates is set as `critical`.
1. **Improved** Added Jitter to Citadel Agent for sending CSR requests
1. **Improved** Extended the lifetime of self-signed Citadel root certificates to 10 years
1. **Improved** JWT public key fetching logic to make it more resilient to network failure

**Telemetry**:

1. **Added** Envoy metrics support to include metrics by prefixes, suffixes and regexes.
1. **Removed** deprecated Adapter and Template CRDs. Use `mixer.templates.useTemplateCRDs=true` and `mixer.adapters.useAdapterCRDs=true` to re-enable them.
1. **Changed** Prometheus generated traffic is excluded from metrics.

**Policy**:

1. **Fixed** TCP Policy enforcement.
1. **Removed** deprecated Adapter and Template CRDs. Use `mixer.templates.useTemplateCRDs=true` and `mixer.adapters.useAdapterCRDs=true` to re-enable them.

**Configuration Management**:

1. **Changed** Galley File System reader code to be require explicit reload signal, instead of automatic detection. The reload can be triggered via SIGUSR1 or through Ctrlz.
1. **Made** legacy Mixer CRDs optional for Galley startup precondition checks
1. **Fixed** a race condition that could cause a deadlock during graceful shutdown of Galley.
1. **Added** Ctrlz support to visualize the state of the MCP Server in Galley. 
1. **Enabled** validation of more Mixer CRDs in Galley validation webhook.
1. **Added** support for specifying connection metadata for MCP dial-out mode in Galley.
1. **Added** an explicit command-line flag to control the service discovery module in Galley.
1. **Introduced** environment variable and config file support for configuring Galley, in addition to command-line flags.
1. **Added** InitialWindowSize and InitialConnWindowSize parameters to Galley and Pilot to allow fine-tuning of MCP (gRPC) connection settings.
