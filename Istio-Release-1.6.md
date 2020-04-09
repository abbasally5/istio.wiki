## Timeline

All dates are tentative

* Branch Cut/Feature Freeze: April 24th, 2020
* Community Test Day #1: April 29, 2020
* Code Freeze: May 13, 2020
* Release Date: May 19, 2020


## Release Managers

* Iris: irisdingbj
* Brian Avery: brian-avery
* Jacob Delgado: jacob-delgado

## Release Notes Draft
1.6
Release Notes Draft: https://docs.google.com/document/d/1smIYqaRA4MXhmRKYLgwr74rxPgOk1UP9ppiFHa6Q4d0/edit
Upgrade Notes Draft: https://docs.google.com/document/d/1F4Yc3AnwRB_1n87vz2IR_jnQp4QB6dTpeBt6pCEBrnc/edit

For any new, user facing changes targeting Istio 1.6, please add a note below. Examples can be found from the previous release: https://istio.io/news/2019/announcing-1.3/#release-notes. Please format entries following the  [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

**Traffic Management**:

**Security**:

**Telemetry**:

**Policy**:

**Configuration Management**:

**Installation & Upgrades**:

**Istioctl and Kubectl**:

**Others**:

(name is who to reach out to for more info, not necessarily the creator)

* howardjohn: experimental support for k8s service apis
* howardjohn: new Ingress changes
* howardjohn: removal of citadel/injector/galley...
* security: removal of alpha api
* howardjohn: removal of legacy helm charts
* costinm: helm3/kustomize support
* howardjohn: grafana dashboard publishing
* howardjohn: prometheus annotation scraping
* howardjohn: remove nodeagent, injector, kubectl, images ...
* howardjohn: removed most flags from pilot-agent
* howardjohn: Fixed https://github.com/istio/istio/issues/16458, allowing all external traffic
* howardjohn: appProtocol for Service
* howardjohn: istioctl does not create namespace
* howardjohn: new dashboards for Istiod
* howardjohn: workloadentry
* howardjohn: legacy istio-pilot service remove, as is port 15011
* howardjohn: remove builtin Sidecar/Gateway/VS
* howardjohn: merge iptables binary into istio-agent
* howardjohn: SDS for mixer
* howardjohn: clean up extranerous listeners and filter chains
* howardjohn: update zipkin
* howadjohn: added preview profile

## How do I get my changes into the release?

On TODO, the `release-1.6` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.6` label to the PR.

A PR on the release branch will only be approved if:
* The change is already on `master`.
  * exception: if a change only applies to the release branch, and should not go to `master`, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.6.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to `master` until after the 1.6.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io).
