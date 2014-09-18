## Building ##
- The add-in DLL is AnyCPU

## Debugging ##
- The Visual Studio project is set up to launch PowerPoint for debugging (hit F5)
- Adjust the path to POWERPNT.exe for your installed version
- To COM register dll, either (1) Tick Register for COM interop in Project Settings > Compile (must always run VS as admin)
- or (2) Build DLL then run "register <your arch>.bat" in debug-tools directory (first time only)

## Building the installer ##
- Requires WiX toolset to be installed to build the MSI
- Separate x64/x86 build configurations due to WOW64 registry paths for both COM registration, and path to PowerPoint's registry
- ICE80 is suppressed, until the x64 installer is fixed to install to "Program Files" instead of "Program Files (x86)"