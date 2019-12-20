This release note describes what’s different between Istio 1.3.6 and Istio 1.3.7.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Installation**

* **Feature** support setting the lifecycle for proxy containers. ([Issue 19540](https://github.com/istio/istio/pull/19540))

**Traffic Management**

**Security**
* **Fixed** root certificate rotator in Citadel which is now passing values from an expiry root certificate into the new root certificate instead of passing values from configuration into new root certificate.

**Telemetry**

**Policy**

**Configuration Management**

**istioctl**

**Installation & Upgrades**

**Other**