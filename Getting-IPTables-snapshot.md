From time to time, we need to find out the iptables that are active inside a proxy container.

```
$ kubectl get pods
NAME                                     READY   STATUS    RESTARTS   AGE
adservice-fcb677f45-nrmms                2/2     Running   0          176m
cartservice-69958cd8f6-bf9k6             2/2     Running   0          176m
checkoutservice-5c5f9d4887-mmgg4         2/2     Running   0          176m
currencyservice-6dc7f65785-sqxd9         2/2     Running   0          176m
emailservice-5cbcc9d99-9wvlc             2/2     Running   0          176m
```
Consider that we want to get iptables for the `adservice-fcb677f45-nrmms`

### Find out the node for the 
```bash
$ NODENAME=$(kubectl get pods adservice-fcb677f45-nrmms -o jsonpath="{.spec.nodeName}")
$ echo $NODENAME
gke-prod-us-west2-wi-pool-11f4e4b5-2pl6
```

### Logon to the node
Find the zone where this is located.
```
$ gcloud compute instances list  --filter="name=${NODENAME}" --project "${PROJECT}"
NAME                                     ZONE        MACHINE_TYPE   PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP    STATUS
gke-prod-us-west2-wi-pool-11f4e4b5-2pl6  us-west2-a  n1-standard-4               10.2.0.34    35.236.18.127  RUNNING
```

zone is `us-west2-a`

```
gcloud beta compute ssh --zone us-west2-a "${NODENAME}" --project ${PROJECT}
```

### [optional] Start toolbox
If running on Container optimized images(`cos`), start `toolbox`

### Find out the `pid` of the proxy container
We use the pod ip to get the pid

```
kubectl get pods adservice-fcb677f45-nrmms -o jsonpath="{.status..podIP}"
```

```
sudo ps auxf | grep 172.16.0.28
```


