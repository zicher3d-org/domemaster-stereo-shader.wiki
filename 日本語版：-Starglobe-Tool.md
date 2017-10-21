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

Starglobeツールを実行する際に、*[Attach to Camera]*プルダウンメニューを使ってシーン内のカメラを選択し、星空メッシュをこのカメラの位置にコンストレイン設定をすることができます。

このコンストレイン設定によってカメラの動きに星空の背景が追従し、無限遠の星空のように見せることができます。コンストレイン設定をしてもMayaのナビゲーションツールで星空の背景を自由に見回すことはできます。

![Starglobeツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/starglobe-1.4b7.png)

新しいStarglobeツールはJason Fletcherのブログ記事"Stars to Surround the Scene"にある星空テクスチャ画像を使用しています。
[http://thefulldomeblog.com/2013/06/22/stars-to-surround-the-scene/](http://thefulldomeblog.com/2013/06/22/stars-to-surround-the-scene/)

# Starglobeのリソース #

## モデル ##
星空モデルはWindows版では`C:\Program Files\Domemaster3D\sourceimages`フォルダに置かれています。

`starglobe.obj`モデルは独自のUV座標系を持つ四辺形ポリゴンベースの球体メッシュで、軸付近でテクスチャ画像がねじ曲ったように歪でしまうことがないよう最適化されています。

`starglobe_mesh.ma`モデルはstarglobe.objモデルと同じもので、MayaのASCIIフォーマットで保存されています。

![四辺形ポリゴンベースの球体メッシュ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/quadsphere-geometry.png)

## テクスチャ画像 ##

星空テクスチャ画像はWindows版では`C:\Program Files\Domemaster3D\sourceimages`フォルダに置かれています。

`starglobe_quadsphere_2k.jpg`ファイルは2048x2048解像度の星空テクスチャ画像で、星空メッシュのUV座標に合わせて展開されています。

`starglobe_quadsphere_8k.jpg`ファイルは8192x8192解像度の星空テクスチャ画像で、星空メッシュのUV座標に合わせて展開されています。

`starglobe_equirect_8k.jpg`ファイルは8192x4096解像度の星空テクスチャ画像で、緯度経度の正距円筒図法で展開されています。

# Starglobeのテクスチャマッピング #

MayaのStarglobeツールは、リアルタイム表示とメンタルレイの`mia_material_x_passes`シェーディングネットワークによるレンダリングで使える自発光ランバートマテリアルの新しいテクスチャマッピング手法を使っています。

![Starglobeシェーディングネットワークの全体像](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/Domemaster3D-Maya-Starglobe.png)

この手法の利点は、リアルタイム表示でのランバートシェーダーでは2048x2048解像度のテクスチャ画像を使い、メンタルレイでのレンダリング時には8192x8192解像度のテクスチャが使用されるということです。メンタルレイのシェーディングノードでは、よくある"ぼやけた線状のゴミ"の問題を回避するための機能も追加されています。

## 光源とのリンク ##

光源に関する問題を避けるため、星空メッシュは`mia_material_x_passes`シェーダーで独自の光源リンクモードを使用しています。これにより、Mayaのシーンにある光源からの影響を手動で無効化する必要が無くなります。

![メンタルレイでの高原リンク](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/mia_material_x_passes_light_linking.png)

## Starglobeの輝度の調整 ##

Domemaster3D v1.5にはシェーディングネットワークに新たな要素が追加されました。これによりremapColorノードでレンダリング時の星空テクスチャの露出を調整することができるようになりました。

![Starglobeのシェーディングネットワーク](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/maya-starglobe-shading-network.png)  

もしStarglobeによる星空背景が暗く感じたら、starglobe_remapColorノードを使ってテクスチャ画像を明るくすることができます。

夜空全体の露出を調整するには、「ハイパーシェード」でstarglobe_remapColorノードを選択し、remapColorノードの**[入力と出力の範囲]**欄を開きます。この**[出力最大値]**は画像の輝度に直接乗算されます。2.0で輝度が200%に、3.0で400%の明るさになり、0.5では50%の暗さになります。

![starglobe_remapColorによる輝度の調整](http://www.andrewhazelden.com/projects/domemaster3D/wiki/starglobe/maya-starglobe-remapcolor-brightness.png)


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>