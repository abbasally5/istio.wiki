
## Who
Every week, one Istio developer is on-call and is responsible for maintaining the Istio build process and
for helping out users and other developers. The on-call person should prioritize on-call duties on top of their daily work.

## Schedule
The on-call schedule can be found [here](https://docs.google.com/spreadsheets/d/1FaHwPpad3F3hva2suJweNeTnocjKtLnbgLkyMRPzgUY/edit#gid=1475801904).

On-call duty starts on Tuesday at noon PST your time zone, ends the following week on Tuesday at noon PST your time zone,
and is performed during regular working hours for your time zone.

## Prerequisites
* Follow the [Istio dev guide](https://github.com/istio/istio/wiki/Dev-Guide) to set up your environment
* Join google group [istio-users](https://groups.google.com/forum/#!forum/istio-users)
* Join google groups [istio-on-call](https://groups.google.com/forum/#!forum/istio-oncall)
* Join the `oncall` Slack channel
* Join the github on-call team at https://github.com/orgs/istio/teams/oncall.

## Responsibilities

**First Day**
* Check the schedule sheet to make sure the next on call is defined. If not defined, create new on-call entries:
  * Copy-paste entries from a previous rotation loop. Ensure names in the rotation are unique.
  * Add a comment to the spreadsheet, and cc everyone on the rotation loop (i.e. write ```+<user>@<email>```) so that they can be notified of the schedule.

**Every Day**
* Check repo health:
  * Familiarize yourself with the current open issues affecting automated tests: https://github.com/istio/istio/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3A%22kind%2Ftest+failure%22+.
  * Monitor the dashboard and triage failures: http://k8s-testgrid.appspot.com/istio#Summary.
    * If there are new failures, open issues and label them with kind/test-failure, with the appropriate area label, with "prow" or "circleci" label, and assign them either directly to an engineer or to the area lead. The issue must contain a link to the failed test log. Add a comment in GitHub cc-ing the assignees and explaining this must be fixed or reverted with highest priority. Nag people when needed.
    * **Pay extra attention to non-required jobs**. Most developers will not pay attention to failing non-required jobs. 
      * Race test: http://k8s-testgrid.appspot.com/istio-presubmits#circleci-racetest
      * Code coverage
  * Monitor daily build status: https://prow.istio.io/?author=istio-release-robot.
  * Help PRs be merged
    * View the [Submit-Queue](http://35.197.104.17:8080/#/queue) to see what current pull-request is queued for merging and [Submit Queue Info](http://35.197.104.17:8080/#/info) for details on prioritizing test-failure fixes
    * Merge PRs that fail tests with known failures, but document the failure with link to the known issue: "Failure in e2e-... test is due to unrelated issue #"
* Monitor communications:
  * Slack: monitor #oncall channel; Update the topic of the channel, so that everyone can see who is on-call.
  * Istio-users mailing list: monitor, and reply or dispatch to the subject matter experts or to the leads.
* Help with creating the release when needed.
* Use this on-call time to improve and learn.
  * Work with the subject matter experts and contribute to the troubleshooting guides on [istio.io](https://istio.io/help/troubleshooting.html).
  * If you find something lacking in the on-call process, create a PR to update this document, send it to the [leads of the Test & Release working group](https://github.com/istio/community/blob/master/WORKING-GROUPS.md#test-and-release).

**On Friday**
 * Notify the next on-call. Give them a heads-up.

**On Tuesday (your last day as on-call)**
  * Handoff to next on-call and send a summary to istio-oncall and istio-dev. Include brief summary of on-going issues. Make the next on-call's life easier.
  * Update the slack on-call channel topic with the user id of the next on-call.


## Instructions for temporarily disabling required tests in GitHub

You must update the list of required checks by creating a PR on test-infra like [so](https://github.com/istio/test-infra/pull/865/commits/8444bad5b84ef6c2fb603dd2b41dec06aeb4c6ff). More information [here](https://github.com/istio/istio/wiki/Working-with-Prow)

If Tide and Merge bot does not work, please follow this

Note: You need admin permissions in Github to do this.

If Prow/CircleCI is impacted by test failures affecting multiple PRs, or there are some test/infrastructure issues,
you can disable that tests temporarily, but only after filing a kind/test-failure issue.
This would make these tests as "not mandatory" to pass before a PR is merged.

In istio/istio repo:
* Go to Settings
* Click branches (see settings-branches-master.png)
* Click on the Edit button next to master
* Scroll down to the section "Require status checks to pass before merging"
* Uncheck the affected tests.
