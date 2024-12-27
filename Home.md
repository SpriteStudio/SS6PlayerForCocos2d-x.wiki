========================================================

# SS6Player For Cocos2d-x v1.6.0

Copyright © CRI Middleware Co., Ltd.

========================================================

## <a name="abut">概要

OPTPiX SpriteStudio 6 で制作したアニメーションデータを Cocos2d-x 上で再生するためのプログラムです。  
[更新内容はこちらのIssueを参照してください。](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/issues)  
[SpriteStudio 5用のSS5Player For Cocos2d-xはこちら](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki)  

### SS6Player For Cocos2d-xは開発を終了しました。  

## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7
)を参照してください。  
- 対応するCocos2d-xのバージョン  
v3系プレイヤー：v3.17.0 での動作検証をしています。  
Visual Studio Community 2017で動作を確認しています。  
**※上記以外のバージョン、および非正式版(アルファ、ベータ、rc 等)については動作保証していません。  
また、今後も基本的に正式版のみへの対応となりますのでご注意下さい。**  

- 対応するSpriteStudio 6 SDKのバージョン  
対応するssbpファイルのフォーマットバージョンは11です。  
OPTPiX SpriteStudio 6 SDK v1.6.xに含まれるSs6Converterで動作確認をしています。  

- 対応するSpriteStudio 6 のバージョン  
OPTPiX SpriteStudio Ver.6.2.0に対応しています。    
  
## （重要）SS6PlayerとSpriteStudio6SDKの互換性について  
SpriteStudio6SDKに付属されているSs6converterで出力するssbpファイルにはフォーマットバージョンが存在します。  
[フォーマットバージョンの一覧はこちら](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
SS6Playerの対応しているフォーマットバージョンを確認し、対応したSs6converterを使用してください。  
フォーマットバージョンが異なる場合ssbpファイル読み込み時にエラーとなります。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合は動作している組み合わせを継続して使用する事を検討してください。  

## <a name="use">使用手順

1. Ss6Converterを使ってアニメデータからsspbファイルを作製します。
  Ss6ConverterはSpriteStudio6SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

1. プログラム側へ組み込みます。

  [Visual Studioの場合はこちらのFAQを参考にしてみてください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/35)  
  [Xcodeの場合はこちらのFAQを参考にしてみてください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/42)  
  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。  
  ```
  #include "./SSPlayer/SS6Player.h"

  
  // SS6プレイヤーの宣言
  ss::SSPlayerControl *ssplayer;
  ss::ResourceManager *resman;


  //プレイヤーを使用する前の初期化処理
  //この処理はアプリケーションの初期化で１度だけ行ってください。
  ss::SSPlatformInit();

  //リソースマネージャの作成
  resman = ss::ResourceManager::getInstance();
  //プレイヤーを使用する前の初期化処理ここまで


  //プレイヤーの作成
  ssplayer = ss::Player::create();

  //アニメデータをリソースに追加
  //それぞれのプラットフォームに合わせたパスへ変更してください。
  resman->addData("character_template_comipo/character_template1.ssbp");
  //プレイヤーにリソースを割り当て
  ssplayer->getSSPInstance()->setData("character_template1");					// ssbpファイル名（拡張子不要）
  //再生するモーションを設定
  ssplayer->getSSPInstance()->play("character_template_3head/stance");		// アニメーション名を指定(ssae名/アニメーション名)


  //表示位置を設定
  Size size = cocos2d::Director::getInstance()->getWinSize();
  ssplayer->setPosition(size.width / 2, size.height / 2);
  ssplayer->setScale(1.0f, 1.0f);
  ssplayer->setRotation(0);
  ssplayer->setOpacity(255);
  ssplayer->getSSPInstance()->setColor(255, 255, 255);
  ssplayer->getSSPInstance()->setFlip(false, false);

  //プレイヤーをゲームシーンに追加
  this->addChild(ssplayer, 10);
  ```


## <a name="reference">リファレンス
再生、制御方法については[SS6Player.h](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/blob/master/Players/Cocos2d-x_v3/SS6Player.h) のPlayer クラスのコメントをご覧ください。

## <a name="sample">サンプルプログラム
- samplesにcocos2d-x のサンプルプログラムが含まれています。
- [SS5PlayerForCocos2d-x](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki)のサンプルもご参照ください。

## <a name="multitex">マルチ解像度対応について
- 解像度によって読み込むテクスチャを変更する  
  director->setContentScaleFactor()を使用してリソースのスケールを変更した場合UVが変わり壊れたように見えます。  
  resman->addData()の第二引数にパスを指定する事によって、そのフォルダから画像を読み込む事ができます。  
  画像ファイル名はアニメで使用している名前と同じ名前で用意してください。  

- UVをスケールに合わせて補正する  
  Playerクラスのメンバ関数setContentScaleEneble()にtrueを設定すると、cocosに設定されたスケールからUVを補正して表示します。  

## <a name="seigen">制限される機能
### 使用可能なアトリビュートについて  
SpriteStudio上で使用できるアトリビュートだけ表示するには、リポジトリに含まれる「plugins」フォルダを「マイドキュメント\SpriteStudio」にコピーしてください。  
プロジェクト設定の互換性設定に以下の項目が増え、アトリビュートを制限する事が出来ます。    
- SS6PlayerForCocos2d-x
 
使用できるアトリビュートの詳細は互換性一覧を確認してください。  
[OPTPiX SpriteStudio 互換性の比較表 SS6PlayerForCocos2d-x](
https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)  


## <a name="download">ダウンロード

Players フォルダの Cocos2d-x フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[各バージョンのダウンロードはこちら](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/releases)  

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [Issues](../issues) に投稿してください。  
非公開でのお問い合わせを希望される場合は、[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。
