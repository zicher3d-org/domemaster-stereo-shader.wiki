## Introduction ##

The Softimage version of the Domemaster3D shader includes a custom shelf with 23 tools that help automate the fulldome production process.

![Softimage Domemaster3D Toolbar](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar.png)

## Domemaster3D Toolbar Details ##

The Softimage Domemaster3D toolbar has buttons for the following features:

###  ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-automagick.png) AutoMagic Button ###

The **AutoMagic** tool creates a `domeAFL_FOV_Stereo` based fulldome stereo camera rig and adds a hemispherical reference grid to the scene.

### [![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-stereo-rig.png) Stereo Rig Button](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Softimage-Domemaster3D-Install) ###

The **Stereo Rig** tool creates a stereo fulldome camera rig with the `domeAFL_FOV_Stereo` lens shader applied.

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-dome-texture.png) Dome Texture Button ###

The **Dome Texture** tool creates a screen space file texture. 

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-domeafl_fov.png) `DomeAFL_FOV` Button ###

The **DomeAFL_FOV** tool creates a standard 2D `domeAFL_FOV` node + camera. 

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-domeafl_wxh.png) `DomeAFL_WxH` Button ###

The **DomeAFL_WxH** tool creates a standard 2D `domeAFL_WxH` node + camera.  This shader uses a diameter and height setting instead of a field of view control.

### [![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-latlong.png) LatLong Button](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Softimage-LatLong) ###

The **LatLong** tool creates a latlong / equirectangular / spherical camera with the `latlong_lens` shader applied.

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-latlong3d.png)  LatLong_Stereo Button ###

The **LatLong_Stereo** tool creates a stereoscopic latlong / equirectangular / spherical camera rig with the `LatLong_Stereo` shader applied.

### [![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-starglobe.png) Starglobe Button](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/StarglobeTool) ###

The **Starglobe** tool creates a starry background for your fulldome scenes.

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-dome-grid.png) DomeGrid Button ###

The **DomeGrid** tool creates a hemispherical yellow wireframe reference grid.

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-s3d-view.png) S3D View Button ###

The **S3D View** tool creates a new Softimage FX Tree node graph that makes it easy to preview anaglyph stereoscopic 3D comps in the Softimage.

### [![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-domeviewer.png) DomeViewer Button](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/DomeViewer) ###

The **DomeViewer** tool creates an immersive fulldome viewer.

### [![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-wiki-help.png) Wiki Button](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/_pages) ###

The **Wiki Help** tool loads the Domemaster Stereo Shader Wiki page in your web browser.

### ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-version-info.png) Version Button ###

The **Version Info** tool shows the current version number for the Domemaster Stereo Shader.

### ![Toolbar Item](http://www.andrewhazelden.com/projects/domemaster3D/wiki/softimage/toolbar/toolbar-render-icons-block.png)  Render Rez Buttons ###
 
- The **0.5k** button sets the render resolution to 512x512 pixels.
- The **1k** button sets the render resolution to 1024x1024 pixels.
- The **2k** button sets the render resolution to 2048x2048 pixels.
- The **4k** button sets the render resolution to 4096x4096 pixels.
- The **8k** button sets the render resolution to 8192x8192 pixels.
- The **1x0.5K** button sets the render resolution to a latlong optimized 1024x512 pixels.
- The **2.x1K** button sets the render resolution to a latlong optimized 2048x1024 pixels.
- The **4x2K** button sets the render resolution to a latlong optimized 4096x2048 pixels.
- The **8x4K** button sets the render resolution to a latlong optimized 8192x4096 pixels.
- The **16x8K** button sets the render resolution to a latlong optimized 16384x8192 pixels.
