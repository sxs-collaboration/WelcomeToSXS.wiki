Slurm is the workload manager used for many of our compute clusters.
Most slurm commands can be [looked up online](https://slurm.schedmd.com), but if you don't know what command you are looking for it can be difficult to figure out how to perform some tasks.

## Querying user limits on queues (which are called 'partitions' by slurm)
* To see basic information for all partitions:
```
sinfo -s
```
* Each partition has associated with it a "quality of service" (QOS), which is a struct that specifies various user limits on that partition (i.e. the amount of run time, number of nodes, number of cores per node, amount of memory, etc that a user can request).  To see the name of the QOS associated with each partition (plus more information associated with that partition), use the following command (look for `QoS=<name>` in the output and `<name>` is the name of the QOS):
```
scontrol show partition
```
* If you want to find the limits associated with every QOS, the command is:
```
sacctmgr show qos
```

For more details, these commands can be looked up [here](https://slurm.schedmd.com)