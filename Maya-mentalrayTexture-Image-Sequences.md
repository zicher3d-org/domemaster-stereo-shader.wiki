# Table of Contents#
- [Introduction](#introduction)
- [Image Sequence Attributes](#image-sequence-attributes)
- [How the Texture Animation Works](#how-the-texture-animation-works)
- [Image Sequence Expression Code](#image-sequence-expression-code)
- [Render Farm Software Setup](#render-farm-software-setup)
   - [Mental Ray Standalone Rendering](#mental-ray-standalone-rendering)
   - [RenderPal Render Farm Software](#renderpal-render-farm-software)
   - [Smedge Render Farm Software](#smedge-render-farm-software)
   - [Other Render Farm Tools](#other-render-farm-tools)

# Introduction #

The new Domemaster3D for Maya mentalrayTexture Image Sequence add-on makes it possible to create animated file textures using a mental ray native shading network and a custom expression. 

The reason this technique is useful is avoiding the use of a stock Maya file texture node will reduce the risk of a [mental ray lens shader induced "blurry grey line streak" artifact](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Maya-Domemaster3D-Tips-and-Tricks#creating-domeafl-optimized-surface-materials) happening in your mental ray fulldome or latlong renderings.

The mentalrayTexture based image sequence is available in three of the Domemaster3D shelf tools:

- ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domemaster3d_version_1.5/shelf-color-image-sequence-material.png) **Color Image Sequence Material Button**  
- ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domemaster3d_version_1.5/shelf-fulldomeibl.png) **FulldomeIBL Button**  
- ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domemaster3d_version_1.5/shelf-hemirect-ibl.png) **HemirectIBL Button**  

## Image Sequence Attributes ##

As you configure and set up a new image sequences texture you can check the image name output by nudging the timeline frame control forwards then backwards by a frame and the Maya expression node will update and the final "Image Name" field contents will refresh with the current settings.

To disable the image sequence mode you can set the Frame Animation Ext attribute to "Native Image Name (passthrough)". At this point the image sequence attributes will be ignored and the default mentalrayTexture Image Name field contents will be used.

Let's review each of the available Extra Attribute controls:

### File Name Prefix ###

![File Name Prefix Control](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-file-name-prefix.png)

This control allows you to write in the first "name" part of an image sequence filename. 

In Maya 2013 and higher there is a folder icon next to the File Name Prefix attribute that allows you to use a file dialog to select an image file from your hard disk. If you use the file dialog to select an image you will have to shorten the file name manually and transfer the frame number, and image extension information into the Extra Attribute `Image Format` and `Frame Animation Ext`, and `Frame Padding` controls.

**Usage Example:**  
If image sequence was named `texture.00001.exr` and it was in the sourceimages the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name.#.ext`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** would be set to  "`OpenEXR (exr)`".  
  > The **Frame Padding** attribute would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".  

### Image Format ###

![Image Format Control](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-image-format.png)

The **Image Format** options menu is used by the image sequence expression to help build up the ".ext" extension part of the image sequence filename. 

Supported options are: 

- Maya IFF (iff)  
- TIFF (tif)  
- JPEG (jpg)  
- Targa (tga)  
- Windows Bitmap (bmp)  
- HDR (hdr)  
- PSD (psd)  
- PNG (png)  
- OpenEXR (exr)  
- Softimage (pic)  
- Portable Pixmap (ppm)  
 

### Frame Animation Ext ###

![Frame Animation Ext Control](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-frame-animation-ext.png)

The **Frame Animation Ext** options menu is used to tell the expression how to merge the `File Name Prefix` "name", with the added combination of (the current frame + `Frame Offset`), and the `Image Format` ".ext" components into the final image sequence filename.

The available options are:

- name (Single Frame)  
- name.ext (Single Frame)  
- name.#.ext  
- name.ext.#  
- name.#  
- name#.ext  
- name_#.ext  
- Native Image Name (Passthrough)  

### Frame Padding ###

![Frame Padding Control](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-frame-padding.png)

The **Frame Padding** control can be used to add leading "zero padded" digits to an image sequence frame number component. Setting the Frame Padding to "0" turns off zero padding. Setting the **Frame Padding** to 5 would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long. With the Frame Padding set to 5, the starting frame 1 of the image sequence name would be translated to "00001" with leading zero characters inserted into the file name.  

The most command **Frame Padding** settings are:
  > 0  (disabled)  
  > 4 (short animation clip)  
  > 5 (longer sequence)  
 

### Frame Offset ###

![Frame Offset Control](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-frame-offset.png)

A positive **Frame Offset** value advances the animated texture frame number forward, ahead of the current timeline frame value. 

For example, if the timeline playhead control was on frame 10, and there was a **Frame Offset** value of "220" added, the image sequence frame number would be 234.

  > image sequence frame number (234) = current frame (14) + Frame Offset (220)

You can also use a negative (-) **Frame Offset** value if you are starting your render mid way into an animation sequence and want to shift the image sequence starting point to a frame number below the current timeline playhead value.

For example, if the timeline playhead control was on frame 50, and there was a **Frame Offset** value of "-25" added, the image sequence frame number would be frame 25.

  > image sequence frame number (25) = current frame (50) + Frame Offset (-25)

### Sequence Naming Examples ###

I've created a list of image name loading examples help reduce the confusion of using the mentalrayTexture image sequence tool and make it easier to figure out how to break down a new image sequence file name.

As always, to test a batch of image sequence extra attribute settings, you can get the expression to update by nudging the timeline frame control forwards then backwards by a frame and the final "Image Name" field contents will update based upon the current settings.

#### name (Single Frame) ####

If you select the "name (Single Frame)" option the only attribute used is the raw value that is in the `File Name Prefix` field. This setting assumes the image format extension has been written into the `File Name Prefix` field like "texture.exr". No texture animation is possible with this setting.

Usage Example:  

If file texture was named `texture.exr` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name (Single Frame)`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture.exr`".  
  > The **Image Format**, **Frame Offset**, and **Frame Padding** settings would have no effect. 

![name (Single Frame)](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-single-frame.png)

#### name.ext (Single Frame) ####

If you select the "name.ext (Single Frame)" option the only attributes used are the current settings for the `File Name Prefix` and the `Image Format` ".ext" setting. No texture animation is possible with this setting.

Usage Example:  
If file texture was named `texture.exr` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name.ext (Single Frame)`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** would be set to  "`OpenEXR (exr)`".  
  > The **Frame Offset** and **Frame Padding** settings would have no effect.  

![name.ext (Single Frame](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-ext-single-frame.png)

#### name.#.ext ####

If you select the "name.#.ext" option all of the Extra Attribute setting are active and animated image sequences are supported.

Usage Example:  
If image sequence was named `texture.00001.exr` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name.#.ext`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** would be set to  "`OpenEXR (exr)`".  
  > The **Frame Padding** would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".

![name.#.ext](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-num-ext.png)

#### name.ext.# ####

If you select the "name.ext.#" option all of the Extra Attribute setting are active and animated image sequences are supported.

Usage Example:  
If image sequence was named `texture.exr.00001` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name.ext.#`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** would be set to  "`OpenEXR (exr)`".  
  > The **Frame Padding** would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".

![name.ext.#](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-ext-num.png)

#### name.# ####

If you select the "name.#" option most of the Extra Attribute setting are active and animated image sequences are supported. This setting assumes mental ray can correctly auto-detect the image format used in the image file since no file extension is specified.

Usage Example:  
If image sequence was named `texture.00001` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name.#`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** setting is ignored and has no effect.  
  > The **Frame Padding** would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".

![name.#](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-num.png)

#### name# ####

If you select the "name#" option most of the Extra Attribute setting are active and animated image sequences are supported. There is no separator added between the "name" and the frame number section of the images filename. This setting assumes mental ray can correctly auto-detect the image format used in the image file.

Usage Example:  
If image sequence was named `texture00001` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name#`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** setting is ignored and has no effect.  
  > The **Frame Padding** would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".

![name#](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-no-separator-num-ext.png)

#### name_#.ext ####

If you select the "name_#.ext" option all of the Extra Attribute setting are active and animated image sequences are supported. This format uses an underscore character `_` as the name and frame number separator. The name_#.ext sequence naming system is often used by After Effects when rendering out animations and movies as image sequences.

Usage Example:  
If image sequence was named `texture_00001.exr` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Frame Animation Ext** mode would be set to "`name_#.ext`".  
  > The **File Name Prefix** would be set to "`sourceimages\texture`".  
  > The **Image Format** would be set to  "`OpenEXR (exr)`".  
  > The **Frame Padding** would be set to "`5`". This would enable 5 digit zero padding so the numbered frame sequence would always be 5 digits long.
  > The **Frame Offset** would be set to "`0`".

![name_#.ext](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-name-underscore-num-ext.png)

#### Native Image Name (Passthrough) ####

If you select the "Native Image Name (Passthrough)" option no extra attribute settings are used and the native mentalrayTexture node's Image Name field is used. No texture animation is possible with this setting.

Usage Example:  
If image was named `texture.exr` and it was in the sourceimages folder the correct Extra Attribute settings would be:

  > The **Image Name** attribute would be set to "`sourceimages\texture.exr`". 
  > All of the file name expression options in the Extra Attributes field are ignored.

![name_#.ext](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/image-sequence-native-image-passthrough.png)


# How the Texture Animation Works #

The process starts with the shelf tool's python script creating a mentalrayTexture based mental ray native shading network. 

**Image Sequence Shading Network**
![The Image Sequence Shading Network](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/mr-texture-animation-shading-network.png)

The 2nd part is where the magic happens with the addition of a custom set of "Extra Attributes" to the mentalrayTexture node and the creation of a new Maya expression node called `sequence_mentalrayTexture1_AnimationExpr`.  

The expression node is linked to the mentalrayTexture node and its responsibility is to builds the animated texture's filename based upon the current set of file naming rules that are stored in the Extra Attributes fields.  

![The Image Sequence Shading Network](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/mentalray-texture-animation-expression.png)

A normal `mentalrayTexture` node comes with a fairly plain interface and it lacks any image sequence controls. Here is an image of the default texture node in the Attribute Editor window:  
![A Stock mentalrayTexture Node](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/stock-mentalray-texture-node.png)

The `Color Image Sequence Material` shelf tool adds a new set of controls that are bolted onto a stock `mentalrayTexture` node. The custom `Extra Attributes` section has settings for the File Name Prefix, the Image Format, the Frame Animation Ext, Frame Padding, and a Frame Offset control. 

When you first run the `Color Image Sequence Material` shelf tool a default texture named "checker.iff" is linked into the mentalrayTexture node. 

![Image Sequence Extra Attributes](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/animated-mentalray-texture-node.png)

A custom note is also added to the node that mentions the need for your render farm software to render the Maya scene using a single frame per render slice rendering mode so the texture will be animated:

> The mentalrayTexture based Extra Attribute image sequence feature requires this scene to be rendered with a single frame job distribution mode in your render farm / render queue software. This means the sequence should be rendered with 1 frame per render slice so Maya's Render.exe program will load a new texture for each frame of the animation.

The custom image sequence controls may seem a bit strange at first but they will become invaluable if you want to be able to render animated textures without the headaches caused by the [mental ray lens shader induced "blurry grey line streak" artifact](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/Maya-Domemaster3D-Tips-and-Tricks#creating-domeafl-optimized-surface-materials). 


## Image Sequence Expression Code #

For the curious Maya user or rendering TD types, I've included an inline version of the code in the  `sequence_mentalrayTexture1_AnimationExpr`expression node here:

    //------------------------------------------------------------------------------------
    //This code goes in the MEL expression
    //------------------------------------------------------------------------------------
    
    //Run the Mental Ray Texture Animation code
    mta_get_sequence_frame_name();
    
    //----------------------------------------------------
    //Add the first part of the file name
    //----------------------------------------------------
    proc string mta_get_filename_prefix(){
      return `getAttr sequence_mentalrayTexture1.File_Name_Prefix`;
    }
    
    //----------------------------------------------------
    //Calculate the current frame
    //----------------------------------------------------
    proc int mta_get_current_frame(){
      int $currentFrame = `currentTime -query`;
      int $frameOffset = `getAttr sequence_mentalrayTexture1.Frame_Offset`;
      //Add the real frame from the timeline and the frame offset value from the Extra Attributes
      int $combinedFrameCount = $currentFrame + $frameOffset;
      return $combinedFrameCount;
    }
    
    //----------------------------------------------------
    //Add frame padding to the current frame string
    //----------------------------------------------------
    proc string mta_get_current_frame_str(){
      int $combinedFrameCount = mta_get_current_frame();
      int $framePadding = `getAttr sequence_mentalrayTexture1.Frame_Padding`;
      return `python ("'%0"+$framePadding+"d' % "+$combinedFrameCount)`;
    }
    
    
    //----------------------------------------------------
    //Get the image format for the file type extension
    //----------------------------------------------------
    proc string mta_get_frame_ext(){
      // sequence_mentalrayTexture1.Image_Format
      // enum list item values
      // 0 = Maya IFF (iff)
      // 1 = TIFF (tif)
      // 2 = JPEG (jpg)
      // 3 = Targa (tga)
      // 4 = Windows Bitmap (bmp)
      // 5 = HDR (hdr)
      // 6 = PSD (psd)
      // 7 = PNG (png)
      // 8 = OpenEXR (exr)
      // 9 = Softimage (pic)
      // 10 = Portable Pixmap (ppm)
    
      int $mta_frame_ext = `getAttr sequence_mentalrayTexture1.Image_Format`;
      string $mta_frame_ext_str;
    
      switch($mta_frame_ext) {
      case 0:
        $mta_frame_ext_str = "iff"; 
        break;
      case 1:
        $mta_frame_ext_str = "tif"; 
        break;
      case 2:
        $mta_frame_ext_str = "jpg"; 
        break;
      case 3:
        $mta_frame_ext_str = "tga"; 
        break;
      case 4:
        $mta_frame_ext_str = "bmp"; 
        break;
      case 5:
        $mta_frame_ext_str = "hdr"; 
        break;
      case 6:
        $mta_frame_ext_str = "psd"; 
        break;
      case 7:
        $mta_frame_ext_str = "png"; 
        break;
      case 8:
        $mta_frame_ext_str = "exr"; 
        break;
      case 9:
        $mta_frame_ext_str = "pic"; 
        break;
      case 10:
        $mta_frame_ext_str = "ppm"; 
        break;
      default:
        $mta_frame_ext_str = "exr"; 
      }
    
      return $mta_frame_ext_str;
    }
    
    //----------------------------------------------------
    //Build the Image Name string
    //----------------------------------------------------
    proc string mta_get_sequence_frame_name(){
      string $finalFrameName = "";
    
      //----------------------------------------------------
      //Get the frame/animation extension format
      //----------------------------------------------------
      // sequence_mentalrayTexture1.Frame_Animation_Ext
      // enum list item values
      // 0 = name (Single Frame)
      // 1 = name.ext (Single Frame)
      // 2 = name.#.ext
      // 3 = name.ext.#
      // 4 = name.#
      // 5 = name#.ext
      // 6 = name_#.ext
      // 7 = Native Image Name (Passthrough)
    
      int $mta_animation_ext = `getAttr sequence_mentalrayTexture1.Frame_Animation_Ext`;
    
      switch($mta_animation_ext) {
        case 0:
          //name (Single Frame)) 
          $finalFrameName += mta_get_filename_prefix();
          break;
        case 1:
          //name.ext
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += ".";
          $finalFrameName += mta_get_frame_ext();
          break;
        case 2:
          //name.#.ext
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += ".";
          $finalFrameName += mta_get_current_frame_str();
          $finalFrameName += ".";
          $finalFrameName += mta_get_frame_ext();
          break;
        case 3:
          //name.ext.#
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += ".";
          $finalFrameName += mta_get_frame_ext();
          $finalFrameName += ".";
          $finalFrameName += mta_get_current_frame_str();
          break;
        case 4:
          //name.#
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += ".";
          $finalFrameName += mta_get_current_frame_str();
          break;
        case 5:
          //name#.ext
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += mta_get_current_frame_str();
          $finalFrameName += ".";
          $finalFrameName += mta_get_frame_ext();
          break;
        case 6:
          //name_#.ext
          $finalFrameName += mta_get_filename_prefix();
          $finalFrameName += "_";
          $finalFrameName += mta_get_current_frame_str();
          $finalFrameName += ".";
          $finalFrameName += mta_get_frame_ext();
          break;
        case 7:
          //Native Image Name (Passthrough)
          $finalFrameName = `getAttr sequence_mentalrayTexture1.fileTextureName`;
    
          break;
      }
    
      //----------------------------------------------------
      //Set the final value
      //----------------------------------------------------
      setAttr -type "string" sequence_mentalrayTexture1.fileTextureName $finalFrameName;
      //print ("Image: " + $finalFrameName +  "\n");
      return $finalFrameName;
    }



# Render Farm Software Setup #
 
Since the mentalrayTexture based image sequence add-on needs to run the expression on each frame of your animation, you need to set up a custom setting in your render farm software. This will tell Maya that the mental ray render needs to be broken into individual frame sized jobs as it is sent across to the render farm nodes.

When the rendering process is started by the each render node the image name field contents will be regenerated for animated texture maps and a fresh image for each frame of the image sequence will be loaded.

If you have an issue with the animated frames loading during rendering you should check the mayaRenderLog.txt file for the image loading line near the top of the jobs output.

Here is an example line from one of my mentalrayTexture based image sequence renders where the current frame for the render frame 434:

> IMG  0.3     12 MB progr: opening texture `R:/Fulldome/MOS_fulldome_dinosaur_tracking_project/sourceimages/MOS_dome_video.00435.jpg`, for reading  
> JOB  0.n     14 MB progr:     0.7%    rendered on 192.168.1.4:7415.14  
> JOB  0.n     14 MB progr:     1.1%    rendered on 192.168.1.4:7415.2  
> JOB  0.3     14 MB progr:     3.1%    rendered on hp.3 
> JOB  0.4     14 MB progr:     3.9%    rendered on hp.4  


## Mental Ray Standalone Rendering #

If you are rendering a Domemaster scene with the mentalrayTexture image sequence add-on using Mental Ray Standalone, you should export your scene from Maya with the "Output file per frame" checkbox enabled in the "Export All" window.

![Mental Ray Export All Settings](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/mentalray_mi_export_per-frame.png)

A good starting point for the mental ray output per frame export options would be a Frame extension setting of "name.#.ext", and a frame padding value of "5".

# RenderPal Render Farm Software #

In the [RenderPal render farm software](http://www.renderpal.com/) you can specify a **Frame List** which has an incrementing sequence of frame numbers that counts by 1 frame at a time. This will cause RenderPal to break the rendering task into single frame sized rendering operations that are distributed to the render farm nodes.

![RenderPal Render Farm Software](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/renderpal-frame-list.png)

## Render Pal Submitter for Maya ##

To adjust the frame distribution mode when launching a new RenderPal Render in Maya you would use the following process:

Open the RenderPal Submitter window and scroll down to the **Frame Splitting** section.  

![RenderPal Submitter](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/maya-renderpal-frame-splitting.png)

Set the **Mode** to: "into X frames per Job".

Then set the **Count** to "1". This will tell each render node to render the animation using a job size of 1 frame per rendering task.

## RenderPal Output Logs ##

If you have issues with the image sequence rendering, you can check in the RenderPal Remote Controller window to look the Maya Output Log statistics. 

In RenderPal, click on the Job name and then switch to the Output Logs tab.

You should see each render task as having a single frame size. For Example: Frame 1 will be listed as 1.00 - 1.00 . Then a few lines beneath the line  `info: Mayabase version ...` you will see a IMG task listed. This will show if the texture was found and if it was loaded correctly. You can use this to compare the current frame number to the final results of the mentalrayTexture Extra Attribute's "frame offset" command.

![RenderPal Submitter](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/renderpal-output-logs.png)

# Smedge Render Farm Software #

In the [Smedge render farm software](http://uberware.net/) you need to open the New Job window. Scroll down in the **Type Specific Parameters** section and change the **Packet Size** to 1. This will cause Smedge to break the rendering task into single frame sized rendering operations that are distributed to the render farm nodes.

![Smedge Render Farm Software](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/smedge-packet-size.png)

To adjust the Packet Size when launching a new Smedge Render in Maya you would use the following process:

From the **Render** Menu, select **Smedge Render[ ]** with options.

![Smedge Render Options Menu](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/smedge-render-menu.png)

In the **Smedge Render** submission window set the **Packet Size** to "1" and then click the **Submit** button.

![Semdge Render Submit GUI](http://andrewhazelden.com/projects/domemaster3D/wiki/image-sequence/maya-smedge-render-packet-size.png)

# Other Render Farm Tools#

In other render farm programs you would similarity set each rendering job task to be 1 frame in size. This causes the mental ray render to be broken into individual frame sized jobs across the render farm nodes.



