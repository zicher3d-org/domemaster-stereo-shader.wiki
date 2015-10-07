## Overview ##

This is the Domemaster3D wiki section for the Maxwell Studio 3.2 integrated version of the LatLong Stereo shader. This section is a work in progress topic that will be expanded over time.

## Known Issues ##

The `Parallax Distance` control in the initial Maxwell 3.2 Beta is in a different unit scale from the Maxwell Studio scene scale. 

In Maxwell Studio the `Separation` control is set to 6.5 cm, you will want to have the `Parallax Distance` set to 3600 units in your Maxwell set up to equate to the same rendering result you would get in the traditional Maya/Domemaster3D shader settings of `Camera Separation` 6.5 / `Parallax Distance` 360.

This is due to the fact that Maxwell Studio uses meters internally and the scene translation feature in the lens shader needs to be updated to synchronize the scene units translation with the camera separation and parallax distance controls.

## Lat-Long Stereo Shader Controls ##

![Lens Shader UI](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-lat-long-stereo.png)

## Screen Space Texture Maps ##

![Texture Picker](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-texture-picker.png)

You can control the stereoscopic effect seen in the Lat-Long Stereo and Fisheye Stereo shaders with the help of control texture maps. 

## Sample Maxwell Studio Scene ##

![CubeX for Maxwell Scene](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-cubex-screenshot.png)

To demonstrate how the LatLong Stereo shader works inside of Maxwell Render, a Maxwell Studio .mxs based version of the classic Maya/Domemaster3D CubeX scene has been prepared. 

You can download this example file here:  
[maxwell_latlong_stereo_cubex.zip](http://www.andrewhazelden.com/projects/domemaster3D/maxwell/maxwell_latlong_stereo_cubex.zip)

### LatLong Stereo Image ###
(The left and right views were merged to red/cyan anaglyph for inline wiki based viewing)
![LatLong Stereo Image](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell_latlong_stereo_cubex_anglyph_merged_1280px.jpg)