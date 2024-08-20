# LocalWorkspaceSync Requirement
## Overview
We need a simple backup mechanism for critical folders in our system. The backup should be stored in a different drive than the system drive where the OS exists.  In the event of an OS crash, the files are still accessible in the external drive, which can be restored once the OS has been fixed or reinstalled.  The backup will not have any revisions rather it would have only one copy based on the last backup.
## Requirements
- The backup should be taken in a regular cadence to a drive which is outside of the system (must have). 
- The configuration should be simple (must have).
	- list of folders to backup
	- any exclude file/folder patterns within the to be backup folders
	- destination location. 
	- Period of backup execution
- The configuration will be provided in a JSON file (must have). 
- The script should be operating system agnostic (nice to have).
## Design
We will be developing product using `Python` language.  This will have 2 scripts - `LocalWorkspaceSyncConfig` and `LocalWorkspaceSyncExecutor`. 

**LocalWorkspaceSyncConfig**
`LocalWorkspaceSyncConfig` is responsible for reading the configuration file and setting up the scheduled job/cron job. It will also interact with the user to update the configurations in the configuration file. The configuration file will be stored in `/home/<username>/.localworkspacesync`.  The configuration itself will be stored in the json format. Here is a sample configuration file
```json
{
	"folders_to_backup": [
							"folder1",
							"folder2"
						],
	"destination_folder": "destination_folder",
	"exclude_file_folder_patterns": [
									],
	"execution_time": "16:30",
	"log_folder": "/var/log/LocalWorkspaceSync" 
}
```

The script will have 3 modes - install, update, uninstall

`./LocalWorkspaceSyncConfig --install`
This will run an interactive mode asking following questions - 
- List folders to backup - a comma separated list of full paths
- Destination folder - root folder where the backup needs to be created
- Exclude File Folder Patterns  - comma separate list of patterns which needs to be excluded from backup
- Execution Time - At what time daily it should execute the backup
Based on the above inputs, it will create the configuration file at location `/home/<username>/.localworkspacesync/config.json`. Once the configuration file created, it will create a cron job which runs daily at time as mentioned by the `ExecutionTime` and it will execute `LocalWorkspaceSyncExecutor`.  It will also create the necessary folders needed for the LocalWorkspaceSyncExecutor execution.

`./LocalWorkspaceSyncConfig --update`
This will again ask the same questions as that of `install` option. It will update the configuration file and also update the cron job's time if needed.

`./LocalWorkspaceSyncConfig --delete`
This will delete the cron job created.
To setup cron job, we will use `python-crontab` module - https://pypi.org/project/python-crontab/

**LocalWorkspaceSyncExecutor**
`LocalWorkspaceSyncExecutor` is responsible for actually performing the backup of the folders as mentioned in the configuration file at  `/home/<username>/.localworkspacesync/config.json`. This will get executed as cron job. This will do an walk on the folders listed in the configuration file. It will put all the logs in location `/var/log/LocalWorkspaceSync/application.log`. For each of the files & folders in the to be backed up folder, it will do the following things - 
- If corresponding folder/file matches one of the exclude patterns ignore them.
- If corresponding folder/file does not exists in the destination location, copy the file/folder to the destination location.
- If corresponding folder/file does exists in the destination location, verify the modification time between actual folder and destination folder. Copy the file only if there is mismatch.

## Task Breakdown
| TaskId | Task                                                                          |
| ------ | ----------------------------------------------------------------------------- |
| M1     | Setup Project Repository in Github                                            |
| M2     | Setup the initial LocalWorkspaceSyncConfig Script                             |
| M3     | Setup the initial LocalWorkspaceSyncExecutor Script                           |
| M4     | Develop the install option of the LocalWorkspaceSyncConfig Script             |
| M5     | Write the Configuration File                                                  |
| M6     | Create the Cron job based on the user input                                   |
| M7     | Develop the update option of the LocalWorkspaceSyncConfig Script              |
| M8     | Develop the delete option of the LocalWorkspaceSyncConfig Script              |
| M9     | Read configuration in the LocalWorkspaceExecutor Script                       |
| M10    | List all the sub files and sub folders based on the configured folder         |
| M11    | Copy the folders to the destination location                                  |
| M12    | Exclude files and folders based on the modification time                      |
| M13    | Exclude files and folders based on the exclusion pattern set in configuration |
| M14    | End to End testing                                                            |

