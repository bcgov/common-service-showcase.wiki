# Resource Allocation Tuning and Management

One of the key aspects of managing any containerized services and applications in a Kubernetes/Openshift platform is understanding the resource footprint your application has in terms of CPU and RAM usage. As container orchestration platforms tend to be multi-tenanted and will likely have many other applications running alongside your services, you will need to have a reasonable understanding of how your application or service will impact the node it is on.

## Key Concepts

Resources are bounded by `Requests` and `Limits`. A resource request is the guaranteed minimum quantity of the resource that is reserved for the pod. Resource requests are used by the container orchestrator in order to answer scheduling questions within the cluster. A resource limit is the upper limit for what a pod can consume during a burst period if the node has extra capacity.

The general rule of thumb is to set your requests as low as possible to still allow your application to work well, but have a minimal footprint on the cluster, and to set your limit to the upper bound of anticipated spikes in workload. By requesting little, but allowing for reasonable limits, your application leaves a smaller footprint on the cluster, while still being able to use more resources when there is a spike in load.

- [DevHub Application Resource Tuning](https://developer.gov.bc.ca/Resource-Tuning-Recommendations)

## Observations

TBD

## Recommendations

TBD
