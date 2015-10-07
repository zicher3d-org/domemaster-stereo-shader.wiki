## Overview ##

This is the Domemaster3D wiki section for the Maxwell Studio 3.2 integrated version of the LatLong Stereo shader. This section is a work in progress topic that will be expanded over time.

## Known Issues ##

The `Parallax Distance` control in the initial Maxwell 3.2 Beta is in a different unit scale from the Maxwell Studio scene scale. If the Separation control is set to 6.5 cm, you will want to have the Parallax Distance set to 3600 units in your Maxwell Set up to equate to the same rendering result you would get in the traditional Maya/Domemaster3D shader settings of Camera Separation 6.5 / Parallax Distance 360.

This is due to the fact that Maxwell Studio uses meters internally and the scene translation feature in the lens shader needs to be updated to synchronize the scene units translation with the camera separation and parallax distance controls.

## Lat-Long Stereo Shader Controls ##

![Lens Shader UI](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-lat-long-stereo.png)

## Screen Space Texture Maps ##

![Texture Picker](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-texture-picker.png)

You can control the stereoscopic effect seen in the Lat-Long Stereo and Fisheye Stereo shaders with the help of control texture maps. 