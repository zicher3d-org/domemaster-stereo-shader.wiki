## Overview ##

This is the Domemaster3D wiki section for the Maxwell Studio 3.2 integrated version of the Fisheye Stereo shader. This section is a work in progress topic that will be expanded over time.

## Known Issues ##

## Fisheye Stereo Shader Controls ##

![Lens Shader UI](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-fisheye-stereo.png)

### Lens ###

Near the top of the Optics section is a **Lens** attribute that lets you switch the current lens shader model.

![Lens Model](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-lens-attr.png)

For this wiki page we are focusing on the Fish Stereo lens model that outputs an angular fisheye format stereo image that is also called an domemaster frame if the field of view is set to 180 degrees (diagonally measured), or a light probe / angular map if rendered to a 360 degree field of view (diagonally measured).

An angular fisheye image is typically rendered to a 1:1 aspect ratio like 2048x2048 px, 3072x3072 px, 4096x4096 px, or 8192x8192 px.

### Type ###

![Type](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-camera-type-center-left-right.png)

The type attribute lets you choose whether the lens shader will output either the **center** view (which has the stereo settings disabled), or you can choose to render a **left** or **right** stereo camera view.

### Field of View ###

![Field of View](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-fov-attr.png)

The field of view control adjusts the focal length of the angular fisheye rendering. By default a fulldome image has a 180 degree field of view.

If you want to include a bit of the "ground" in the scene, it is possible to increase the field of view slightly to a value like 220 degrees and the final rendered image will still look acceptable in a dome.

**Tip:** If you want to render a full 360 degree angular fisheye image which is also known as an `HDRI light probe` you will need to update the custom maps that are applied to the stereo separation, and turn attributes.

### Separation ###

![Separation](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-separation-attr.png)

This controls the camera separation / stereo base of the stereo camera rig and is always measured in centimeters in Maxwell Studio.

This value would typically be set to a number between 6 to 6.5 centimeters for a real world scale scene.

If you are working in a scene that has a large scale, or a scene with a small scale, you can freely change the dome radius, and camera separation values to match the world size and keep the stereoscopic effect comfortable on the eyes. However, when you are tuning the camera separation value and the dome radius values, you should keep a basic ratio between the two controls.

The default settings have a 55:1 ratio where the dome radius is set to 3600 mm, and the camera separation is set to 6.5 cm. This would represent the scale of a 22 foot dome. If you wanted to have the same 55:1 ratio on a much smaller scene you could set the dome radius to 3.6 and the camera separation to 0.65 units.

Some artists prefer to use a higher ratio value 110:1 with a dome radius of 7200 mm with a camera separation of 6.5 cm. This would represent the scale of a 47 foot planetarium dome.

Fulldome artist Aaron Bradbury [http://www.luniere.com/](http://www.luniere.com/) has suggested a ratio of approximately 154:1 gives a near ideal fulldome stereo result (with a 0.372 degree maximum separation on the rendered image). This would equate to a dome radius of 10000 mm, and a camera separation of 6.5 cm.

### Separation Map ###

![Separation Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-separation-map-attr.png)

A texture attached to this control has an effect of multiplying a 0-1 range value against the current camera **Separation** attribute. 

This texture map control is meant to be used with an RGB image that has a black to white style grayscale texture applied. The image is used to control the amount of 3D effect, and eliminate it where desired.

This topic is discussed further down on this wiki page in the Screen Space Texture Maps section.

### Vertical Mode ###

![Vertical Mode](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-vertical-mode-attr.png)

The vertical mode control can be used if you have a curved fulldome screen that is mounted vertically against a wall and the viewers look forward at the screen.

### Dome Radius ###

![Dome Radius](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-dome-radius-attr.png)

The Dome Radius control can be thought of as a fulldome equivalent of the standard zero parallax zone in Maya's default stereo camera rig. This control adjusts the distance in the scene where the depth converges in the left and right eye views.

Objects placed closer to the camera than the dome radius distance appear to come out at the audience. Anything located in and around the dome radius distance appears in stereoscopic 3D as if it is sitting right on the wall of the fulldome theater screen. Objects placed further away from the camera than the dome radius value appear to the viewer as if they are existing beyond the physical wall of the planetarium screen.

### Head Turn Map ###

![Head Turn Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-head-turn-map.png)

A texture attached to this control has an effect of controlling the head rotation as the panoramic image is rendered. This is especially important in the pole regions of an angular fisheye frame.

This texture map control is meant to be used with an RGB image that has a black to white style grayscale texture applied. The image is used to control the amount of 3D effect, and eliminate it where desired.

This topic is discussed further down on this wiki page in the Screen Space Texture Maps section.

### Dome Tilt Compensation ###

![Dome Tilt Compensation](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-dome-tilt-compensation-attr.png)

This control enables or disables the effect of the Dome Tilt attribute.

### Dome Tilt ###

![Dome Tilt](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-dome-tilt-attr.png)

This control can be used to compensate for a tilted fulldome theater screen. If your theater has no tilt angle you can leave this value at zero.

### Head Tilt Map ###

![Head Tilt Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/fisheye-head-tilt-map.png)

A texture attached to this control has the ability to adjust the stereo rendering method and push the pole region backwards past the zenith area.

This texture map control is meant to be used with an RGB image that has a black to white style grayscale texture applied. The image is used to control the amount of 3D effect, and eliminate it where desired.

This topic is discussed further down on this wiki page in the Screen Space Texture Maps section.

## Screen Space Texture Maps ##

You can control the stereoscopic effect seen in the Lat-Long Stereo and Fisheye Stereo shaders with the help of control texture maps.

![Texture Picker](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/maxwell-studio-texture-picker-latlong.png)

You can control the stereoscopic effect seen in the Lat-Long Stereo and Fisheye Stereo shaders with the help of control texture maps.

These texture maps work in the Maxwell stereo lens shaders and are designed to use the same stereo control texture maps as the original Domemaster3D shaders do. 

The stereo control texture maps are typically an RGB image (like a PNG texture) that have a black to white color in the image which represents the area of the rendered frame that will have full stereo effect or a reduced stereo effect. 

The control texture maps take care of "swirly" artifacts that would occur in the pole zones during the turning "panoramic" stereo camera rendering phase that is used to make a continuous and seamless 360 degree stereo effect.

The control maps are applied by the Maxwell lens shaders using "screen space" coordinates which means they are directly mapped 1:1 with the areas in the final rendered image. 

In a separation texture map pure black means no stereo effect will appear in that area, and white means the stereo effect will be at full strength. The areas of shading between pure black and white have a feathered out stereo effect to gradually reduce the stereo depth.

The sample control texture maps files that are included with the regular Domemaster3D shaders are installed to the following location: 

(These texture maps can also be used with the Maxwell Stereo lens shaders too)

**Domemaster3D on Windows Images**

`C:\Program Files\Domemaster3D\sourceimages\`

or 

**Domemaster3D on Mac Images**

`/Applications/Domemaster3D/sourceimages/`

or 

**Domemaster3D on Linux Images**

`opt/Domemaster3D/sourceimages/`

### The Stereo Control Maps  ###

The textures "separation_map.png", "turn_map.png", and "head_tilt_map.png" are for use with 180 degree angular fisheye renderings which are also called domemaster frames due to their use in planetarium "dome" theaters.

When rendered, these 180 degree angular fisheye images typically have a black circular mask applied to the perimeter of the frame so anything outside the circular area in the final rendering is cut off.

#### separation_map.png ####

The 180 degree angular fisheye separation map texture may look a bit strange but what it is indicating is the area just behind the viewer's head when seated in a dome theater has the stereo effect reduced where the viewer may be fully tilted back in their chair and looking back past the top pole region of the theater. 

![ Separation Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/separation_map.png)

#### head_tilt_map.png ####

The head tilt map has two shaded areas that are used to cause the stereo rendering settings in the lens shader to adjust for the fact a seated viewer in the planetarium theater is rolling their head at a slightly tilted angle when looking to the far left or far right area on the "front half" of the dome screen.

The neutral value for the head tilt map is a 50% grey color in the RGB image.

![Head Tilt Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/head_tilt_map.png)

#### turn_map.png ####

The turn map image is used to take care of the stereoscopic effect at the zenith area directly above the viewers head. The texture map removes a swirl effect that would be present without the turn control setting.

The turn map can be used to take care of the area 180 degrees behind the viewer where the stereoscopic effect would be reversed if the viewer rotated their head to look at the back of the fulldome screen.

It is also is used to control the lens shaders panoramic stereo rendering mode where you can keep the stereoscopic orientation of a fisheye rendering facing forwards in the pole region.

![Turn Map](http://www.andrewhazelden.com/projects/domemaster3D/wiki/maxwell/turn_map.png)
