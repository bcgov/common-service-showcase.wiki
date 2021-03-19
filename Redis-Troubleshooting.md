# Redis Troubleshooting

Redis is a performant in-memory data store. While it is relatively easy to use in standalone mode, cluster mode introduces a handful of challenges that one must keep a close eye on during normal operations. As with anything else, High Availability is a complex topic, and there are many ways that a cluster can degrade or fail, eventually leading to an outage. This article will outline general tips and suggestions for common Redis maintenance related tasks, as well as considerations and steps on how to recover from more serious issues. For more background information on Redis deployments and examples, check out the following gist [here](https://gist.github.com/jujaga/7048148a7c960d6a910ff29f33565407).

## General CLI Commands

Most of the time, you will be interacting with Redis directly through their CLI application `redis-cli`. If your Redis instance requires authentication, you will need to add in `-a YOURPWHERE` as an argument. However, our templates have the environment variable `REDISCLI_AUTH` defined, which allows you to skip needing to pass in a password explicitly via command line arguments. If you are in standalone mode, that command alone will be sufficient to drop into interactive terminal. However, if you are in cluster mode, you must add in the `-c` argument to tell redis-cli that you want to automatically forward commands within the cluster.

You can also run one-liner redis commands in-line with the following format:

```sh
redis-cli -c <REDIS COMMAND HERE>
```

The CLI will interpret your command, and then execute the command as a one-off execution, returning the results to stdout. If you do not need interactive mode, this is the recommended way to interact with and manipulate your Redis instance.

### Common CLI Commands

Redis has a large variety of commands that can be executed; all of which are documented in great detail on their official documentation [here](https://redis.io/commands). There are so many commands available, it may be daunting to figure out which command(s) you need to use to get the job done. However, in most cases, you will only need an extremely small subset of commands which we list below for general Redis inspection:

- [`GET`](https://redis.io/commands/GET)
- [`HGET`](https://redis.io/commands/hget)
- [`HGETALL`](https://redis.io/commands/hgetall)
- [`KEYS`](https://redis.io/commands/KEYS)
- [`SET`](https://redis.io/commands/set)

There are plenty more commands that may be used depending on how you leverage your Redis, but the above few are generally enough to assist with quick observations. Check the following [cheat sheet](https://gist.github.com/LeCoupa/1596b8f359ad8812c7271b5322c30946) for succinct list of other potential commands you may need.

### Maintenance CLI Commands

These commands are more targeted towards the maintenance of a Redis instance:

- [`TBD`]

Check the following [cheat sheet](https://lzone.de/cheat-sheet/Redis) targetted more for sysadmin tasks.
