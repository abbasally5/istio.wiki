Prow provides CI features as well as a set of tools to improve developers productivity. Prow was developed by the [Kubernetes community](https://github.com/kubernetes/test-infra/tree/master/prow) and is deployed in Google Container Engine, but could be deployed in any kubernetes cluster.

Prow runs pre-submit, post-submit and periodic jobs, but also comes with a set of productivity tools:
* Tide: Automatically merges PRs
* Assign: Use /assign to assign your PR
* Blunderbuss: Automatically assign 2 reviewers to a new PR based on history and OWNERS files.
* lgtm / approve: Adds lgtm / approve labels based on OWNERS file
* hold: Hold a PR such that it is not merged
* branch-protection: Update github branch protection based on configuration and prow jobs config.
* needs-rebase: Alert used that PR needs rebase

Prow is available at https://prow.istio.io and more details about the plugins can be found on [Prow Command Help section](https://prow.istio.io/command-help?repo=istio%2Fistio).

## Why do we have multiple CI systems ?
Circle CI is mostly used for local / hermetic testing. It is easy to use and is very well integrated with GitHub. Prow is deployed on Kubernetes and used for tests that requires bigger resources; we use Prow and [Boskos](https://github.com/istio/test-infra/tree/master/boskos) for environment provisioning.

As described above, Prow provides features to improve the contributor experiences. GitHub's permission model is very basic, and unless your have write access to a repo, there is not much you can do. Prow provides ways to get around this. Contributors can interact with PRs via comments (/assign owner to or /close PR or Issues, /approve or /lgtm a PR /retest failing tests). Finally the merge bot can merge a PR without the need for an admin.

## Prow Configuration

There are 2 main configurations:
* [config.yaml](https://github.com/istio/test-infra/blob/master/prow/config.yaml): Define jobs, general settings
* [plugins.yaml](https://github.com/istio/test-infra/blob/master/prow/plugins.yaml): Plugins configuration

All deployment information is stored [here](https://github.com/istio/test-infra/tree/master/prow/cluster).

Prow configuration can be updated via PR on istio/test-infra. Once the PR is merged, Prow will update its configuration.

## Branch Protection
Istio uses GitHub Branch Protection to control use of individual branches. Prow helps Org Admins manage this, by setting multiple repo/branch protections at once and keeping changes in git history. It enables contributors to  add or remove required checks and it enable all of us to be able to audit. 

Each update is done via PR. Everybody can create a PR, but only a certain set of people can approve them (as determined by the OWNERS file). All changes are stored within Git history.

In Branch Protection, prow jobs are protected by default and do not need to be specified. In order to make a prow job optional, just add ```optional: true``` to its job definition.

A daily cronjob will push branch protection changes to GitHub, meaning that manual changes in GitHub will be overridden.

More updated information about [branch-protection](https://github.com/kubernetes/test-infra/tree/master/prow/cmd/branchprotector).

## Tide (Merge Bot)
Tide will merge PRs that have been /lgtm and /approve. As long as required checks are passing, Tide will attempt to merge a PR. if a PR needs to be rebased, a comment will be added to the PR to alert the user. It does not prevent in any way admins to merge a PR, but enables contributors that do not have write access to the repo.

Tide configuration is stored in [config.yaml](https://github.com/istio/test-infra/blob/master/prow/config.yaml) in the ```tide:``` section. Tide works by querying GitHub for PRs (with existing or missing labels, GitHub approval, etc...) and attempting to merge them one by one (for a given branch) assuming tests are passing.

In Istio we store Github Branch Protection in Prow config, so Tide will use this information to understand if a PR can be merged or not.

More updated information about [tide](https://github.com/kubernetes/test-infra/tree/master/prow/cmd/tide).

Tide's status can be found on the [status page](https://prow.istio.io/tide).

## Boskos

Boskos is the system that manages resources for Prow. Occasionally, tests will fail with errors "failed to acquire resource from Boskos". This may happen when resources are fully utilized. Resource usage can be found on the [boskos dashboard](https://velodrome.istio.io/dashboard/db/boskos-dashboard?orgId=1).