We’re proud to release Istio 1.2!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from Google, IBM, VMware, Huawei, RedHat, Cisco, SAP, Salesforce, Pivotal, SUSE, Datadog and LightStep (TODO: double check the list), to name a few. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

These release notes describe what’s different between Istio 1.1.8 and Istio 1.2.

**Incompatible changes from 1.1**:

**Upgrades**:

**Installation**:

**Istioctl and Kubectl**:
- verify-install has graduated out of experimental.  It also checks if a given Kubernetes environment meets Istio prerequisites.
- istioctl auto completion.

**Traffic Management**:

- traffic.sidecar.istio.io/includeInboundPorts annotation is introduced to eliminate the need for service owner to declare containerPort in the deployment yaml.

**Security**:

**Telemetry**:

**Policy**:

**Configuration Management**:
