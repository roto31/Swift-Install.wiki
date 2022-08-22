# Swift-Install Script Configuration 

The configuration of the Swift-Install script is simply adding the applications after the "selectvalues=" string separated by comma with no spaces. If the application label in Installomater ends in "pkg" add that to the end as well so it matches it to the correct label in the Installomater script ex. "Firefox Pkg. 


**Script Snippet**
````
#Variables
dialogApp="/usr/local/bin/dialog"
title="Select Your Application"
message="The below applications are available to install for your computer. Please select from drop down below"
icon="/System/Applications/App Store.app/Contents/Resources/AppIcon.icns"
selecttitle="Available Applications"
selectvalues="Firefox Pkg,Atom,Brave,Keka,Microsoft Edge,Opera,Google Chrome Pkg,Slack, Universal Type Client"
````
**How it appears in the script with your preferred text editor**

<img width="1028" alt="Screen Shot 2022-08-21 at 5 28 17 PM" src="https://user-images.githubusercontent.com/47955141/185811669-93e8f355-b51f-4825-9848-0c3cfb9b8ae9.png">



**When the swiftDialog window appears and you click on the dropdown it will appear like this:**


<img width="622" alt="Screen Shot 2022-08-21 at 5 15 38 PM" src="https://user-images.githubusercontent.com/47955141/185811718-c210731b-7fd9-4f57-bf74-8122bd1e9ab8.png">


## Installing Keka via Swift Install
[![Keka Install](https://i9.ytimg.com/vi/-GL3XIbYG6Y/mq2.jpg?sqp=CLCtjJgG&rs=AOn4CLCWjmJqyM6L-GDN1pcs-_1hOTnn4g)](https://www.youtube.com/watch?v=-GL3XIbYG6Y)




