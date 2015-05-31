# VRay for Max Domemaster3D #

## 目次 ##

*    [概要](#overview)
*    [既知の問題](#known-issues)
*    [VRay for 3DS Maxへのインストール方法](#vray-for-3ds-max-shader-installation)
*    [VRay RT for 3DS Maxへのインストール方法](#vray-rt-for-3ds-max-shader-installation)
*    [VRay for 3DS Maxへのインストール方法](#vray-for-3ds-max-lens-shaders)

## <a name="overview"></a>概要 ##

Domemaster3Dレンズシェーダー（以下、Domemaster3Dと呼びます）は、立体ドーム映像や立体パノラマ映像制作ためのレンズシェーダーセットで、3DS Max、Maya、Softimage、Houdini、Maxwell Studio、Mental Ray Standalone、VRay StandaloneおよびArnold Standaloneに対応しています。レンズシェーダーはメンタルレイ、VRay、ArnoldおよびMaxwell Render version 3.1+から利用できます。

ここではVRay for 3DS Max版のDomemaster3Dについて説明します。

## <a name="known-issues"></a>既知の問題 ##

現在のVRay Domemaster3D (2015-05-23版)は、開発途中のバージョンです。

ドームマスター画像の円周外部のマスクレンダリングは開発途中です。現在のところ、DomemasterStereoシェーダーは0/0/0 X/Y/Z光線方向に対して単色塗りつぶしを行なっています。シェーダーは円形のαチャンネルオーバーレイもまだ行なっていません。

現在のところ、3DS Max版のDomemaster3Dは、3DS Max 2015と3DS Max 2014用のVRay 3.0、3DS Max 2015用のVRay 2.5、および3DS Max 2013用のVRay 2.4向けに用意されています。

## <a name="vray-for-3ds-max-shader-installation"></a>VRay for 3DS Maxへのインストール方法 ##

現在のところ、3DS Max 2013用のVRay 2.4、3DS Max 2015用のVRay 2.5、3DS Max 2015と3DS Max 2014用のVRay 3.0のためのDomemaster3Dが用意されています。

### Windows 64-bit ###

**ステップ 1.** [Visual Studio 2013 (VC++ 12.0) Redistributable Package](http://www.microsoft.com/en-us/download/details.aspx?id=40784)をダウンロードしてインストールします。

**ステップ 2.** .dloファイルをVRay for 3DS Maxのプラグインフォルダにコピーします。

`C:\Program Files\Autodesk\3ds Max <Maxバージョン番号>\plugins\vrayplugins`

注意: `<Maxバージョン番号>`を3DS Maxのリリース番号に置き換えてください。例えば、3DS Max 2015を使用する場合は、`<Maxバージョン番号>`を2015に置き換えてください。

VRayプラグインファイル:  

    vraylatlongstereo2015.dlo
    vraydomemasterstereo2015.dlo

    vraylatlongstereo2014.dlo
    vraydomemasterstereo2014.dlo

    vraylatlongstereo2013.dlo
    vraydomemasterstereo2013.dlo


**ステップ 3.**
Domamster3Dの読み込み時に"Error Loading Plugin-DLL"というエラーメッセージが表示される場合は、**Step 1**のMicrosoft Visual Studio 2013 x64 Redistributable LibraryがＰＣにインストールされていません。Step 1に戻ってライブラリファイルをインストールしてください。

![Visual Studio 2013 Libraryが見つからないエラー](http://www.andrewhazelden.com/projects/domemaster3D/wiki/vray/vray-max-no-vs2013-libs.png)
    
## <a name="vray-rt-for-3ds-max-shader-installation"></a>VRay RT for 3DS Maxへのインストール方法 ##

### Windows 64-bit ###

**ステップ 1.** [Visual Studio 2013 (VC++ 12.0) Redistributable Package](http://www.microsoft.com/en-us/download/details.aspx?id=40784)をダウンロードしてインストールします。

**ステップ 2.** .dllファイルをVRay RTのプラグインフォルダにコピーします。

`C:\Program Files\Chaos Group\V-Ray\RT for 3ds Max <Maxバージョン番号> for x64\bin\plugins`

注意: `<Maxバージョン番号>`を3DS Maxのリリース番号に置き換えてください。例えば、3DS Max 2015を使用する場合は、`<Maxバージョン番号>`を2015に置き換えてください。

VRayプラグインファイル:  

    vray_DomemasterStereo.dll (まだコンパイルされていません)
    vray_LatLongStereo.dll
    
**ステップ 3.** Windowsの環境変数に`VRAY_PLUGINS_x64`を追加して、VRay RTのプラグインフォルダのパスを設定します。

`C:\Program Files\Chaos Group\V-Ray\RT for 3ds Max <Maxバージョン番号> for x64\bin\plugins`

注意: `<Maxバージョン番号>`を3DS Maxのリリース番号に置き換えてください。例えば、3DS Max 2015を使用する場合は、`<Maxバージョン番号>`を2015に置き換えてください。

**ステップ 4.** Windowsの環境変数の実行パス`PATH`に、下記のようにVRay RTの`Bin`フォルダのパスを追加します。

`;C:\Program Files\Chaos Group\V-Ray\RT for 3ds Max <Max番号> for x64\bin`

注意: `<Maxバージョン番号>`を3DS Maxのリリース番号に置き換えてください。例えば、3DS Max 2015を使用する場合は、`<Maxバージョン番号>`を2015に置き換えてください。

## <a name="vray-for-3ds-max-lens-shaders"></a>VRay for 3DS Maxへのインストール方法 ##

下図はVRay for 3DS Max ベータ版のDomemaster3Dのインターフェースです。

![VRay for 3DS Max DomemasterStereo](http://www.andrewhazelden.com/projects/domemaster3D/wiki/vray/vray_max_domemaster_stereo.png)

![VRay for 3DS Max LatLongStereo](http://www.andrewhazelden.com/projects/domemaster3D/wiki/vray/vray_max_latlong_stereo.png)

以下の２つの新しい機能がVRay for 3DS Maxのレンズシェーダーに初めて追加されます。

- [Neck Offset]はカメラの中心から立体視カメラリグを視線交点の方へ物理的にずらしながら360度レンダリングを行います。

![Neck Offset](http://www.andrewhazelden.com/projects/domemaster3D/wiki/vray/neck-offset.png)

- LatLongStereoシェーダーの[Hemirect]（hemi-equirectangular）にチェックを入れると、パノラマの上半分だけに限定してレンダリングを行います。これは水平360度、垂直方向は天頂から地平線までの90度のレンダリングになり、180度魚眼のドームマスター形式に変換するための無駄のないレンダリングを行えます。


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>