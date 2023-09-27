Documentation: https://www.hpc.caltech.edu

SXS software: `module use /central/groups/sxs/modules`

## Running ParaView scripts

Request a GPU node:

```sh
srun --gres=gpu:1 --nodes 1 -t 02:00:00 --pty /bin/bash
```

See also https://www.hpc.caltech.edu/documentation/slurm-commands.

On the GPU node, load the `paraview/5.11.1-egl` module. Then use `pvpython` to render. You can also load a Python module with the same version as ParaView's Python (currently 3.9 for ParaView 5.11.1) and create a `venv` to install any Python packages you want to use in your rendering scripts. SpECTRE's Python environment on CaltechHPC already does that, so you can just load the SpECTRE modules plus ParaView.

## Running ParaView interactively (GUI)

One way of running ParaView interactively is with the interactive desktop:

1. Login to https://interactive.hpc.caltech.edu/.
2. Request an interactive desktop on a compute node.
3. In the interactive desktop, open a terminal and start ParaView:

  ```sh
  /central/groups/sxs/paraview/5.11.1-gui/bin/paraview --mesa
  ```

  The `--mesa` tells ParaView to use the CPU for rendering instead of GPUs. Please update this Wiki if you figure out how to use the GPU.

Alternatively, we can try running a `pvserver` on a compute node and connecting to it from the GUI running on your local machine. This needs some SSH port forwarding from `localhost` to the compute node.