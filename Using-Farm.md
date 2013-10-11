Farm is a computer cluster that runs a distribution of Linux called CentOS version 5.8.

Farm has a **head node**, which controls the cluster and **compute nodes** which is where the action happens. For the most part, you interact with Farm using scripts to launch jobs on the compute nodes; you don't run processes on the head node and you don't log into the compute nodes directly.