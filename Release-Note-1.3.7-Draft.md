This release note describes what’s different between Istio 1.3.6 and Istio 1.3.7.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Installation**

* **Added** support for setting the lifecycle for proxy containers.

**Traffic Management**

**Security**

* **Fixed** root certificate rotation in Citadel to reuse values from the expiring root certificate into the new root certificate. ([Issue 19644](https://github.com/istio/istio/issues/19644))
* **Fixed** `securityContext` of injected containers to support automatic injection when restrictive `PodSecurityPolicies` are used. ([Issue 17318](https://github.com/istio/istio/issues/17318))
* **Added** support of generating `PKCS#8` private key at Citadel agent. ([Issue 19948](https://github.com/istio/istio/issues/19948))

**Telemetry**

**Policy**
* **Fixed** back port the fix to ignore forwarded attributes at the gateway ([PR 17692](https://github.com/istio/istio/pull/17692)). 

**Configuration Management**

**istioctl**

**Installation & Upgrades**

**Other**