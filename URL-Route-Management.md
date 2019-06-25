# URL and Route Management

As your application matures, you will likely encounter situations where the default assumption of mounting and accessing your application at the root path `/` will no longer hold. This article outlines some of the issues and complexities that you will likely encounter over time, and what solutions can be applied.

## Complexity Factors

As requirements and technologies are introduced to the application, they have the possibility of making the default `/` path strategy no longer work. Below we outline some of the complexity factors that you may encounter, their background, and what the solutions for them are.

1. Keycloak
2. Vanity URL with `/path`
3. PR Based Pipeline
4. Multi-Pod Deployment
5. Reverse Proxy Design

### Keycloak

Keycloak is a widely used Open Source Identity and Access Management solution. It is a standards compliant solution for providing Open ID Connect and OAuth IAM. One of the issues you will encounter with Keycloak client configuration is that the Valid Redirect URIs it permits is either a wildcard `*` for any domain, or a wildcard for a path under a specific domain such as `http://domain.com/blah/*/api`.

There have been [discussions](https://issues.jboss.org/browse/KEYCLOAK-5943) within the Keycloak community to add wildcard subdomain support such as `http://*.domain.com`. However, subdomain support is not something that can and will be supported because it goes contrary to the guidelines specified by [RFC6819 - Section 5.2.3.5](https://issues.jboss.org/browse/KEYCLOAK-5943) and is generally considered an [unsafe approach](https://security.stackexchange.com/a/180532) to OAuth callbacks.

As a result, the only two feasible solutions, especially when you factor in PR based pipeline support are:

1. Use the insecure full `*` wildcard as a valid redirect URI
2. Force your application to differentiate itself in the path instead of the subdomain such as `http://domain.com/pr-34/`

Option one is not actually a true solution as that the wildcard effectively means that it is not checking the redirect URI validity at all. This means that you could be vulnerable to any maliciously crafted redirect callback URI. However, in certain cases, this could be considered an acceptable risk if and only if you do not care about that potential attack vector (i.e. this is on a development environment.)

Option two is therefore the only effective long-term solution to the redirect URI problem. Here, instead of differentiating the application through a unique subdomain, the differentiation point is put into the path. This would result in a valid redirect URI something along the lines of `http://domain.com/*/api/auth/callback`, where the wildcard allows for any subpath. This option can cleanly allow an application to use Keycloak AND the PR based pipeline, but at the cost of potentially requiring more complex networking in the cluster.

### Vanity Subpath URLs

### PR Based Pipelines

### Multi-Pod Deployments

### Reverse Proxy Design
