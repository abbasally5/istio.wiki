# Release Note 1.4 Draft

## Instructions

For any new, user facing changes targeting Istio 1.4, please add a note below before 10/30. Examples can be found from the previous release: https://istio.io/news/2019/announcing-1.3/#release-notes

## Draft

**Traffic Management**:

1. **Added** support for fractional mirroring of requests.
1. **Removed** 
1. **Updated** TODO(rshriram, hzxuzhonghu, howardjohn): TCP headless service stuff
1. **Updated** HTTP services on port 443 are no longer allowed, to prevent conflicts with external HTTPS services (https://github.com/istio/istio/issues/16458)
1. **Updated** pilot-agent to exit when Envoy exits. This allows Kubernetes to handle restarts and improve visibility into issues.
1. **Updated** Pilot to skip sending redundant config to Envoy when no changes are required.
1. **Update** regex library to use RE2 syntax, instead of std::regex. See https://github.com/istio/istio.io/issues/5154 for details (TODO replace with upgrade notice link)

**Security**:

1. **Added** the new Authorization Policy that deprecates the RBAC policy for access control in Istio.
1. **Added** Support Citadel to periodically check and rotate expiry root certificate when Citadel is running in self-sign CA mode.
1. **Added** An experimental auto mTLS feature to automatically enable client sidecar send mutual TLS traffic without requiring Destination Rule. TODO(?): some istoi.io docs for more explanation?
1. **Added** Istio DNS certificate management.
1. **Added** Secure webhook management.
1. **Added** a helm variable (pilot.jwksResolverExtraRootCA) that allows to specify trusted Root certificates for resolving JWKS files (https://github.com/istio/istio/issues/15086)
1. **Added** Trust domain migration for authorization policy. TODO(pitlv2109): Add a task to istio.io
1. **Removed** 
1. **Updated**

**Telemetry**:

1. **Added** TODO(dougreid): new metric for proxy version
1. **Removed** 
1. **Added** Added support for configuring stat patterns for the stats emitted by Envoy. Please see [here](https://preliminary.istio.io/docs/reference/config/istio.mesh.v1alpha1/#MeshConfig) for more about the supported patterns.
1. **Updated** The Http Connection Manager stats emitted by Envoy are now prefixed with traffic direction so that we can easily identify their purpose. All inbound stats are prefixed with *inbound_* and outbound stats are prefixed with *outbound_*.

**Policy**:

1. **Added** 
1. **Fixed**
1. **Removed**

**Configuration Management**:

1. **Added** Many additional validation messages to `istioctl experimental analyze`. Please see [Here](https://preliminary.istio.io/docs/ops/diagnostic-tools/istioctl-analyze/) for more about this tool.
1. **Added** experimental support for validation messages to appear in Istio resource status fields. See [here](https://preliminary.istio.io/docs/ops/diagnostic-tools/istioctl-analyze/#enabling-validation-messages-for-resource-status) for more details. 
1. **Added** OpenAPIv3 schema validation to CRDs in Kubernetes. Please see the [Upgrade Notes](https://preliminary.istio.io/news/2019/announcing-1.4/upgrade-notes/) for details.
1. **Removed** 
1. **Updated**

**Installation & Upgrades**:

1. **Added** assortment of Operator improvements TODO(ostromart)
1. **Removed** the `proxy_init` docker image. Instead, the istio-init and istio-proxy containers share the same `proxyv2` image.
1. **Updated** the base image to Ubunutu 18.04.

**Istioctl and Kubectl**:

1. **Added** TODO(waret87) istioctl proxy-config log subcommand
1. **Added** experimental `istioctl experimental multicluster` commands to help manage Istio control plane across multiple clusters.
1. **Added** `istioctl experimental post-install webhook` command to securely manage webhooks.
1. **Enhanced** TODO(diemtvu) istioctl authn tls-check now is able to resolve which policy impact the Envoy config. (incfly's first wording, diemtvu@ to confirm/polish)
1. **Enhanced** `istioctl version` command to include information about proxy versions.
1. **Added** experimental wait command, which blocks until an istio resource change has been delivered to all sidecars
1. **Removed** 
1. **Updated**

**Others**:
1. **Added** 
1. **Removed** daily builds of Istio, previously published as gcr.io/istio-release:master-latest-daily. These are now published for [each commit](https://github.com/istio/istio/wiki/Dev%20Builds).
1. **Updated**
