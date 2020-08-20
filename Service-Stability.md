# Service Stability

As software projects grow in maturity, questions along the lines of how reliable and available a service is become more critical. There are many facets to this question, but they all come down to a set of core principles around implementing services designed with High Availability in mind ([wikipedia](https://en.wikipedia.org/wiki/High_availability)).

## Core Concepts

In order for a service to be considered highly available, the application needs to be able to ensure availability and accessibility to a certain degree of operational performance. This can be achieved many ways in a containerized environment. For some concrete examples such as an HA Postgres DB, refer to [High Availability](High-Availability).

The core concepts of making a service highly available are as follows:

* **Fault Tolerance** - Applications should be able to reasonably catch unforseen issues and gracefully fail as to not produce erroneous results.
* **Fail Fast** - Services must be able to detect when they have gone into an invalid application state, and quickly terminate itself to allow the container orchestrator to restore the service.
* **Multiple Instances** - A deployment config or stateful set should have at least 2 or more replicas so that in the event one of the instances fails, the remaining instances can still service requests.

## Common Service Stability Approaches

Our common services are designed with the above concepts at its core.

### CHES

TBD

### CDOGS

TBD
