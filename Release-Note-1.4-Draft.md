# Release Note 1.4 Draft

## Instructions

For any new, user facing changes targeting Istio 1.4, please add a note below before 10/30. Examples can be found from the previous release: https://istio.io/news/2019/announcing-1.3/#release-notes

## Draft

**Traffic Management**:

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

**Policy**:

**Configuration Management**:


**Installation & Upgrades**:

1. **Added** assortment of Operator improvements TODO(ostromart)
1. **Removed** the `proxy_init` docker image. Instead, the istio-init and istio-proxy containers share the same `proxyv2` image.
1. **Updated** the base image to Ubunutu 18.04.

**Istioctl and Kubectl**:

1. **Added** TODO(waret87) istioctl proxy-config log subcommand
1. **Enhanced** TODO(diemtvu) istioctl authn tls-check now is able to resolve which policy impact the Envoy config. (incfly's first wording, diemtvu@ to confirm/polish)


**Others**: