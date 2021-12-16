# Installation
No installation is required, simply download the latest release and place the executable somewhere.  
If you want to be able to call the program from anywhere, you'll have to add that location to your PATH environment variable.

## Windows PATH
_I don't recommend using PowerShell cmdlets like `setx` unless you know what you're doing, as it will truncate your PATH var to 1024 characters, and potentially merge the system/user PATHs._
1. Press ___Win+R___ and enter `rundll32.exe sysdm.cpl,EditEnvironmentVariables`
2. Double-click __Path__ in the top (User variables) pane, then click __New__ & enter the path to the directory where you put the executable _(Don't include a trailing slash!)_, or use the __Browse...__ dialog.
3. Keep clicking __OK__ until the environment variables window is closed.

# Setup
To use the utility, you'll need a `.ingredients` registry file, which contains all of the ingredients in your load order & their effects.  

First, download the latest release of the registry generator from [here](https://github.com/radj307/alch-registry-generator/releases).  
Extract the archive to a location of your choice.

## With a Mod Manager
1. Add `alch-registry-generator.exe` as a custom/external executable with the following settings:
- Binary:   
  The path to `alch-registry-generator.exe`  
- Working Directory / Start In:  
  The directory to place the generated `.ingredients` file.
2. Run the executable through your mod manager, it will place `alch.ingredients` in the directory specified in Working Directory / Start In.  
   Place the generated registry file next to the executable, it will automatically detect & use it next time you run `alch.exe`

## Manual
For instructions on using alch-registry-generator manually without a mod manager, see the wiki [here](https://github.com/radj307/alch-registry-generator/wiki#manual)