Istio components written in Go take advantage of a common set of packages that delivers
key functionality. Using these packages ensures consistency across our components, and
in many cases help document our product better. 

The common packages are located in the [istio/pkg](https://github.com/istio/pkg) repo.
Some packages are required and must be used by all components that part of the Istio
product, others are utility libraries.

The set of required packages includes:

- [annotations](https://godoc.org/istio.io/pkg/annotations). Record Kubernetes annotations used by your component, which is
then incorporated in your component's documentation.

- [collateral](https://godoc.org/istio.io/pkg/collateral). Handles the automated creation of reference
documentation for individual components. It collects information coming from Cobra, from the annotation
package, the log package, and the env package to produces documentation suitable for inclusion on our
consumer [istio.io](https://istio.io).

- [ctrlz](https://godoc.org/istio.io/pkg/ctrlz). Provides Istio's generic introspection facility. This makes it
possible for users to directly  connect to individual component running instances and poke around. You can
augment what Ctrl-Z displays by adding component-specific information topics.

- [env](https://godoc.org/istio.io/pkg/env). Records the environment variables used by your component, which is
then incorporated in your component's documentation.

- [log](https://godoc.org/istio.io/pkg/log). The logging library used by all Istio components, built as a layer on top
of the [Zap](https://godoc.org/go.uber.org/zap) logger.

- [version](https://godoc.org/istio.io/pkg/version). Standard way for Istio components to track and report their version.

In addition to the above, all Istio components are expected to parse command-line options using the [Cobra](https://godoc.org/github.com/spf13/cobra) package.
This is required since we have full end-to-end integration for Cobra in our documentation pipeline.

The set of utility packages we have includes:

- [appsignals](https://godoc.org/istio.io/pkg/appsignals). Integration with OS signals. 

- [attribute](https://godoc.org/istio.io/pkg/attribute). Support for manipulating attributes.

- [cache](https://godoc.org/istio.io/pkg/cache). A high-performance in-memory cache.

- [filewatcher](https://godoc.org/istio.io/pkg/filewatcher). Watches files for modifications.

- [pool](https://godoc.org/istio.io/pkg/pool). Highly efficient object pooling.

- [probe](https://godoc.org/istio.io/pkg/probe). Canonical implementation of health probes.

- [timedfn](https://godoc.org/istio.io/pkg/timedfn). Utility function to execute code with a timeout.
