This Wiki page is here to accumulate release notes for Istio 1.1. Please add significant things in here that we want to communicate to our users.

## Security

* We support Kubernetes HTTP readiness/liveness probers when mTLS is turned on.

## Policy and Telemetry

_in no particular order_

* Policy **off** by default for new installs
* Significant reduction in default collection of Envoy-generated statistics (configurable via annotations)
* Route directive support (more details needed here)
* Out-of-process adapter support (more details needed here)
* Improved add-on security features
* Improved tracing support
   * 128-bit trace ids
   * enhanced deployment options for jaeger/zipkin
   * added support for lightstep
   * enabled full disablement of tracing for Mixer-backed services
   * added policy decision-aware tracing to istio-policy
* Numerous performance, scalability, and functional improvements, including:
   * Added load-shedding functionality to Mixer workloads
   * Updates to client libraries to address identified performance bottlenecks
* Added new out-of-the-box metrics for tracking TCP connections

