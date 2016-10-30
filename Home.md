# plantUMLのサンプル集
[plantUML](http://plantuml.com/)を使ったサンプルを集めたもの。

## 010 ワイヤフレーム(画面サンプル)
https://github.com/keita69/plantUML/tree/master/puml/010_wireframe
* 010 ヘッダ、フッダ、メニュー、タブ、ボディ構成  
    * 画面を検討するときに使用するワイヤフレーム。  
   ヘッダ、フッダ、メニュー、タブ、ボディ構成のサンプルです。  

   ![wireframe010.png](wiki/img/010_wireframe/wireframe010.png)

## 020 ユースケース図

## 030 アクティビティ図

## 040 ステートチャート図

## 050 シーケンス図

## 060 クラス図

## 090 参考情報

### gitコミット時に画像ファイルpngを自動で作成する設定手順


##### バッチファイル
gitから呼び出されるバッチファイルのソースコード。  
http://yohshiy.blog.fc2.com/blog-entry-185.html

``` bat
@ECHO off
::
:: PlantUML Execute
:: 

:: SET GRAPHVIZ_DOT=d:\Programme\Dev\graphviz\bin\dot.exe

SET CONFIG_FILE="%~dp0\config.txt"
SET PLANTUML_JAR="%~dp0\plantuml.jar"

java -jar %PLANTUML_JAR% -config %CONFIG_FILE% %*
``` 