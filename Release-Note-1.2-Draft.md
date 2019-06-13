We’re proud to release Istio 1.2!

We’ve spent the last 3 months making some significant improvements to the overall product, with fixes and features from Google, IBM, VMware, Huawei, RedHat, Cisco, SAP, Salesforce, Pivotal, SUSE, Datadog and LightStep (TODO: double check the list), to name a few. Special thanks to all of our end-users for providing feedback, feature requests, and testing the release candidates at various scales.

These release notes describe what’s different between Istio 1.1.8 and Istio 1.2.

**Incompatible changes from 1.1**:

Please fill in.

**Upgrades**:

Please fill in.

**Installation**:

Please fill in.

**Istioctl and Kubectl**:

1. **Graduated** verify-install out of experimental.  verify-install now also checks if a given Kubernetes environment meets Istio prerequisites.
1. **Added** auto-completion support to istioctl.
1. **Added** experimental dashboard to istioctl, making it easy to open the web UI of your Istio add-ons.

**Traffic Management**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** a performance bug in Galley, yielding a 1% reduction in CPU consumption.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.

1. **Introduced** traffic.sidecar.istio.io/includeInboundPorts annotation so service owners do not have to declare containerPort in the deployment yaml.

**Security**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.

**Telemetry**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.

**Policy**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.

**Configuration Management**:

Please fill in.  Start every release note with a bolded verb in the past tense. Follow the verb immediately with the component or feature impacted.  Best practice, include why the action was needed or its impact.  Example:
1. **Added** mTLS support for egress gateways to enable secure control of egress traffic.
1. **Fixed** performance bug in Galley reducing CPU consumption by 1%.
1. **Removed** deprecated fields of the networking API.
1. **Improved** sidecar performance to reduce memory requirements.