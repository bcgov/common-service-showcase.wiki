# Network Security Policy

As of October 9, 2019, the Pathfinder OpenShift Platform transitioned into a [Zero-Trust Security](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/) (ZTS) Model. ZTS in a nutshell effectively means that all network traffic is disabled by default and must be explicitly defined in a Network Security Policy before it can be allowed. This model improves security by enforcing microsegmentation, and ensuring that only explicitly defined network traffic is allowed. One of the core benefits of the ZTS model is that it can prevent data breaches as well as severely limit the attack surfaces of compromised pods, thereby improving overall security.

## Previous Security Model

Before the transition to ZTS, the Pathfinder OpenShift Platform used to effectively run with the following three policies:

1. All pods are allowed egress traffic to the internet.
2. All pods are allowed to connect to any other pod sharing the same namespace as itself.
3. All pods are allowed to interact with the k8s API.

The above three "default" policies provided most namespaces and pods reasonable security within the cluster, as well as be permissive enough to allow most common forms of network traffic. However, it is by no means completely secure and should only be used as a temporary measure until you are able to apply your own custom Network Security Policies. If you need this oc template, you can download the above three policies [here](assets/nsp.yaml).
