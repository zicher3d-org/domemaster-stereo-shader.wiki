# Table of Contents#
- [Introduction](#introduction)
- [Where is the Sourceimages Directory?](#where-is-the-sourceimages-directory)
- [What assets are included?](#what-assets-are-included)
	- [3D Models](#3d-models)
	- [2D Texture Maps](#2d-texture-maps)

# Introduction #

The Domemaster3D shader includes a variety of bundled assets to help with fulldome production. The Domemaster3D assets are stored in a sourceimages directory on each Domemaster3D equipped render node and workstation and provide a collection of texture maps, alignment grid images, and 3D models.


# Where is the Sourceimages Directory? #

On Windows the sourceimages folder is located at:  

    C:\Program Files\Domemaster3D\sourceimages

On Mac OS X the sourceimages folder is located at:  
 
	/Applications/Domemaster3D/sourceimages

On Linux the sourceimages folder is located at:  

	/opt/Domemaster3D/sourceimages


# What Assets Are Included? #

## 3D Models ##

The majority of the 3D models in the sourceimages folder are used with the DomeViewer tool to display panoramic texture maps on globes, cubes, cylinders, and dome shapes. 

There is a `spiralTorus.obj` mesh which provides a simple test shape for renderings. The shape is a polygon torus mesh which has a tubular coil wrapped around the edge of the torus. 

The `starglobe_mesh.obj` and `starglobe_mesh.ma` meshes use an all quads based spherical geometry that avoids any pinch pole artifacts at the nadir and zenith points. This shape is similar to the spherical mesh used in Mudbox. You can use mental ray texture baking with the starglobe_mesh model to apply equirectangular / latlong imagery onto the unique starglobe UV mesh layout.

The `fulldome_quads_mesh.obj` file has an all quads based hemispherical dome shape with a domemaster based UV layout. 

The `fulldome_quads_4_3_mesh.obj` mesh has a  hemispherical dome shape but uses a domemaster based UV layout that has been centered inside a 4:3 aspect ratio texture space. This is useful for looking at fulldome movies or images that have been placed inside an NTSC or 1920x1440 sized video frame.
 
The `fulldome_quads_16_9_mesh.obj` mesh has a hemispherical dome shape but uses a domemaster based UV layout that has been centered inside a 16:9 aspect ratio texture space. This is useful for looking at fulldome movies that have been placed inside a 720p or 1080p video frame.

### OBJ Meshes ###

    angular360_mesh.obj
    cube3x2_mesh.obj
    cylinder_mesh.obj
    fulldomeGrid_mesh.obj
    fulldome_mesh-simple.obj
    fulldome_mesh.obj
    fulldome_quads_16_9_mesh.obj
    fulldome_quads_4_3_mesh.obj
    fulldome_quads_mesh.obj
    horizontalCrossCube_mesh.obj
    horizontalStripCube_mesh.obj
    horizontalTeeCube_mesh.obj
    latlongSphere_mesh.obj
    mentalRayCube1_mesh.obj
    mirrorball_mesh.obj
    spiralTorus.obj
    starglobe_mesh.obj
    verticalCrossCube_mesh.obj
    verticalStripCube_mesh.obj
    verticalTeeCube_mesh.obj

### Maya ASCII Meshes ###

    angular360_mesh.ma
    cube3x2_mesh.ma
    cylinder_mesh.ma
    fulldomeGrid_mesh.ma
    fulldome_mesh.ma
    fulldome_quads_16_9_mesh.ma
    fulldome_quads_4_3_mesh.ma
    fulldome_quads_mesh.ma
    horizontalCrossCube_mesh.ma
    horizontalStripCube_mesh.ma
    horizontalTeeCube_mesh.ma
    latlongSphere_mesh.ma
    mentalRayCube1_mesh.ma
    mirrorball_mesh.ma
    starglobe_mesh.ma
    verticalCrossCube_mesh.ma
    verticalStripCube_mesh.ma
    verticalTeeCube_mesh.ma

### FBX Meshes ###
	
	starglobe_mesh_8K.fbx
	starglobe_mesh_2K.fbx

### 3DS MAX Meshes ###
	
	starglobe_mesh_8K.max
	starglobe_mesh_2K.max

## 2D Texture Maps ##

### Domemaster3D Control maps ###

	head_tilt_map.png
	separation_map.png
	turn_map.png

The Domemaster3D control maps are the default images used with the `domeAFL_FOV_Stereo` shader.
	
![Control Maps](http://www.andrewhazelden.com/projects/domemaster3D/wiki/bundled-assets/domemaster-control-maps.png)

### Grid Test Patterns ###
	
	fulldomeAlignmentGrid_4k.png
	hemirectAlignmentGrid_4x2k.png

The test patterns are used to display an accurate grid shape in your scene and are the default texture maps used with the Maya Domemaster3D shelf's `FulldomeIBL` and `HemirectIBL` tools.

![Grid Test Patterns](http://www.andrewhazelden.com/projects/domemaster3D/wiki/bundled-assets/grid-test-patterns.png)

### Misc Textures ###
	
	bumpChecker.iff
	checker.iff
	domemaster_mask.png

The `checker.iff` and `bumpChecker.iff` images are the default textures applied in Maya when the Domemaster3D shelf's color, and color + bump tools are used to create a mental ray native shading network.

### Panoramic Images ###

	fulldome_2K.jpg
	latitude_longitude.jpg
	moon_color_quadsphere_4k.jpg
	moon_displacement_4k.jpg

The `fulldome_2k.jpg` image shows a sunset ocean rendering and is the default domemaster formatted starting image used in the Maya DomeViewer tool.

The `moon_color_quadsphere_4k.jpg` and `moon_displacement_4k.jpg` texture maps can be used to create a quick moon model when used with the all quads based polygon mesh files `starglobe_mesh.ma` or `starglobe_mesh.obj`.
	

### Starglobe Textures ###

	starglobe_equirect_8k.jpg
	starglobe_equirect_reversed_16x8k.jpg
	starglobe_quadsphere_2k.jpg
	starglobe_quadsphere_8k.jpg

The starglobe texture maps provide a quick way to create a starry night sky background for your scene. The `starglobe_quadsphere_2k.jpg` and `starglobe_quadsphere_8k.jpg` images are used by the Domemaster3D Starglobe tool.

The `starglobe_equirect_8k.jpg` and `starglobe_equirect_reversed_16x8k.jpg` images are equirectangular / spherical / latlong formatted images of the starry night background. The `starglobe_equirect_reversed_16x8k.jpg` image has been flipped horizontally so it looks correct when applied to a spherical mesh and is viewed from "inside" the spherical shape.
