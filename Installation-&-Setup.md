# Installation
No installation is required, simply download the latest release and place the executable somewhere.  
If you want to be able to call the program from anywhere, you'll have to add that location to your PATH environment variable.

## Windows PATH
_I don't recommend using PowerShell cmdlets like `setx` unless you know what you're doing, as it will truncate your PATH var to 1024 characters, and potentially merge the system/user PATHs._
1. Press ___Win+R___ and enter `rundll32.exe sysdm.cpl,EditEnvironmentVariables`
2. Double-click __Path__ in the top (User variables) pane, then click __New__ & enter the path to the directory where you put the executable _(Don't include a trailing slash!)_, or use the __Browse...__ dialog.
3. Keep clicking __OK__ until the environment variables window is closed.

# Setup
In order for `alch` to actually *do* anything, it needs to know about ingredients & their effects, which it receives from a file called the "ingredients registry". You can automatically generate this file from your current load order by running the **registry-generator** utility. This allows `alch` to work with any load order & support **all modded ingredients**.

First, download the latest release of the registry generator from [here](https://github.com/radj307/alch-registry-generator/releases/latest) & place the executable in a location of your choice, then follow the directions from one of the sections below.


## With a Mod Manager
1. In your mod manager, add `alch-registry-generator.exe` as a ***custom/external executable*** with the following settings:
- Target / Binary:   
  The path to `alch-registry-generator.exe`  
- Working Directory / Start In:  
  The directory to place the generated `.ingredients` file.
- _(Optional)_ Arguments:  
  `--no-pause`
2. Place the generated `alch.ingredients` file next to the executable. 

You're now ready to use the program.

## Manual
For instructions on using alch-registry-generator manually without a mod manager, see the wiki [here](https://github.com/radj307/alch-registry-generator/wiki#manual)