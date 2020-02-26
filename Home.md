Welcome to the robot-group wiki!

# 編集の注意
文章は Markdown で記述してください。  
また、項目タイトルに半角スペースがあるとリンクに出来ません。  
ここを見ても大抵解決しないと思うのでインターネットで検索しよう(検索は英語推奨)(大体answers.ros.orgで既に質問されてる)

## Markdown の記述方法 ([参考リンク](https://qiita.com/Blueman81/items/72ca43681d16d44e21ad))  
  * 改行 : 半角スペース2つ もしくは 空行1つ
  * 空行を複数入れたいときは\<br\>を使う

# 目次
1. [Ubuntu](#Ubuntu)
   * [デバイスを接続したときに毎回chmodしなくて良くなる](#デバイスを接続したときに毎回chmodしなくて良くなる)
   * [スクリーンショットの撮影範囲を指定する](#スクリーンショットの撮影範囲を指定する)

2. [ROS](#ROS)
   * [ros-kinetic簡単インストールスクリプト](#ros-kinetic簡単インストールスクリプト)
   * [roscoreやroslaunchの実行が遅い](#roscoreやroslaunchの実行が遅い)
   * [roslaunchでシェルスクリプトを起動する](#roslaunchでシェルスクリプトを起動する)
   * [rostopic_echoで表示するときに配列の要素を省略する](#rostopic_echoで表示するときに配列の要素を省略する)
   * [rostopic_echoで特定のメンバーのみ表示する](#rostopic_echoで特定のメンバーのみ表示する)
   * [rostopic_echoで特定条件を満たす場合のみ表示する](#rostopic_echoで特定条件を満たす場合のみ表示する)
   * [rostopic_echoから直接ファイルに出力](#rostopic_echoから直接ファイルに出力)
   * [rosbag_filterで複数の条件を指定](#rosbag_filterで複数の条件を指定)
   * [rosbag_playでABループ](#rosbag_playでABループ)
   * [rosbagのデータを使うときtfやmessage_filterが上手く動かない](#rosbagのデータを使うときtfやmessage_filterが上手く動かない)
   * [RTAB-MAPで設定出来るパラメータ一覧](#RTAB-MAPで設定出来るパラメータ一覧)

3. [役立つリンク](#役立つリンク)

# Ubuntu
## デバイスを接続したときに毎回chmodしなくて良くなる
以下のコマンドを一回入力すると以後chmodしなくてもデバイスにアクセスできる([参考](http://answers.ros.org/question/63813/how-can-i-shell-programming-in-launch-file/))
```
$ sudo usermod -a -G dialout USER
```
**USER**の部分はデバイスにアクセスするユーザーの名前 (ex. ros, nvidia,...etc)

## スクリーンショットの撮影範囲を指定する
Shiftキーを押しながらPrintScreenキーを押すと十字が出るので、それで範囲を指定

<br>
<br>

[目次に戻る](#目次)

<br>
<br>
  
# ROS
## ros-kinetic簡単インストールスクリプト
* ubuntu16をインストールした後、次のコマンドを実行する(場合によっては使えなくなってるかもしれません)
* ros-kinetic, turtlebot, その他ツールのセットアップをやってくれます(多分)

```
$ sudo apt install curl

$ bash <(curl -sL https://raw.githubusercontent.com/Yuki-Narita/my_ros_setup/master/ros_setup.sh)
```
修正する場合、スクリプトは[https://github.com/Yuki-Narita/my_ros_setup](https://github.com/Yuki-Narita/my_ros_setup)においてあります


## roscoreやroslaunchの実行が遅い
* おそらくmasterとの通信が上手くいってないことが原因  
ROS_MASTER_URIやROS_HOSTNAMEの設定、通信状況の見直しをしてください  
単独のPCで実行する場合はROS_MASTER_URIとROS_HOSTNAMEをコメントアウトするのがおすすめ(自動的にlocalhostで実行される)

## roslaunchでシェルスクリプトを起動する
事前にスクリプトファイルに実行権限をつけること  
sudoを要求するスクリプトはエラーが出て実行できませんでした
```
<node pkg="package-name" type="shellscript-name.sh" name="shellscript-name"/> 
```
## rostopic_echoで表示するときに配列の要素を省略する
地図や画像など配列に要素数が多いtopicを表示するときに便利  
省略すると data: "<array type: int8, length: 290160>"  のような表示になる
* /map topicの配列要素を省略して表示
```
$ rostopic echo --noarr /map
```

## rostopic_echoで特定のメンバーのみ表示する
メッセージのメンバーにアクセスするときの"."が"/"になる  
* /odom topicのheaderのみ表示
```
$ rostopic echo /odom/header
```
* /tf topicのtransforms[0].headerのみ表示
```
$ rostopic echo /tf/transforms[0]/header
```

## rostopic_echoで特定条件を満たす場合のみ表示する
* /tf topicでchild_frame_idが/odomの場合のみ表示  
変数 m がtopicのメッセージになっている  
※frame_idは先頭に"/"が付いている場合と無い場合があるので注意
```
$ rostopic echo --filter "m.transforms[0].child_frame_id == '/odom'" /tf
```

## rostopic_echoから直接ファイルに出力
-p オプションを使う
* /odomを~/Desktop/odom.csvに出力  
```
$ rostopic echo -p /odom > ~/Desktop/odom.csv
```

* /poseのposition.xのみ~/Desktop/pose_x.csvに出力  
```
$ rostopic echo -p /pose/position/x > ~/Desktop/pose_x.csv
```

## rosbag_filterで複数の条件を指定
基本的な事項は[ROSwiki](http://wiki.ros.org/rosbag/Commandline#rosbag_filter)をチェック  
\<expression\>の部分にpython形式の条件式( &&と|| ではなく andとor を使う )を書く
* topicと時間でフィルタ
```
$ rosbag filter A.bag A_filtered.bag "topic == '/odom' and t.to_sec() <= 1284703931.86"
```

* 複数のtopicでフィルタ
```
$ rosbag filter A.bag A_filtered.bag "topic == '/odom' or topic == '/map'"
```

* topicのデータがある条件を満たしているかどうかでフィルタ
```
$ rosbag filter A.bag A_filtered.bag "topic == '/odom' and m.pose.pose.position.x > 0"
```

## rosbag_playでABループ
-s : 再生開始時間(bagファイルの先頭が0秒地点)の指定  
-u : t秒間だけ再生  
-l : 再生終了後ループ  
を組み合わせる

* bagファイルの500秒地点から10秒間を無限ループ
```
$ rosbag play -s 500 -u 10 -l A.bag
```
## rosbagのデータを使うときtfやmessage_filterが上手く動かない
おそらくbagファイルを作成したときとプログラムを実行したときの時刻が違うことが原因  
* sim_timeとrosbagのclockオプションを使う
```
$ rosparam set /use_sim_time true
```
```
$ rosbag play --clock A.bag
```

## RTAB-MAPで設定出来るパラメータ一覧
[リンク](https://github.com/introlab/rtabmap/blob/master/corelib/include/rtabmap/core/Parameters.h) に書いてあります  
それぞれのパラメータの意味はよく分からないので雰囲気で利用してください(一応パラメータごとにコメントが付いています)

<br>
<br>

[目次に戻る](#目次)

<br>
<br>

# 役立つリンク
* GUIでLatexの表を作れるサイト - TablesGenerator
[http://www.tablesgenerator.com/latex_tables](http://www.tablesgenerator.com/latex_tables)

* フローチャートが作れるサイト- draw.io
[https://www.draw.io/](https://www.draw.io/)

* 3回鳴らせる発表練習用タイマー - TimeKeeper
[https://maruta.github.io/timekeeper/#t1=7:00&t2=10:00&t3=15:00](https://maruta.github.io/timekeeper/#t1=7:00&t2=10:00&t3=15:00)  
URLのt1=, t2, t3= の部分を書き換えると鳴らす時間を変えられる
<br>
<br>

[目次に戻る](#目次)
