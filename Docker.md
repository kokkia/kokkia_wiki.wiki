# Installation
1. [公式サイト](https://docs.docker.com/engine/install/ubuntu/)を見てインストール
1. sudoなしで使うため、dockerをユーザーグループに追加
```
$ getent group docker
$ sudo gpasswd -a <$user_name> docker
$ id <$user_name>
$ sudo reboot now
```
参考
- https://qiita.com/katoyu_try1/items/1bdaaad9f64af86bbfb7

# GUI
docker container内のGUIをhost側で表示する方法  
hostのターミナルで  
```
$ xhost +local:root
```
.xprofileに記述すればデフォルトで起動できる