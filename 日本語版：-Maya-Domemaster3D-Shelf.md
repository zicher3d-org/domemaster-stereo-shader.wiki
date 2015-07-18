# 目次 #

-  [はじめに](#はじめに)
-  [Domemaster3D シェルフツール](#Domemaster3D-シェルフツール)
-  [Domemaster3D メニュー](#Domemaster3D-メニュー)


# はじめに #

Maya版のDomemaster3Dレンズシェーダー（以下、Domemaster3Dと呼びます）には32個の独自シェルフツールが用意されており、ドーム映像制作の過程を効率的に進められるようになっています。これらの機能はDomemaster3Dのメニューからも利用できます。

![Maya Domemaster3D シェルフ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/domemaster-v1.6.1-shelf.png)

# Domemaster3D シェルフツール #

##  ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-automagick.png) AutoMagic ボタン ##

**[AutoMagic]**ツールは`domeAFL_FOV_Stereo`を使用した立体ドーム映像用のカメラリグを作成し、さらにシーンに参照用の半球グリッドを追加します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-stereo-rig.png) Domemaster3D ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-DomeAFL_FOV_Stereo) ##

`domeAFL_FOV_Stereo`を使用した立体ドーム映像用のカメラリグを作成します。
 
## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-dome-texture.png) Dome Texture ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Domemaster3D-Tips-and-Tricks#screen-space-texture) ##

**[Dome Texture]**ツールはスクリーン座標系テクスチャ画像ファイルを作成します。これは`domeAFL_FOV_Stereo`シェーダー用の制御用テクスチャ画像ファイルを読み込むのに便利です。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-dome-ramp.png) Dome Ramp ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Domemaster3D-Tips-and-Tricks#screen-space-ramp) ##

**[Dome Ramp]**ツールはスクリーン座標系のランプテクスチャを作成します。これは`domeAFL_FOV_Stereo`の制御用テクスチャ画像としてグラデーション画像を作成するのに便利です。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-domeafl_fov.png) `DomeAFL_FOV` ボタン ##

**[DomeAFL_FOV]**ツールは`domeAFL_FOV`を使用した非立体ドーム映像用のカメラリグを作成します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-domeafl_wxh.png) `DomeAFL_WxH` ボタン ##

**[DomeAFL_WxH]**ツールは`domeAFL_WxH`を使用した非立体ドーム映像用のカメラリグを作成します。このレンズシェーダーは視野角の代わりに直径と高さを設定に使用します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-latlong.png) LatLong ボタン ##

**[LatLong]**ツールは`latlong_lens`を使用した全天球/正距円筒図法/緯度経度映像用のカメラリグを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-latlong_stereo.png) LatLong Stereo ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-LatLong_Stereo) ##
**[LatLong Stereo]**ツールは`LatLong_Stereo`を使用した立体視対応の全天球/正距円筒図法/緯度経度映像用のカメラリグを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-color-material.png) Color Material ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Domemaster3D-Tips-and-Tricks#creating-domeafl-optimized-surface-materials) ##

**[Color Material]**ツールはカラーテクスチャファイルのために、`mia_material_x_passes`によるメンタルレイ シェーディングネットワークを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-color-bump-material.png) Color + Bump Material ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Domemaster3D-Tips-and-Tricks#color--bump-material-node-connections) ##

**[Color + Bump Material]**ツールはカラーおよびバンプテクスチャファイルのために、`mia_material_x_passes`によるメンタルレイ シェーディングネットワークを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-color-image-sequence-material.png) Color Image Sequence Material ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-mentalrayTexture-Image-Sequences)  ##

**[Color Image Sequence Material]**ツールはカラーテクスチャファイルのために、`mia_material_x_passes`によるメンタルレイ シェーディングネットワークを作成します。mentalrayTextureノードは連番画像を作成するための追加アトリビュートを持っています。

**注意:** 連番画像モードでは、バッチレンダリングソフトウェアはパケット/レンダースライスごとに１フレームを使用したレンダリングジョブを分配するために、連番画像のフレームごとに新しい画像を読み込む必要があります。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-starglobe.png) Starglobe ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Starglobe-Tool#maya-starglobe) ##

**[Starglobe]**ツールは`mia_material_x_passes`を使用した星空背景をドーム映像シーンに追加します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-fulldomeibl.png) FulldomeIBL ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-FulldomeIBL) ##

**[FulldomeIBL]**ツールは180度ドームマスター画像や連番画像をメンタルレイのIBLノードの球状テクスチャ入力に読み込んで、mentalrayTextureを使用したシェーディングネットワークを作成します。

**注意:** 連番画像モードでは、バッチレンダリングソフトウェアはパケット/レンダースライスごとに１フレームを使用したレンダリングジョブを分配するために、連番画像のフレームごとに新しい画像を読み込む必要があります。*FulldomeIBL*ツールはMaya 2015の新しい進化したLight Emission IBL光源システムでも動作します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-hemirect-ibl.png) HemirectIBL ボタン ##

**[HemirectIBL]**ツールは正距円筒図法（パノラマ）画像や連番画像の上半分をメンタルレイのIBLノードの球状テクスチャ入力に読み込んで、mentalrayTextureを使用したシェーディングネットワークを作成します。"Hemirect"は"hemi-equirectangular"の略称で、正距円筒図法の天頂から90どぶんの視野角を使って水平360度・垂直90度のドームマスター画像と同様の全天周映像を扱う、新しいパノラマ形式です。

**注意:** 連番画像モードでは、バッチレンダリングソフトウェアはパケット/レンダースライスごとに１フレームを使用したレンダリングジョブを分配するために、連番画像のフレームごとに新しい画像を読み込む必要があります。*FulldomeIBL*ツールはMaya 2015の新しい進化したLight Emission IBL光源システムでも動作します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-domegrid.png) DomeGrid ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-DomeGrid) ##

**[DomeGrid]**ツールは黄色いワイヤーフレームで参照用の半球グリッドを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-galaxy-creator.png) Galaxy Creator ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Galaxy-Creator) ##

**[Galaxy Creator]**ツールはダイナミックパーティクルを使用した銀河モデルを作成します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-dometext.png) DomeText ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-DomeText) ##

**[DomeText]**ツールはドーム映像や立体視ドーム映像用に平面タイトルや流れるクレジットを作成します。このツールではImageMagickを利用して、システムにインストールされているフォントを使ったタイトルグラフィックスのレンダリングを行います。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-crossbounce.png) CrossBounce ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-CrossBounce-Simulation) ##

ドームシアターで映像を投影した時に起こる「ドーム内反射」によるコントラストの低下をシミュレートします。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-domeviewer.png) DomeViewer ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-DomeViewer#domeviewer-for-maya-introduction) ##

**[DomeViewer]**ツールはドーム映像やパノラマ映像をインタラクティブに確認できるビューア―です。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-histogram.png) Histogram ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Histogram) ##

**[Histogram]**ツールはImageMagikを使用して、現在の「レンダービュー」で表示されている画像のヒストグラム解析を行います。[Refresh the Histogram]ボタンを押すことでヒストグラムが更新されます。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-512px.png) ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-1k.png) ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-2k.png) ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-4k.png) ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-8k.png) Render Rez ボタン ##
 
- **[0.5k]**ボタンはレンダリング解像度を512x512ピクセルに設定します。
- **[1k]**ボタンはレンダリング解像度を1024x1024ピクセルに設定します。
- **[2k]**ボタンはレンダリング解像度を2048x2048ピクセルに設定します。
- **[4k]**ボタンはレンダリング解像度を4096x4096ピクセルに設定します。
- **[8k]**ボタンはレンダリング解像度を8192x8192ピクセルに設定します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-render-wide.png)  Wide Aspect Ratio Render Rez ボタン ##

2:1アスペクト比の各種解像度ボタンは`LatLong`および`LatLong_Stereo`シェーダー向けに最適化されています。

- **[2x1k]**ボタンはレンダリング解像度を2048x1024ピクセルに設定します。
- **[4x2k]**ボタンはレンダリング解像度を4096x2048ピクセルに設定します。
- **[8x4k]**ボタンはレンダリング解像度を8192x4096ピクセルに設定します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-open-scenes.png) Open Scenes Folder ボタン ##

**[SCN]**ボタンは現在のプロジェクトの`scenes`フォルダを新しいウィンドウで表示します。これはファインダー（Mac OS X）、エクスプローラ（Windows）またはNautilus（Linux）でこのフォルダを手動で開くのと同じです。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-open-images.png) Open Images Folder ボタン ##

**[IMG]**ボタンは現在のプロジェクトの`images`フォルダを新しいウィンドウで表示します。これはファインダー（Mac OS X）、エクスプローラ（Windows）またはNautilus（Linux）でこのフォルダを手動で開くのと同じです。

## ![Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-tmp.png) Open Temporary Folder Button ##

**[TMP]**ボタンはOSの一次ファイルフォルダ`%TEMP%`を開きます。これはDomeTextツールから出力されたログファイルを確認したり、システムの空き容量を確保するためにフォルダを開いたりする際に便利です。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-mayarenderlog.png) Display Render Log ボタン ##

**[rLog]**ボタンは現在の`MayaRenderLog.txt`ファイルをテキストエディタで開き、レンダリングについての統計情報を表示します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-diagnostics.png) Diagnostics ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/日本語版：-Maya-Dome-Diagnostics-Tool) ##

**[Diag]**ボタンは`Maya Diagnostics Report`を作成し、デスクトップに保存します。これはMayaとDomemaster3Dについて問題があったときの解決に役立ちます。

この出力結果はプレーンテキストファイルに"markdown"文法で出力されます。これを開くには[Markdown Pad](http://www.markdownpad.com/) / [StackEdit](https://stackedit.io/) /  [Notepad++](http://www.notepad-plus-plus.org/) / [TextWrangler](http://www.barebones.com/products/textwrangler/)  / [BBedit](http://www.barebones.com/products/bbedit/)や、その他のテキストエディターを利用してください。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-task.png) Task Manager ボタン ##

このボタンはMac OS Xのアクティビティモニタ、Gnomeシステムモニタ、あるいはWindowsのタスクマネージャーを開きます。これはメモリの使用状況やCPU使用率からレンダリング効率を確認するのに便利です。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-upgrade-nodes.png) Upgrade Domemaster Node IDs ボタン ##

**[Upgr]** / "Upgrade Domemaster Node IDs"ボタンはMayaバイナリシーンファイル（拡張子.mb）を調べて、古い`latlong_lens`、`domeAFL_FOV`、`domeAFL_FOV_Stereo`および`domeAFL_WxH`ノードを、`domeFL_FOV_Stereo.mi`および`latlong_lens.mi`メンタルレイ インクルードファイルで定義されている現在の新しいNode ID情報を使ったノードに置換します。domeAFLノードに追加されたアトリビュート設定も、ドームプレビューシェイプにリンクされたエクスプレッションに従って更新されます。

更新が必要なレンズシェーダーノードは「ハイパーシェード」内で赤く「NodeID Upgrade Required.」と表示されます。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-load-mental-ray.png) Load Mental Ray Plugin ボタン ##

**[Load MentalRay Plugin]**ツールはメンタルレイを再読み込みします。このボタンは、Mayaが正しくメンタルレイプラグインを自動読み込みできなかった時の問題を解決します。

## [![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-wiki-help.png) Wiki ボタン](https://github.com/zicher3d-org/domemaster-stereo-shader/wiki/_pages) ##

**[Wiki Help]**ツールはウェブブラウザでDomemaster3Dのwikiページを表示します。

## ![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/shelf-icons-version-info.png) Version ボタン ##

**[Version Info]**ツールは現在読み込まれているDomemaster3Dのバージョンナンバーを表示し、ダウンロードページとNINGグループへのリンクも表示します。

# Domemaster3D メニュー #

Domemaster3Dシェルフと同じツールはメニューからも利用できます。Domemaster3Dメニューにアクセスするには、[レンダリング]メニューセットに切り替えます。

![Domemaster3D メニュー](http://www.andrewhazelden.com/projects/domemaster3D/wiki/shelf/domemaster3d-v1.7.3-menus-maya-2016.png)

Domemaster3Dのメニューを自分のシェルフに追加するには、[Control]+[Shift]キーを押しながらメニュー項目をクリックします。これで選択されたメニュー項目が現在のシェルフタブに追加され、対応したアイコンが表示されます。

Maya 2015では、Domemaster3D が新しい`menuItem -dividerLabel`グループ化システムによってメニュー項目をわかりやすくカテゴリ分けされます。

Maya 2016ではメニューの横にそれぞれアイコンが表示されます。


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>