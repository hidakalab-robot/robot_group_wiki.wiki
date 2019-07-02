Welcome to the robot-group wiki!

# 編集の注意
文章は Markdown で記述してください。
## Markdown の記述方法
  * 改行 : 半角スペース2つ もしくは 空行1つ

# 目次
1. [Ubuntu](#Ubuntu)
   * [デバイスを接続したときに毎回chmodしなくて良くなる](#デバイスを接続したときに毎回chmodしなくて良くなる)

2. [ROS](#ROS)
   * [roslaunchでシェルスクリプトを起動する](#roslaunchでシェルスクリプトを起動する)


# Ubuntu
## デバイスを接続したときに毎回chmodしなくて良くなる
以下のコマンドを一回入力すると以後chmodしなくてもデバイスにアクセスできる([参考](http://answers.ros.org/question/63813/how-can-i-shell-programming-in-launch-file/))
```
$ sudo usermod -a -G dialout USER
```
**USER**の部分はデバイスにアクセスするユーザーの名前 (ex. ros, nvidia,...etc)


# ROS
## roslaunchでシェルスクリプトを起動する
事前にスクリプトファイルに実行権限をつけること  
sudoを要求するスクリプトはエラーが出て実行できませんでした
```
<node pkg="package-name" type="shellscript-name.sh" name="shellscript-name"/> 
```
