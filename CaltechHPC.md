# CaltechHPC

Documentation: https://www.hpc.caltech.edu

## Running ParaView

One way of running ParaView is with the interactive desktops:

1. Login to https://interactive.hpc.caltech.edu/.
2. Request an interactive desktop on a compute node.
3. In the interactive desktop, open a terminal and start ParaView:

  ```sh
  /central/groups/sxs/paraview/5.11.1-gui/bin/paraview --mesa
  ```

  The `--mesa` tells ParaView to use the CPU for rendering instead of GPUs. Please update this Wiki if you figure out how to use the GPU.