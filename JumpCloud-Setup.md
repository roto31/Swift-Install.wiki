## JumpCloud Setup

1. Use the JumpCloud Software Management function under Device Management to add [swiftDialog](https://github.com/bartreardon/swiftDialog/releases/download/v1.11.1/dialog-1.11.1-2839.pkg) and [Installomater](https://github.com/Installomator/Installomator/releases/download/v9.2/Installomator-9.2.pkg) as available software. 

<img width="217" alt="Screen Shot 2022-07-31 at 8 51 13 PM" src="https://user-images.githubusercontent.com/47955141/182053383-27750982-4567-49fe-a3b0-f9c7e8f18a33.png">

<img width="1124" alt="Screen Shot 2022-07-31 at 8 51 41 PM" src="https://user-images.githubusercontent.com/47955141/182053397-0c559a92-d961-40a2-8bcc-1376f8ab20c3.png">

2. Scope accordingly

3. Add new Command from JumpCloud Commands Menu to add Swift-Install.sh script to "/Users"

*Note: For my purposes I did this as an install from my GitHub for ease of use. I would recommend forking my GitHub, then making the script edits there and then use the below script format. Alternatively you can also copy and paste the RAW script into your favorite text editor. Add the script as a file and specify an installation path at the bottom of the same page where it shows "Upload File" (shown in screenshot below).

**Script to add to Command section**:

`#!/bin/bash

#Download Swift-Install

sudo curl -o /Users/Swift-Install.sh "https://raw.githubusercontent.com/roto31/Swift-Install/main/Swift-Install.sh"

#Make Swift-Install Executable

sudo chmod 755 /Users/Swift-Install.sh


<img width="1525" alt="Screen Shot 2022-08-21 at 6 23 16 PM" src="https://user-images.githubusercontent.com/47955141/185813336-288a5667-5b24-4199-8f02-9585f4c1dc8e.png">

<img width="1192" alt="Screen Shot 2022-08-22 at 12 53 35 AM" src="https://user-images.githubusercontent.com/47955141/185842131-57e5bc02-5dde-41c5-a30e-5edbff2dadb8.png">





4. Download Swift-Install .pkg file [here](https://github.com/roto31/Swift-Install/releases/download/Latest/Swift-Install.pkg) and upload to JumpCloud via the Software Management function under Device Mangagement. 


<img width="1498" alt="Screen Shot 2022-08-01 at 12 20 16 AM" src="https://user-images.githubusercontent.com/47955141/182071910-ad0b9f27-5dfc-43b7-b924-d46050a561e2.png">


