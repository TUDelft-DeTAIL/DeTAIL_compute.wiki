At some point, you are probably going to use Julia [registered packages](https://github.com/JuliaRegistries/General), or maybe even make and use your own packages.

Before you use a package for the first time, you need to install it on the system. Once installed, it can be used by all your Julia programs on that laptop or cluster. This sounds great, but is not always what you want.

Some packages are dependent on other packages. Sometimes your code will depend on a specific version of a package. If you install that specific version, it may break a piece of code in another project that requires a different version.

Packages and dependencies can get complicated quickly. Fortunately, Julia has its own built-in development environment manager. You can find the [documentation here](https://pkgdocs.julialang.org/v1.2/environments/). [Here is a useful Jupyter Notebook](https://github.com/AaltoRSE/julia-introduction/blob/master/notebooks/07_creating_packages.ipynb) developed by the Aalto Research Software Engineers that explains these concepts well.

Here is an example that you can try on hpc06:
```shell
cd ~  # go to your home directory
mkdir packenvs  # create a new directory
cd packenvs  # ...and move into it

julia
julia> using Pkg  # package is always available
julia> Pkg.activate(".")  # activate the environment. It will be created if it doesn't already exist
julia> Pkg.add("Primes")  # install the Primes package
julia> using Primes
julia> primes(0,10)
2
3
5
7

julia> exit()
```
This will create `Manifest.toml` and `Project.toml` in your `packenvs` directory. These files contain the information that Julia needs to recreate the package environment.

Note that `using Primes` will cause an error, unless you activate your `packenvs` environment first (...or you have already installed the Primes package into the general environment).

Here's an example jobfile for the hpc06:
```shell
#PBS -l nodes=1:ppn=1:typel
cd $PBS_O_WORKDIR

# record where you submitted the job from
echo "Current working directory is"
pwd
echo

# record which Julia is used:
echo "Version of Julia"
which julia
julia -v
echo

# Setting an environment variable helps to reduce typing mistakes
export JULIA_FILE="./primes.jl"

# It's useful to have a reminder in the output file of what you are running.
echo "Program to run"
cat $JULIA_FILE
echo

# Now run the job:
echo "running the job..."
# the '--project=.' flag is equivalent to:
# using Pkg
# Pkg.activate(".")
julia --project=. $JULIA_FILE

```

and here is the output:
```shell
Current working directory is
/home/<NetID>/packenvs

Version of Julia
/home/<NetID>/julia-1.6.3/bin/julia
julia version 1.6.3

Program to run
using Primes
println(primes(0,10))

running the job...
[2, 3, 5, 7]
```
