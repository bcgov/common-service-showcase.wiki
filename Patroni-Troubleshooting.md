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

TBD

## Total Cluster Failure Recovery

TBD
