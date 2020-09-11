# Patroni Troubleshooting

Generally once you have a Patroni cluster up and running, there is not much else that needs to be done for day to day operations and maintenance. However, High Availability is a complex topic, and there can be many subtle ways for a cluster to fail, eventually leading to an outage. This article will outline general tips and suggestions for common Patroni maintenance related tasks, as well as considerations and steps on how to recover from more serious issues. Check out the official [Patroni Documentation](https://patroni.readthedocs.io) for more in-depth details on how Patroni works.

## Useful Maintenance Commands

Most of the time, you will be interacting with Patroni directly through their CLI application `patronictl`. When you run `patronictl`, you will get the following:

```sh
Usage: patronictl [OPTIONS] COMMAND [ARGS]...

Options:
  -c, --config-file TEXT  Configuration file
  -d, --dcs TEXT          Use this DCS
  -k, --insecure          Allow connections to SSL sites without certs
  --help                  Show this message and exit.

Commands:
  configure    Create configuration file
  dsn          Generate a dsn for the provided member,...
  edit-config  Edit cluster configuration
  failover     Failover to a replica
  flush        Flush scheduled events
  list         List the Patroni members for a given Patroni
  pause        Disable auto failover
  query        Query a Patroni PostgreSQL member
  reinit       Reinitialize cluster member
  reload       Reload cluster member configuration
  remove       Remove cluster from DCS
  restart      Restart cluster member
  resume       Resume auto failover
  scaffold     Create a structure for the cluster in DCS
  show-config  Show cluster configuration
  switchover   Switchover to a replica
  version      Output version of patronictl command or a...
```

The key commands you will want to be familiar with `patronictl` are:

- `failover`
- `list`
- `pause`
- `reinit`
- `resume`
- `version`

### General Diagnosis Steps

Normally the first thing you would need to do on a Patroni cluster is to figure out if the cluster itself is reporting an issue or not. You can get an overall view of the state of the cluster with `patronictl list`. An example output is as follows:

```sh
$ patronictl list
+---------+------------------+----------------+--------+---------+----+-----------+
| Cluster |      Member      |      Host      |  Role  |  State  | TL | Lag in MB |
+---------+------------------+----------------+--------+---------+----+-----------+
|  master | patroni-master-0 | 172.51.185.229 | Leader | running |  7 |         0 |
|  master | patroni-master-1 | 172.51.136.38  |        | running |  7 |         0 |
|  master | patroni-master-2 | 172.51.163.170 |        | running |  7 |         0 |
+---------+------------------+----------------+--------+---------+----+-----------+
```

The columns you will care about the most are Role, State, TL and Lag in MB. The above output example shows a healthy cluster because:

1. Only one pod is marked as Leader/Master under Role
2. All pods are running under State
3. All timelines are the same number as the Leader/Master under TL
4. All values under Lag in MB are 0

If your cluster does not match the above 4 signals, you will need to determine next steps on how to repair a degraded cluster.

## Partial Cluster Failure Recovery

Normally when one of the nodes in the cluster is not behaving correctly, you will be able to easily tell which one it is either through `patronictl list` or through the Pod overview in the OpenShift console. There can be many things that can make a Patroni node fail (WAL recovery corruption, general table inconsistencies, etc). A general rule of thumb is that as long as one of the nodes in the cluster is acting as master and behaving correctly, you can force a misbehaving node to reset and synchronize with the current leader.

To reset a specific node, run `patronictl reinit <cluster_name>` and then follow the CLI prompts. It will ask you to select which member needs to be reinitialized. After choosing, in nearly all cases, the defective node will reboot and align itself to the current Patroni timeline. Unless a spurious error appears, your cluster should now be restored.

## Total Cluster Failure Recovery

While total cluster failure is an exceedingly rare situation in a container environment, it can sometimes happen such as with [this incident](https://gist.github.com/jujaga/7b43c9c31d72a71d3103f36cc750088e). In this specific incident, our team was unfortunately not able to detect the initial Patroni cluster degredation incident and resolve it as outlined in the previous section. We ended up getting total cluster failure because of a series of cluster degredations over the span of a few days.

### Analysis

As mentioned in the [Root Cause](https://gist.github.com/jujaga/7b43c9c31d72a71d3103f36cc750088e#root-cause) of the incident report, we had a defective patroni-0 pod already for some extended amount of time. While this alone did not take down the cluster, it did leave it vulnerable. Since our StatefulSet had `.spec.podManagementPolicy` configured to `OrderedReady`, our StatefulSet would only deploy pods in sequential ascending order. When patroni-2 went down due to expected maintenance, it was unable to come back up because patroni-0 was still crash-looping. This left the cluster with only patroni-1 being the functional leader and no available replicas. When patroni-1 crashed, it was also unable to recover because patroni-0 was crash-looping (it never passed any health checks).

### Recovery Steps

_Note: This section is still under construction!_

For this specific incident, we learned the following symptoms:

- Health checks (liveness/readiness probes) caused patroni-0 to endlessly crash-loop
- The StatefulSet being in `OrderedReady` mode meant higher numbered pods would not be able to refresh while patroni-0 was defective
- We were able to discover (based off of Kibana logs from the platform) that patroni-1 had our most recent "source of truth".

As such, our effective goal was to get patroni-1 online again and have it act as the leader/master. Once that was done, we could leverage that node to reinitialize and reset the other degraded nodes to restore the cluster.

#### Raw Notes

```sh
Step 1: Connect debug pod to patroni-master-0
Step 2: On debug pod, run patronictl pause
Step 3: Set StatefulSet replica=0
Step 4: Remove Liveness/Readiness probes from StatefulSet
Step 5: Set StatefulSet replica=2
At this point, no postgres should be running as patroni is paused
Otherwise, manually run pg_ctl -D /home/postgres/pgdata/pgroot/data stop
Step 6: On patroni 1, restart postgres 1 via patronictl restart master patroni-master-1
Step 7: patroni failover to 1 - verify it is flagged as leader
Step 7.5: connect to db to verify data integrity on patroni 1
Step 8: patroni resume
Step 9: patronictl reinit patroni-master-0
Step 10: Set StatefulSet replica=3
Step 11: Verify all 3 pods are on same timeline
Step 12: Set StatefulSet replica=0, and restore Liveness/Readiness probes from StatefulSet
Step 13: Set StatefulSet replica=3
```

### Prevention

One of the key lessons with this incident is that while Patroni High Availability is actually quite resilient the way it is designed, it can easily also mask degredation symptoms within the cluster. If these signals are not caught and dealt with early enough, you can end up in a total cluster failure situation. Going forwards, we can avoid this situation by being more vigilant with periodically checking that our Patroni clusters are healthy manually.

Down the road, it is more beneficial to have some form of monitoring and alerting system in place to inform the team when a pod in the cluster has become defective. One potential avenue for furthere exploration is to leverage the Patroni REST API and periodically probe that for statuses. Another avenue of consideration is to change the StatefulSet to be `Parallel` instead of `OrderedReady`. While this would prevent this specific incident from happening, there is a potential for a different class of issues (multiple leaders, deadlocks, etc) which could occur. More research will need to be done in order to evaluate the risk of both StatefulSet approaches.
