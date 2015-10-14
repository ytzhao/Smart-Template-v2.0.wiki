### Welcome to the Smart-Template-v2.0 wiki!

#### Introduction and Acknowledgement
This work is funded by National Institutes of Health(R41CA192446).

Author: Yuting Zhao, INP Toulouse - ENSEEIHT


Contact: yuting.zhao@outlook.com

#### Module Description
The Smart Template module can establish the communication connection with the Smart Template Robot device which produced by Surgical Planning Laboratory at Brigham and Women's Hospital and Physical Sciences Inc. Another feature of this module is to determine the angulated needle insertion planning path for prostate biopsy. The users can configure the connection settings and use template configuration file formatted in CSV (!!! ONLY support 2 types of template now).

#### Use Cases
N/A

#### Tutorials
###### INSTALLATION
This module is not available in Slicer Extension. Please obtain the source code from [Git repository](https://github.com/ytzhao/Smart-Template-v2.0) to your local folder and add it into 3D Slicer by following the instruction.

1. Start 3D Slicer
2. Select "Edit" in the top menu bar -> "Application Settings"


![](https://github.com/ytzhao/Smart-Template-v2.0/blob/images_wiki/images_wiki/edit.png)


3. Select "Modules" on the left side of the pop-up settings window
4. In the "Additional module paths" section, click ">>" -> "Add" -> Choose your source code path
5. Click "OK" to save the changes in the settings
6. Restart 3D Slicer 

===
###### EXAMPLE DATA
Example template data is in the downloaded folder "Config". This file includes:
ProstateTemplate.csv (Example template configuration file)

===
###### STEP BY STEP INSTRUCTION
From the Modules menu, go to "IGT" -> "Smart Template", the panel of the module looks:

First, set up the configurations in "Configuration":
* Hostname: the default value is "localhost", you can change it with IP address;
* Port Number: the default value is "10000";
* Choose "14\*7 Old template"; (!!! TODO: update the controller part to be available for the 9\*7 New template)
* Template Config File: Click the button next to the text input, and choose the "ProstateTemplate.csv" which is in the Config folder in the source.

If you check the option "Show Template" in "SNRMRRobot Controller" panel, you will see the model in the 3D viewer.

Then, establish the connection with the Smart Template device. Open the port at controller part and set the controller software to be "waiting" status! Click the button "Connect" in "SNRMRRobot Controller". If it is successful, you could see the "Connection status" in "SNRMRRobot status" becomes "Connected" as below:

Next, do Z-frame registration, click the button "Registration", the module will automatically send out the registration matrix to the robot controller software (!!! TODO: now the default registration matrix is identity matrix). If the robot controller software successfully receives the registration matrix, it will send back the registration time to 3D Slicer. The time will be displayed in "Registration time" as below:

You can set the targets by using Markups, then the targets group can be selected in the pop-up "Select a MarkupsFiducial" menu.

The top table lists all the MarkupsFiducial targets with "Name", "Hole", "Depth(mm)", "Position(RAS)".

Choose one of the targets from the list table and then set up the "Number of Optional Path", the default value for the optional path is 1.

Click "Generate Path" button, the module automatically generates the planning insertion path and lists the results in the bottom table.

If you choose one of the optional paths from the table, you will see the chosen path is highlighted with XXXXX color in 2D/3D viewer.

Then, if you choose the path from the bottom list, click "Send Target" button, a pop-up window will show up to ask you for a double check with the path information. 

By clicking the "Disconnect" button, the communication with the Smart Template device will disconnect. (!!! TODO: reconnect)

#### Panels and their use
N/A

#### Similar Modules
N/A

#### References
N/A

#### Information for Developers
N/A

