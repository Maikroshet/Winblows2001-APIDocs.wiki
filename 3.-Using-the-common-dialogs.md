Winblows 2001 has its own common dialogs.

Since MDI has no ShowDialog function, the recommended way to use the dialogs is to add an event handler to the FormClosed event.

## `WinbOpenFileDialog`
A basic dialog to let the user choose a file to open.

Simple usage example:
```vbnet
Imports Winblows_2001
Dim OFDlg As New WinbOpenFileDialog ' create a new dialog instance
AddHandler OFDlg.FormClosed, Sub() ' attach a basic event handler
                                 If OFDlg.DialogResult = Windows.Forms.DialogResult.OK Then
                                     ' code here runs if OK has been pressed
                                     PrintLn(OFDlg.FileName) ' print to debugger
                                 Else
                                     ' code here runs if anything other than OK (like cancel) has been pressed
                                 End If
                             End Sub
btoskrnl.RawLaunchForm(OFDlg) ' launch the dialog
```

## `WinbSaveFileDialog`
A basic dialog to let the user save a file.
This one works the same as the open dialog:
```vbnet
Imports Winblows_2001
Dim SFDlg As New WinbSaveFileDialog ' create a new dialog instance
AddHandler SFDlg.FormClosed, Sub() ' attach a basic event handler
                                 If SFDlg.DialogResult = Windows.Forms.DialogResult.OK Then
                                     ' code here runs if OK has been pressed
                                     Dim decoded As String = Shell34.WinbPathToRealPath(SFDlg.FileName) ' convert path
                                     IO.File.WriteAllText(decoded, "Hello World!") ' save example text
                                 Else
                                     ' code here runs if anything other than OK (like cancel) has been pressed
                                 End If
                             End Sub
btoskrnl.RawLaunchForm(OFDlg) ' launch the dialog
```