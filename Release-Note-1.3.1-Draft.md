This release note describes what’s different between Istio 1.3.0 and Istio 1.3.1.

Please format entries following the [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Installation**

**Traffic Management**

**Security**

**Telemetry**

* **Added** priorityClass for telemetry pod spec.
* **Added** annotation for datadog tracing that controls extra features in sidecars.
* **Fixed** an issue with handling invalid UTF-8 characters in the Stackdriver logging adapter.

**Policy**

**Configuration Management**

**istioctl**

* **Removed** time diff info in proxy-status command.

**Installation & Upgrades**

**Other**