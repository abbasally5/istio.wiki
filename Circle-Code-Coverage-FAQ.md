# How does it work?
The job runs all tests under [`istio.io/istio`](https://github.com/istio/istio/) twice, except those that are blacklisted in [`codecov.skip`](https://github.com/istio/istio/blob/master/codecov.skip). In the first pass, the tests are run at the PR head. In the second run the tests are run at the PR base (determined using an github API). A [go test](https://github.com/istio/istio/tree/master/tests/codecov) then compares the delta in these coverage results, and fails if any file coverage is dropped beyond the pre-configured [`codecov.threshold`](https://github.com/istio/istio/blob/master/codecov.threshold), which defines the default istio-wide threshold, and per package/file override. 

# What signals does it give me?
In addition to the codecov job status (pass/fa# il), the job now produces useful files in `go/out/codecov/` as artifacts.  The files generated from tests at PR head can be found at `go/out/codecov/pr` , and the files generated at the PR base can be found at `go/out/codecov/baseline`. The `codecov.skip` and `codecov.threshold` used by the job are also conveniently stored in `go/out/codecov/` for reference. See the following example:
![](https://raw.githubusercontent.com/hklai/istio/istio_wiki/wiki/codecov_artifacts.png)

In particular, go/out/codecov/pr/coverage.html and go/out/codecov/baseline/coverage.html show you graphical coverage views of every tracked files. Example:
![](https://raw.githubusercontent.com/hklai/istio/istio_wiki/wiki/codecov_html.png)

# What happens if the codecov job fails in my PR? 
Look at the test log. If you see something like the following, coverage is dropped unexpectedly.
~~~~
--- FAIL: TestCheckCoverage (5.74s)
       main_test.go:200: Coverage dropped:
              istio.io/istio/pilot/pkg/model/push_context.go:-6.400000% (80.600000% to 74.200000%)
~~~~

The best action is to add more tests to restore the coverage. If the drop is due to running tests in non production packages, you can skip it by updating [`codecov.skip`](https://github.com/istio/istio/blob/master/codecov.skip). And if you believe the drop is expected, or if the failure is due to flaky coverage (see known issues below), you can update [`codecov.threshold`](https://github.com/istio/istio/blob/master/codecov.threshold) to relax tolerate of the file or package. Both these files are in the root directory on purpose, and changing them requires top level approval.

The codecov job also fails if any of the tests fails. Please check the other circle test job and make sure your PR has not broken any test.

# Known Issues

