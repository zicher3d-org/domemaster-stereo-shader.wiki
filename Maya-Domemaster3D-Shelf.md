# Introduction #

The Maya version of the Domemaster3D shader comes with a shelf that automates the fulldome production process.

![Maya Domemaster3D Shelf](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domemaster3d_version_1.5/domemaster3d-1.5-beta2-shelf.png)

# Details #

The Maya Domemaster3D shelf has buttons for the following features:

- The **AutoMagic** tool creates a Domemaster3D fulldome stereo camera rig and a hemispherical yellow wireframe test scene.  
- The **Stereo Rig** tool creates a standard Domemaster3D stereo camera rig.  
- The **Dome Texture** tool creates a screen space file texture.  
- The **DomeRamp** tool creates a screen space ramp texture.  
- The **`DomeAFL_FOV`** tool creates a standard 2D `domeAFL_FOV` node + camera.  
- The **`DomeAFL_WxH`** tool creates a standard 2D `domeAFL_WxH` node + camera.  
- The **LatLong** tool creates a 2D latlong_lens node + camera.  
- The **Color Material** tool creates a `mia_material_x_passes` based mental ray shading network with support for color file textures.  
- The **Color + Bump Material** tool creates a `mia_material_x_passes` based mental ray shading network with support for color and bump file textures.  
- The **Color Image Sequence Material** tool creates a mia_material based mental ray shading network with support for color file textures. The mentalrayTexture node has extra attributes applied that allow you to create image sequences. **Note:**This mode requires your batch rendering software to distribute the rendering job using 1 frame per packet/ render slice so a new image is loaded for each from of the sequence.  
- The **Starglobe** tool creates a `mia_material_x_passes` based starry background for your fulldome scenes.  
- The **FulldomeIBL** tool creates a custom mentalrayTexture based shading network that lets you feed fulldome 180 degree images and image sequences into mentalray IBL's angular texture input. **Note:** This mode requires your batch rendering software to distribute the rendering job using 1 frame per packet/render slice so a new image is loaded for each from of the sequence.  The *FulldomeIBL* tool works with Maya 2015's newly improved "emit light" IBL lighting system  
- The new **HemirectIBL** tool (hemirect = hemi-equirectangular = half height equirectangular 360x90 degree image) tool creates a custom mentalrayTexture based shading network that lets you feed in an image with the top half of an equirectangular panorama into mentalray IBL's spherical texture input. **Note:** This mode requires your batch rendering software to distribute the rendering job using 1 frame per packet/render slice so a new image is loaded for each from of the sequence. The *HemirectIBL* tool works with Maya 2015's newly improved "emit light" IBL lighting system.  
- The **DomeGrid** tool creates a hemispherical yellow wireframe reference grid.  
- The **Galaxy Creator** tool creates dynamic particle based galaxies.  
- The **DomeText** tool created raster titles and scrolling credits using the Dome Text GUI and ImageMagick.  
- The **DomeViewer** tool creates an immersive fulldome and panoramic image+movie viewer. 
- The **Histogram** tool uses ImageMagick to calculate a histogram analysis for the current image in the render view window. Clicking the "Refresh the Histogram" button updates the plot. 
- The **Load MentalRay Plugin** tool forces mental ray to reload. This can fix issues if Maya didn't startup correctly.  
- The **Wiki Help** tool loads the Domemaster Stereo Shader Wiki page in your web browser.  
- The **Version Info** tool shows the current version number for the Domemaster Stereo Shader and provides links to the download page, and the NING group.  
- The **0.5k** button sets the render resolution to 512x512 pixels.  
- The **1k** button sets the render resolution to 1024x1024 pixels.  
- The **2k** button sets the render resolution to 2048x2048 pixels.  
- The **4k** button sets the render resolution to 4096x4096 pixels.  
- The **8k** button sets the render resolution to 8192x8192 pixels.  
- The **rLog** button opens the current MayaRenderLog.txt file.
- The **Diag** button generates a Maya Diagnostics Report and saves it to your desktop. This is helpful for detecting issues with Maya and the Domemaster3D shader. The diagnostics output is formatted in plain text format using the "markdown" syntax and can be opened in Notepad / [Notepad++](http://www.notepad-plus-plus.org/)  /[TextWrangler](http://www.barebones.com/products/textwrangler/)  / [BBedit](http://www.barebones.com/products/bbedit/) / [Gedit](https://wiki.gnome.org/Apps/Gedit) / [VIM](http://www.vim.org/) /[Markdown Pad](http://www.markdownpad.com/) / [StackEdit](https://stackedit.io/) or any other plain text editor.
- The **Upgr** Upgrade Old Node IDs button will look in your Maya scene for any "unknown" node types that are `domeAFL_FOV`, `domeAFL_FOV_Stereo`, or `domeAFL_WxH` node types and replace them with newly created nodes using the information from the current `domeFL_FOV_Stereo.mi` mental ray include file for the shader's current Node ID type. The domeAFL node Extra Attributes will be refreshed too, along with the linked in dome preview shape.