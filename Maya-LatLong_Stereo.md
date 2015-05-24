The **LatLong Stereo Shader** shader is a stereoscopic spherical/equirectagular/latlong shader that can be used to create immersive stereoscopic renderings of your scene. You can control which camera view is rendered with the **Camera** control set to render either **Left** or **Right** view. 

If you set the camera mode to **Center** you can render an optimized 2D `LatLong Shader` style image.

# LatLong Stereo Shader Controls #

![Maya LatLong_Stereo Shader GUI](http://www.andrewhazelden.com/projects/domemaster3D/wiki/latlong_stereo/maya_latlong_stereo_attribute_editor.png)

**Field of View Vertical**: Controls the vertical FOV angle (in degrees) of the rendered Latitude/Longitude image.

**Field of View Horizontal**: Controls the horizontal FOV angle (in degrees) of the rendered Latitude/Longitude image.

**Flip X**: Flips the view horizontally

**Flip Y**: Flips the view vertically

**Camera**: Choices are **Center**/**Left**/**Right**. Selects the camera to use for rendering. **Center** skips 90% of the calculations and gives you a highly optimized standard latlong image.

**Zero Parallax Distance** (focus plane): This is the distance at which the camera's line of sight converges.

**Camera Separation**: The initial separation of the left and right cameras.

**Separation Multiplier**: A value between 0-1 that multiples the **Camera Separation**. This attribute is meant to be used with a grayscale texture mapped to the screen space. It's used to control the amount of 3D effect, and eliminate it where desired.

**Zenith Mode**: This attribute allows you to adjust the `LatLong Stereo` lens shader to work with either a horizontal orientation (Zenith Mode OFF), or an upwards / vertical orientation (Zenith Mode ON) that lines up with the upright view orientation of the `DomeAFL FOV` / `Domemaster Stereo Shader` shaders.

# Screen Space Texture Maps #

You can control the stereoscopic effect seen in the LatLong Stereo shader with the help of a texture maps. The `LatLong Stereo` shader's **Separation Multiplier** attribute supports control texture mapping that is applied using screen space coordinates. 


To get you started there is a collection of pre-made control texture maps for the Domemaster3D shaders in the following folder:  

`C:\Program Files\Domemaster3D\sourceimages`

You can also create your own control map images if you want to precisely control the stereoscopic effect across your scene and sculpt the stereo depth in your renderings.

# Fixing Texture Artifacts #

If you are experience a texturing artifact in your renderings that looks like a blurry streak that runs through a surface material it is caused by mental ray texture sampling issues on Maya native file texture nodes. A solution to this problem is to switch to using a native `mentalrayTexture` node to apply textures to your surface materials. 

For more details on the mental ray texturing artifact that effects 360 degree lens shaders check out the wiki topic [Creating domeAFL Optimized Surface Materials](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Maya-Domemaster3D-Tips-and-Tricks#creating-domeafl-optimized-surface-materials).

There are three Domemaster3D shelf tools named `color material`, `color + bump material`, and `color image sequence material` that make it easier to start creating mental ray shading networks that use a mentalrayTexture node.

If you are rendering with the LatLong Stereo shader you can have a dark streaky line artifact occur when you are rendering with a camera inside a Maya Fluid Effects volume. You can check out the wiki topic [Maya Fluid Effects and Mental Ray Lens Shaders](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Maya-Domemaster3D-Tips-and-Tricks#maya-fluid-effects-and-mental-ray-lens-shaders) for a solution to the problem.
