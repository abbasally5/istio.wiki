This release note describes what’s different between Istio 1.3.3 and Istio 1.3.4.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Installation**

* **Fixed** an issue with Istio CNI has a config file access race condition with networking CNI during cluster restart ([Issue 14327](https://github.com/istio/istio/issues/14327))

**Traffic Management**

**Security**

* **Fixed** an issue with Helm upgrades not updating global mTLS policy on changes. ([Issue 16170](https://github.com/istio/istio/issues/16170))
* **Fixed** an issue with Citadel agent not reloading and pushing TLS key/certificate when ingress secret is updated. ([Issue 17409](https://github.com/istio/istio/issues/17409))

**Telemetry**

**Policy**

**Configuration Management**
* **Fixed** an issue with Galley pods being periodically garbage collected and deleted because of a misconfigured validatingwebhookconfiguration. ([Issue 16181](https://github.com/istio/istio/issues/16818))

**istioctl**

**Installation & Upgrades**

**Other**