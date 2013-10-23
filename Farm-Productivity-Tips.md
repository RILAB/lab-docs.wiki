These are some tips to make work on our Slurm cluster more productive.

## More informative Squeue

This is useful to add to your `~/.profile` — it makes the job name column wider and adds the number of CPUs requested per job.

    squeue --format='%.12i %.0P %.18j %.8u %.2t %.10M %.6D %R %C'