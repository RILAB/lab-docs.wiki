## Using R and Bash Interactively on Farm

In scientific computing, we usually need to work
interactively. Normally we interact with SLURM by submitting batch
scripts with `sbatch`. To work with the cluster interactively, we need
to use `srun`.

## Workflow: Using a bigmem Machine for an Interactive R Session Using X11

Make sure you have [XQuartz](http://xquartz.macosforge.org/landing/)
installed on your machine (if it's a Mac; if it's Linux you should
already be set). Then, calculate how much memory you need in
megabytes. 1 gigabyte is 1024 megabytes. You can also use Google,
i.e. [16GB in megabytes](https://www.google.com/search?q=16GB+in+megabytes&oq=16GB+in+megabytes&aqs=chrome..69i57j0.2550j0j7&sourceid=chrome&espv=210&es_sm=91&ie=UTF-8).

You can launch either bash, R, or xterm. Bash and xterm will give you
a shell, from which you can launch R. Using xterm is necessary if you
want to have the plots you make on Farm appear on your local
machine. For example, to use xterm and R to work interactively with
16GB of memory, you would use:

    $ ssh -X farm
	$ srun -p bigmem --pty --mem 16384 xterm

This will open up an xterm on your local machine, and from there you
can start R and work with it interactively.

A **very important** bit of advice: remember to save and close your R
sessions, as a network interuption will lead to a loss of your
connection and data. Be sure to maintain your work in a script locally
too. Also, when you're done, **always close your R session and xterm
window**. If not, SLURM will assume you are still using the session
and its resources will held from other users.

## Workflow: Using bigmem to Work Interactively with Bash

If you need to use `samtools` or other programs to interactively
inspect data, you'll need to use a similiar approach to above. To do
this, launch:

    $ ssh -X farm
	$ srun -p bigmem --pty --mem 16384 bash

Then, you can work with bash directly. Remember, close your bash
session after you are done!
