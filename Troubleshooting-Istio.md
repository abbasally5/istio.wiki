# Troubleshooting Istio

# Sidecar Injection

If your pods are failing to start, look into the `MutatingAdmissionWebhook` `istio-sidecar-injector`. When a pod is created, the Kubernetes api-server will call the sidecar injector service. Errors during injection, or failure to connect to the service, can result in pods not being created.

## Collecting Information

The replica set will generally contain any error messages. Gather this information with `kubectl describe replicaset REPLICA_SET > replicaset.txt`.

To get logs from the sidecar injector, run: `kubectl logs -n istio-system -l istio=sidecar-injector --tail=100000000 > injector.log`.

To get the injection template: `kubectl -n istio-system get configmap istio-sidecar-injector -o jsonpath={.data.config} > template.yaml`

# Pilot

## Collecting information

To capture logs: `kubectl logs -n istio-system -l istio=pilot --tail=100000000 -c discovery > pilot.log`.

To capture mesh config: `kubectl get configmap -n istio-system -o jsonpath={.data.mesh} istio > meshconfig.yaml`

To capture a proxy config dump from Pilot's perspective: `kubectl exec PILOT_POD -- curl 'localhost:8080/debug/config_dump?proxyID=POD_NAME.POD_NAMESPACE'`,

[Capture a snapshot](https://grafana.com/docs/reference/sharing/#publish-snapshots) of the Pilot dashboard. Prefer this to a screenshot if possible, as it allows zooming, etc.

## Performance Issues

If you are experiencing performance issues with Pilot, such as excessive CPU or memory usage, memory leaks, etc, it is helpful to capture profiles. Please see [this page](https://github.com/istio/istio/wiki/Analyzing-Istio-Performance) for help. 

## Common Issues

* `Configuration not synced: first push for [...] not received` in Pilot logs. This indicates Pilot did not recieve configuration from Galley. This can occur if Galley is not healthy or if the CRD is missing from the cluster.

# Sidecar/Gateway problems

## Collecting Information

To get configuration and stats from a proxy (gateway or sidecar):

* Stats: `kubectl exec $POD -c istio-proxy -- curl 'localhost:15000/stats' > stats`
* Config Dump: `kubectl exec $POD -c istio-proxy -- curl 'localhost:15000/config_dump' > config_dump.json`
* Clusters Dump: `kubectl exec $POD -c istio-proxy -- curl 'localhost:15000/clusters' > clusters`
* Logs: `kubectl logs $POD -c istio-proxy > proxy.log`

To enable debug logging, which may be useful if the default log does not provide enough information:

* `kubectl exec $POD -c istio-proxy -- curl -X POST 'localhost:15000/logging?level=debug'`

To enable access logging, which may be useful to debug traffic, see [here](https://istio.io/docs/tasks/observability/logs/access-log/). More info about access log format can be found in [Envoy docs](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log#command-operators).

## Performance Issues

See [Analyzing Istio Performance](https://github.com/istio/istio/wiki/Analyzing-Istio-Performance)

## Common Issues

* `gRPC config stream closed: 13` in proxy logs, every 30 minutes. This error message is expected, as the connection to Pilot is intentionally closed every 30 minutes.
* `gRPC config stream closed: 14` in proxy logs. If this occurs repeatedly it may indicate problems connecting to Pilot. However, a single occurance of this is typical when Envoy is starting or restarting.