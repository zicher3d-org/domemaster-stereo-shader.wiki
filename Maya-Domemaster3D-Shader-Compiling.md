# Compiling a Mac OS X Build #

The latest Mac versions of the Domemaster3D shaders for Mac OS X require OS 10.8, 10.9, and 10.10, due to Xcode compatibility issues. If you wish to run the Domemaster3D shader with Maya 2011-2014 on Mac OS X 10.6 or 10.7 you need to compile a legacy version of the shader on your own system.

This step-by-step guide should explain everything you need to do to compile a native Maya on Mac OS X version of the Domemaster3D shaders.

Open terminal and navigate to the directory:

      /Applications/Domemaster3D/sources/latlong_stereo/sources/

Edit the file `Makefile.osx` in a text editor (like TextWrangler).

If you are using Maya 2014's mental ray devkit for compiling, you need to un-comment line 16 by removing the # sign from the start of the line:

    MAYA_DIR=/Applications/Autodesk/mentalrayForMaya2014

You will then have to add a # sign to line 17 to comment out the currently active Maya 2015 mental ray devkit:

    #MAYA_DIR=/Applications/Autodesk/mentalrayForMaya2015

Then run the makefile from the terminal using:

    make -f Makefile.osx

This will generate a file with the name `LatLong_Stereo.dylib` in the same folder.

If this shader compiles correctly on your system, you can do the same steps for the other shaders:

    /Applications/Domemaster3D/sources/latlong_lens_sources/
    /Applications/Domemaster3D/sources/domeAFL_2013/

When you have the .dylib files compiled, copy them to the following folder (and overwrite the old shader files):

   /Applications/Domemaster3D/maya/shaders/

You may have to update the new .dylib file's permissions since you are placing them in the applications folder. The file should be readable by all users and executable.

You should be all set to start rendering immersive content.

If you would like to compile a copy of the domeAFL_FOV_Stereo, domeAFL_FOV, or domeAFL_WxH shaders, you can repeat the process listed above using the source code stored in the folder:

   /Applications/Domemaster3D/sources/domeAFL_2013/sources/
