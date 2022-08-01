# Swift-Install Script Configuration 

The configuration of the Swift-Install script is adding the applications you would like to make available and editing the text you would like to appear in the dialog window. The top portion of the script contains the variables to add based on their labels Installomater and the common name as well as the variable. Once you have added the variables and their Common names add the Common Name to the _selectvalues_ variable shown in the lowest script snippet in (shown in red in picture of script). These are the only variables you will need to change and portion you will add to.



**Script Snippet**

    #Variables
    #Applications - Add any Application here with its Installomater label as the variable and Common Name after.Add the common name to the    "selectvalues" under swiftDialog variables. 
    #swiftDialog variables.`
    firefoxpkg="Firefox"`
    atom="Atom"`
    brave="Brave"`
    
    #Default path to Installomater
    path="/usr/local/Installomator/Installomator.sh"
    
    #swiftDialog variables
    title="Select Your Application"
    message="The below applications are available to install for your computer."
    selecttitle="Applications Available"
    selectvalues="Firefox,Atom,Brave"    

**How it appears in the script with your preferred text editor**

<img width="1434" alt="Screen Shot 2022-08-01 at 12 47 09 AM" src="https://user-images.githubusercontent.com/47955141/182074315-6d0c3e4f-3ad0-4c32-9e9d-002afd0ba2b9.png">


**When the swiftDialog window appears and you click on the dropdown it will appear like this:**


<img width="826" alt="Screen Shot 2022-07-31 at 8 45 13 PM" src="https://user-images.githubusercontent.com/47955141/182074828-5259c90a-e578-4e9a-a21b-cc61b6d7abe1.png">

 
