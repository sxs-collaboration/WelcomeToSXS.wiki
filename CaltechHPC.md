Documentation: https://www.hpc.caltech.edu

SXS software: `module use /central/groups/sxs/modules`

## Running ParaView scripts

Request a GPU node:

```sh
srun --gres=gpu:1 --nodes 1 -t 02:00:00 --pty /bin/bash
```

See also https://www.hpc.caltech.edu/documentation/slurm-commands.

On the GPU node, load the `paraview/5.11.1-egl` module. Then use `pvpython` to render. You can also load a Python module with the same version as ParaView's Python (currently 3.9 for ParaView 5.11.1) and create a `venv` to install any Python packages you want to use in your rendering scripts. SpECTRE's Python environment on CaltechHPC already does that, so you can just load the SpECTRE modules plus ParaView.

## Connecting to ParaView

You can run a ParaView server on CaltechHPC and connect to it to avoid transferring all the data to your machine. Do do this, first forward a port when connecting to CaltechHPC. Add this to your `~/.ssh/config`:

```
Host caltechhpc
  HostName login4.hpc.caltech.edu
  User YOURNAME
  # ... possibly more settings
  # Forward a port for ParaView
  LocalForward 11111 localhost:11111
```

Then follow the steps above to get a compute node and load the ParaView module. Then:

1. Run `pvserver` on the node. It will show the message "Waiting for client..."
2. Forward the port from the head node to the compute node that you have: log in to CaltechHPC in a new terminal, then `ssh -L 11111:localhost:11111 NODE_NAME`, where you insert the name of the node that you have (e.g. `hpc-23-34`).
3. On your local machine, open ParaView **with the exact same version** as the server. You can find the version with `pvserver --version`.
4. Choose "Connect" and enter host `localhost` and port `11111`. The server should print "Client connected".
5. Now you can access the file system on CaltechHPC and visualize your data from your local machine.

## Running ParaView in the interactive desktop

Another way of running ParaView on CaltechHPC is with the interactive desktop:

1. Login to https://interactive.hpc.caltech.edu/.
2. Request an interactive desktop on a compute node.
3. In the interactive desktop, open a terminal and start ParaView:

  ```sh
  /central/groups/sxs/software/paraview/5.11.1-gui/bin/paraview --mesa
  ```

  The `--mesa` tells ParaView to use the CPU for rendering instead of GPUs. Please update this Wiki if you figure out how to use the GPU.
