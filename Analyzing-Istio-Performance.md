# Analyzing Istio Performance

## Control Plane

Most control plane components are instrumented with [pprof](https://golang.org/pkg/net/http/pprof/). This allows profiling of memory, CPU usage, etc.

To profile Pilot, follow these steps:

All of these steps assume Pilot is located at `localhost:8080`. For most situations, this can be achieved with `kubectl port-forward -n istio-system PILOT-POD 8080`.

More details about pprof can be found [here](https://jvns.ca/blog/2017/09/24/profiling-go-with-pprof/).

### Memory

To profile memory usage:

```
$ go tool pprof -http=:8888 localhost:8080/debug/pprof/heap
Fetching profile over HTTP from http://localhost:8080/debug/pprof/heap
Saved profile in /home/pprof/pprof.pilot-discovery.alloc_objects.alloc_space.inuse_objects.inuse_space.032.pb.gz
```

Running this will fetch a memory profile from Pilot, open up a web UI, and save the profile to a `gz` file.

On the web UI (`localhost:8888` in this example), you can view current memory and total allocated memory, in different formats. Generally the "Flame Graph" view is the easiest to understand.

### CPU

To profile CPU:

```
$ go tool pprof -http=:8888 localhost:8080/debug/pprof/profile
```

Note: whereas memory will capture a snapshot of current usage and all lifetime allocations, this will poll for 30s and capture CPU usage during this time.

### Goroutines

To debug a goroutine leak or deadlock, it can be useful to dump all active goroutines. This can be done with

```
curl 'http://localhost:8080/debug/pprof/goroutines?debug=2'
```

Note: output may be very large

## Data Plane

TODO