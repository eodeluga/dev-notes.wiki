## Install support for Linux GUI apps

### Prerequisites
* You will need to be on Windows 11 Build 22000 or later to access this feature.
* Installed driver for vGPU

To run Linux GUI apps, you should first install the driver matching your system below. This will enable you to use a virtual GPU (vGPU) so you can benefit from hardware accelerated OpenGL rendering.

[Intel GPU driver for WSL](https://www.intel.com/content/www/us/en/download/19344/intel-graphics-windows-dch-drivers.html)

[AMD GPU driver for WSL](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-wsl-support)

[NVIDIA GPU driver for WSL](https://developer.nvidia.com/cuda/wsl)

### Fresh install - No prior WSL installation
You can now install everything you need to run Windows Subsystem for Linux (WSL) by entering this command in an administrator PowerShell or Windows Command Prompt and then restarting your machine.

`wsl --install`

Once your machine has finished rebooting, installation will continue and you will be asked to enter a username and password. This will be your Linux credential for the Ubuntu distribution.

You're now ready to begin using Linux GUI apps on WSL!

For more info check [install WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

### Existing WSL install

If you already have WSL installed on your machine, you can update to the latest version that includes Linux GUI support by running the update command from an elevated command prompt.

Select Start, type PowerShell, right-click Windows PowerShell, and then select Run as administrator.

Enter the WSL update command:

`wsl --update`

You will need to restart WSL for the update to take effect. You can restart WSL by running the shutdown command in PowerShell.


`wsl --shutdown`