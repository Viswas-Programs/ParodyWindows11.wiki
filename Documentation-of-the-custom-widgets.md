# dwm.py

This handles all the window management operations like dragging a window, closing, minimizing, and theme changing on demand.

To use this, in your app: Just call the `createTopFrame()` function with the required parameters. 

Make sure you use grid, or if you're using something else that doesn't go with grid, make a mainframe with grid and then convert your code
The reason is: the DWM frame will take up row=1, column=0 of the main window. 

The main documentation here-

## External methods intended for use:
### createTopFrame() [function]:
This function is designed to do `root.overrideredirect(True)` on the window, giving control of the window to the shell.
Dragging, Focus, and Closing/Minimizing the window happens here.

This stores the given root window, the initial app name, label, and the close button (this is for theming but not affecting the close button).

This theoretically also handles window previews from the taskbar, however it doesnt work in most linux system due to the host OS blocking the ImageGrab.bbox() function due to a display server error. (In my case with WSL2, an error with X11 comes up).
 
This function handles parameters of: 
`def createTopFrame(root: tkinter.Tk, T_FG: str, T_BG: str, iconName: str, appName: str, PID: int, destroyFunc=None):`

* root (a tkinter.Tk object)
* T_FG (string of the foreground/text colour)
* T_BG (string of the background colour)
* iconName (string of the icon name to be pulled from the loaded icons or from ProgramFiles/Icons/)
* appName (string of the app name to be displayed in the title bar) 
* PID (process ID in integer)
* destroyFunc=None: By default its none, so it uses a default function. If given, this function will be called when the user hits the "X" button.

It returns the DWMFrame (The frame that contains the title bar and stuff), Incase if you're going to access it sometime later. 

Example: If you're going to use the custom Menu object that I've written, you can use this DWMFrame return to give it to that class. 

### close(PID):
`def close(PID):`
This function is the default function called when `destroyFunc` isn't provided in `createTopFrame()` and the user clicks on the "X" button
This also is used in the task manager to end a process by default

It first calls the .destroy() method on the given root object, preferrably the tkinter.Tk() window
Then it calls the `callHost.acknowledgeEndTask()` method to let the shell know that the process is closed

This function handles parameters of:
* PID: integer of the concerned process ID

### title(newTitle=None, PID=0):
`def title(newTitle=None, PID=0):`
This function is used as a redirect function, overriding the existing tkinter.Tk's title function. This overriding is usually done by the `createTopFrame()` method, where the PID is auto-filled when you call that method with the PID given as the parameter. So, it behaves normally just like the tkinter.Tk's title function

If newTitle is none (not provided, or a falsely value), then it returns the existing title of the window.
If it's provided, then it sets the window's title to newTitle

This function handles the parameters of: 
* newTitle=None: Already explained above, and it expects a string value to set the title to, or a falsely value to skip
* PID=0: Usually autofilled by createTopFrame, but if used standalone, expects the integer form of the process ID of the window

Returns the title of the window

### focus(PID, *args):
`def focus(PID, *args):`

This function minimizes or returns normal state of the window depending on the previous state of the window with the concerned process ID
It checks whether the state of the window is normal. If yes, it changes state to "withdrawn", and vice-versa.

This is automatic, and if you want to set a manual focus, scroll below to the `setFocus` function

This function handles the parameters of: 
* PID: An integer form of the process ID to auto-swap the focus of the window with the concerned process ID
* *args: Escape for any event parameters.

Returns the new state of the widget as string
(WRITTEN AS OF 19:36 IST AT 07/03/2025. MORE DOCUMENTATION COMING SOON)