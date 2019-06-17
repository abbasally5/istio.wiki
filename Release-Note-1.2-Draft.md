We’re proud to release Istio 1.2!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from Google, IBM, VMware, Huawei, RedHat, Cisco, SAP, Salesforce, Pivotal, SUSE, Datadog and LightStep (TODO: double check the list), to name a few. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

These release notes describe what’s different between Istio 1.1.8 and Istio 1.2.

**Incompatible changes from 1.1**:

Please fill in.

**Upgrades**:

Please fill in.

**Installation**:

Please fill in.

**Istioctl and Kubectl**:

1. **Graduated** `istioctl verify-install` out of experimental.  verify-install now also checks if a given Kubernetes environment meets Istio prerequisites.
1. **Added** auto-completion support to istioctl.
1. **Added** `istioctl experimental dashboard` to allow users to easily open the web UI of your Istio add-ons.
1. **Added** `istioctl x` alias to quickly run `istioctl experimental` command.
1. **Improved** `istioctl verify-install` to validate if a given Kubernetes environment meets Istio prerequisites.
1. **Improved** `istioctl version` to report both Istio control plane and istioctl version info by default.

**Traffic Management**:

There are no major features in Istio 1.2. Istio 1.2 stabilizes the features delivered in 1.1 with assorted bug fixes and performance improvements across the board. The following are some salient changes in this release:
1. **Improved** locality based routing in multicluster environments.
1. **Improved** outbound traffic policy in ALLOW_ANY mode. Traffic for unknown HTTP/HTTPS hosts on an existing port will be forwarded as is. Unknown traffic will be logged in Envoy access logs.
1. **Added** support for sending traces to Datadog.
1. **Added** support for setting HTTP idle timeouts to upstream services.
1. **Improved** Sidecar support for NONE mode (without iptables).
1. **Added** support for configuring the paths for Istio mTLS certificates. 
1. **Added** ability to configure the DNS refresh rate for sidecar Envoys, to reduce the load on the DNS servers. 
1. **Deprecated**

**Security**:

There are no major features in Istio 1.2. Istio 1.2 stabilizes the features delivered in 1.1 with assorted bug fixes and performance improvements across the board. The following are some salient changes in this release:
1. **Added** Support PKCS#8 private keys for workloads, enabled by the field `pkcs8-keys`.
1. **Fixed** SAN field in workload certificates is set as critical.
1. **Improved** Added Jitter to Citadel Agent for sending CSR requests
1. **Improved** Extend the lifetime of self-signed certificates to 10 years
1. **Improved** JWT public key fetching logic to make it more resilient to network failure
1. **Improved** Improved code quality of Citadel Agent
1. **Improved** Improved code quality of Ingress Gateway
1. **Improved** Integration and performance test on Citadel and Secret Discovery Service

**Telemetry**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.
1. **Deprecated**

**Policy**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.
1. **Deprecated**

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
