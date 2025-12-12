Winblows has it's own format for paths that are relative to the Winblows root directory:

For example: `C\:WINBT\EXPLODER.EZE` points to `C:\Users\<username>\AppData\Roaming\WinbRoot\WINBT\EXPLODER.EZE`. (assumes standard Winblows 2001 install path)
***
There are two functions in `Shell34` to convert between the functions:
### 1. `RealPathToWinbPath(path As String) As String`
Converts a real (Windows) path to a Winblows-style path.

Example: `RealPathToWinbPath("C:\Users\<username>\AppData\Roaming\WinbRoot\Users")` outputs `C\:Users`.

### 2. `WinbPathToRealPath(path As String) As String`
Converts a Winblows-style path to a real (Windows) path.

Example: `RealPathToWinbPath("C\:WINBT")` outputs `C:\Users\<username>\AppData\Roaming\WinbRoot\WINBT`.
***
There are also some (currently just one) utility functions:

### `CheckIfPathValid(path As String) As Boolean`
Checks if the specified Winblows-style path is valid. (this does NOT check if the path actually exists)

Example: `CheckIfPathValid("C\:Pogram Files")` outputs `True`.

Example: `CheckIfPathValid("C:\this-doesnt-exist")` outputs `False`.