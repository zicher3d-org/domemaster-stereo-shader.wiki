# 目次 #
- [はじめに](#はじめに)
- [Histogramツールの使い方](#histogramツールの使い方)  


# はじめに #

**Histogram**ツールは、ImageMagickを使って現在「レンダービュー」に表示されている画像のヒストグラム解析を行います。RGB表示、輝度スペクトル、赤、緑、青チャンネルのヒストグラム表示のタブがあります。

![Histogramツールのタブ](http://www.andrewhazelden.com/projects/domemaster3D/wiki/histogram/histogram-tool.gif) 


# Histogramツールの使い方 #

[Histogram]タブをサイドバーに追加するには、[レンダリング]メニューセットのDomemaster3Dのメニューから[Dome Histogram]を選択するか、Domemaster3Dシェルフから[Histogram]シェルフツールをクリックします。

![シェルフツール](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domemaster3d_version_1.5/shelf-icons-histogram.png) [Histogram]シェルフツールのアイコンをクリックしてください。

「Histogram」ウィンドウがMayaのサイドバー内に「アトリビュートエディタ」や「チャンネルボックス」と並んでドッキング表示されます。「Histogram」タブをクリックしてウィンドウを表示してください。

![Refresh the Histogramボタン](http://www.andrewhazelden.com/projects/domemaster3D/wiki/histogram/histogram-sidebar-tab.png)

CPUの使用率を下げるために、ヒストグラムの描画は手動で更新する仕組みになっています。「レンダービュー」に画像をレンダリングしたら、[Refresh the Histogram]ボタンをクリックしてヒストグラムの描画を更新してください。

![Refresh the Histogramボタン](http://www.andrewhazelden.com/projects/domemaster3D/wiki/histogram/histogram-refresh-button.png)

更新ボタンが押されると、HistogramツールのMELスクリプトがMayaの「レンダービュー」内の画像を保存し、それをDomemaster3Dに付属したImageMagickに送ります。そこでヒストグラムの描画が行なわれ、その結果が「Historgram」ウィンドウに読み込まれます。

「Histogram」ウィンドウはドッキング可能なウィンドウなので、ドラッグしてMayaの左右のサイドバーにドッキングしたり、別ウィンドウに分離してヒストグラム表示を別のモニタ画面に表示したりすることができます。

![Histogramウィンドウの分離](http://www.andrewhazelden.com/projects/domemaster3D/wiki/histogram/floating-histogram-view.png)

下図はMayaの「レンダーウィンドウ」のサンプルドーム画像と、そのヒストグラムを「Histogram」ウィンドウに表示した様子です。この画像は曇りの日に撮影したものでコントラストも十分ではないため、あまりヒストグラムに顕著な分散は見られません

![Mayaのヒストグラム表示](http://www.andrewhazelden.com/projects/domemaster3D/wiki/histogram/histogram-rendering-layout.png)


<bt><br><div style="text-align: right;">（翻訳: 株式会社オリハルコンテクノロジーズ 高幣俊之）</div>