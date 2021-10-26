To use your own version of Julia on the hpc06, you need to download it, unzip it and add its location to the `$PATH` environment variable. The path is where hpc06 looks for programs to execute.
Log into hpc06 and type these commands (for version 1.6.3), starting in your `$HOME` directory (/home/\<NetID> or `~` for short):
```shell
wget https://julialang-s3.julialang.org/bin/linux/x64/1.6/julia-1.6.3-linux-x86_64.tar.gz
tar zxvf julia-1.6.3-linux-x86_64.tar.gz
rm julia-1.6.3-linux-x86_64.tar.gz
export PATH="$PATH:~/julia-1.6.3/bin"
```
To make sure hpc06 can find your version of Julia every time you open a shell, you need to add the last line above(`export PATH="$PATH:~/julia-\<version_number>/bin"`) to the end of a file called `.bashrc` in your `$HOME` directory. If it doesn't already exist, you can make a new one.

Also make a file called `.bash_profile`, in your `$HOME` directory, with this content:
```shell
# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

export PATH
```
You now have all you need to run your preferred version of Julia on the hpc06.

You can always check that Julia has been added to the `$PATH` with:
```shell
echo $PATH
```
You can check which version hpc06 will use with:
```shell
which julia
```

> **_REMEMBER:_**
Do not run compute intensive calculations on the login node. See [TORQUE jobs](./TORQUE-jobs).

You can run Julia on the login node interactively by typing `julia`. However, you should only do this to install packages:
```shell
julia> using Pkg
julia> Pkg.add("Example")
```
or to check that a package is installed:
```shell
julia> using Example  # this should not give an error
julia> exit()
```
Packages you install will be pre-compiled and stored in your `~/.julia` directory. See also [Packages and Dependencies](./Packages-and-Dependencies).