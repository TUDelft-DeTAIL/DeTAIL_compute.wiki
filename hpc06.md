# hpc06

The hpc06 is a cluster of computers that belongs to the TU Delft 3mE faculty and is managed by the central IT department.

You can find detailed documentation here:
* [https://intranet.dcsc.tudelft.nl/Labs/cluster-intro.asp](https://intranet.dcsc.tudelft.nl/Labs/cluster-intro.asp) (you may need to log in with your NetID)
* [https://hpcwiki.tudelft.nl/](https://hpcwiki.tudelft.nl/)

Note that hpc06 uses the TORQUE (not SLURM) queuing system to distribute work over its nodes.

todo: add useful illustration here

Never run a compute intensive job on the login node of the cluster. Use the queuing system. 

hpc06 has limited storage and no backup. You should think about where you want to store changes to your code (e.g. GitHub or GitLab) and where you want to store your data.

To work on hpc06, you can use a Linux command line interface (CLI). There is no graphical user interface (GUI) available. You can learn how to use the command line with this [Software Carpentry lesson](https://swcarpentry.github.io/shell-novice/).

To log into, or copy files to and from, hpc06 you can use a Linux-like terminal. For Linux and MacOS computers, the standard terminal works well. For Windows computers, [Git Bash](https://git-scm.com/downloads) works well.

To log in:
```shell
ssh <NetID>@hpc06.tudelft.net
```
to log out:
```shell
exit
```
To copy a file from you computer to hpc06:
```shell
scp <local.file> <NetID>@hpc06.tudelft.net:<remote_directory>/
```
To copy a file from hpc06 to you computer:
```shell
scp <NetID>@hpc06.tudelft.net:<remote_directory>/<remote.file> <local.file>
```

There are more options and more user friendly ways to copy files. See the detailed documentation mentioned at the top of this page.