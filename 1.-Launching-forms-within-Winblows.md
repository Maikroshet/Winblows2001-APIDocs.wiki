All regular forms should use the WinbForm class. That class has the most functionality and already includes special window-borders.
The regular Form class can also be used if custom window borders are required, but those offer less Winblows-specific functionality.

There are several functions in the btoskrnl module to launch a form:
### 1. `LaunchFormEx(frm As WinbForm, Optional args As String = "") As WinbForm`
This function launches a new instance of the WinbForm specified and returns the instance.
Note that this also creates a new Winblows process, so it'll appear seperate in Tack Manager.

### 2. `LaunchForm(frm As Form, Optional args As String = "")`
This Sub launches the Form specified. It does not create a new instance.
This Sub also creates a new Winblows process. Because Form does not include `ProcessName`, it uses the `Name` property:

`form.Name.ToLower.Replace(" ", "_")`

### 3. `RawLaunchForm(frm As Form)`
This Sub launches the Form specified. It does not create a new instance or create a process.
This should be used when launching child windows.

## WinbForm-specific properties:
`Process`: The Process object of the WinbForm.

`Resizeable`: A boolean specifying if the WinbForm is resizeable.

`ProcessName`: The name of the process, if using LaunchFormEx or LaunchForm.

`Arguments`: The arguments passed to the application.