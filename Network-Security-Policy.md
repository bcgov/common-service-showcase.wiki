# Network Security Policy

As of October 9, 2019, the Pathfinder OpenShift Platform transitioned into a [Zero-Trust Security](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/) (ZTS) Model. ZTS in a nutshell effectively means that all network traffic is disabled by default and must be explicitly defined in a Network Security Policy before it can be allowed. This model improves security by enforcing microsegmentation, and ensuring that only explicitly defined network traffic is allowed. One of the core benefits of the ZTS model is that it can prevent data breaches as well as severely limit the attack surfaces of compromised pods, thereby improving overall security.

## Previous Security Model

Before the transition to ZTS, the Pathfinder OpenShift Platform used to effectively run with the following three policies:

1. All pods are allowed egress traffic to the internet.
2. All pods are allowed to connect to any other pod sharing the same namespace as itself.
3. All pods are allowed to interact with the k8s API.

The above three "default" policies provided most namespaces and pods reasonable security within the cluster, as well as be permissive enough to allow most common forms of network traffic. However, it is by no means completely secure and should only be used as a temporary measure until you are able to apply your own custom Network Security Policies. If you need this oc template, you can download the above three policies [here](assets/nsp.yaml).

## Applying Zero Trust Security

While the idea of Zero Trust Security may sound daunting to implement at first, it is fundamentally only thinking about what kinds of network traffic your applications require access to, and then restricting/dropping everything else.

### Best Practices

There are some best practices which can be found on [DevHub](https://developer.gov.bc.ca). Before you begin implementing your own custom NSPs, please make sure you take a look at the following resources to make sure you have 1) a working understanding of how NSPs work and 2) what are the best practices to creating and maintaining custom NSPs.

* [Developer Guide to ZTS](https://developer.gov.bc.ca/Platform-Services-Security/Developer-Guide-to-Zero-Trust-Security-Model-on-the-Platform)
* [Quick Start Guide](https://developer.gov.bc.ca/Platform-Services-Security/NetworkSecurityPolicy:-Quick-Start)
* [Custom NSP Development](https://developer.gov.bc.ca/Platform-Services-Security/Custom-Network-Security-Policy-Development)

#### Notes

Some of the key points to take away from the resources above:

* Ensure your deployment configs are properly labelled. It needs to have enough to be able to uniquely identify and select on. However, it should not be more complicated than necessary. ([ref](https://developer.gov.bc.ca/Platform-Services-Security/Custom-Network-Security-Policy-Development#application-identity-naming-convention))
* Custom NSPs only need to be defined for outbound traffic from the resource. If you have an application with a defined route and service, you do not need to worry about that as the route itself is an NSP definition.
* Our implementation of ZTS is done through [Aporeto](https://www.aporeto.com/). The key takeaway is that Aporeto has the concept of a "Processing Unit" (PU) which is how it identifies and manages network policies and enforcement.
  * A PU can represent many things, but is normally associated with a pod.
  * PU are uniquely identifiable, but for most use cases you do not need to worry about this.
  * The identifiers for a PU and a pod are not the same, even though they may point to the same resources.
* You can get, describe, and manipulate NSP objects via the OC CLI with the shorthand `nsp` selector. For example, `oc describe nsp your-custom-nsp-name`
* Network Security Policies are NOT atomic! Expect a small window of delay between when an NSP object is created and when it is enforced on the cluster.

### Decision Points

### Process
