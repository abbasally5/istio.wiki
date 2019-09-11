## Istio 1.3 Experimental Mixerless http telemetry.

As part of the ongoing MixerV2 effort to move Mixer like processing to the proxy as Envoy filters, we are releasing experimental support for standard prometheus telemetry. 

It is a drop in replacement for the http metrics currently emitted by Mixer, namely:
`istio_requests_total`, `istio_request_duration_*` and `istio_request_size`

## How to enable

1. Disable `istio-telemetry`
   * `helm template install/kubernetes/helm/istio --name istio --namespace istio-system --set mixer.telemetry.enabled=false  --set mixer.policy.enabled=false`
   * Or by commenting out `mixerCheckServer` and `mixerReportServer` from mesh config.

2. Enable metadata exchange filter
      `kubectl -n istio-system apply -f https://raw.githubusercontent.com/istio/proxy/master/extensions/stats/testdata/istio/metadata-exchange_filter.yaml`

3. Enable stats filter
   `kubectl -n istio-system apply -f https://raw.githubusercontent.com/istio/proxy/master/extensions/stats/testdata/istio/stats_filter.yaml`

4. Visit Grafana "Istio Mesh" dashboard, it will display the same information as before. 

### Differences
`istio_request_duration_` metric uses more granular buckets inside the proxy. This results in lower latency measurements in the histograms than before. The new metric is called `istio_request_duration_milliseconds`. The Grafana dashboard is updated to account for the new metric. 

## Performance impact
1. istio-telemetry deployment can be switched off saving 0.5 vCPU per 1000 rps of mesh traffic. This halves the CPU consumed by Istio while collecting Istio standard metrics. 
2. The new filters use 10% less CPU on istio-proxy than the original Mixer filter.
3. The P90 latency @1000 rps now adds `5ms` over the plain proxy. The goal is to reduce it to half.

## Limitations in 1.3
1. No TCP metrics.

## Details
1. The preview version uses the WASM sandbox API, but *does not* run inside a WASM VM. It is natively compiled in Envoy using `NullVM`.
2. In later release we will enable running filters in the V8 WASM VM. 
3. We have many planned optimization.
4. At present The filters are configured using the Istio Envoy Filter API, in 1.4 we will introduce new ways of configuring extensions.