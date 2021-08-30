# Welcome to the PyQt wiki!

***

> ## python用のPyQt5ライブラリの使い方についてざっと。
<br>
<br>
PyQtの使い方は、通常のライブラリのimportに加えてGUI作成ソフトを使う方法があります。
<br>
<br>

## 1.通常の方法。ライブラリをimportしてふつうにコーディングする

<br>
<br>
よくある感じの文頭にこのように書く形式です
<br>
<br>
 > from PyQt5.QtWidgets import *
<br>
<br>
です。
必要に応じて、<br>
* from PyQt5.QtGui import QIcon <br>
（アイコンを読み込むとき）<br>
* from PyQt5.QtGui import QPixmap<br>
（画像を読み込むとき）<br>
などライブラリの関連モジュールのimportを適宜していくことになります。<br>
<br>
<br>
基本的なコーディング様式については他のページで記載します。
<br>
<br>

***
<br>
<br>
## 2. Qt Designerについて
<br>
<br>
PyQtにはQt DesignerというGUI操作で
PyQtのGUI画面を作成できるアプリがあります。
<br>
<br>

### 親切な使い方を紹介されているサイトが下記

<br>
<br>

[親切なサイトはこちら](https://qiita.com/Dreamwalker/items/60b9fbc931381a849525)

<br>
<br>
作成したデータはui拡張子ファイルで書き出すことができます。たとえばsample.ui
<br>
<br>
***

### コマンドラインからQt DesignerからPyQtのpythonファイルを生成する方法 
<br>
※uiファイルがあるディレクトリに移動すること<br>
<br>
<br>

> 1. 作成したsample.uiファイルがあるディレクトリで下記コマンドを実行
> pyuic5 -x sample.ui -o sample.py
> ※PyQt5の場合のコマンドです
> 2. 同ディレクトリにsample.pyファイルが生成される。
> 3. python sample.pyで実行するとQt Designerで作成したPyQtのGUIが表示される（はず）

<br>
<br>
Qt Designerはざっと作ってみるのに便利ですが、
細かい調節はpyファイルでしていったほうがいいかもしれない気がします。
<br>
<br>
