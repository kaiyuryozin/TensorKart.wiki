### Welcome to the TensorKart wiki!

# TensorKart
TensorFlowを使った自己運転MarioKart   
　ロイヤルレースウェイの新しい（訓練されていない）セクションを運転する：  
![](https://camo.githubusercontent.com/b60d254c1ae3d99f86cc44ac7abbbf81a0265e44/68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f313433355676436f7356657a51592f67697068792e676966)   
　Luigi Racewayを運転する：  
![](https://github.com/kaiyuryozin/TensorKart/raw/master/screenshots/luigi_raceway.png?raw=true)  
[VIDEO](https://youtu.be/vrccd3yeXnc)  
　モデルは以下により訓練されました：  
  * ルイジレースウェイで4レース
  * カリマンリ砂漠で2レース
  * マリオレースウェイで2レース  

少しのトレーニングセットで、モデルは新しいトラック（上記のRoyal Raceway）に一般化することができます。
## Dependencies
* python and pip then run pip install -r requirements.txt
* mupen64plus (install via apt-get)
```
　　・pythonとpipで pip install -r requirements.txtを実行する。
　　・apt-getで mupen64plus インストールする。
```
## Recording Samples
* Start your emulator program (mupen64plus) and run Mario Kart 64
* Make sure you have a joystick connected and that mupen64plus is using the sdl input plugin
* Run record.py
* Make sure the graph responds to joystick input.
* Position the emulator window so that the image is captured by the program (top left corner)
* Press record and play through a level. You can trim some images off the front and back of the data you collect * afterwards (by removing lines in data.csv).
```
　・エミュレータプログラム（mupen64plus）を起動し、マリオカート64を実行してください
　・ジョイスティックを接続し、mupen64plusがsdl入力プラグインを使用していることを確認してください
　・record.pyを実行する
　・グラフがジョイスティックの入力に反応することを確認します。
　・イメージがプログラムによってキャプチャされるようにエミュレータウィンドウを配置する（左上隅）
　・レコードを押して、あるレベルで再生します。 
　　後で収集するデータの表と裏の一部の画像をトリミングすることができます  
　　（data.csvの行を削除することによって）。
```
![](https://github.com/kevinhughes27/TensorKart/raw/master/screenshots/record_setup.png?raw=true)  
注意事項
> 減速を避けるために、録画中にGUIの更新が停止します。   サンプルをダブルチェックしてくだ
さい。  
> スクリーンショットがデスクトップであることがあります。 data.csvファイルから適切な行を削除します。  
## Viewing Samplespython 
サンプルの表示には、samples/luigi_raceway の python utils.pyを実行する。
## Preparing Training Data
* トレーニングデータの準備
python utils.py　を実行すると、サンプルディレクトリの配列で　samples/*を準備し、トレーニングのためのXとYの行列を作成します。  
(zshはsamples/*をすべてのディレクトリに展開します。globを直接渡すこともできます。）
* Xは画像の3次元配列です
* yは配列として期待されるジョイスティックです：
```
  [0] joystick x axis
  [1] joystick y axis
  [2] button a
  [3] button b
  [4] button rb
```
## Training
train.pyプログラムは、GoogleのTensorFlowフレームワークとcuDNNを使用してGPUアクセラレーションをモデル化します。  
トレーニングには、トレーニング中のデータ量とシステム仕様に応じて時間がかかります（約1時間）。  
プログラムは、完了したらモデルをディスクに保存します。  
## Play
play.pyプログラムは、gym-mupen64plus環境を使用してMarioKart環境に対して訓練されたエージェントを実行します。  
環境は、エミュレータのスクリーンショットを提供します。  
これらの画像はモデルに送信され、送信するジョイスティックコマンドを取得します。  
AIジョイスティックのコマンドは、コントローラーの 'LB'ボタンを押して無効にすることができます。  
## Future Work / Ideas
* 将来の仕事/アイデア：
ラップタイムやその他の測定基準に基づいて補強層を追加することで、AIがベースラインを持つようになった時点で教えることができます。  
環境は現在、タイムステップごとに-1という報酬信号を提供し、報酬を最大化し、従って全体の競技期間を最短にすることを目標としている。  
また、AIがアクションを送信するのではなく、何をするかを描くシャドウモードを持つこともできます。  
本当の自律走行車はこれを持っていて、ハンドルを切る前にそれをたくさん使うでしょう。  
深層学習はすべてデータに関するものです。 
おそらく大量のデータを収集し、このAIのパフォーマンスを押し上げることになるコミュニティが形成される可能性があります。
## Special Thanks To
[https://github.com/SullyChen/Autopilot-TensorFlow](https://github.com/SullyChen/Autopilot-TensorFlow)
## Contributing
Open a PR! I promise I am friendly :)