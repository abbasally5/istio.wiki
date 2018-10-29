_This guide should take less than 30 minutes to follow._

Istio 1.1 introduces support for out-of-process attribute generating adapters (occasionally abbreviated as APAs). Attribute generating adapters implement templates of `ATTRIBUTE_GENERATOR` variety. Their purpose is to produce additional attributes as a pre-processing step prior to execution of `Check()` and `Report()` calls. In this guide, we implement a simple `mapper` attribute generating adapter, that supplies an extra attribute value using a key-value store. 

* [Before you start](#before-you-start)

# Step 0: Before you start

You will need a development environment set-up with Go and Kubernetes per [Dev Guide](https://github.com/istio/istio/wiki/Dev-Guide).

Download and build a local copy of Istio:

```bash
mkdir -p $GOPATH/src/istio.io/ && \
cd $GOPATH/src/istio.io/  && \
git clone https://github.com/istio/istio
cd istio
go build ./...
```

Install protoc (version 3.5.1 or higher) from [https://github.com/google/protobuf/releases](https://github.com/google/protobuf/releases) and make it available as an executable from `$PATH`.

# Step 1: Define a template

The following template takes a string as input and produces a string as output:

```proto
syntax = "proto3";
package mapper;
import "mixer/adapter/model/v1beta1/extensions.proto";
option (istio.mixer.adapter.model.v1beta1.template_variety) = TEMPLATE_VARIETY_ATTRIBUTE_GENERATOR;
message Template {
  string key = 1;
}
message OutputTemplate {
  string value = 1;
}
```

Note the template variety declaration; it indicates that the adapter RPC interface should produce an `OutputMsg` corresponding to the `OutputTemplate`.

Save this file as `mixer/adapter/mapper/template.proto` in `istio` root directory. Run the following command to generate the code artifacts from the template:

```bash
bin/mixer_codegen.sh -t mixer/adapter/mapper/template.proto
```

After running this command, you should see several new files in `mixer/adapter/mapper` directory, including a file called `template.yaml`.

Note we generally recommend using pre-defined templates. Istio comes with a `kubernetesenv` APA out of the box, which has a template for populating workload metadata from Kubernetes.

# Step 2: Implement the adapter

Let us write a simple mapper adapter that uses a fixed lookup table. Save the following file as `mixer/adapter/mapper/mapper.go`:

```golang
package mapper

import context "golang.org/x/net/context"

type MyAdapter struct{}

func (MyAdapter) HandleMapper(_ context.Context, req *HandleMapperRequest) (*OutputMsg, error) {
        lookup := map[string]string{
                "hello": "world",
        }
        return &OutputMsg{Value: lookup[req.Instance.Key]}, nil
}
```

We also need a main function to run the adapter as a standalone process. Save the following file as `mixer/adapter/mapper/main/main.go`:

```golang
package main

import (
        "net"

        "google.golang.org/grpc"
        "istio.io/istio/mixer/adapter/mapper"
)

func main() {
        listener, err := net.Listen("tcp", ":9070")
        if err != nil {
                panic(err)
        }
        server := grpc.NewServer()
        mapper.RegisterHandleMapperServiceServer(server, mapper.MyAdapter{})
        server.Serve(listener)
}
```

Try running this adapter:
```bash
go run mixer/adapter/mapper/main/main.go
```

If all goes well, the adapter should be waiting to accept requests! If binding to a port fails, feel free to adjust the port number (from 9070).

# Step 3: Configure the adapter

For Mixer to accept the adapter, we also need to provide a configuration schema for the mapper adapter. We will use the following empty schema:

```proto
syntax = "proto3";
package config;
message Params{}
```

Save this snippet as file `mixer/adapter/mapper/config/config.proto` and run the following command to generate the adapter configuration:

```bash
bin/mixer_codegen.sh -a mixer/adapter/mapper/config/config.proto -x "-s=false -n myadapter -t mapper"
```

Note that this command should produce a file called `mixer/adapter/mapper/config/myadapter.yaml`. The command above requests that this adapter is called `myadapter`, it implements `mapper` template, and it is not session-based.

# Step 4: Connect Mixer to the adapter

Now that we have all the pieces, we are ready to connect our new adapter to Mixer. Let's start Mixer locally using a Kubernetes cluster for configuration:

```bash
go run mixer/cmd/mixs/main.go server --configStoreURL=k8s://$HOME/.kube/config
```

In another terminal window, start the adapter:
```bash
go run mixer/adapter/mapper/main/main.go
```

Now that we have both Mixer and the adapter running, load the new template, the adapter definitions, and the handler:
```bash
kubectl create namespace istio-system
kubectl apply -f mixer/adapter/mapper/template.yaml
kubectl apply -f mixer/adapter/mapper/config/myadapter.yaml
cat <<EOF | kubectl create -f -
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
  name: h1
  namespace: istio-system
spec:
  adapter: myadapter
  connection:
    address: ":9070"
  params: {}
EOF
```

To activate the handler, we need to supply an input instance and the output mapping. First, let us load the attribute declarations:
```bash
kubectl apply -f mixer/testdata/config/attributes.yaml
```

Then define the following input instance:
```bash
cat <<EOF | kubectl create -f -
apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
  name: i1
  namespace: istio-system
spec:
  template: mapper
  params:
    key: destination.namespace
  attribute_bindings:
    source.namespace: output.value
EOF
```

This instance sets the `key` field in the `mapper` template to the value of `destination.namespace`. After `myadapter` executes on this instance, it applies the output as the value for `source.namespace` attribute.

Finally, let us add an unconditional rule to define an action application for `myadapter`:
```bash
cat <<EOF | kubectl create -f -
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
  name: r1
  namespace: istio-system
spec:
  actions:
  - handler: h1.istio-system
    instances: ["i1"]
EOF
```

# Step 5: Try the new adapter!













Now let's call 'report' using mixer client. This step should cause the mixer server to call your sample adapter with
instance objects constructed using the operator configuration.

On a new terminal, set the `$ISTIO` and `$MIXER_REPO` variables.
```bash
export ISTIO=$GOPATH/src/istio.io
export MIXER_REPO=$GOPATH/src/istio.io/istio/mixer
```

Then run the following.

```bash
pushd $ISTIO/istio && make mixc
// locate mixc binary, should be $GOPATH/out/linux_amd64/release/mixc on linux os and 
// $GOPATH/out/darwin_amd64/release/mixc on mac os. 
// Choose command below according to your os:
$GOPATH/out/linux_amd64/release/mixc report -s destination.service="svc.cluster.local" -i request.size=1235
```

Inspect the `out.txt` file that your adapter would have printed. If you have followed the above steps, then the `out.txt` should be in your `$MIXER_REPO/adapter/mygrpcadapter/` directory.

```bash
tail $MIXER_REPO/adapter/mygrpcadapter/out.txt
```

You should see something like:

<pre>
HandleMetric invoked with:
  Adapter config: &Params{FilePath:out.txt,}
  Instances: 'i1metric.instance.istio-system':
  {
		Value = 1235
		Dimensions = map[response_code:200]
  }
</pre>

You can even try passing other attributes to mixer server and inspect your out.txt file to see how the data passed to the adapter changes. For example,

```bash
pushd $ISTIO/istio && make mixc && mixc report -s destination.service="svc.cluster.local" -i request.size=9999999999
```

**If you have reached this far, congratulate yourself !!**. You have successfully created a Mixer adapter. You can
close (ctrl + c) on your terminals that were running mixer server and gRPC adapter to shut them down.









# Step 6: Write test and validate your adapter.

The above steps 5 (start mixer server and validate ..) were mainly to test your adapter code. You can achieve the same thing by writing a simple test that uses the Mixer's 'pkg/adapter/test' package to start an in-proc Mixer and make calls to it via mixer client.

Add a test file for your adapter code

```bash
touch $MIXER_REPO/adapter/mygrpcadapter/mygrpcadapter_integration_test.go
```

Add the following content to that file

```golang
package mygrpcadapter

import (
  "fmt"
  "io/ioutil"
  "testing"

  adapter_integration "istio.io/istio/mixer/pkg/adapter/test"
  "os"
  "strings"
)

func TestReport(t *testing.T) {
  adptCrBytes, err := ioutil.ReadFile("config/mygrpcadapter.yaml")
  if err != nil {
     t.Fatalf("could not read file: %v", err)
  }

  operatorCfgBytes, err := ioutil.ReadFile("sample_operator_cfg.yaml")
  if err != nil {
     t.Fatalf("could not read file: %v", err)
  }
  operatorCfg := string(operatorCfgBytes)
  shutdown := make(chan error, 1)

  var outFile *os.File
  outFile, err = os.OpenFile("out.txt", os.O_RDONLY|os.O_CREATE, 0666)
  if err != nil {
     t.Fatal(err)
  }
  defer func() {
     if removeErr := os.Remove(outFile.Name()); removeErr != nil {
        t.Logf("Could not remove temporary file %s: %v", outFile.Name(), removeErr)
     }
  }()

  adapter_integration.RunTest(
     t,
     nil,
     adapter_integration.Scenario{
        Setup: func() (ctx interface{}, err error) {
           pServer, err := NewMyGrpcAdapter("")
           if err != nil {
              return nil, err
           }
           go func() {
              pServer.Run(shutdown)
              _ = <-shutdown
           }()
           return pServer, nil
        },
        Teardown: func(ctx interface{}) {
           s := ctx.(Server)
           s.Close()
        },
        ParallelCalls: []adapter_integration.Call{
           {
              CallKind: adapter_integration.REPORT,
              Attrs:    map[string]interface{}{"request.size": 555},
           },
        },
        GetState: func(ctx interface{}) (interface{}, error) {
           // validate if the content of "out.txt" is as expected
           bytes, err := ioutil.ReadFile("out.txt")
           if err != nil {
              return nil, err
           }
           s := string(bytes)
           wantStr := `HandleMetric invoked with:
       Adapter config: &Params{FilePath:out.txt,}
       Instances: 'i1metric.instance.istio-system':
       {
           Value = 555
           Dimensions = map[response_code:200]
       }
`
           if normalize(s) != normalize(wantStr) {
              return nil, fmt.Errorf("got adapters state as : '%s'; want '%s'", s, wantStr)
           }
           return nil, nil
        },
        GetConfig: func(ctx interface{}) ([]string, error) {
           s := ctx.(Server)
           return []string{
              // CRs for built-in templates (metric is what we need for this test)
              // are automatically added by the integration test framework.
              string(adptCrBytes),
              strings.Replace(operatorCfg, "{ADDRESS}", s.Addr(), 1),
           }, nil
        },
        Want: `
     {
      "AdapterState": null,
      "Returns": [
       {
        "Check": {
         "Status": {},
         "ValidDuration": 0,
         "ValidUseCount": 0
        },
        "Quota": null,
        "Error": null
       }
      ]
     }`,
     },
  )
}

func normalize(s string) string {
  s = strings.TrimSpace(s)
  s = strings.Replace(s, "\t", "", -1)
  s = strings.Replace(s, "\n", "", -1)
  s = strings.Replace(s, " ", "", -1)
  return s
}
```

Now run the test

```bash
cd $MIXER_REPO/adapter/mygrpcadapter && go build ./... && go test *.go
```

The test starts a inproc mixer, provides it with all the configuration to route metrics to the `mygrpcadapter` and invoke it via mixer client.

# Step 7: Cleanup

Delete the `adapter/mygrpcadapter` directory
