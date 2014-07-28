![](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domeafl_fov_stereo/maya_domeafl_fov_rendering.png)

# Table of Contents #

-  [Maya Installation Instructions](#maya-installation-instructions)
   *  [Mac OS X 10.8 and 10.9 Tip](#mac-os-x-108-and-109-tip)
   *  [Domemaster3D File Path](#domemaster3d-file-path)
   *  [Maya Environment File](#maya-environment-file)
-  [Uninstaller Details](#uninstaller-details)
   *  [Uninstall Start Menu Item](#uninstall-start-menu-item)
   *  [Uninstaller Program](#uninstaller-program)

# Maya Installation Instructions #

![Domemaster3D Installer](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/domemaster-installer1.png)

The Domemaster installer makes it easy to use the 64-bit Domemaster3D shader with Maya 2010-2015 on Windows and Maya 2011-2015 on Mac OS X. The installer allows you to choose which versions of Maya you want to use with the fulldome rendering shader.

**Note:** You should quit Maya before you run the installer so the Domemaster3D shelf and mental ray shaders will be installed correctly.

![Domemaster3D Installer - Maya Options](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/domemaster-installer2.png)


## Mac OS X 10.8, 10.9, and 10.10 Tip ##

If you are running Mac OS X 10.8, 10.9, and 10.10 you need to open your System Preferences and adjust the Security & Privacy settings to allow apps downloaded from "Anywhere" to run.

This will allow the unsigned Domemaster3D installer to create the `/Applications/Domemaster3D` resource folder.

![Mac System Preferences](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/disable_gatekeeper_on_mac_os_x.png)

## Domemaster3D File Path ##

The Domemaster3D installer creates a new folder on your hard drive to hold the Domemaster3D shader, scripts, documentation, texture maps, source code, and the uninstaller program. 

On Windows the Domemaster3D folder is located in:  
`C:\Program Files\Domemaster3D`

On Mac OS X the Domemaster3D folder is located in:  
`/Applications/Domemaster3D`

On Linux the Domemaster3D folder is located in:  
`/opt/Domemaster3D`

Check out the **[Bundled Assets wiki page](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Bundled-Assets)** for more details on the models and textures included in the Domemaster3D folder.

Check out the **[Maya Domemaster3D Presets wiki page](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Maya-Domemaster3D-Presets)** for more details on the attribute presets included in the Domemaster3D folder.

## Maya Environment File ##

The Domemaster3D for Maya v1.5 installer also places a **Maya.env** file in your user account's Maya Preference folder. If you have a pre-existing Maya.env file it is backed up with the name Maya.env.bak .

On Windows the Maya.env file is located in:  
`C:\Users\<User Account>\Documents\maya\<Maya Version Number>-x64\Maya.env`

On Mac OS X the Maya.Env file is located in:  
`~/Library/Preferences/Autodesk/maya/<Maya Version Number>-x64/Maya.env`

On Linux the Maya.Env file is located in:  
`~/maya/<Maya Version Number>-x64/Maya.env`

The Maya.env file is used to specify the custom shader path for the Domemaster3D mental ray shaders, the location of the Maya shelf, the scripts folder, the attrPresets folder, and  the icons folders.

As an example, here is the contents of the Domemaster3D Maya.env file that is installed for Maya 2014 on Windows:
    
    // ---------------------------------------------------------------------
    // Domemaster3D Custom Environment Vars Windows
    // for Maya 2014
    // 2014-06-11 12pm
    // ---------------------------------------------------------------------
    DOMEMASTER3D_MAYA_TARGET=2014
    DOMEMASTER3D_MAYA_DIR=C:\Program Files\Domemaster3D\maya
    
    //Domemaster3D Maya Supporting Files Path
    MAYA_SHELF_PATH=%DOMEMASTER3D_MAYA_DIR%\%DOMEMASTER3D_MAYA_TARGET%\shelves
    MAYA_MODULE_PATH=%DOMEMASTER3D_MAYA_DIR%
    MAYA_SCRIPT_PATH=%DOMEMASTER3D_MAYA_DIR%\common\scripts;%DOMEMASTER3D_MAYA_DIR%\%DOMEMASTER3D_MAYA_TARGET%\scripts
    XBMLANGPATH =%DOMEMASTER3D_MAYA_DIR%\common\icons
    MAYA_PRESET_PATH=%DOMEMASTER3D_MAYA_DIR%\common\presets
    PYTHONPATH=%MAYA_SCRIPT_PATH%
    
    // Domemaster3D Mental Ray Shader Paths
    MI_CUSTOM_SHADER_PATH=%DOMEMASTER3D_MAYA_DIR%\shaders\include
    MI_LIBRARY_PATH=%DOMEMASTER3D_MAYA_DIR%\shaders
    
    // ---------------------------------------------------------------------
    
If you accidentally delete the Maya.env file there is a backup copy stored in the Domemaster3D folder.

On Windows the backup Maya.env files are located in:  
`C:\Program Files\Domemaster3D\maya\<Maya Version Number>\`

On Mac OS X the backup Maya.env files are located in:  
`/Applications/Domemaster3D/<Maya Version Number>/`

On Linux the backup Maya.env files are located in:  
`/opt/Domemaster3D/maya/<Maya Version Number>/`

There are three Maya.env files included for each Maya version. You should select the appropriate environment file for your platform, rename it to Maya.env and copy it to your User Account's Maya preference folder.

The backup Maya.env files are named:

- Maya.env.win
- Maya.env.osx
- Maya.env.linux 


# Uninstaller Details #

The installation program creates a start menu folder for the Domemaster3D shader. If you want to uninstall the Domemaster3D software you can use the item in the Windows Start menu or the uninstaller application in the Domemaster3D program folder.

## Uninstall Start Menu Item ##

The Start Menu item is the easiest way to remove old versions of the Domemaster3D shader.

![Start Menu](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/Domemaster3D-Uninstaller.png)


## Uninstaller Program ##

![Domemaster3D Program Files Folder](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/Domemaster-Program-Folder.png)

You can uninstall all of the components in the Domemaster3D shader using the uninstall application in the Domemaster3D program folder.

On Windows the Domemaster3D uninstaller is located at:  
`C:\Program Files\Domemaster3D\uninstall.exe`

On Mac OS X the Domemaster3D uninstaller is located at:  
`/Applications/Domemaster3D/uninstall.app`

If you have run the installer multiple times you may notice a few rollback files left in the Domemaster3D folder after the uninstallation is complete. At this point you can can delete the rollback folders and the Domemaster3D folder without any issues.
