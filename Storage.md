To learn more about storage options, please see [this information](https://www.tudelft.nl/library/research-data-management/r/beheer/storage), provided by the TU Delft library.

> **_REMEMBER:_**
No backups will be made of your files on the hpc06. If you delete something, even by accident, it is gone forever. Making backups is your own responsibility.

Transferring files to and from your laptop is described at the end of the [hpc06 page](./hpc06).

Alternatively, you can transfer files to the TU Delft network storage drives, directly from the cluster. (Details may change over time. October 2021.)

* Personal Drive (H:)
  - /tudelft/\$USER/staff-homes/\<first initial of your surname>/\<NetID>
  - 8 GB
  - Data classification: Normal – Sensitive – Critical
  - No sharing

* Staff Group Data (M:) Data storage for departments
  - /tudelft/\$USER/staff-group/3me/dcsc
  - 50 GB, can be extended
  - Data classification: Normal
  - Shares automatic with department
  - Share based on TU Delft organisation structure

* Project Data (U:) Data storage for researchers
  - /tudelft/\$USER/staff-umbrella/\<project name>
  - 250 GB, can be extended
  - Data classification: Normal – Sensitive – Critical
  - Group based access (owner manages)

Requests for a Project Drive or for more storage should be sent to your [FIM (Faculty ICT Manager)](https://intranet.tudelft.nl/en/-/faculty-it-manager).

For more information on accessing these drives from the hpc06 see ['How to access your Windows network shares'](https://hpcwiki.tudelft.nl/index.php/How_to_log_in#How_to_access_your_Windows_network_shares).

If you are working on a TU Delft managed Windows laptop and you are on the campus network, or are connected via eduVPN, the network drives mentioned above will appear automatically in your File Explorer.

If you are working on a Mac, and you are on campus or are connected via eduVPN, you can access these drives from the Finder. Choose `Go -> Connect to Server` and then enter
* `smb://tudelft.net/staff-homes/<\<first initial of your surname>/\<NetID>` for your personal drive
* `smb://tudelft.net/staff-groups/` for the group drive, or
* `smb://tudelft.net/staff-umbrella/` for a project drive

For alternative ways to access these drives, [see here](https://webdata.tudelft.nl/).
