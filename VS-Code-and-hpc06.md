> **_REMEMBER:_**
Do not run computations in VS Code. Your computation would run on the login node, and may prevent others from logging in. 
See [TORQUE jobs](./TORQUE-jobs).

See [VS Code documentation](https://code.visualstudio.com/docs/remote/ssh) for a diagram and more details.

## First time
First install the VS Code [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

In VS Code press `F1` to open the command palette.

Type and select `Remote-SSH: Connect to Host...`

Type in `ssh <NetID>@hpc06.tudelft.net`. You will be asked which `config` file to use, the default is fine. You may be prompted to enter your password (unless you have set up ssh-keys). Select `Linux` as the platform of the remote host. Click on `Connect`.

A new window will open and you may be prompted for your password again. It may take some time to set things up. You can see which computer environment you are working in at the bottom left corner of the VS Code window:

![Active connection](./Active-connection.png)

You can close the connection with `File -> Close Remote Connection`.

## Next times
The `Remote Explorer` is now in the activity bar at the left of the VS Code Window.

![Remote Explorer](./Remote-Explorer.png)

Click it and then make sure `SSH Targets` is selected at the top of the window. Click on the `Connect to Host in New Window` icon to the right of `hpc06.tudelft.net`. In the new window, enter your password when prompted.

Select a folder to open and enter your password when prompted.

> **_REMEMBER:_**
Do not run computations in VS Code when connected to hpc06. Open a VS Code terminal pane and use `qsub` instead. 
See [TORQUE jobs](./TORQUE-jobs).