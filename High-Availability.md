# High Availability Database

As with any production grade database, it requires a certain degree of high availability in order to ensure that applications and users are relatively unaffected due to unplanned crashes, forced pod rescheduling, and accidents. Especially in a cloud-native environment, any persistence providers should have mechanisms in place to handle semi-frequent termination and rescheduling, meaning you should expect your database containers to not be long lived.

## Postgres Background

Postgres has multiple ways to implement and handle High Availability depending on the degree of reliability your applications and users require. Postgres can operate in either asynchronous or synchhronous mode. Asynchronous replication provides eventual consistency between nodes as the replication happens outside of a transaction. This mode is the most performant. However, this mode is unable to guarantee that there is no loss of commited transactions. Synchronous replication is able to provide reasonable assurance that no commited transactions are lost by forcing a transaction to have written to both nodes first before returning a success to the client. This transactional assurance comes at the cost of database throughput.

For most common use cases, it is sufficient to just have multiple instances of Postgres running and be available at a moment notice. For this reason, we generally use the asynchronous replication strategy for high availability as it is considered good enough as shown in Figure 1.

![Streaming Replication Diagram](images/streaming-replication.png)
**Figure 1 - A diagram of asynchronous streaming replication via WAL**

For more specific details, refer to the [Postgres Documentation](https://www.postgresql.org/docs/10/warm-standby.html#STANDBY-PLANNING).

## Patroni

In Figure 1, there is a monitoring agent that helps to orchestrate high availability for Postgres. [Patroni](https://github.com/zalando/patroni) is an implementation of that monitoring agent. Patroni is a distributed configuration store with quorum and master selection capabilities written in Python. It is designed to allow developers to quickly deploy a HA Postgres database onto a  Kubernetes compatible orchestration platform.

For more specific details, refer to the [Patroni Documentation](https://patroni.readthedocs.io/en/latest/).
