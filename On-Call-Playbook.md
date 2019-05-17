
Every week, one Istio developer is on-call and is responsible for maintaining the Istio build process and
for helping out users and other developers. The on-call person should prioritize on-call duties on top of their daily work.

- [Schedule](#schedule)
- [Prerequisites](#prerequisites)
- [Responsibilities](#responsibilities)
    - [First Day](#first-day)
    - [Every Day](#every-day)
        - [Check Repo Health](#check-repo-health)
        - [Triage Incoming Issues](#triage-incoming-issues)
        - [Help PRs be merged](#help-prs-be-merged)
        - [Monitor Communications](#monitor-communications)
        - [Improve Istio and Learn](#improve-istio-and-learn)
    - [On Friday](#on-friday)
    - [On Tuesday](#on-tuesday)
- [Instructions for temporarily disabling required tests in GitHub](#instructions-for-temporarily-disabling-required-tests-in-github)

## Schedule

The [on-call schedule](https://docs.google.com/spreadsheets/d/1FaHwPpad3F3hva2suJweNeTnocjKtLnbgLkyMRPzgUY/edit#gid=1475801904) tracks who is on-call.

On-call duty starts on Tuesday at noon PST (20:00 UTC), ends the following week on Tuesday at noon PST (20:00 UTC), and is performed during regular working hours for your time zone.

## Prerequisites

* Follow the [Istio dev guide](https://github.com/istio/istio/wiki/Dev-Guide) to set up your environment
* Join [discuss.istio.io](https://discuss.istio.io/)
* Join [istio-on-call@](https://groups.google.com/forum/#!forum/istio-oncall) Google group.
* Join the `oncall` Slack channel
* Enable [ZenHub](https://github.com/marketplace/zenhub) on GitHub to access ZenHub UIs.

## Responsibilities

### First Day
* Check the schedule sheet to make sure the next on call is defined. If not defined, create new on-call entries:
  * Copy-paste entries from a previous rotation loop. Ensure names in the rotation are unique.
  * Add a comment to the spreadsheet, and cc everyone on the rotation loop (i.e. write ```+<user>@<email>```) so that they can be notified of the schedule.

### Every Day

#### Check Repo Health
* **This is your most important job**.
* Familiarize yourself with the current open issues affecting automated tests: https://github.com/istio/istio/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3A%22kind%2Ftest+failure%22+.
* Monitor the dashboard and triage failures: http://k8s-testgrid.appspot.com/istio#Summary.
* If there are new test failures, open a GitHub issue.
  * **Mark it as P0**.
  * Label them with kind/test-failure.
  * Add appropriate area label (i.e. area/config, area/networking etc.).
  * Assign them either directly to an engineer or to the area lead. **Test Failure Bugs Must Be Assigned to Someone**.
  * Add a link to the failed test log to the bug. [Example](https://github.com/istio/istio/issues/13895)
* If the failure is blocking checkins (i.e. required gate, consistent failure etc.), feel free to rollback offending changes.
* **Nag people** that have kind/test-failure issues assigned. These are flakes or test failures that needs to be investigated. **These issues affect everyone's productivity!**
* If issue owners are not responsive, **escalate**. Notify Test WorkGroup leads, or Technical Oversight Committee Members.
* **Pay extra attention to non-required jobs**. Most developers will not pay attention to failing non-required jobs. 
* Monitor daily build status: https://prow.istio.io/?author=istio-release-robot.

#### Triage Incoming Issues
* As the on-call, it is your responsibility to do a first-line triage of issues.
* Go to [Istio ZenHub Panel](https://github.com/istio/istio#workspaces/istio-58d18fe71b06cdd27338c362/board?notFullScreen=false&repos=74175805&showPRs=false&showClosed=false&showPipelineDescriptions=false)
* Scroll down to the end of the "New Issues List" and start triaging new issues, from bottom to top.
* At a minimum, assign area labels to issues, based on the potential problem area.
  * For example, if the issue seems to be about validation web-hook or Galley, then area/config should be applied.
* If the assignee of the bug is obvious (e.g. a failing test that was recently added by a particular author) then assign the issue directly. Otherwise leave assignee field empty (or unchanged if the assignee is already set).
* For non-urgent issues, **Leave the milestone and priority empty**. This allows the workgroup leads to do the next level of triage.
* If the issue is obviously urgent (i.e. a customer production outage), set its priority as P0 and assign it to the corresponding area lead or the appropriate assignee.
  * Don't wait for people to respond to the bug. Reach out to the assignees/leads directly through Slack.

#### Help PRs be merged
  * View the [Tide Page](http://prow.istio.io/tide) to see what current pull-request is queued for merging in Tide.
  * You can also see the Prow test status for batched PRs: [http://prow.istio.io/?repo=istio%2Fistio&type=batch](http://prow.istio.io/?repo=istio%2Fistio&type=batch).
  * Merge PRs that fail tests with known failures, but document the failure with link to the known issue: "Failure in e2e-... test is due to unrelated issue #"

#### Monitor Communications
* Slack: monitor #oncall channel; Update the topic of the channel, so that everyone can see who is on-call.
* Istio-users mailing list: monitor, and reply or dispatch to the subject matter experts or to the leads.

#### Improve Istio and Learn
* Work with the subject matter experts and contribute to the ops guide on [istio.io](https://istio.io/help/ops).
* If you find something lacking in the on-call process, create a PR to update this document, send it to the [leads of the Test & Release working group](https://github.com/istio/community/blob/master/WORKING-GROUPS.md#test-and-release).


### On Friday
* Notify the next on-call. Give them a heads-up.

### On Tuesday (your last day as on-call)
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
