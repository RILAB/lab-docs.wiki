
For a helpful basic tutorial on logging in via SSH see [Linux Academy](https://linuxacademy.com/blog/linux/ssh-and-scp-howto-tips-tricks/). They also go over [scp](https://linux.die.net/man/1/scp), the most straightforward tool for file transfer. Other options include [rsync](https://linux.die.net/man/1/rsync) and the nice GUI [FileZilla](https://filezilla-project.org).

For larger files, please note that another server has been set up to offload rsync, scp, rm, zip, gzip on the farm head node. You reach this server by connecting to port 2022 on farm.