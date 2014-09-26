# Table of Contents #

- [3D Studio Max Installation Instructions](#3d-studio-max-installation-instructions)
- [Using the Map Browser](#using-the-map-browser)
- [DomeAFL_FOV_Stereo Shader Controls](#domeafl_fov_stereo-shader-controls)
- [Manual Install for 3DS Max 2009 to 2015 x64](#manual-install-for-3ds-max-2009-to-2015-x64)

# 3D Studio Max Installation Instructions #

The Domemaster installer makes it easy to use the 64-bit Domemaster3D shader with 3DS Max 2009-2015. The installer allows you to choose which version of Max you want to use with the fulldome rendering shader.

![3DS Max Install Options](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/3dsmax-installer-options.png)

If you customized the location of your of 3DS Max program folder, you can specify which folder you want to use for your 3DS Max mental ray shader & include files. This is useful if you moved your copy of 3DS Max from the default `C:\Program Files\Autodesk` folder.

![3DS Max Custom Shaders Path Selection](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/3dsmax-installer-shaders-directory.png)

The Domemaster3D installer creates a new folder on your hard drive to hold the Domemaster3D documentation, texture maps, source code, and the uninstaller program. 

The folder is located at:  

`C:\Program Files\Domemaster3D`

A copy of the Domemaster3D mental ray shader lib & include files are stored in the following folder so you have the option to manually install them on 3DS Max based render nodes:  

`C:\Program Files\Domemaster3D\max\shaders`

## Installer Software ##

The Domemaster3D installer software was created with the assistance of [Bitrock InstallBuilder's](http://installbuilder.bitrock.com/) open source developer program.

![Bitrock InstallBuilder](http://www.andrewhazelden.com/projects/domemaster3D/wiki/bitrock_installer.png)

# Using the Map Browser #

This is a screenshot of the 3DS Max Material Browser after the Domemaster Stereo Shaders have been loaded.

![](http://www.andrewhazelden.com/projects/domemaster3D/images/version-1.3/3dsmax_material_browser.png)

When you start 3D Studio Max, you will have 5 new mental ray lens shaders:

- `Domemaster Stereo Shader`
- `domeAFL_FOV`
- `domeAFL_WxH`
- `latlong_lens`
- `rob_lookup_background`

The **Domemaster Stereo Shader** is a lens shader that is used to render a set of stereoscopic angular fisheye images. You can control which camera view is rendered with the **Camera** control set to render either **Left** or **right** view. If you set the camera mode to "Center" you can render an optimized 2D `DomeAFL_FOV` style fulldome image.

The **`DomeAFL_FOV`** lens shader is an updated version of the 2D fulldome angular fisheye lens shader.

The **`DomeAFL_WxH`** lens shader is an updated version of the 2D fulldome angular fisheye lens shader that calculates the field of view based upon diameter and height controls.

The **`latlong_lens`** shader is a spherical/equirectagular/latlong shader that can be used to create panoramic backdrops or HDRIs from your scene.

The **`rob_lookup_background`** lens shader is a utility shader that is used to double check the **Separation Multiplier**, **Turn Multiplier**, and **Head Tilt** texture maps are projected into "screen space" coordinates before they are applied to the **Domemaster Stereo Shader**.

# DomeAFL_FOV_Stereo Shader Controls #

![](http://www.andrewhazelden.com/blog/wp-content/uploads/2012/04/domemaster_3DS_Max_UI.png)

**Field of View**: The field of view for the rendered fisheye image.

**Camera**: Choices are Center/Left/Right. Selects the camera to use for rendering. Center skips 90% of the calculations and gives you a highly optimized standard angular fisheye shader.

**Dome Radius** (focus plane): This is actually the distance at which the camera's line of sight converges. This is also known as the zero parallax distance so the control isn't really the dome size.

**Dome Forward Tilt**: Dome tilt in degrees. Note that this value is not used unless you enable Dome Tilt Compensation.

**Camera Separation**: The initial separation of the left and right cameras.

**Separation Multiplier**: A value between 0-1 that multiples the Camera Separation. This attribute is meant to be used with a grayscale texture mapped to the screen space using the right button. It's used to control the amount of 3D effect, and eliminate it where desired.

**Turn Multiplier**: A value 0-1 that controls the amount of the head turn. To be used with a grayscale texture. Typical use, keep the head straight while looking at the top of the dome.

**Head Tilt**: A value 0-1 (with 0.5 being the "neutral" value) that tilts the cameras (or head) left/right. 0 means 90 degrees to the left, 1 means 90 degrees to the right (if I remember correctly).

**Dome Tilt Compensation**: Enabling this option, shifts all the calculations by the # of degrees specified in Dome Forward Tilt. (Basically, it keeps the fulldome cameras / viewer's head vertical while the dome rotates forward.)

Maps used for the various multipliers and tilt settings will have to be custom made for the proper dome tilt.

**Vertical Mode**: Enables the vertical dome mode which automatically adjusts the head turn setting and adds a turn compensation for the upper and lower part of the dome. It's a simplified and optimized version of the Dome Tilt Compensation with a 90 degree tilt angle. It is faster and easier to use.


# Manual Install for 3DS Max 2009 to 2015 x64 #

**Step 1.**  Extract the ZIP file and copy the included "Domemaster3D" folder to:  
`C:\Program Files\Domemaster3D\`


**Step 2.** Copy the .mi 'include' files to your 3DS Max mental ray include folder.

The Domemaster3D .mi include files are stored in the folder:  
`C:\Program Files\Domemaster3D\max\shaders\include\`

The Domemaster3D mental ray shader .mi include files should be copied in one of the following the 3DS Max folders:  

    C:\Program Files\Autodesk\3ds Max 2015\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2014\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2013\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2012\mentalimages\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2011\mentalimages\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2010\mentalray\shaders_autoload\include
    C:\Program Files\Autodesk\3ds Max 2009\mentalray\shaders_autoload\include


**Step 3.** Copy the .dll 'library' files to your 3DS Max mental ray shader folder.

The Domemaster3D .dll shader lib files are stored in the folder:  
`C:\Program Files\Domemaster3D\max\shaders\lib\`

The Domemaster3D mental ray shader .dll files should be copied in one of the following the 3DS Max folders:  

    C:\Program Files\Autodesk\3ds Max 2015\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2014\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2013\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2012\mentalimages\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2011\mentalimages\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2010\mentalray\shaders_autoload\shaders
    C:\Program Files\Autodesk\3ds Max 2009\mentalray\shaders_autoload\shaders


**Step 4.** Add the Domemaster3D "bin" folder to your Windows System path:  
`C:\Program Files\Domemaster3D\bin`

This is done by opening the System Control panel, and selecting Advanced
System Properties > Environment Variables and then editing the current
"Path" system variable.