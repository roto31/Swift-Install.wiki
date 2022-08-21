## JumpCloud Setup

1. Use the JumpCloud Software Management function under Device Management to add [swiftDialog](https://github.com/bartreardon/swiftDialog/releases/download/v1.11.1/dialog-1.11.1-2839.pkg) and [Installomater](https://github.com/Installomator/Installomator/releases/download/v9.2/Installomator-9.2.pkg) as available software. 

<img width="217" alt="Screen Shot 2022-07-31 at 8 51 13 PM" src="https://user-images.githubusercontent.com/47955141/182053383-27750982-4567-49fe-a3b0-f9c7e8f18a33.png">

<img width="1124" alt="Screen Shot 2022-07-31 at 8 51 41 PM" src="https://user-images.githubusercontent.com/47955141/182053397-0c559a92-d961-40a2-8bcc-1376f8ab20c3.png">

2. Scope accordingly

3. Add new Command from JumpCloud Commands Menu to add Swift-Install.sh script to "/Library/Application Support/Dialog"

**Script to add to Command section**:

`#!/bin/bash

#Download Swift-Install

sudo curl -o /usr/local/lib/Swift-Install.sh "https://raw.githubusercontent.com/roto31/Swift-Install/main/Swift-Install.sh"

#Make Swift-Install Executable

chmod 755 /usr/local/lib/Swift-Install.sh/Swift-Install.sh


<img width="1527" alt="Screen Shot 2022-08-21 at 5 22 08 PM" src="https://user-images.githubusercontent.com/47955141/185811456-2614c3c4-f34a-445f-b8e7-c3af2fdb933e.png">





4. Download Swift-Install .pkg file [here](https://github.com/roto31/Swift-Install/releases/download/Latest/Swift-Install.pkg) and upload to JumpCloud via the Software Management function under Device Mangagement. 


<img width="1498" alt="Screen Shot 2022-08-01 at 12 20 16 AM" src="https://user-images.githubusercontent.com/47955141/182071910-ad0b9f27-5dfc-43b7-b924-d46050a561e2.png">


