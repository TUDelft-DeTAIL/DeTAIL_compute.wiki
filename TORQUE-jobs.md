To run your a program on a cluster, you will need a job file to tell the cluster what you need and how to run the program. It's a good idea to create a new directory that contains your job file, your program file(s) and any additional files you may need.

In this directory, you can consider using Julia's built-in development environment manager to handle dependencies. See [Packages and Dependencies](./Packages-and-Dependencies).

You can find good documentation about the queueing system and how to run a job [here](https://hpcwiki.tudelft.nl/index.php/Main_Page). Below is an example job file. It is a shell script with special comment lines, starting with `#PBS`, which instruct TORQUE on how to handle the script.
```shell
#PBS -l nodes=1:ppn=1:typel
# The first line specifies the number of nodes and
# the number of processors, or cores, per node.
# Optionally, you can specify the type of the node.
# 
# Some jobs take a long time. The following lines tell the
# queueing system to send an e-mail when the job ends
# and where to send it.
#PBS -m ae
#PBS -M <name>@tudelft.nl

# Change to the directory from where you submitted the job
cd $PBS_O_WORKDIR

# Activate the Julia version you want, hopefully coming soon
# module load julia/1.6.3

# check your environment
echo "\$PATH is"
echo $PATH
echo

# record where you submitted the job from
echo "Current working directory is"
pwd
echo

# record which Julia is used:
echo "Version of Julia"
which julia
julia -v
echo

# It's useful to have a reminder of what you are running in the output file:
echo "Program to run"
cat hello.jl
echo

# Now run the job:
echo "running the job..."
julia hello.jl  # this is suitable when running on one core on one node
```
You can now submit the job as follows:
```shell
qsub <name_of_job_file>
```
The response will be:
```shell
<jobID>.hpc06.hpc
```

You can check the status of all your jobs running in the queue with:
```shell
qstat -nau <netID>
```
If you need to abort a job, you will need to know the jobID:
```shell
qdel <jobID>
```
Once the job has finished, you will find 2 files in the directory you submitted the job from:
* `jobfile.o\<jobID>` with the output and
* `jobfile.e\<jobID>` with the errors. Hopefully this is empty

Here is the contents of the output file:
```shell
$PATH is
<...>:~/julia-1.6.3/bin
Current working directory is
/home/<netID>/testjob
Version of Julia
/home/<netID>/julia-1.6.3/bin/julia
julia version 1.6.3
Program to run
println("Hello Susan")
running the job...
Hello Susan
```

To get the most out of the cores and nodes of a cluster, you can consider parallel computing. Julia has four ways to do this. You can find the [Julia documentation here](https://docs.julialang.org/en/v1/manual/parallel-computing/).

If you want to work on a cluster that uses SLURM instead of TORQUE, you may find [this conversion cheat sheet](https://www.msi.umn.edu/slurm/pbs-conversion) useful.
