# dwm.py

This handles all the window management operations like dragging a window, closing, minimizing, and theme changing on demand.

To use this, in your app: Just call the `createTopFrame()` function with the required parameters. 

Make sure you use grid, or if you're using something else that doesn't go with grid, make a mainframe with grid and then convert your code
The reason is: the DWM frame will take up row=1, column=0 of the main window. 

### Important notes: 
This over-rides the root.quit method to call it and then call `callHost.acknowledgeEndTask()` for letting the host know about the closure. 

The main documentation here-

## External methods intended for use:
### createTopFrame():
``def createTopFrame(root: tkinter.Tk, T_FG: str, T_BG: str, iconName: str, appName: str, PID: int, destroyFunc=None):``

This function is designed to do `root.overrideredirect(True)` on the window, giving control of the window to the shell.
Dragging, Focus, and Closing/Minimizing the window happens here.

This stores the given root window, the initial app name, label, and the close button (this is for theming but not affecting the close button).

This theoretically also handles window previews from the taskbar, however it doesnt work in most linux system due to the host OS blocking the ImageGrab.bbox() function due to a display server error. (In my case with WSL2, an error with X11 comes up).
 
This function handles parameters of: 
* root (a tkinter.Tk object)
* T_FG (string of the foreground/text colour)
* T_BG (string of the background colour)
* iconName (string of the icon name to be pulled from the loaded icons or from ProgramFiles/Icons/)
* appName (string of the app name to be displayed in the title bar) 
* PID (process ID in integer)
* destroyFunc=None: By default its none, so it uses a default function. If given, this function will be called when the user hits the "X" button.

It returns the DWMFrame (The frame that contains the title bar and stuff), Incase if you're going to access it sometime later. 

Example: If you're going to use the custom Menu object that I've written, you can use this DWMFrame return to give it to that class. 

### close():
`def close(PID):`

This function is the default function called when `destroyFunc` isn't provided in `createTopFrame()` and the user clicks on the "X" button
This also is used in the task manager to end a process by default

It first calls the .destroy() method on the given root object, preferrably the tkinter.Tk() window
Then it calls the `callHost.acknowledgeEndTask()` method to let the shell know that the process is closed

This function handles parameters of:
* PID: integer of the concerned process ID

### title():
`def title(newTitle=None, PID=0):`

This function is used as a redirect function, overriding the existing tkinter.Tk's title function. This overriding is usually done by the `createTopFrame()` method, where the PID is auto-filled when you call that method with the PID given as the parameter. So, it behaves normally just like the tkinter.Tk's title function

If newTitle is none (not provided, or a falsely value), then it returns the existing title of the window.
If it's provided, then it sets the window's title to newTitle

This function handles the parameters of: 
* newTitle=None: Already explained above, and it expects a string value to set the title to, or a falsely value to skip
* PID=0: Usually autofilled by createTopFrame, but if used standalone, expects the integer form of the process ID of the window

Returns the title of the window

### focus():
`def focus(PID, *args):`

This function minimizes or returns normal state of the window depending on the previous state of the window with the concerned process ID.

It checks whether the state of the window is normal. If yes, it changes state to "withdrawn", and vice-versa.

This is automatic, and if you want to set a manual focus, scroll below to the `setFocus` function

This function handles the parameters of: 
* PID: An integer form of the process ID to auto-swap the focus of the window with the concerned process ID
* *args: Escape for any event parameters.

Returns the new state of the widget as string

### setFocus():
`def setFocus(PID, newState):`

Manually sets focus of the window concerned with the process ID

It calls the tkinter.Tk's state function but with additional calls to .lift and .update the window.

This function handles the parameters of: 
* PID: Integer of the process ID of the window
* newState: String of the new state of the window.

Returns nothing, since there's no return statements.

### getFocus():
`def getFocus(PID):`

Returns the current focus state of the window with the concerned process ID.

### changeThemeForAllApps():
`def changeThemeForAllApps(newBg, newFg):`

Changes theme for all apps under the control of the window manager (Basically, all instances stored under `MANAGED_DWM_INSTANCES`).

It changes the background, and tries to change foreground of all widgets, and if an error shows up that foreground is not applicable for the widget, it skips it instead of stopping there.

This function handles the parameters of: 
* newBg: background colour in string
* newFg: foreground colour in string

Returns nothing, there's no return statement here.

### returnWindow():
`def returnWindow(PID) -> tkinter.Tk`

Returns the window, that is, the tkinter.Tk/tkinter.Toplevel object with the concerned process ID


## Depreciated functions: 
### focusMaximise():
`def focusMaximise(PID):`

Maximizing the window to a full screen window attached to the concerned process ID, or restore the window when already maximised.

The problem with this function is, after it sets the full screen window, when you try to un-maximize this by calling the function again, the window's size wont update anymore with widgets. So the window wont resize dynamically for widgets.

This is due to the problem with how root.geometry() works. Whenever I set a custom geometry with a set resolution (in this case, switching resolutions between screen resolution and default launch resolution), The window doesn't resize automatically anymore.  

I couldn't find a suitable fix for this error, so if you have a full screen app that you don't want to restore again, you can use this. If not, plan your app use and widget stuff beforehand because after restoring the window wont be resizing by itself.

Returns nothing, no return statement here as well.

## Internal functions:
### _changeThemeForAllApps():
`def _chnageThemeForAllApps(newBg: string, newFg: string, widget: tkinter.BaseWidget):`

This function sets the given theme with background and foreground for the specified widget.

It is a recursive function, where it loops over the given widget's children widgets using the widget.winfo_children() function. It iterates over that list and tries to find more children inside of them, and change their background, and tries to change foreground with an exception handler for unsupported widgets (Like Frame for example)

This function handles the parameters of: 
* newBg: background colour in string
* newFg: foreground(text) colour in string
* widget: Any tkinter widget

# errorHandler.py (messagebox class)

The errorHandler.py file contains the messagebox class for displaying various types of Message boxes like error boxes, warning boxes and much more.

This also takes use of the DWM library.

This has some basic preset error messages specified in errorHandles.py where there are message codes with strings attached.

All the methods in this class are **STATIC** methods, so this is a static class. There's no constructor here.
Reason is, I am trying to imitate the tkinter.messagebox class definition and its parameter structure, so that an existing app that uses tkinter.messagebox can easily port over to errorHandler.messagebox without much of a hassle. 

There are 5 methods in this class-
* showerror()
* showwarning()
* showinfo()
* askyesno()
* askyesnocancel()

We can split these into two groups, where each group has a slightly different set of parameters

Group 1: Error/Info display boxes. 

These don't give a choice to the user but instead displays what happened with the related task. 

These contain
* showerror()
* showwarning()
* showinfo()

All these have a common parameter expectation. Here's an example from showerror()

`def showerror(header=None, msg=None, root=None, use_preset=False, type_preset=None, quitOnResponse=False):`

These methods create the appropriate message box with the correct icon, the given header (the title), the given message, and the root to create the TopLevel on

Parameter explanation:
* header: The header/title of the message box in string. If you're using a preset error message, the message code will be the title
* msg: The message content of the message box in string. If you're using a preset error message, the default error message linked to the message code will be the content
* root: The root window of the message box to attach and create a TopLevel on. If not specified, it'll create it's own root window and then attach itself to that.
* use_preset: A boolean with default value false to determine whether to use a preset value.
* type_preset: The message box preset code to use, the codes are at errorHandles.py. You can mention any one of those keys here.
* quitOnResponse: A boolean with default value false, to determine whether on giving a response or clicking a button should close the application itself. It basically calls root.destroy() after a button is clicked.

(UPDATED AS OF 09:59 IST 09/Mar/2025)