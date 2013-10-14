Farm is the College of Agriculture and Environmental Sciences computer
cluster that runs Ubuntu Linux version 13.04. It's our primary high
performance computing resource in the Ross-Ibarra lab.

This document serves as a reference for the most commonly used SLURM
commands and workflows. Setup and other topics can be found on the
pages listed in [Other Resources](#other-resources).

## Other Resources

 - [[Setting Up Your Farm Account]
 - [[Using R and Bash on Farm]]

## Contents

 - [Quick Introduction to Computer Clusters](#quick-introduction-to-computer-clusters)

## Quick Introdution to Computer Clusters

Farm has a **head node**, which controls the cluster and **compute
nodes** which is where the action happens. For the most part, you
interact with Farm using scripts to launch jobs on the compute nodes;
you don't run processes on the head node and you don't log into the
compute nodes directly.
