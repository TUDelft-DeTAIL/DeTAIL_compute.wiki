Julia 1.7.1 is installed on the hpc06 at `/home/everybody`. To use it, you need to add its location to the `$PATH` environment variable. The path is where hpc06 looks for programs to execute.
```shell
export PATH="$PATH:/home/everybody/julia-1.7.1/bin"
```
You can check that Julia has been added to the `$PATH` with:
```shell
echo $PATH
```
You can check which version of Julia hpc06 will use with:
```shell
which julia
```
The change to your `$PATH` is only valid in your current shell session and will be lost when you log out.
To make the change permanent, move to your `$HOME` directory (`/home/<NetID>` or `~` for short) and edit a file called `.bashrc`.
If the file doesn't already exist, you can create a new one.
Add this line at the end:
```shell
export PATH="$PATH:/home/everybody/julia-1.7.1/bin"
```

Also make a file called `.bash_profile`, in your `$HOME` directory, with this content:
```shell
# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

export PATH
```
Log out and in again for the changes to take effect.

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

## Installing a different version of Julia
To use your own version of Julia on the hpc06, you need to download and unzip it. 
Starting in your `$HOME` directory, type these commands (for version 1.6.3):
```shell
wget https://julialang-s3.julialang.org/bin/linux/x64/1.6/julia-1.6.3-linux-x86_64.tar.gz
tar zxvf julia-1.6.3-linux-x86_64.tar.gz
rm julia-1.6.3-linux-x86_64.tar.gz
```
You can use your new version by calling it directly:

```shell
~/julia-1.6.3/bin/julia
```

or by changing the version in your `$PATH`:
```shell
export PATH="~/julia-1.6.3/bin:$PATH"
```
Don't forget to add this line to your `.bashrc` file if you want to use this version every time.

You may want to move your `julia-<version-number>` directory to `/home/everybody/` so that everybody can use it.
