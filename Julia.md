To use your own version of Julia on the hpc06, you need to download the version of interest, unzip it and add its location to the `$PATH` environment variable. The path is where hpc06 looks for programs to execute. These are the commands for version 1.6.3, starting in your `$HOME` directory (/home/\<NetID>):
```shell
wget https://julialang-s3.julialang.org/bin/linux/x64/1.6/julia-1.6.3-linux-x86_64.tar.gz
tar zxvf julia-1.6.3-linux-x86_64.tar.gz
rm julia-1.6.3-linux-x86_64.tar.gz
export PATH="$PATH:~/julia-1.6.3/bin"
```
To make sure hpc06 can find your version of Julia every time you open a shell, you need to add the last line above(`export PATH="$PATH:~/julia-1.6.3/bin"`) to the end of a file called `.bashrc` in your `$HOME` directory.

Also make file called `.bash_profile`, in your `$HOME` directory, with this content:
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

> **_NOTE:_**
Remember not to run compute intensive calculations on the login node. See TORQUE.