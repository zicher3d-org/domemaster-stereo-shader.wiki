![](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domeafl_fov_stereo/maya_domeafl_fov_rendering.png)

# Table of Contents #

-  [Maya Installation Instructions](#maya-installation-instructions)
   *  [Mac OS X 10.8 and 10.9 Tip](#mac-os-x-108-and-109-tip)
-  [Uninstaller Details](#uninstaller-details)
   *  [Uninstall Start Menu Item](#uninstall-start-menu-item)
   *  [Uninstaller Program](#uninstaller-program)

# Maya Installation Instructions #

![Domemaster3D Installer](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/domemaster-installer1.png)

The Domemaster installer makes it easy to use the 64-bit Domemaster3D shader with Maya 2010-2015 on Windows and Maya 2011-2015 on Mac OS X. The installer allows you to choose which versions of Maya you want to use with the fulldome rendering shader.

**Note:** You should quit Maya before you run the installer so the Domemaster3D shelf and mental ray shaders will be installed correctly.

![Domemaster3D Installer - Maya Options](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/domemaster-installer2.png)

The Domemaster3D installer creates a new folder on your hard drive to hold the Domemaster3D documentation, texture maps, source code, and the uninstaller program. 

On Windows the Domemaster3D folder is located at:
`C:\Program Files\Domemaster3D`

On Mac OS X the Domemaster3D folder is located at:
`/Applications/Domemaster3D`

## Mac OS X 10.8, 10.9, and 10.10 Tip ##

If you are running Mac OS X 10.8, 10.9, and 10.10 you need to open your System Preferences and adjust the Security & Privacy settings to allow apps downloaded from "Anywhere" to run.

This will allow the unsigned Domemaster3D installer to copy the lens shader library into the Mental Ray shaders folder, and create the `/Applications/Domemaster3D` resource folder.

![Mac System Preferences](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/disable_gatekeeper_on_mac_os_x.png)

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
