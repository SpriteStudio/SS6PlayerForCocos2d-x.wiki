Visual Studio Community 2017 でビルドする手順です。  
この記事はCocos2d-x Ver3.16を元に作成されています。

----
- cocos2d-xを取得します。  
[http://www.cocos2d-x.org/download](http://www.cocos2d-x.org/download)  
からVer3を取得します。    
Zipファイルを適当なフォルダに解凍します。  
今回使用したのはCocos2d-x Ver3.16です。  

- Pythonのインストール  
[https://www.python.org/downloads/release/python-2714/](https://www.python.org/downloads/release/python-2714/)  
からWindows x86 MSI installerを取得してインストールします。  
今回使用したのはPython 2.7.14です。  
コマンドプロンプトから
```
python --version
```
と入力し
```
Python 2.7.14
```
と表示されればインストールは成功です。

- Cocos2d-xの環境設定  
解凍したcocos2d-x のフォルダに含まれる setup.py を実行します。  
今回はWindowsのみのビルドなので、NDK_ROOT、ANDROID_SDK_ROOT、ANT_ROOTは空欄のままEnterとします。  

- Cocos2d-xプロジェクトの新規作成  
プロジェクトを作成するフォルダは D:\projects 直下とします。  
プロジェクト名は『MyGame』とします。  
コマンドプロンプトから
```
cocos new MyGame -p com.mycompany.mygame -l cpp -d D:\projects
```
と入力するとD:\projects\MyGameフォルダが作成されます。  

- Visual Studio Community 2017 のインストール  
[https://www.microsoft.com/ja-jp/dev/default.aspx](https://www.microsoft.com/ja-jp/dev/default.aspx)  
からCommunity版を入手します。  
インストールする内容は以下を選択します。 
 - ユニバーサル Windows プラットフォーム開発 
 - C++ によるデスクトップ開発
 - C++ によるゲーム開発 
 - 個別のコンポーネントからデスクトップ C++ x86およびx64用Windows 10 SDK

- ソリューションをビルドします。  
D:\projects\MyGame\proj.win32\MyGame.slnを開きます。
プロジェクトの再ターゲットが表示されたらキャンセルし、プロジェクトウィンドウからlibbox2dとlibSpineの右クリックメニュー、プロジェクトの再ターゲットを選択し2017に変更します。  
ソリューションをビルドできることを確認します。  

- プレイヤーを追加します。
クローン下リポジトリに含まれている[Sampleフォルダ](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/tree/master/Cocos2d-x_v3/samples/basic)の内容をプロジェクトへ追加します。  