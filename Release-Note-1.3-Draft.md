We’re proud to release Istio 1.3!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from the Istio community. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

This release note describes what’s different between Istio 1.2.x and Istio 1.3.

**Traffic Management**:

1. **Added** 
* Enable protocol sniffing on the port whose protocol is not defined or name doesn't start with protocol. The feature is on by default. Turn off the feature by setting `PILOT_ENABLE_PROTOCOL_SNIFFING`. *When protocol sniffing is configured on a port, authN could be bypassed if client send TCP traffic instead of HTTP traffic*. Protocol sniffing is not available for gPRC and H2 ports and traffic will use TCP by default. 
* Secure sidecar proxy by isolating inbound listener and adopt filter chain matches for inbound traffic.
TODO(silentdai): Determine if it is default on.
  * Pro: Deployment spec does not need to specify `containerPort`. Reduce the latency at connection creation. Activate by set annotation `traffic.sidecar.istio.io/includeInboundPorts` to `*` (STAR). 
  * Con: Very few advanced user who specify non empty `traffic.sidecar.istio.io/includeInboundPorts` may need to use `traffic.sidecar.istio.io/excludeInboundPorts` to set which ports should bypass the traffic capture. This step could be done prior to istio 1.3
  See examples [nginx as ingress gateway](https://github.com/istio/istio/pull/16213)
* Add `ISTIO_MUTUAL` TLS mode to the `Gateway` API to enable Istio managed secrets

1. **Removed** 
1. **Updated**
* Redis cluster Load balancing policy is now defaulted to MAGLEV when using the Redis proxy filter.
* Proxy readiness check now checks Envoy status to ensure it is ready
* Locality Load Balancing is enabled by default, which will result in traffic being directed to services in the same region/zone. To configure this, see [the docs](https://istio.io/docs/ops/traffic-management/locality-load-balancing/)
* Significantly improved Pilot performance. CPU usage may be up to 5-10x lower. This is a result of changing how config is serialized, avoiding duplicate pushes, and skipping pushes that are not needed.
* TODO(rshriram): new EnvoyFilter functionality
* Fixed resolution of overlapping hostnames in ServiceEntries. Previously, defining a ServiceEntry for the same hostname in different namespace had undefined behavior. Now, a single ServiceEntry will be chosen, as determined by the closest match based on the configured [Sidecar](https://istio.io/docs/reference/config/networking/v1alpha3/sidecar/).


**Security**:

1. **Added** 
* Unified logging pattern at Citadel agent, introduced a set of metrics into Citadel agent to monitor SDS push, and added CtrlZ support into Citadel agent.
* Added to validate requests from the same trust domain when mTLS is used on Sidecars
* TODO(pitlv2109): JWT authentication only when SDS is enabled. Use trustworthy jwts only in 1.3 for SDS. 
* Introduce the `ca.istio.io/env` and `ca.istio.io/override` labels to allow operators to control which namespaces Citadel will generate service account secrets for
1. **Removed** 
1. **Updated**
* Updated to use the Envoy JWT filter by default for better security and reliability

**Telemetry**:

1. **Added** 
* Added support for Envoy gRPC Access Log Service (ALS)
* Added a new dashboard for Citadel metrics.
* Added metrics for Sidecar Injector
* TODO(mandarjog): stackdriver tracing
* Added telemetry reporting for traffic destined to Passthrough/BlackHole cluster when the outbound traffic policy mode is set to ALLOW_ANY/REGISTRY_ONLY. TODO (nrjpoddar): Link to blog which explains how users can configure it.
1. **Removed** 
1. **Updated**
* Improved the Pilot dashboard to expose additional key metrics, such as time to push changes, and more clearly identify errors. The Mesh dashboard has also been improved to display configuration metrics.

**Policy**:

1. **Fixed** TCP Policy enforcement. (TODO: I thought this was in 1.2?)
1. **Removed** deprecated Adapter and Template CRDs. Use `mixer.templates.useTemplateCRDs=true` and `mixer.adapters.useAdapterCRDs=true` to re-enable them. (TODO: I thought this was in 1.2?)

**Configuration Management**:

1. **Fixed** an [issue](https://github.com/istio/istio/issues/15088) where too many gRPC pings to Galley could close connections.
1. **Updated** Galley CRD to proto conversion to be non-strict, avoiding failures during control plane upgrades.


**Installation & Upgrades**:

1. **Added** 
* TODO(costinm): new installer demo
1. **Removed** 
* Removed legacy Ansible and GCP deployment manager installations
1. **Updated**

**Istioctl and Kubectl**:

1. **Added** 
* TODO(ibm-jason): New istioctl download separately
1. **Removed** 
1. **Updated**

**Others**:
1. **Added** 
* New images based on [distroless](https://preliminary.istio.io/docs/ops/security/harden-docker-images/) base images. These images have a smaller attack surface and size.
* The Istio CNI Helm chart now has the same version as the other Helm charts.
* Implemented a `/quitquitquit` endpoint in pilot-agent status server, which allows Kubernetes Jobs to notify the sidecar to exit once a job is complete.
1. **Removed** 
1. **Updated**
