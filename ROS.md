# ROS勉強録
## kobuki
### kobukiドライバの動かし方
`roslaunch kobuki_node minimal.launch`
### kobukiで使用できるkeyopの動かし方
`roslaunch kobuki_keyop keyop.launch`

## ROSのインストール
1. packages.ros.org からのソフトウェアを受け入れるようにコンピュータを設定する。<br>
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
1. サーバーへアクセスするための鍵の設定<br>
`sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`
* 鍵サーバーへの接続に問題が発生した場合は、前のコマンドでhkp://pgp.mit.edu:80 または hkp://keyserver.ubuntu.com:80を代入
* プロキシサーバーを使用している際は以下のコマンドを使用すると便利らしい<br>
`curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -`
1. ubuntuに入っているソフトウェアを新しいバージョンにアップグレードするためのコマンド<br>
`sudo apt-get update`
1. ROSには様々なツールがあり，ここでは4つのデフォルト設定のツールをすべてインストールする<br>
`sudo apt-get install ros-kinetic-desktop-full`
* 特定のROSのパッケージをインストールする方法<br>
`sudo apt-get install ros-kinetic-パッケージ名`
1. 環境変数のセットアップ
* 新しいシェルを起動するたびにROSを使えるようにするためのコマンドを追加<br>
```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
* ROS専用ビルドシステムのcatkinをインストール後作業フォルダを作成したのちは以下のコマンドを使用することによりライブラリやパッケージなどをROSで実行できるようにできる
```
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
1. ROSのパッケージを実行するために必要なものをインストールする
`sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential`
1. rosdepの初期化<br>
```
sudo apt install python-rosdep
sudo rosdep init
rosdep update
```
* rosdepコマンドは、パッケージに必要なシステム依存物をインストールするのに使うコマンド<br>
* システム依存物(System Dependencies)とは，パッケージが必要とする外部ライブラリのツールで，特にOSが提供するようなもののこと。デフォルトでは，システム依存物がインストールされないので，ダウンロードやインストールを行うrosdepというコマンドが用意されている<br>
[rosdepとは](http://oohito.com/nqthm/archives/1682)
## ROSについてのメモ
[ROSの基本的な概念](https://kazuyamashi.github.io/ros_lecture/ros_overview.html)
* プログラムに記載されているnav_msg.msgはこのメッセージ型を使ってトピック通信をするということ
* 例えばnav_msg.srvはこのサービス型を使ってサービス通信をするということ
* nav_msg.msgは/opt/ros以下ディレクトリの構造
* := はROSコマンドの代入文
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

