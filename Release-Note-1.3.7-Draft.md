This release note describes what’s different between Istio 1.3.6 and Istio 1.3.7.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Bug fixes**

* **Fixed** root certificate rotation in Citadel to reuse values from the expiring root certificate into the new root certificate ([Issue 19644](https://github.com/istio/istio/issues/19644)).
* **Fixed** telemetry to ignore forwarded attributes at the gateway.
* **Fixed** sidecar injection into pods with containers that export no port ([Issue 18594](https://github.com/istio/istio/issues/18594)).
* **Added** telemetry support for pod names containing periods ([Issue 19015](https://github.com/istio/istio/issues/19015)).
* **Added** support for generating `PKCS#8` private keys in Citadel agent ([Issue 19948](https://github.com/istio/istio/issues/19948)).

**Improvements**

* **Improved** injection template to fully specify `securityContext`, allowing `PodSecurityPolicies` to properly validate injected deployments ([Issue 17318](https://github.com/istio/istio/issues/17318)).
* **Added** support for setting the `lifecycle` for proxy containers.
* **Added** support for setting the Mesh UID in the Stackdriver Mixer adapter ([Issue 17952](https://github.com/istio/istio/issues/17952)).