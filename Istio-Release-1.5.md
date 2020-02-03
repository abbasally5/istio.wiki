
## Timeline

All dates are tentative

* **January 24th** Code freeze
* **February 11th** Community Testing Day 1
* **February 18th** Community Testing Day 2
* **March 5th** 1.5.0 release date

## Release Managers

* Francois Pesce @fpesce
* Mariam John @johnma14
* Daniel Grimm @dgn 

## Release Notes Draft

Available to the community [here](https://docs.google.com/document/d/1y4dyA9f8RYIb0Y5oIlMXZdSkVNOkeGqViVR3MuUN72E/edit#heading=h.f0nxq031a6xb)

For any new, user facing changes targeting Istio 1.5, please add a note below. Examples can be found from the previous release: https://istio.io/news/2019/announcing-1.3/#release-notes

**Traffic Management**:

* Added support for configuring locality load balancing settings in Destination Rule (https://github.com/istio/istio/pull/18406)
* Enable protocol sniffing on inbound traffic by default (https://github.com/istio/istio/pull/18666)
* Enhance Pilot to send only partial XDS updates when config changes (https://github.com/istio/istio/pull/18354)
* Enhance Envoy readiness probe (TODO Rama Chavali) 
* Optimize EDS pushes (https://github.com/istio/istio/pull/18412)
* Virtual Service, Destination Rule, Gateway, Sidecar and Service Entry APIs now support the v1beta1 version (https://github.com/istio/api/pull/1232)

**Security**:

**Telemetry**:

**Policy**:

**Configuration Management**:

**Installation & Upgrades**:

**Istioctl and Kubectl**:

**Others**:
* Use golang implementation for istio-iptables instead of bash script (https://github.com/istio/istio/pull/18962)
* Return an error upon fail to obtain pod info (https://github.com/istio/cni/pull/223) 

## How do I get my changes into the release?

On January 21st, the `release-1.5` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.5` label to the PR.

A PR on the release branch will only be approved if:
* The change is already on `master`.
  * exception: if a change only applies to the release branch, and should not go to `master`, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.5.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to `master` until after the 1.5.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io).
