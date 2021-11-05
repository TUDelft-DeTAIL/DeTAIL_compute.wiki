> **_REMEMBER:_**
Do not run computations in VS Code. You would be running on the login node, which could prevent others from logging in. 
See [TORQUE jobs](./TORQUE-jobs).

See [this page](https://code.visualstudio.com/docs/remote/ssh) for a diagram and more details.

## First time
Install the VS Code [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

In VS Code press `F1` to get to command palette.

Select `Remote-SSH: Connect to Host...`

Enter `ssh <NetID>@hpc06.tudelft.net`. You will be asked which config file to use. The default works fine. Select `Linux` as the platform of the remote host. Click on `Connect`.

A new window will open. You will be prompted for your password (unless you use keys). It will take a while for things to set up. You can see where you are at the bottom left corner of this new window.

When you are finished, you can close the connection with `File -> Close Remote Connection`.