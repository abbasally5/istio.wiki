We’re proud to release Istio 1.4!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from the Istio community. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

This release note describes what’s different between Istio 1.3.x and Istio 1.4.

**Traffic Management**:

1. **Added** support for fractional mirroring of requests.
1. **Removed** 
1. **Updated** TODO(rshriram, hzxuzhonghu, howardjohn): TCP headless service stuff
1. **Updated** HTTP services on port 443 are no longer allowed, to prevent conflicts with external HTTPS services (https://github.com/istio/istio/issues/16458)
1. **Updated** pilot-agent to exit when Envoy exits. This allows Kubernetes to handle restarts and improve visibility into issues.
1. **Updated** Pilot to skip sending redundant config to Envoy when no changes are required.

**Security**:

1. **Added** TODO(ymzhu) New authz stuff
1. **Added** TODO(greghanson, incfly): auto-mtls
1. **Removed** 
1. **Updated**

**Telemetry**:

1. **Added** TODO(dougreid): new metric for proxy version
1. **Removed** 
1. **Updated** TODO(ramachavali): stat name pattern fix

**Policy**:

1. **Added** 
1. **Fixed**
1. **Removed**

**Configuration Management**:

1. **Added** TODO(sushicw, esnible): istioctl analyze stuff
1. **Removed** 
1. **Updated**

**Installation & Upgrades**:

1. **Added** assortment of Operator improvements TODO(ostromart)
1. **Removed** 
1. **Updated** the base image to Ubunutu 18.04.

**Istioctl and Kubectl**:

1. **Added** TODO(waret87) istioctl proxy-config log subcommand
1. **Added** TODO(ajy) istioctl multicluster stuff
1. **Enhanced** TODO(diemtvu) istioctl authn tls-check now is able to resolve which policy impact the Envoy config. (incfly's first wording, diemtvu@ to confirm/polish)
1. **Removed** 
1. **Updated**

**Others**:
1. **Added** 
1. **Removed** daily builds of Istio, previously published as gcr.io/istio-release:master-latest-daily. These are now published for each commit. TODO(howardjohn) quick istio.io doc and link to it on where builds can be found.
1. **Updated**
