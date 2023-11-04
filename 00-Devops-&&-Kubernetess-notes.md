### Why to define your desired state in YAML?
```
The reason why K8s is very popular is because it is declarative via yaml

```

### Get events about k8s and what happens behind the scenes, rollout
```
kubectl get deployments -o wide
kubectl get events
kubectl rollout history deployment/<app1>
kubectl logs -f <pod1>
```

### Useful links, udemy wiki about k8s
https://github.com/lukes8/devops-master-class/tree/master/kubernetes

```
https://github.com/lukes8/devops-master-class/tree/master/kubernetes
```

### Containers, docker
```
We can run not only Docker on K8s but also another containers that are compatible with OCI that is Open Container Interface
```

### Load balancing, service, expose, pods
```
pods are serving the requests for specific service (we have some kind of service with type Load Balancer see GCP)

Load balancer - it's load balancing the traffic between pods we agreed on - for eg. we have 3 pods
```

### K8s deployment strategies, rolling update
```
There are a variety of deployment strategies
when I'm releasing a new version of the application.
I might want to actually send 50% of traffic to v1
and 50% of traffic to v2
or I would want actually do
something like a rolling update,
where I want to first create one instance of v2,
test it, once it's fine.
I'll reduce the number of instances of v1.
After that I'll create a new instance of v2.
Once it's up and running,
I'll reduce the number of instances of v1
and so on and so forth

https://github.com/lukes8/devops-master-class/tree/master
```

### GKE - google kubernetes engine

### Kubernetess
> https://www.kubermatic.com/blog/keeping-the-state-of-apps-1-introduction-to-volume-and-volumemounts/
>
> KubeOne - https://github.com/kubermatic/kubeone#getting-started

