# kobuki
## kobukiドライバの動かし方
`roslaunch kobuki_node minimal.launch`
## kobukiで使用できるkeyopの動かし方
`roslaunch kobuki_keyop keyop.launch`

## ROSのインストール

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

## ROSについてのメモ
[ROSの基本的な概念](https://kazuyamashi.github.io/ros_lecture/ros_overview.html)
* プログラムに記載されているnav_msg.msgはこのメッセージ型を使ってトピック通信をするということ
* 例えばnav_msg.srvはこのサービス型を使ってサービス通信をするということ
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
1. どのようなトピックが使われているかを見る
`rostopic list`
1. トピックから配信されているデータの中身を確認する
`rostopic echo [トピック名]`
1. トピック通信とはノード間でつながっている管のことをトピックといいその中を通っている中身のことをメッセージという。このメッセージのやり取りのことをトピック通信という
`rostopic type [トピック名]`
1. rosmsgを使用することでメッセージ型の内容をみることができる

## ROS
### トピック通信
[トピックの理解](http://wiki.ros.org/ja/ROS/Tutorials/UnderstandingTopics)

