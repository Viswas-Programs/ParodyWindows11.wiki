# Welcome to the ParodyWindows11 wiki!

## About:-
This is a project where I try to imitate Operating Systems with GUI modules fully in python.
Do note however that this parody Operating system works with your file system with the 'os' module and many others, either to copy\cut files, view files, or look up on your system settings.

## Why?:-
Just because I can ;)

## Documentation:-
-Class Apps(object):-> This one has all the in-built apps, and the command to run the apps with the appropriate parameters to the app.

-Class Notifications(object):-> This is the Notification system, it has a list tracking up all the notifications, the time of the notification, and the action to do if the notification is getting clicked on.
You can create it with the aptly named .createNotification() method, shows the notification menu with .showNotificationList() method, and if you want to alert the user depending on the type of the notification, you call the .showNotification() method, it creates a message box, that acts as a popup notification!

-Class GUIButtonCommand(object):-> As the name sounds, it is the GUI feature part, where if some widget were to be shown, or desktop icons creation, it will happen here, basically it acts as a function to do different things, only when asked for, not with the OS starting.
-def loginVerification():-> This one, obviously, checks the login details. actually, this one is for the Login Button, where this grabs what user has typed in the Username and Password box, and checks them.
