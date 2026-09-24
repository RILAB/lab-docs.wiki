More advanced Farm use: checking on jobs and resources, making jobs efficient, and working around common problems. Start with [[Using Farm]] if you're new.

## Checking on your jobs

    squeue --me                         # your queued and running jobs
    squeue --me -t PD                   # just the pending ones
    squeue --me --start                 # Slurm's estimate of when pending jobs will start
    scontrol show job JOBID             # everything about one job: node, resources, working dir, log paths
    scancel JOBID                       # cancel one job (JOBID_7 for one array task)
    scancel -u $USER -t PD              # cancel all your pending jobs

A more informative `squeue` (add to `~/.bashrc`) shows longer job names, CPUs, memory, and time left:

    alias sq='squeue --me -o "%.12i %.8P %.25j %.2t %.10M %.10L %.4C %.8m %R"'

**Why is my job pending?** The last column (`NODELIST(REASON)`) tells you:

| Reason | Meaning |
|---|---|
| `Priority` / `Resources` | Normal: waiting its turn or waiting for a node with enough free CPU/memory. |
| `QOSGrpCpuLimit` / `QOSGrpMemLimit` | The **lab** has hit its 608 CPU / 1,372 GB limit on `high`. Wait, or use `low`. |
| `QOSMaxMemoryPerJob` etc. | You asked for more than the account/partition allows. Ask for less. |
| `ReqNodeNotAvail` | Nodes are reserved, often for upcoming maintenance. Check the [status page](https://status.farm.caes.ucdavis.edu/). A shorter `-t` may let the job fit in before maintenance. |
| `Dependency` | Waiting on another job (`--dependency`). |

`sprio -u $USER` shows the priority factors of your pending jobs. `sshare -U` shows your fairshare, which drops as you use more.

## Checking lab resources

What you have access to, and the limits:

    /opt/hpccf/bin/slurm-show-resources.py --full

What the lab is using on `high` right now:

    squeue -A jrigrp -p high -t R -o "%.10u %.5C %.8m %.10M %.10L"

Total CPUs in use against the 608 limit:

    squeue -A jrigrp -p high -t R -h -o "%C" | awk '{s+=$1} END {print s " of 608 CPUs in use"}'

Cluster-wide:

    sinfo -s                                          # partitions and node counts (A/I/O/T = allocated/idle/other/total)
    sinfo -p low -N -o "%N %c %m %G %T"               # every node: CPUs, memory (MB), GPUs, state
    sinfo -p low -o "%G|%D" | column -s'|' -t         # GPU types and counts

## After a job finishes: how much did it actually use?

`seff` isn't installed on Farm. Use `sacct` instead:

    sacct -j JOBID --format=JobID,JobName%20,State,Elapsed,TotalCPU,AllocCPUS,ReqMem,MaxRSS,ExitCode
    sacct -S now-2days -X --format=JobID,JobName%20,Partition,State,Elapsed,ExitCode   # your recent jobs

`MaxRSS` is peak memory. `TotalCPU` ÷ (`Elapsed` × `AllocCPUS`) is CPU efficiency. The function below computes both, like `seff` does. Add it to `~/.bashrc`:

    jobeff() {
      sacct -j "$1" -n -P --units=G --format=JobID,State,Elapsed,TotalCPU,AllocCPUS,ReqMem,MaxRSS |
      awk -F'|' '
        function secs(t,  d,a,n){d=0; if(t~/-/){split(t,a,"-");d=a[1];t=a[2]} n=split(t,a,":");
          if(n==3) return d*86400+a[1]*3600+a[2]*60+a[3]; if(n==2) return d*86400+a[1]*60+a[2]; return t}
        NR==1{id=$1; st=$2; el=$3; cpu=secs($4); cpus=$5; req=$6}
        {r=$7; sub(/G/,"",r); if(r+0>mx) mx=r+0}
        END{w=secs(el)*cpus; printf "Job %s  %s  elapsed %s\nCPU efficiency: %.0f%% of %d CPUs\nMemory: max %.2fG used of %s requested\n",
            id, st, el, (w?100*cpu/w:0), cpus, mx, req}'
    }

Run it on a few test jobs before launching a big array, then set `-c` and `--mem` to match (plus some headroom). Over-requesting on `high` uses up the lab's share, and over-requesting on `low` makes you wait longer. `State` = `OUT_OF_MEMORY` or `TIMEOUT` tells you which limit killed a job.

To check a *running* job, use `sstat -j JOBID --format=JobID,AveCPU,MaxRSS` (or `JOBID.batch` for a batch script). You can also open a shell inside the job's allocation and run `top` or `htop`:

    srun --jobid=JOBID --overlap --pty bash -l

## Making `low` jobs safe to restart

`low` jobs can be killed and requeued at any time. When that happens the job restarts **from the beginning**. To make that harmless:

- Split work into many short tasks (an array) instead of one long job.
- Make each task skip work that's already done, e.g. `[[ -s ${sample}.bam ]] && exit 0` at the top. Write to a temp name and `mv` it at the end, so a half-written file doesn't look finished.
- Use `#SBATCH --open-mode=append` so the log from the first attempt isn't overwritten.
- Tools that support checkpointing (many MCMC/simulation programs) should write checkpoints to `/quobyte`.

## Chaining jobs

Start a job only after another one succeeds:

    jid=$(sbatch --parsable step1.sh)
    sbatch --dependency=afterok:$jid step2.sh

For multi-step pipelines, consider Snakemake or Nextflow (`module load conda/nextflow`), which submit and track Slurm jobs for you.

## Local scratch for I/O-heavy jobs

Each job gets its own private `/scratch` and `/tmp` (`$TMPDIR`) on the node's local disk. They are **deleted automatically when the job ends**. For jobs that read and write many small files (sorting, MCMC, simulations), work there and copy results back once at the end:

    cd $TMPDIR
    cp /quobyte/jrigrp/USERNAME/input.bam .
    samtools sort -@ $SLURM_CPUS_PER_TASK -T $TMPDIR/tmp -o sorted.bam input.bam
    cp sorted.bam /quobyte/jrigrp/USERNAME/results/

Anything you don't copy out is lost. Add `#SBATCH --tmp=200G` if you need a lot of local space.

## Big memory and GPUs

The lab's `high` allocation has no big-memory or GPU nodes, so use `low` (and make the job restartable):

    sbatch -A jrigrp -p low --mem=1000G -c 16 bigjob.sh             # big-memory nodes have 1–2 TB
    sbatch -A jrigrp -p low --gres=gpu:a100:1 -c 8 --mem=64G gpujob.sh

## Keeping sessions alive: tmux

Run long interactive work and transfers inside `tmux` on the login node so they survive a dropped connection:

    tmux new -s work        # start a session named "work"
    # Ctrl-b then d          detach; you can now log out
    tmux ls                 # list sessions
    tmux attach -t work     # reattach

`screen` also works (`screen`, `Ctrl-a d`, `screen -r`).

## "Argument list too long"

Commands like `rm *.tmp` fail with this error when the glob matches too many files. Use `find` instead:

    find . -name "*.tmp" -delete
    find . -name "*.fq" -print0 | xargs -0 -n 1000 gzip

## Shared lab data

Datasets used by more than one person go in `/quobyte/jrigrp/DATA/` (`ACTIVE`, `ARCHIVED`, `RESOURCES` for references and annotations), not in personal copies. Add a `README` with the source (URL or path), download date, and associated publication.
