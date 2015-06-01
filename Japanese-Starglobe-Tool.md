# 目次 #
- [はじめに](#introduction)
- [3DS Max版のStarglobe](#3ds-max版のstarglobe)
- [Softimage版のStarglobe](#softimage版のstarglobe)
- [Maya版のStarglobe](#maya版のstarglobe)

# はじめに #

Starglobeツールは、手軽に星空背景を作るためのツールです。Starglobeツールは四辺形ポリゴンベースの特別な球体モデルを使用してレンダリングを行います。これによってNURBSやポリゴンの球体で起こりやすい、ねじ曲ったような映像の歪みを抑えることができます。

StarglobeツールはDomemaster3D version 1.5以降に、.ma、.max、.fbxおよび.obj形式のメッシュファイルと独自の星空テクスチャ画像として付属しています。

# 3DS Max版のStarglobe #

![3DS Max版のStarglobe](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/3ds_max_starglobe.png)

Starglobeの3DS Max版は、Domemaster3D 1.4 Beta 9で完全に作り直されました。`C:\Program Files\Domemaster3D\sourceimages`フォルダ内に`starglobe_mesh_2K.max`と`starglobe_mesh_8K.max`の二つのバージョンの星空モデルがあります。

この新しいモデルは、これまでのバージョンにあった自発光についての問題が修正されています。この問題の調査と解決法を示してくれたRoberto Zicheに感謝します。

# Softimage版のStarglobe #

![Softimage版のStarglobeツールバー](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/softimage-starglobe.png)

Domemaster3D Softimage版でツールバーからStarglobeを使用することができます。

デフォルトでは2K解像度の星空テクスチャ画像が適用されています。このデフォルトの2K画像を8K画像に更新するには、下記のアドオンフォルダにある`starglobe_quadsphere_8k.jpg`ファイルに参照を修正します。

`C:\Users\<ユーザー名>\Autodesk\Softimage_<バージョン番号>\Addons\domemaster3D\Application\bitmaps`

# Maya版のStarglobe #

Maya版のStarglobeツールはDomemaster3Dシェルフ内にあり、わずか数クリックで星空背景を作成することができます。

![Maya版のStarglobeシェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/starglobe-shelf-item.png)

When you run the starglobe tool you can use the *Attach to Camera* options menu to select a camera in your scene. This menu item will cause the starglobe mesh to be point constrained to your fulldome camera rig.

This point constrain technique creates the impression of an infinitely large starry backdrop by causing the starglobe to follow the camera around the scene. The point constraint still allows you to rotate the view freely around the night sky backdrop using the standard Maya view navigation tools.

![Starglobe tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/starglobe-1.4b7.png)

The new starglobe tool is based upon Jason Fletcher's starglobe texture map that is explained on the blog post "Stars to Surround the Scene":

[http://thefulldomeblog.com/2013/06/22/stars-to-surround-the-scene/](http://thefulldomeblog.com/2013/06/22/stars-to-surround-the-scene/)

# Starglobe Resources #

## Models ##
The starglobe models are stored in the `C:\Program Files\Domemaster3D\sourceimages` folder on Windows.

The model `starglobe.obj` is an all quads based polygon sphere with a custom UV layout that is optimized to avoid texture pinching at the poles.

The model `starglobe_mesh.ma` has the same geometry as the starglobe.obj model but is stored in a Maya ascii file.

![quadsphere mesh](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/quadsphere-geometry.png)

## Textures ##

The starglobe textures are stored in the `C:\Program Files\Domemaster3D\sourceimages` folder on Windows.

The texture map named `starglobe_quadsphere_2k.jpg` is a 2048x2048 resolution starglobe image in the custom quadsphere UV layout.

The texture map named `starglobe_quadsphere_8k.jpg` is a 8192x8192 resolution starglobe image in the custom quadsphere UV layout.

The texure map named `starglobe_equirect_8k.jpg` is a 8192x4096 resolution starglobe image in the latitude/longitude equirectangular format.

# Starglobe Texture Mapping #

The Maya Starglobe Shelf tool uses a novel approach to texture mapping where an incandescent Lambert material is used in the realtime viewports and a mental ray native `mia_material_x_passes` shading network is used at render time.

![Complete starglobe shading network](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/Domemaster3D-Maya-Starglobe.png)

The benefit of this approach is the 2048x2048 texture map is linked to the realtime version of the Lambert shader and at 8192x8192 texture map is used at render time with the mental ray shader.The mental ray shading nodes have the additional feature of avoiding the common "blurry-line" artifact.

## Light Linking ##

In order to avoid lighting issues on the starglobe mesh a custom light linking mode was used in the `mia_material_x_passes` shader. This should remove the need to manually stop the starglobe from interacting with the lights in your Maya scene.

![light linking in mental ray](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/mia_material_x_passes_light_linking.png)

## Starglobe Brightness Controls ##

The Domemaster3D v1.5 release adds another component to the starglobe shading network: a remapColor node that can be used to adjust the exposure of the render time starglobe texture map.

![starglobe shading network](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/maya-starglobe-shading-network.png)  

If the starglobe night sky background texture looks dark for your tastes, you can use the starglobe_remapColor node to brighten the texture map at render time.

To adjust the overall night sky image exposure, select the starglobe_remapColor node in the hypershade and expand the remapColor node's **Input and Output Ranges** section. The **Output Max** attribute is a direct multiplier for the image brightness. A value of 2.0 will make the image 200% brighter, a value of 4.0 will make the image 400% brighter, and a value of 0.5 will make the image 50% as bright.

![starglobe_remapColor brightness adjustments](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/maya-starglobe-remapcolor-brightness.png)