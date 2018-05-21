Prow is not only one of the system for continuous integration, it is also a tool to improve developers productivity. Prow was developed by the [Kubernetes community](https://github.com/kubernetes/test-infra/tree/master/prow) and is deployed in Google Container Engine, but could be deployed in any kubernetes cluster.

Prow runs pre-submit, post-submit and periodic jobs, but also comes with a set of productivity tools:
* Tide: Will automatically merge PR
* Assign: Use /assign to assign your PR
* Blunderbuss: Automatically assign 2 reviewers to a new PR based on history and OWNERS files.
* lgtm / approve: Adds lgtm / approve labels based on OWNERS file
* hold: Hold a PR such that it is not merged
* branch-protection: Update github branch protection based on configuration and prow jobs config.

Prow is available at https://prow.istio.io and more details about the plugins can be found on [Prow Command Help section](https://prow.istio.io/command-help?repo=istio%2Fistio).

## Prow Configuration

There are 2 main configurations:
* [config.yaml](https://github.com/istio/test-infra/blob/master/prow/config.yaml): Define jobs, general settings
* [plugins.yaml](https://github.com/istio/test-infra/blob/master/prow/plugins.yaml): Plugins configuration

All deployment information is stored [here](https://github.com/istio/test-infra/tree/master/prow/cluster)

Prow configuration can be updated via PR on istio/test-infra. Once the PR is merged, Prow will update its configuration.

### Tide (Merge Bot)

Tide con

