#todo: Needs a lot more work...

Create a directory for your job.

Create a job file, e.g.:
```shell
#PBS -l nodes=1:ppn=1:typel
# Mail me when the job ends for any reason
#PBS -m ae
# This is my email address
#PBS -M <name>@tudelft.nl

# Go to the directory where I entered the qsub command
cd $PBS_O_WORKDIR

# Activate the Julia version I want, hopefully coming soon
# module load julia/1.6.3

echo "$PATH is"
echo $PATH
echo "Current working directory is"
pwd
echo "Version of Julia"
which julia
julia -v
echo "Program to run"
cat hello.jl
echo "running the job..."
julia hello.jl
```
Submit the job:
```shell
qsub <name_of_job_file>
```
You will get output:
```shell
<jobID>.hpc06.hpc
```
Need to abort the job?
```shell
"qdel <jobID>"
```
Check the status:
```shell
qstat -nau <netID>
```
Output in `jobfile.o\<jobID>` (hopefully, the error file `jobfile.e\<jobID>` is empty):
```shell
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