.. csv-table::
   :delim: |
   :header-rows: 1

   Partition  |Max Nodes|Max Node Mem (GB) |Max Cores/Node| Time Limits  | Use
   <default>  |            |            |            |            | If you leave off the system will queue you to the next available place in any of the below partitions   
   batch-<TYPE>      | 16 nodes   | 512GB  | 128 | 5d         | CPU partitions. If you need a specific CPU architecture/type e.g. for benchmarking where all runs should run on the same architecture. Available types: milan, csl, skl 
   hugemem    | 1 node     | 2048       | 80         | 3d         | huge memory cpu jobs, 1 node only
   gpu-<TYPE>-<GPUMEM>| 1 node, 8GPUs   | 990GB     | 8-32 per GPU     | 5d         |  Long GPU jobs, limits in place for number of CPUs per GPU on higher end GPUs, available GPU types: v100, a100, h100, h200, b300   
   gpu-debug   | 1 node, 8 GPUs | 512GB     | 32         | 30min         | GPU debugging queue (max a100 GPUs) for short debugging runs. 
   gpu-<TYPE>-<GPUMEM>-short | 1 node, 8GPUs   | 2048GB     | 8-32 per GPU     | 2d         |  Short GPU jobs, limits in place for number of CPUs per GPU on higher end GPUs
   gpu-<TYPE>-<GPUMEM>-m | 8 nodes, 64GPUs   | 2048GB     | 8-32 per GPU     | 8h         |  Multi Node GPU jobs. 
   gpu-interactive and interactive and partitions marked -ia | 1 node, 8GPUs   | 2048GB     | 8-32 per GPU     | 2h         |  Interactive GPU jobs for short work sessions.
   gpu-grace-h200-141g | 2 nodes, 2 GPU/Node   | 1024GB     | 62 per GPU     | 5d         |  Grace Hopper H200 GPUs with arm architecture.

Use ``slurm partitions`` or ``scontrol show partitions`` to see more details.

A note on interactive partitions: These partitions are intended exclusively for interactive use.
Examples would be:

- JupyterHub via openondemand, 
- Visualisation via a tool run on triton desktop
- interactive coding on the terminal 

Jobs that are clearly not interactive can be terminated at any time.

