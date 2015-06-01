# 目次 #

- [3DS Maxへのインストール方法](#3DS-Maxへのインストール方法)
- [3DS Maxでのシェーダーの利用](#3DS-Maxでのシェーダーの利用)
- [Domemaster Stereo Shaderの各種設定](#Domemaster-Stereo-Shaderの各種設定)
- [LatLong Stereo Shaderの各種設定](#LatLong-Stereo-Shaderの各種設定)
- [スクリーン座標系テクスチャー画像](#スクリーン座標系テクスチャー画像)
- [3DS Max 2009～2015 64bit版への手動インストール](#3DS-Max-2009～2015-64bit版への手動インストール)
- [アンインストールの詳細](#アンインストールの詳細)
   *  [スタートメニューからのアンインストール](#スタートメニューからのアンインストール)
   *  [アンインストーラー](#アンインストーラー)

# 3DS Maxへのインストール方法 #

インストーラーを使えば、64bit版のDomemaster3Dレンズシェーダー（以下、Domemaster3Dと呼びます）を3DS Max 2009-2015に簡単にインストールすることができます。インストールの際に、どのバージョンの3DS Maxでシェーダーを利用するか選択できます。

![3DS Maxインストール設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/3dsmax-installer-options.png)

もし3DS Maxのインストール先をデフォルトの`C:\Program Files\Autodesk`フォルダから変更している場合には、どのフォルダに3DS Maxメンタルレイシェーダーとインクルードファイルに置くか指定できます。

![3DS Maxシェーダー格納場所の指定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/3dsmax-installer-shaders-directory.png)

Domemaster3Dのインストーラーは、ハードディスクに新しいフォルダを作ってマニュアル、テクスチャ画像、ソースコード、アンインストーラーなどを格納します。

このフォルダは下記の場所に作成されます。

`C:\Program Files\Domemaster3D`

Domemaster3Dのlibおよびincludeファイルは下記のフォルダにコピーされます。3DS Maxのレンダーノードとしてこれらを手動でインストールすることもできます。

`C:\Program Files\Domemaster3D\max\shaders`

## インストーラー ##

Domemaster3Dのインストーラーはオープンソースの[Bitrock InstallBuilderの](http://installbuilder.bitrock.com/)によって作成されています。

![Bitrock InstallBuilder](http://www.andrewhazelden.com/projects/domemaster3D/wiki/bitrock_installer.png)

# 3DS Maxでのシェーダーの利用 #

3D Studio Maxを開始すると、新しく６個のメンタルレイレンズシェーダーが使用できるようになっています。

- `Domemaster Stereo Shader`
- `domeAFL_FOV`
- `domeAFL_WxH`
- `LatLong Shader`
- `LatLong Stereo Shader`
- `rob_lookup_background`

Domemaster3Dはメンタルレイ用なので、「Render Setup」ウィンドウを開いて使用するレンダラ―を[NVIDIA mental ray]に変更する必要があります。

![使用するレンダラ―の変更](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/1-max-render-setup-assign-renderer.png)

「Render Setup」ウィンドウの[Renderer]タブを開き、スクロールした下の方にある[Camera Shaders]欄から現在の3DS MaxシーンにDomemaster3Dレンズシェーダーのひとつを追加できます。

[レンズ]パラメーターの横にボタンがあります。接続されているノードがあれば、レンズシェーダーの名前がボタンに表示されます。接続されていなければ[None]と表示されているはずです。

新しくレンズシェーダーを追加するには、レンズシェーダーボタンをクリックして「Material/Map Browser」ウィンドウにレンズシェーダーの一覧を表示します。下図ではDomemaster3Dのレンズシェーダーを緑色に強調表示しています。

![Map Browser内のレンズシェーダー](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/2-max-render-setup-camera-shaders-lens.png)

**DomeAFL FOV**レンズシェーダーは2D fulldome angular fisheyeレンズシェーダーの修正版です。

**DomeAFL WxH**レンズシェーダーは2D fulldome angular fisheyeレンズシェーダーの修正版で、視野角を直径と高さから指定できます。

**Domemaster Stereo Shader**は立体視用のドームマスター画像をレンダリングするために使用します。**Camera**パラメーターで**Left**または**Right**のどちらの視点をレンダリングするかを指定します。**Center**を指定した場合は、最適化された非立体視の`DomeAFL FOV`方式でドームマスター画像がレンダリングされます。

**LatLong Shader**は全球/正距円筒図法/緯度経度レンズシェーダーで、パノラマ形式のシーン背景やHDRI画像をレンダリングするために利用できます。

**LatLong Stereo Shader**は立体視用の全球/正距円筒図法/緯度経度レンズシェーダーで、シーンを全周囲を立体視できる高没入空間としてレンダリングします。**Camera**パラメーターで**Left**または**Right**のどちらの視点をレンダリングするかを指定します。**Center**を指定した場合は、最適化された非立体視の`LatLong Shader`方式でパノラマ画像がレンダリングされます。

**rob lookup background**レンズシェーダーは**Domemaster Stereo Shader**でレンダリングする前に**Separation Multiplier**、**Turn Multiplier**および**Head Tilt**のテクスチャー画像をスクリーン座標系に投影してチェックするための確認用レンズシェーダーです。

# Domemaster Stereo Shaderの各種設定 #

![Domemaster Stereo Shader](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/max-domemaster-stereo-shader-node.png)

**Field of View**: レンダリングする全周魚眼画像の視野角を設定します。「ドームマスター」形式の画像には180度を、「ライトプローブ」形式の画像には360度の視野角を設定します。

**Flip X**: 水平方向に反転します。

**Flip Y**: 垂直方向に反転します。

**Camera**: **Center**/**Left**/**Right**のいずれかを選択して、レンダリングする視点を設定します。**Center**は90%の計算をスキップし、非常に最適化された全周魚眼レンダリングを行います。

**Dome Radius** (焦点面): カメラからの視線が交差する距離を設定します。これは視差がゼロになる距離を表しており、実際のドーム半径というわけではありません。

**Dome Forward Tilt**: ドームの傾斜角を設定します。この値は**Dome Tilt Compensation**が有効な場合に使用されます。

**Camera Separation**: 左右のカメラ間の距離を設定します。

**Separation Multiplier**: ０から1までの値で**Camera Separation**に乗算されます。このパラメータはスクリーン座標系にグレースケールのテクスチャー画像をマッピングすることで使用されます。これにより、部分的に立体視効果を強調したり除去したりすることができます。

**Turn Multiplier**: ０から1までの乗算値で首の向きを設定します。このパラメータはスクリーン座標系にグレースケールのテクスチャー画像をマッピングすることで使用されます。例えば、ドームの天頂を見上げる時には正面を向いている、などの設定に使用されます。

**Head Tilt**: ０から1までの乗算値（0.5が通常状態）でカメラ(または首）の左右の傾きを設定します。このパラメータはスクリーン座標系にグレースケールのテクスチャー画像をマッピングすることで使用されます。０で90度左に、1で90度右に傾きます。

**Dome Tilt Compensation**: このパラメータを有効化することで、**Dome Forward Tilt**パラメータで指定した角度だけすべての計算値をずらします。これによってドームが前傾している場合にも全天周カメラや観客の頭が水平を向くようになります。

注意: 各種のMultiplier用のテクスチャ画像や傾斜設定は、ドームの傾斜ごとに適切なものを作成する必要があります。

**Vertical Mode**: 垂直ドーム用に傾斜設定や補正値を自動調整します。これはDome Tilt Compensationを90度に設定した場合よりシンプルで最適化された方法で、高速かつ簡単に垂直ドーム用のレンダリングを行います。

# LatLong Stereo Shaderの各種設定 #

![](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/max-latlong_stereo-node.png)


**Field of View Vertical**: レンダリングする緯度経度画像の垂直画角（度）を設定します。

**Field of View Horizontal**: レンダリングする緯度経度画像の水平画角（度）を設定します。

**Flip X**: 水平方向に反転します。

**Flip Y**: 垂直方向に反転します。

**Camera**: **Center**/**Left**/**Right**のいずれかを選択して、レンダリングする視点を設定します。**Center**は90%の計算をスキップし、非常に最適化された緯度経度レンダリングを行います。

**Zero Parallax Distance** (焦点面): カメラからの視線が交差する距離を設定します。

**Camera Separation**: 左右のカメラ間の距離を設定します。

**Separation Multiplier**: ０から1までの値で**Camera Separation**に乗算されます。このパラメータはスクリーン座標系にグレースケールのテクスチャー画像をマッピングすることで使用されます。これにより、部分的に立体視効果を強調したり除去したりすることができます。

**Zenith Mode**: `LatLong Stereo`レンズシェーダーでの立体効果の適用方法を設定します。Zenith Modeのチェックを外すと、水平方向のみに立体視を適用します。チェックを入れると、`DomeAFL FOV`や`Domemaster Stereo Shader`と同様に垂直方向で天頂まで見上げられる立体視効果を適用します。

# スクリーン座標系テクスチャー画像 #

テクスチャ画像を使ってDomemasterおよびLatLong Stereo Shaderの立体視効果の強さを制御することができます。`Domemaster Stereo Shader`シェーダーの**Separation Multiplier**、**Turn Multiplier**および**Head Tilt**パラメータ、`LatLong Stereo`シェーダーの**Separation Multiplier**パラメータで制御テクスチャー画像を使用することができます。これらの画像はスクリーン座標系にマッピングされます。

この特別なスクリーン座標系のマッピングは3DS Maxでテクスチャー画像の[Coordinates]欄を開き、[Environ]を有効にして[マッピング]に[Screen]を選択します。

![スクリーン座標系にテクスチャ画像をマッピング](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/bitmaps-in-screen-mapping.png)

すぐに作業を始めるために、あらかじめいくつかのDomemaster Stereo Shader用の制御テクスチャ画像が以下のフォルダに用意してあります。

`C:\Program Files\Domemaster3D\sourceimages`

立体視効果を精密に制御したければ、独自にこれらの制御用テクスチャー画像を作成することもできます。

注意: 16bitのグレースケール画像を使用し、適切なグラデーションを作成しないと、レンダリング結果にジャギーが発生する場合があります。

## Domemaster Stereo用制御テクスチャー画像 ##

![Domemaster Stereo用制御テクスチャー画像](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/domemaster-control-maps.png)

`head_tilt_map.png`  
`separation_map.png`  
`turn_map.png`  

## LongLat Stereo用制御テクスチャー画像 ##

![LongLat Stereo用制御テクスチャー画像](http://www.andrewhazelden.com/projects/domemaster3D/wiki/3dsmax/latlong-control-maps.png)

`latlong_separation_map.png`  

# 3DS Max 2009～2015 64bit版への手動インストール #

**ステップ 1.**  ZIPファイルを展開し、その中の"Domemaster3D"フォルダを以下の場所にコピーします。
`C:\Program Files\Domemaster3D\`


**ステップ 2.** 拡張子.miのインクルードファイルを3DS Maxのメンタルレイインクルードフォルダにコピーします。

Domemaster3Dの.miインクルードファイルは下記の場所にあります。
`C:\Program Files\Domemaster3D\max\shaders\include\`

このDomemaster3Dの.miインクルードファイルを、下記のいずれかの3DS Maxフォルダにコピーします。

    C:\Program Files\Autodesk\3ds Max 2015\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2014\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2013\NVIDIA\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2012\mentalimages\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2011\mentalimages\shaders_autoload\mentalray\include
    C:\Program Files\Autodesk\3ds Max 2010\mentalray\shaders_autoload\include
    C:\Program Files\Autodesk\3ds Max 2009\mentalray\shaders_autoload\include

**ステップ 3.** 拡張子.dllのライブラリファイルを3DS Maxメンタルレイライブラリフォルダにコピーします。

Domemaster3Dの.dllシェーダーライブラリファイルは下記の場所にあります。
`C:\Program Files\Domemaster3D\max\shaders\lib\`

このDomemaster3Dメンタルレイシェーダーの.dllライブラリファイルを、下記のいずれかの3DS Maxフォルダにコピーします。

    C:\Program Files\Autodesk\3ds Max 2015\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2014\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2013\NVIDIA\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2012\mentalimages\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2011\mentalimages\shaders_autoload\mentalray\shaders
    C:\Program Files\Autodesk\3ds Max 2010\mentalray\shaders_autoload\shaders
    C:\Program Files\Autodesk\3ds Max 2009\mentalray\shaders_autoload\shaders


**ステップ 4.** Windowsの実行パスにDomemaster3Dの"bin"フォルダを追加します。
 
`C:\Program Files\Domemaster3D\bin`

コントロールパネルから**システム**を開き、**システムの詳細設定**の中から**環境変数**を選択して、現在の**PATH**変数の値に上記のパスを*;*で区切って追記します。

# アンインストールの詳細 #

インストーラーはDomemaster3Dのフォルダをスタートメニュー内に作成します。Domemaster3Dをアンインストールする場合には、Windowsの**スタートメニュー**からこの`Domemaster3D`フォルダ内にあるアンインストーラーを実行します。

## スタートメニューからのアンインストール ##

古いバージョンのDomemaster3Dをアンインストールするには、スタートメニューからアンインストーラーを実行するのが一番簡単です。

![スタートメニュー](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/Domemaster3D-Uninstaller.png)


## アンインストーラー ##

![Domemaster3Dプログラムフォルダ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/installer/Domemaster-Program-Folder.png)

スタートメニュー内の`Domemaster3D`フォルダにあるアンインストーラーから、Domemaster3Dシェーダーのすべてのファイルを削除することができます。

Domemaster3Dのアンインストーラーは下記の場所にあります。
`C:\Program Files\Domemaster3D\uninstall.exe`

もしインストールを複数回行なっていると、アンインストール後にもいくつかの復元ファイルが`Domemaster3D`フォルダ内に残る場合があります。アンインストール後にこれらのファイルやフォルダを削除しても問題ありません。


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>