# ROS_development
## ROSについてのメモ
[ROSの基本的な概念](https://kazuyamashi.github.io/ros_lecture/ros_overview.html)
* プログラムに記載されているnav_msg.msgはこのメッセージ型を使ってトピック通信をするということ
* 例えばnav_msg.srvはこのサービス型を使ってサービス通信をするということ
* nav_msg.msgは/opt/ros以下ディレクトリの構造
## ROSの基本的な開発
[ROSの基本的な開発](https://kazuyamashi.github.io/ros_lecture/ros_study.html)
### ROSのワークスペースを作成する方法
ROSに関するツールを使うためのディレクトリを作成する
[mkdirコマンドのオプションについて](https://linuxfan.info/mkdir)
```
mkdir -p ros_ws/src
cd ros_ws
source /opt/ros/kinetic(ROSのバージョンに合わせる)/setup.bash
```
### ROSの解析方法
1. どのようなトピックが使われているかを見る<br>
`rostopic list`
1. トピックから配信されているデータの中身を確認する<br>
`rostopic echo [トピック名]`
1. トピック通信とはノード間でつながっている管のことをトピックといいその中を通っている中身のことをメッセージという。このメッセージのやり取りのことをトピック通信という。以下のコマンドはそのトピックで使用されているメッセージ型を調べるためのコマンド<br>
`rostopic type [トピック名]`
1. rosmsgを使用することでメッセージ型の内容をみることができる<br>
`rosmsg show [メッセージ型]`

## ROS
### トピック通信
[トピックの理解](http://wiki.ros.org/ja/ROS/Tutorials/UnderstandingTopics)