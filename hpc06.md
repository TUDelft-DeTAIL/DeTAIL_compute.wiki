The hpc06 is a cluster of computers that belongs to the TU Delft 3mE faculty and is managed by the central IT department.

You can find detailed documentation here:
* [https://intranet.dcsc.tudelft.nl/Labs/cluster-intro.asp](https://intranet.dcsc.tudelft.nl/Labs/cluster-intro.asp) (DCSC members only. You may need to log in with your NetID)
* [https://hpcwiki.tudelft.nl/](https://hpcwiki.tudelft.nl/)

Note that hpc06 uses the TORQUE (not SLURM) queuing system to distribute work over its nodes.

Here is an artist's impression of an hpc06-like cluster (images thanks to Pixabay [1](https://pixabay.com/illustrations/snail-silhouette-to-crawl-animal-1314465/) [2](https://pixabay.com/vectors/rabbit-animal-logo-pet-bunny-6577849/) [3](https://pixabay.com/vectors/rabbit-animal-bunny-hare-ears-2798808/) [4](https://pixabay.com/vectors/hare-rabbit-silhouette-animal-fur-5467204/)):

![Artists impression of hpc06](./artists_hpc06.png)

When you log in, you enter at a login node. The power of a cluster is in the worker nodes and their cores or processors. TORQUE is used to distribute work over the available nodes and cores.

Never run a compute intensive job on the login node of the cluster. You may prevent other people from logging in. Use the queuing system to send your job to a worker node. 

hpc06 has limited storage and no backup. You should think about where you want to store changes to your code (e.g. GitHub or GitLab) and where you want to store your data.

To work on hpc06, you can use a Linux command line interface (CLI). There is no graphical user interface (GUI) available. You can learn how to use a command line with this [Software Carpentry lesson](https://swcarpentry.github.io/shell-novice/).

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

If you want to copy several files, you could consider grouping and compressing them into a 'tar' first:
```shell
tar zcvf <transfer name>.tar.gz <file01> <file02>
```
and then restoring them after the transfer:
```shell
tar zxvf <transfer name>.tar.gz
```
Note the difference between `zcvf` to create and `zxvf` to extract.

There are more options and more user friendly ways to copy files. See the detailed documentation mentioned at the top of this page.
