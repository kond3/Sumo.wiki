# Welcome to the Sumo wiki!
## Program structure schema
![Program schema](https://github.com/kond3/Images/blob/main/Sumo/schema.png)
***
### The program execution follows this steps:
### Initial configuration
**1. Asks the user for id-key pair of the new tenant he wants to set up**
<br>
Credentials are saved under `./creds/new.txt`.

**2. Asks the user if he wants to create a backup archive of logs from previous execution.**
<br>
Eventually, the archive is saved under `./backups/log_date.tar`. This step is performed only if the program actually finds logs from a previous execution.

**3. Asks the user for id-key pair of previous tenant(s) from which he wants to replicate resources on the new one**
<br>
Credentials are saved under `./creds/old_n.txt`.

**4. For each previous tenant inserted, asks what resources he wants to replicate, along with their API url and parameters**
<br>
API url and parameter are taken from `./api/import.txt` and saved under `./import/old_n/resources.txt`.
### Import section
**5. Performs the actual import using the "Get list of all resource" API call for each selected resource**
<br>
See [Sumologic API docs](https://help.sumologic.com/docs/api/) for details. The API returns a single file with a list of all resources (as the name suggests), this file is saved under `./import/old_n/all/resource_name.json`. For example, collector imported from the first old tenant inserted, are saved under `./import/old_001/all/collector.json`.

**6. For each resource, the program extract single file from the list**
<br>
These files are saved under `./import/old_n/resource_name/resource_name_n.json`.
### Upload section
**7. For each resource extracted in the prievious step, the program creates json file ready to be used in the POST query**
<br>
These files are saved under `./upload/reasource_name/old_n/resource_name_n.json`.

**8. For each resource ready to be uploaded, the program shows the total count of resources and asks how the user want to perform the upload step**
<br>
There are three options:
* Basic:     All resources are uploaded at once, without the user interacting    
* Medium:    For each resource the json file is shown, the user can confirm or cancel the uplaod
* Advanced:  For each resource the json file is shown, the user can confirm, cancel the uplaod or change the resource (throug the `nano` editor) and then perform the upload
### Final steps
**9. If errors where encountered, they are listed with the relative resosurces**

**10. All credentials are deleted**
<br>
This is done with 50 iterations of the `shred` command, making them unrecoverable (military standard is 25).

***

## Example of program execution
#### First step
Create all needed id-key pairs through the Sumologic web interface. This is done going to `Administration` -> `Security` -> `Access Key`.

![Step 01](https://github.com/kond3/Images/blob/main/Sumo/Step_01.png)

![Step 02](https://github.com/kond3/Images/blob/main/Sumo/Step_03.png)

#### Actual execution
![Step 03](https://github.com/kond3/Images/blob/main/Sumo/Step_05.png)
![Step 04](https://github.com/kond3/Images/blob/main/Sumo/Step_06.png)
![Step 05](https://github.com/kond3/Images/blob/main/Sumo/Step_07.png)
![Step 06](https://github.com/kond3/Images/blob/main/Sumo/Step_08.png)
![Step 07](https://github.com/kond3/Images/blob/main/Sumo/Step_09.png)
![Step 08](https://github.com/kond3/Images/blob/main/Sumo/Step_10.png)
![Step 09](https://github.com/kond3/Images/blob/main/Sumo/Step_11.png)
![Step 10](https://github.com/kond3/Images/blob/main/Sumo/Step_12.png)
![Step 11](https://github.com/kond3/Images/blob/main/Sumo/Step_13.png)

![Step 12](https://github.com/kond3/Images/blob/main/Sumo/Step_14.png)
![Step 13](https://github.com/kond3/Images/blob/main/Sumo/Step_15.png)
![Step 14](https://github.com/kond3/Images/blob/main/Sumo/Step_16-fotor.png)
![Step 15](https://github.com/kond3/Images/blob/main/Sumo/Step_17-fotor.png)
![Step 16](https://github.com/kond3/Images/blob/main/Sumo/Step_18.png)

![Step 17](https://github.com/kond3/Images/blob/main/Sumo/Step_19-fotor.png)

![Step 18](https://github.com/kond3/Images/blob/main/Sumo/Step_20-fotor.png)
![Step 19](https://github.com/kond3/Images/blob/main/Sumo/Step_21-fotor.png)
![Step 20](https://github.com/kond3/Images/blob/main/Sumo/Step_22.png)
![Step 21](https://github.com/kond3/Images/blob/main/Sumo/Step_23.png)

***
## Notes
All documentation for Sumologic API can be found at [Sumologic API docs](https://help.sumologic.com/docs/api/).
This Wiki can be improved, feel free to contribute!