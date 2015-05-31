# DomeGridの紹介 #

![DomeGridのユーザーインターフェース](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-user-interface.png)

Mayaの**DomeGrid**ツールは、ドーム映像レンダリングのテストに便利なプレビュー用のグリッド半球モデルを提供します。

DomeGridツールを制御するには、「アウトライナ」で"domeGrid"のトランスフォームノードを選択します。「アトリビュートエディタ」で**[追加のアトリビュート]**欄を開くと、設定を変更することができます。

![domeGridグループを選択](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-select-domegrid-transform-object.png)

# DomeGridのユーザーインターフェース #

下図はdomeGridの**[追加のアトリビュート]**欄のインターフェースを「アトリビュートエディタ」で表示した様子です。

![Dome Gridアトリビュート](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-attributes.png)

**`domeGrid`**グループノードでは、下記の設定が変更可能です。

- Field Of View
- Dome Radius
- Dome Spans
- Dome Sections
- Display Mode
- Double Sided Shading
- Grid Line Thickness
- Grid Surface Color
- Grid Surface Transparency
- Grid Line Color
- Grid Line Transparency

## Field Of View ##

![Field Of Viewの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-fov-control.png)  

*[Field of View]*で設定した任意の視野角でドームグリッドパターンを表示します。半球ドームであれば180を、より広げるには220や270などの値を設定します。360に設定すると全球スクリーンになります。

![Field of Viewのデモ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-fov-demo.png)  

## Dome Radius ##

![Dome Radiusの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-dome-radius-control.png)  

*[Dome Radius]*はビューポート内でのDomeGrid形状のサイズを設定します。視野角を180度以上にする時は、*[Dome Spans]*も増やすことでグリッドの正方形の形状を維持することができます。

例えば*[Dome Spans]*のデフォルト値である12は、*[Field of View]*のデフォルト値である180度とうまく合致します。*[Field of View]*を360度に変更する場合は、*[Dome Spans]*も２倍の24に設定することでグリッドが正方形のままになります。

## Dome Spans ##

![Dome Spansの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-dome-spans-control.png)  

*[Dome Spans]*は垂直方向のグリッドの分割数を設定します。設定可能な値は4～40の範囲です。

## Dome Sections ##

![Dome Sectionsの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-dome-sections-control.png)  

*[Dome Sections]*は水平方向のグリッドの分割数を設定します。設定可能な値は4～120の範囲です。

## Display Mode ##

![Display Modeの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-display-mode-control.png)  

*[Display Mode]*ではDomeGridの表示を非表示（**[Off]**）、ワイヤーフレーム表示（**[Wireframe]**）、曲面表示（**[Shaded]**）、 曲面とワイヤーフレーム表示（**[Wireframe on Shaded]**）、のいずれかに設定します。

## Double Sided Shading ##

![Double Sided Shadingの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-double-sided-shading-control.png)  

*[Double Sided Shading]*はDomeGridの表面を内側か外側のどちらかで"見通せる"ようにします。

## Color Controls ##

**[Grid Surface Color]**と**[Grid Line Color]**の機能を使って、自由自在にカラースタイルを設定することができます。特に*Grid Line*と*Grid Surface*の半透明機能を組み合わせて利用すると良いでしょう。

下図は同じdomeGridに異なる色の組み合わせを試してみた様子です。

![Grid Colorデモ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-color-demo.png)  

### Grid Line Thickness ###

![Grid Line Thicknessの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-grid-line-thickness-control.png)  

*[Grid Line Thickness]*の値を設定して、domeGridのラインの太さを変更します。この設定によって、paintFX toonノードのラインのアトリビュートが変更されます。*[Dome Radius]*の値を変更したら、見た目のラインの太さが変わらないように*[Grid Line Thickness]*も調整する必要があります。

### Dome Line Color ###

![Dome Line Colorの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-grid-line-color-control.png)  

*[Dome Line Color]*スウォッチによって、カラーピッカーからワイヤーフレームのラインの色を選択することができます。

### Grid Line Transparency ###

![Grid Line Transparencyの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-grid-line-transparency-control.png)  

*[Grid Line Transparency]*の値を設定することで、ワイヤーフレームのラインの透明度を通常、半透明、または完全に透明に変更することができます。

### Dome Surface Color ###

![Dome Surface Colorの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-grid-surface-color-control.png)  

*[Dome Surface Color]*スウォッチによって、カラーピッカーからグリッドのマスの色を選択することができます。

### Grid Surface Transparency ###

![Grid Surface Transparencyの設定](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-grid-surface-transparency-control.png)  

*[Grid Surface Transparency]*の値を設定することで、グリッドのマスの透明度を通常、半透明、または完全に透明に変更することができます。

# DomeGridのデモビデオ #

下の動画は、Domemaster3D v1.4でのDomeGridの機能のデモンストレーションです。
[http://www.youtube.com/watch?v=5yC4Vw-Asq8](http://www.youtube.com/watch?v=5yC4Vw-Asq8)


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>