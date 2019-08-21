We’re proud to release Istio 1.3!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from the Istio community. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

This release note describes what’s different between Istio 1.2.x and Istio 1.3.

**Traffic Management**:

1. **Added** 
* TODO(yxue): Protocol sniffing
  - Potential issue: when protocol sniffing is configured on a port, authN could be bypassed if client send TCP traffic instead of HTTP traffic. 
* Secure sidecar proxy by isolating inbound listener and adopt filter chain matches for inbound traffic.
TODO(silentdai): Determine if it is default on.
  * Pro: Deployment spec does not need to specify `containerPort`. Reduce the latency at connection creation. Activate by set annotation `traffic.sidecar.istio.io/includeInboundPorts` to `*` (STAR). 
  * Con: Very few advanced user who specify non empty `traffic.sidecar.istio.io/includeInboundPorts` may need to use `traffic.sidecar.istio.io/excludeInboundPorts` to set which ports should bypass the traffic capture. This step could be done prior to istio 1.3
> See examples [nginx as ingress gateway](https://github.com/istio/istio/pull/16213)

1. **Removed** 
1. **Updated**
* Redis - Redis cluster Load balancing policy is now defaulted to MAGLEV with redis proxy filter for Listners. This behaviour can be controlled by the flag PILOT_ENABLE_REDIS_FILTER.
* TODO(howardjohn): Proxy readiness check now checks Envoy status to ensure it is ready
* TODO(howardjohn): Locality LB on by default -- how to configure it
* TODO: Turned on any marshalling, making pilot use up to 10x less CPU. Also selectively push using Sidecar to minimize redundant pushes.
* TODO(rshriram): new EnvoyFilter functionality
* TODO(howardjohn): New hostname resolution for ServiceEntries


**Security**:

1. **Added** 
* TODO(JimmyCYJ): better logging, controlz
* TODO(clyang82): support running all (?) control plane components as non-root
* TODO(yangminzhu): use Envoy JWT filter by default
* TODO(yangminzhu): validate peer trust domain when mTLS is used
* TODO(pitlv2109): JWT authentication only when SDS is enabled. Use trustworthy jwts only in 1.3 for SDS. 
* Change the rules Citadel uses to decide which namespaces to generate service account secrets for
1. **Removed** 
1. **Updated**

**Telemetry**:

1. **Added** 
* TODO(hanahmily): Enabling Envoy gRPC Access Log Service (ALS) (#13638)
* Added default Grafana dashboard for Citadel metrics
* Added metrics for Sidecar Injector
* TODO(mandarjog): stackdriver tracing
* Telemetry reporting for traffic destined for Passthrough/BlackHole cluster when the outbound traffic policy mode is set to ALLOW_ANY/REGISTRY_ONLY. TODO (nrjpoddar): Link to blog which explains how users can configure it.
1. **Removed** 
1. **Updated**
* TODO: Improved Pilot dashboard, mesh dashboard

**Policy**:

1. **Fixed** TCP Policy enforcement.
1. **Removed** deprecated Adapter and Template CRDs. Use `mixer.templates.useTemplateCRDs=true` and `mixer.adapters.useAdapterCRDs=true` to re-enable them.

**Configuration Management**:

1. **Added** 
1. **Removed** 
1. **Updated**

**Installation & Upgrades**:

1. **Added** 
* TODO(costinm): new installer demo
1. **Removed** 
* Removed legacy ansible and GCP deployment manager installations
1. **Updated**

**Istioctl and Kubectl**:

1. **Added** 
* TODO(ibm-jason): New istioctl download separately
1. **Removed** 
1. **Updated**

**Others**:
1. **Added** 
* TODO(kramerul,jsPlachetka,jkbschmid,c0d1ngm0nk3y,phil9909): Distroless
* Implemented `/quitquitquit` handler to process POST method in pilot-agent status server, which allows Kubernetes job/cronjob to notify sidecar exit.
1. **Removed** 
1. **Updated**
