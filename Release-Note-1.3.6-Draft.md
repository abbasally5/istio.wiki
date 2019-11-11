This release note describes what’s different between Istio 1.3.5 and Istio 1.3.6.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Installation**

**Traffic Management**

* **Fixed** some example Envoy bug. ([Issue 17748](https://github.com/istio/istio/issues/17748))

**Security**

**Telemetry**

* **Improved** load-shedding options for Mixer. Support for a requests-per-second threshold for load-shedding enforcement was added, to allow operators to turn off load-shedding for Mixer in low traffic scenarios.
* **Fixed** an issue with `destination_service` label in HTTP related metrics incorrectly falling back to `request.host` which can cause metric cardinality explosion for ingress traffic. ([Issue 18818](https://github.com/istio/istio/issues/18818)).

**Policy**

* **Improved** load-shedding options for Mixer. Support for a requests-per-second threshold for load-shedding enforcement was added, to allow operators to turn off load-shedding for Mixer in low traffic scenarios.

**Configuration Management**

**istioctl**

**Installation & Upgrades**

**Other**