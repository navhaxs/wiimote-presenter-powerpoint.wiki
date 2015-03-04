## Dear users ##
Only the first Wiimote is utilised if multiple are connected.

## Dev notes ##
Check out the README's in the [Installer](https://github.com/navhaxs/wiimote-presenter-powerpoint/tree/master/AddinInstaller) and [debug-tools](https://github.com/navhaxs/wiimote-presenter-powerpoint/tree/master/debug-tools) subfolders.

- WiX error ICE80 is known when building the x64 installer

Often when office add-ins crash, they bring down the whole app (e.g. PowerPoint) with it. In order to increase the stability of the Addin:
- I have tried to handle the heaps of errors that the PowerPoint COM API throws by wrapping calls in try catch statements
- Handling sudden Wiimote disconnects + bluetooth switched off with the patches from https://wiimotelib.codeplex.com/workitem/7980


## Roadmap ##
Implement user mapping of the Wiimote buttons to actions. Configuration storage (My.Settings) to retain these settings.