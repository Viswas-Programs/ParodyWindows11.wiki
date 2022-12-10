# Welcome to the ParodyWindows11 wiki!

## About: -
This is a project where I try to imitate Operating Systems with GUI modules fully in python.
Do note however that this parody Operating system works with your file system with the 'os' module and many others, either to copy\cut files, view files, or look up on your system settings.

## Why? -
Just because I can ;)

## Documentation: -
-Class Apps(object):-> This one has all the in-built apps, and the command to run the apps with the appropriate parameters to the app.

-Class Notifications(object):-> This is the Notification system, it has a list tracking up all the notifications, the time of the notification, and the action to do if the notification is getting clicked on.
You can create it with the aptly named .createNotification() method, shows the notification menu with .showNotificationList() method, and if you want to alert the user depending on the type of the notification, you call the .showNotification() method, it creates a message box, that acts as a popup notification!

-Class GUIButtonCommand(object):-> As the name sounds, it is the GUI feature part, where if some widgets were to be shown, or desktop icons creation, it will happen here, basically it acts as a function to do different things, only when asked for, not with the OS starting.

-def loginVerification():-> This one, obviously, checks the login details. actually, this one is for the Login Button, where this grabs what user has typed in the Username and Password box and checks them.

## Progress -
This is (as of typing) in v1.1.1. Currently, a prototype of desktop icons has been launched in this version, with support for 3rd party apps, that with a loader built-in to the OS. This doesn't need an internet connection if you already installed it, however, the app needs it, to check for updates. Don't expect so many "Windows 11" like features, as it is hard to implement all of them with just tkinter 8.6 of python. (I mean, I am not even using customtkinter for rounded buttons!)

## Foundation and the start -
This project was started as a dummy GUI, single filed program, with just a dummy installer, back in 2021. This was the "Phase 1" of developement. after that, I added more and more features to it, and by the time, it made into a GUI mess, with still the dummy installer, but apps bundled into the installer, so it was just a GUI mess.

Then Phase 3 began, and this is Phase 3 in action, to Fix the GUI Mess. Originally, I planned Phase 3 as a fixing environment to fix phase 2, but I thought to redevelop it. 
And this is it!

## How to contribute?
### Code Contributions
You can clone this project, and just change it and then make a PR to this main project, and I will merge it if it's good :)

### 3rd party apps
You can create third party apps for this parody OS too! You need to create the app with the suffix of (ignore quotes) "SETUP". 

so for example, "aSETUP.py" should be the main file name. 

### Adding your app to the software store [IN DEVELOPEMENT!]
This is currently not implemented yet, however, the development is going to start for this feature. will update as accordingly.