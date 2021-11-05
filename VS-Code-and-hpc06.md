> **_REMEMBER:_**
Do not run computations in VS Code. You would be running on the login node, and may prevent others from logging in. 
See [TORQUE jobs](./TORQUE-jobs).

See [VS Code documentation](https://code.visualstudio.com/docs/remote/ssh) for a diagram and more details.

## First time
Install the VS Code [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

In VS Code press `F1` to open the command palette.

Type and select `Remote-SSH: Connect to Host...`

Enter `ssh <NetID>@hpc06.tudelft.net`. You will be asked which config file to use. You can use the default. You may be prompted to enter your password (unless you have set up ssh-keys). Select `Linux` as the platform of the remote host. Click on `Connect`.

A new window will open. You will be prompted for your password again. It will take a while to set things up. You can see where you are at the bottom left corner of the MS Code window:

![Active connection](./Active-connection.png)

When you are finished, you can close the connection with `File -> Close Remote Connection`.

## Next times
The `Remote Explorer` is now in the activity bar at the left of the VS Code Window.

![Remote Explorer](./Remote-Explorer.png)

Click it and then make sure `SSH Targets` is selected at the top of the window. Click on the `Connect to Host in New Window` to the right of 'hpc06.tudelft.net'.

Select a folder to open.

You may have to enter your password more than once.

> **_REMEMBER:_**
Do not run computations in VS Code when connected to hpc06. Open a VS Code terminal pane and use `qsub` instead. 
See [TORQUE jobs](./TORQUE-jobs).