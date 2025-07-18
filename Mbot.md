This page contains general info for `mbot.cac.cornell.edu`. The full SLURM documentation can be found here: https://slurm.schedmd.com/documentation.html

### Job Partitions

For SXS members, please use:
```
#SBATCH -p nd357_0001
```
in your submit scripts and `srun --partition=nd357_0001 ...` for interactive runs.

For Anna's group use
```
#SBATCH -p ayh24_0001
```
in your submit scripts and `srun --partition=ayh24_0001 ...` for interactive runs.

### Default Shell

The default shell is `zsh`. If you prefer bash, the easiest is to add `exec bash --login` to your `~/.zshrc` (at the front should be fine). You can also email cac-help at Cornell (cornell.edu) to have them change it. Please format the email as:

```
Title: mbot user default shell change

Body:
Hello,

Would it be possible to change the default shell of my account (NetID/specABCD) to bash?

Thank you!
```

### Moving data to/from mbot

For small numbers of files and simple copies, you can use scp. For large numbers of files or large in size, `rsync` is usually a better option. A nice tutorial on how to use `rsync` is available [here](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories). If you are moving data to/from another machine, connect to either the other machine or mbot with `ssh -A` to ensure that your SSH keys are forwarded and can be used by `rsync` and `scp` to transfer files.

### Mobile Development with mosh

At the current time you will need to either be on Cornell's network or use Cornell's VPN in order to use mosh.

### Compute Nodes

Compute nodes on mbot have 192 physical cores and 384GB of RAM. Hyperthreading is currently disabled, but can be enabled if we determine it to be beneficial.

#### Etiquette with large nodes

You can request fewer cores than you need, e.g. if your job doesn't need 192 cores, please don't request all of them. For example, you can do:
```
#SBATCH --ntasks-per-node 12
```
to request 12 of the 192 cores.

After you start a job you should also make sure that it's using whatever you requested reasonably efficiently. You can do this by SSHing into the compute node where your job is running. For example, if your job is running on `c0001` then you can do `ssh c0001` from the login node to access the compute node. You can now run `htop` or `top -u $USER` to see your jobs. You can figure out if your usage is good by verifying that the CPU percentage of all your processes and/or threads is close to 100%. You should also ideally only have 1 thread per core. If you use mpi4py or any other MPI, make sure to launch the MPI executable appropriately. If you want to use threading you must request the number of cores per task/MPI rank. This can be done with `--cpus-per-task=CPUs`.


### Queues

Not yet fully configured. We'll adjust as we figure out what role mbot plays in the collaboration.

### Job Manager

mbot uses SLURM. For a full list of commands, see the [SLURM
documentation](http://slurm.schedmd.com/quickstart.html). Below is a
toolbox of commands you will likely use frequently:

    sbatch <job script>          # submit a batch job
    scancel <job id>             # cancel a job
    squeue --start               # show estimated start times
    squeue -u <username>         # query current jobs
    scontrol show job <job id>   # query details on a job
    sinfo -a                     # query queue and node statuses

All of these SLURM commands have help flags and man pages: e.g. to print
a summary of options for `sinfo` use `sinfo -h` and to examine the
manual use `man sinfo`.

### Interactive Jobs

In addition, to submit an interactive job to the debug queue, use *one* of the following commands (see warning :warning: below)

    srun -n <number of cores> -t <time in minutes> --pty /bin/zsh

or

    srun -N <number of nodes> -c <number of cores per node> -t <time in minutes> --pty /bin/zsh

:warning: For running SpEC, which assumes one mpi rank per core, use the `-n` option.
For running SpECTRE, which assumes one mpi rank per node, use the `-c` option. Using the
wrong option can result in MPI hangs. :warning:

You can change the number of processes used on each node by defining
`--ntasks-per-node`. Note that `<number of cores>` does **NOT** need to
be a multiple of 192, i.e. you can request a fraction of a node, and the
time limit cannot exceed 120 minutes for the debug queue.

You can run multi-threaded MPI jobs with GDB on the compute nodes. The easiest way is to use only 1 MPI rank but multiple threads. To do this you should use
```sh
mpirun -n 1 gdb --args ./bin/Exec --input-file ./Blah.yaml
```
where everything after `args` are arguments to the executable that you want to debug.

### Pipelining Jobs

If you have a job you want to have run as soon as a previous job finishes, you can add the following to your submit file
```sh
#SBATCH --dependency=afterany:JOB_ID
```
where `JOB_ID` is the numeric ID of the job you are waiting on, e.g. `40726`.

### Disk quota

The default disk quota on mbot is 2TB per user. To check your quota run:
```bash
zfs get userquota@$USER deppe00/home
```
to get how much you've used run
```bash
zfs get userused@$USER deppe00/home
```
This can be increased upon request if necessary, but quite often the better solution is deleting data that is no longer needed. E.g. checkpoint files from older simulations, large amounts of volume data from a simulation that hasn't been looked at in several months.

### ParaView for Remote Visualizations

**Note:** You must have the same version of ParaView on your machine as the one you are using on mbot. To figure out the version on mbot run `mpirun -n 1 pvserver --version`. The version must be exact, even 5.11.0 will not work with 5.11.1.

ParaView server has support for rendering data on mbot and sending the results to a local machine for viewing. To run `pvserver`, use
```bash
mpirun -np 1 pvserver -p PARAVIEW_REMOTE_PORT
```
where the variable `PARAVIEW_REMOTE_PORT` will be described below. You can use more cores, but please be mindful that other people are also using the head node, so requesting 32 cores would be impolite. Please do not background the `pvserver` processes, since these can sometimes get stuck and then we have dead/abandoned processes on the headnode. With `pvserver` running on the remote machine, start a new SSH connection to using:
```bash
ssh -L11111:mbot.cac.cornell.edu:PARAVIEW_REMOTE_PORT USERNAME@mbot.cac.cornell.edu
```
where `PARAVIEW_REMOTE_PORT` is the port that the ParaView server will use on mbot and `11111` is the local port client will use. For `PARAVIEW_REMOTE_PORT`, if you have a non-Cornell username, please use port `1ABCD` where `ABCD` are the numbers in your username. If you have a Cornell NetID, please replace the last `N` digits with the `N` digits in your Cornell NetID. For example, if your NetID as AAA322, then use port `11322`, if your NetID is AAA13 use port `11113`, and if your NetID is AAA2 use port `11112`. This is to allow different users to simultaneously use ParaView without conflicts.

On your local machine open ParaView and select File->Connect.... Select Add Server, give the new server a name, for ServerType choose Client/Server, for Host use localhost, and for the port use 11111 (the port needs to match the first port specified in the ssh connection). Click Configure and set the Startup Type to Manual. Now click Save. In the future, to connect to Wheeler select the server you just created and click Connect. You can now open files on the remote server through the ParaView GUI as if you were working locally on that server. Keep in mind that there will be some delay due to internet connectivity and due to the amount of data you might be visualizing.

### Jupyter Notebooks

Jupyter notebooks can be launched on mbot and then viewed locally on one's desktop via the following.

On mbot, ssh into a compute node (e.g., `srun -n 1 -t 120 --pty /bin/zsh`), and then run:

    jupyter notebook --no-browser --port=<PORT> --ip=0.0.0.0

where `<PORT>` is the port you would like to be on, e.g., 8888. Locally, run:

    ssh -NfL <PORT>:<NODE>:<PORT> <USERNAME>@mbot.cac.cornell.edu

where `<NODE>` is the compute node you ssh'd into on mbot, e.g., `c0001`.
Finally, type `localhost:<PORT>` into your favorite browser. If it asks for a password,
this is the token printed when running `jupyter notebook` on mbot.

### Viewing HTML files remotely

Connect to mbot using
```bash
ssh -L8000:mbot.cac.cornell.edu:HTML_REMOTE_PORT USERNAME@mbot.cac.cornell.edu
```
where `HTML_REMOTE_PORT` is the port that the http server will use on mbot and `8000` is the local (on your computer) port you will use. For `HTML_REMOTE_PORT`, if you have a non-Cornell username, please use port `1ABCD` where `ABCD` are the numbers in your username. If you have a Cornell NetID, please replace the last `N` digits with the `N` digits in your Cornell NetID. For example, if your NetID as AAA322, then use port `11322`, if your NetID is AAA13 use port `11113`, and if your NetID is AAA2 use port `11112`. This is to allow different users to simultaneously use remote connections without conflicts.

Next `cd` to the directory with the HTML file and run
```bash
python3 -m http.server HTML_REMOTE_PORT
```
If you do not have a local python environment configure, you can use `module load gcc/11.4.0 python/3.10.3` to load one. Finally, in your web browser, go to `localhost:8000/index.html` to view the site.

### Parallel Bilby

#### TODO: update once final modules are installed.

For running parallel bilby on mbot, you need to have the following modules loaded:

    gcc/9.3.0 impi/2017.1 python/3.8.7 

and should create a python venv (and activate it) before installing parallel bilby and its dependencies

    python -m venv /path/to/python_venv
    source /path/to/python_venv/bin/activate

If you don't do this, then MPI interoperablitiy issue will cause your multi-node jobs to run forever or crash.

#### gdb

Within a single-node interactive job, a multithreaded executable can be
run under gdb using

    srun <srun args> --pty gdb --args <executable> <executable args>

where the `<srun args>` are the same as what would be used to run
without gdb.

### Email Notification

It is often convenient to be notified via email when your job finishes
or is aborted. To do this, include the following in your submission
script:

    #SBATCH --mail-user=USER@EMAIL.com
    #SBATCH --mail-type=ALL

where `USER@EMAIL.com` is your email address. This will notify you when
the job starts, if it is aborted, and when it finishes.

### Multiple Job Steps in a Single Job

Usually every job on mbot reserves an integer number of nodes, where each node has 192 cores.  So what do you do if you want to run a job that uses fewer than 192 cores? Please **do not** just run that job on a 192-core node without thinking; by default if you run (for example) a 4-core job on a 192-core node, then 188 cores will be doing nothing, and nobody else can use them (including other jobs owned by you).  **If you repeatedly do not use all cores you request, you will lose access to the machine.** So here's what you do:

#### Method 1: request part of a node

Slurm on mbot currently assumes that you use 2GB of memory per core. If you need more or less memory than that, `#SBATCH --mem-per-cpu=2G` is the option you need.  If you specify `--ntasks` less than 192 (the number of cores on a mbot node), then more than one job can run on a single node, as long as those jobs don't request more than 382GB in total (the amount of memory on a mbot node).

Here's an example script that uses 12 cores (`--ntasks-per-node 12`) and uses `--mem-per-cpu` to allow more than one slurm job to run on the same node.  If you run this same script twice (with two different executables), both jobs should end up on the same node.

    #!/bin/bash -
    #SBATCH -o SpEC.stdout
    #SBATCH -e SpEC.stdout
    #SBATCH --ntasks-per-node 12
    #SBATCH --no-requeue
    #SBATCH -J ID_delta_1_82_
    #SBATCH --nodes 1
    #SBATCH -t 01:00:00
    #SBATCH --mem-per-cpu=2G

    mpirun -np 12 MyExecutable >Output.out 2>&1

#### Method 2: Run multiple jobs in the same slurm script

Here is an example submit script that launches two 12-core job steps together:

    #!/bin/bash -
    #SBATCH -o SpEC.stdout
    #SBATCH -e SpEC.stdout
    #SBATCH --ntasks-per-node 24
    #SBATCH --no-requeue
    #SBATCH -J ID_delta_1_82_
    #SBATCH --nodes 1
    #SBATCH -t 01:00:00
    #SBATCH --mem-per-cpu=2G

    module purge
    umask 0022
    set -x
    # load modules, etc.

    # Note that the '&' is used to background each job step that
    # launches MPI jobs. In this setup the jobs are not explicitly
    # pinned to specific cores. You can set specific cores to run
    # on by launching with
    #  'srun --mpi=pmi2 -n 12 --cpu_bind=map_cpu:0,1,2,3,etc MyExecutable'
    cd ./A0.075
    mpirun -np 12 MyExecutable >Output.out 2>&1 &

    cd ../A0.0755
    mpirun -np 12 MyExecutable >Output.out 2>&1 &

    # Wait for the backgrounded jobs to complete
    wait

The `wait` command at the end of the submit script is important; without
it the job would end before the backgrounded tasks completed.

In order to achieve good performance when running multiple executables on a single
node they must all have their own dedicated cores. For MPI executables `mpirun` can pin
executables to cores. For single or multithreaded applications `taskset` can be used.
For SpECTRE or other Charm++-based executables (e.g. SpECTRE CCE) you can use
```
{spectre_build_dir}/bin/CharacteristicExtract ++ppn 1 +setcpuaffinity \
    +pemap some_number1 \
    +commap some_number2 2>&1 &
```
In this example CCE is run on 2 cores, 1 communication core and 1 worker core. The `+pemap`
specifies which core(s) the worker(s) should use, while `+commap` specifies which core(s)
the communication thread(s) should be placed on. See the Charm++ manual for more details.


## Admins

### Add Temporary Queues/Partitions

Slurm calls queues "partitions". Partitions are assigned nodes, allowed
groups/users, time limits, etc. To set up a temporary partition for only
some users it is easiest to leave the existing partitions as they are
and use a reservation to block off the desired nodes. What the overall
procedure looks like is:

1.  Set up a new partition with the desired time limits, etc. (all users
    is fine here). Choose whichever nodes you want to have in the
    partition. You can check the queue for nodes that will be available
    soon and grab those.
2.  Set up a reservation on the same nodes specifying which users you
    want to be able to run on the reservation. Make sure that you set
    the flag `IGNORE_JOBS`, which tells Slurm not to kill any jobs
    currently using those nodes but to not allow anyone to allocate the
    nodes.
3.  Have users submit jobs to the new partition specifying both the
    partition and reservation. The flags for this are
    `-p PARTITION_NAME --reservation RESERVATION_NAME`. The reservation
    name will be the name of the first user of the reservation followed
    by `_` followed by a number. If no users are specified when the
    reservation is created it will be named `root_NUMBER`.

**Note:** you can update the partition and reservation later in any way
you want, you do not need to recreate it.

Now for the more detailed instructions.

1.  To create a new partition run
    `sudo scontrol create partition PartitionName=PARTITION_NAME Default=no Nodes=LIST_OF_NODES MaxTime=MAX_TIME`.
    The `LIST_OF_NODES` can be a comma separated list including a range,
    e.g. `c0001,c003,c[0005-0008]`. The `MAX_TIME` can be
    in the format `day:hours:minutes:seconds` or `UNLIMITED`. For more
    details see the [scontrol
    documentation](https://slurm.schedmd.com/scontrol.html) section on
    `SPECIFICATIONS FOR CREATE, UPDATE, AND DELETE COMMANDS, PARTITIONS`.
2.  Next we want to reserve the nodes so that only the users we want can
    run on them. This is also done using the `scontrol` command. To
    create the reservation use
    `sudo scontrol create reservation Reservation=RESERVATION_NAME StartTime=HH:MM:SS Duration=HH:MM:SS Flags=SPEC_NODES,OVERLAP,IGNORE_JOBS Nodes=NODE_LIST`.
    Instead of supplying a node list, the Slurm documentation says you
    can also add the flag `PART_NODES` and specify
    `PartitionName=PARTITION_NAME` to have the nodes associated with a
    specific partition control the nodes of the reservation.
3.  Finally, any user who wants to run on the new partition and
    reservation will need to set `#SBATCH -p PARTITION_NAME` and
    `#SBATCH --reservation RESERVATION_NAME` in the Slurm submit script.

### Updating partition configurations

You can update partition configurations using, e.g.
```shell
scontrol update PartitionName=normal MaxNodes=2
```
A list of available options can be found in the man pages or at
https://slurm.schedmd.com/scontrol.html#SECTION_PARTITIONS---SPECIFICATIONS-FOR-CREATE,-UPDATE,-AND-DELETE-COMMANDS.

### Partitions for Anna's users

Genevieve's 16-core reservation:
```
sudo scontrol create reservation starttime=now duration=infinite Nodes=c0009 CoreCnt=16 User=gms279 partition=ayh24_0001
Reservation created: gms279_1
```

Anna's 64-core reservation:
```
sudo scontrol create reservation starttime=now duration=infinite Nodes=c0009 CoreCnt=64 User=ayh24 partition=ayh24_0001
Reservation created: ayh24_2
```


### Unusable Nodes in DRAIN State

When a node is put up for maintenance it gets put into a `DRAIN` state
so that no new jobs are run on the node. Sometimes the state isn't
cleared properly. To check the state of a node run
`scontrol show node NODE_NAME` where `NODE_NAME` would be, for example,
`c0001`. To check the reason why a node is in a `DRAIN` state run
`sinfo -R`. To bring a node out of a `DRAIN` state run
`scontrol update NodeName=NODE_NAME State=UNDRAIN` where the `NODE_NAME`
would be, for example, `c0008`.

### Job stuck in CG State/Node stuck in comp state

Sometimes jobs get stuck as they are completing and will hang in the CG
state. The only solution I've found is SSHing to the compute node(s) and
running `systemctl restart slurmd`. Note that this will take a few
minutes to complete and your terminal will be "stuck" waiting.

### Reviving DOWN nodes

Compute nodes can go down for a variety of reasons. If there is a
hardware issue then someone on the Caltech HPC team must revive the
node. However, often a node goes down because of some issue with the
slurm daemon, slurmd on the node. There is slurm documentation on this
at: <https://slurm.schedmd.com/troubleshoot.html#nodes> However, there
are a few subtle differences. To restart the slurm daemon on the node
you must run `systemctl restart slurmd` instead of the `/etc/init.d/...`
in the slurm manual. It might take a while to restart the daemon (a
minute or two), or you may need to kill the process manually and then
run `systemctl start slurmd`. You can then log out of the compute node
and set the node back to IDLE by running
`sudo /panfs/ds09/support/slurm/install/current/bin/scontrol update NodeName=c0004 State=IDLE Reason="Start node"`.
The node will be in the `IDLE*` state, where the `*` means the node is
"unreachable". This is because it might take a few (10-20) minutes for
slurm to realize the node has returned. The node may even go back to a
`DOWN*` for a bit before returning to service.

### Managing user disk quota

You can run
```bash
zfs set userquota@USERNAME=2T deppe00/home
```
to set the disk quota for user `USERNAME` to `2T` or 2 terabytes. Note this must be run as root.

You can get a list of all users by running
```bash
zfs userspace deppe00/home
```
as root.

File quotas can also be enforced if users have a large amount of small files and this becomes an issue.

### Building Singularity

#### TODO: This is still from Wheeler. Not yet updated.

Singularity needs to be built as root in order for it to work properly,
but also requires the Go compiler. To build Go follow the installation
instructions in the Singularity dox. On mbot Go was installed inside
`/usr/local/go` using

    export VERSION=1.13.7 OS=linux ARCH=amd64
    wget https://dl.google.com/go/go$VERSION.$OS-$ARCH.tar.gz
    tar xzf go$VERSION.$OS-$ARCH.tar.gz

Note that Go does not need to be installed as root. The Go directory was
then renamed to being `$VERSION` so that multiple compiler versions can
be supported via modules. The module was set up in
`/usr/local/Modules/modulefiles/compilers/go/$VERSION`. Only the `bin`
directory needs to be appended to the path in the module file.

Singularity was built into `/usr/local/singularity` using

    sudo su
    export VERSION=3.5.2
    wget https://github.com/sylabs/singularity/releases/download/v${VERSION}/singularity-${VERSION}.tar.gz
    tar -xzf singularity-${VERSION}.tar.gz
    cd ./singularity
    ./mconfig --prefix=/usr/local/singularity/${VERSION}
    cd ./builddir
    make
    make install

Note that the `sudo su` at the beginning is necessary to set up
Singularity correctly because it needs to be built as root. The
Singularity module file is in
`/usr/local/Modules/modulefiles/tools/singularity/$VERSION`. Only the
`bin` directory needs to be appended to the path in the module file.

### Mathematica

Use a real language.

### Measuring MPI Performance

Depending on the exact MPI installation different hardware backends can be used, with extremely different performance characteristics. When testing an MPI installation, be it an existing module on a system or an installation you are doing, it is important to understand the performance characteristics of the MPI library. Ohio State University, who developed MPICH, has created a set of benchmarks to test the performance of an MPI library. The OSU microbenchmarks are available [here](https://ulhpc-tutorials.readthedocs.io/en/latest/parallel/mpi/OSU_MicroBenchmarks/). Below is a plot and the row data of latency and bandwidth measurements on mbot. The OpenMPI installation uses [UCX](https://github.com/openucx/ucx), but UCX has some bug in it that prevents Charm++ from running properly. However, UCX is generally one of or the fastest layer to use.

In order to figure out if everything is performing correctly, you must first know the InifiniBand card you have. Assuming you have a Mellanox device, run
``` bash
lspci | grep Mellanox
```
You then need to look up the specs for that card.

![MbotLatency](https://github.com/sxs-collaboration/WelcomeToSXS/assets/13531030/9a05463c-96a6-4282-b865-320dd1a97eee)

![MbotBandwidth](https://github.com/sxs-collaboration/WelcomeToSXS/assets/13531030/d0b8930c-6ea8-4d91-ab9d-4d365059b790)


```
# 0: Packet size
# 1: Intel MPI 2021.11 Bandwidth (MB/s)
# 2: Intel MPI 2021.11 latency (us)
#
# Theoretical max with Mellanox MT28908 ConnectX-6 with 200Gb/s=25GB/s max
# bandwidth and sub-800 nanosecond latency.
#
# To get info: lspci | grep Mellanox
#
# Switch details at:
# https://www.nvidia.com/en-sg/networking/ethernet/connectx-6/
#
# Data obtained used OSU microbenchmarks:
# ulhpc-tutorials.readthedocs.io/en/latest/parallel/mpi/OSU_MicroBenchmarks/
#
# In practice to get the OSU benchmarks do:
# https://mvapich.cse.ohio-state.edu/download/mvapich/osu-micro-benchmarks-5.8.tgz
# tar xf osu-micro-benchmarks-5.8.tgz && cd osu-micro-benchmarks-5.8
# ./configure CC=/path/to/mpicc CXX=/path/to/mpicxx --prefix=~/osu-impi-5.8
# make -j30
# make install
# cd ~/osu-impi-5.8/libexec/osu-micro-benchmarks/mpi
#
# At this point get access to 1 core per node on 2 nodes, then run
# mpiexec -n 2 ./one-sided/osu_get_latency
# mpiexec -n 2 ./one-sided/osu_get_bw
#
# Intel MPI launch command:
#  mpiexec ...
#
# To visualize the data with numpy:
# import numpy as np
# import matplotlib.pyplot as plt
# data = np.loadtxt('MpiMbot.txt')
# plt.yscale('log')
# plt.xscale('log')
# plt.xlabel("Packet size (bits)")
#
# # Latency plot
# plt.ylabel("Latency (us)")
# plt.plot(data[:, 0], data[:, 2], label="Intel MPI 2021.11")
# plt.savefig("MbotLatency.jpg", bbox_inches='tight')
#
# # Bandwidth plot
# plt.ylabel("Bandwidth (MB/s)")
# plt.plot(data[:, 0], data[:, 1], label="Intel MPI 2021.11")
# plt.plot(data[:, 0], np.full((len(data[:, 1])), 25000), label="Max Bandwidth")
# plt.savefig("MbotBandwidth.jpg", bbox_inches='tight')
 1                       4.78     2.17
 2                       9.60     2.13
 4                      19.20     2.15
 8                      38.53     2.15
 16                     77.28     2.18
 32                    154.89     2.13
 64                    305.93     2.24
 128                   599.88     2.31
 256                  1159.54     2.33
 512                  1976.35     2.37
 1024                 4223.10     2.45
 2048                 8264.84     2.55
 4096                13441.96     2.86
 8192                17905.08     3.24
 16384               20657.50     3.87
 32768               23191.65     5.05
 65536               23947.07     6.56
 131072              24369.24     9.38
 262144              24529.61    14.84
 524288              24602.70    25.38
 1048576             24646.42    46.59
 2097152             24668.49    89.54
 4194304             24679.26   174.53
```
