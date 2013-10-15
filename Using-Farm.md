Farm is the College of Agriculture and Environmental Sciences computer
cluster that runs Ubuntu Linux version 13.04. It's our primary high
performance computing resource in the Ross-Ibarra lab.

This document serves as a reference for the most commonly used SLURM
commands and workflows. Setup and other topics can be found on the
pages listed below:

## Other Resources

 - [[Setting Up Your Farm Account]]: Generating SSH keys.
 - [[Installing Programs on Farm]]: Compiling software, using Java programs, and using `module`.
 - [[Using R and Bash on Farm]]: Working interactively on Farm.
 - [[Farm Tips and Tricks]]

## Contents

 - [Quick Introduction to Computer Clusters](#Quick-Introduction-to-Computer-Clusters)

## Quick Introdution to Computer Clusters

Farm has a **head node**, which controls the cluster and **compute
nodes** which is where the action happens. For the most part, you
interact with Farm using scripts to launch jobs on the compute nodes;
you don't run processes on the head node and you don't log into the
compute nodes directly.
