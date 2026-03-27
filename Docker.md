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

# Network
### can0の確認方法
- ifconfig -a

### 上記で can0が見つからないとき  
下記のオプション設定  
- --privileged \(hostのデバイスへのアクセス権限)
- --net host \(networkをhostと同じように)

参考  
- https://armadillo.atmark-techno.com/blog/10899/4191  
- https://qiita.com/zembutsu/items/1da05cb6a60e1c5acc25  

# GUI
docker container内のGUIをhost側で表示する方法  
hostのターミナルで  
```
$ xhost +local:root
```
**.xprofileに記述すればデフォルトで起動できる**
https://wiki.archlinux.jp/index.php/Xprofile

# GPU関連
- Dockerfileのcuda version >= host PCのcuda versionにしないとnvidia-smiが表示されない
- `docker run --rm  -it --gpus all --runtime=nvidia` が必要  

- Could not load dynamic library 'libcudart.so.11.0'
```
$ sudo apt install cuda-cudart-11-8 
```
- docker: Error response from daemon: unknown or invalid runtime name: nvidia.  
ホスト環境でnvidia-docker2を設定（参考：https://qiita.com/cinchan/items/0706f19c67eb30e0954f）
```
$ sudo apt-get install nvidia-docker2 
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
```
- docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].

## ubuntu24
nvidia-container-toolkitを入れ直す
```
$ curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
$ curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
$ sudo apt update
$ sudo apt install nvidia-container-toolkit -y
```

参考
- https://effegma.com/how-to-install-nvidia-container-toolkit/

## ubuntu22まで
nvidia-docker-runtimeを入れ直す
```
curl -s -L https://nvidia.github.io/nvidia-container-runtime/gpgkey |   sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-container-runtime/$distribution/nvidia-container-runtime.list |   sudo tee /etc/apt/sources.list.d/nvidia-container-runtime.list
sudo apt-get update
sudo apt-get install nvidia-container-runtime
service docker restart
```
# 研究室サーバーでの使用法
1. sudo権限がない場合は、dockerをユーザーグループに追加してもらう
  ```
  $ sudo gpasswd -a kokkia docker
  $ id kokkia # 確認
  ```
1. 再起動
1. グループ情報の更新
```
$ newgrp docker
```
1. docker確認
```
$ docker run hello-world
```
このhello-worldの確認後に他のイメージのdocker runができるようになる。謎。　
しかし、このままでは`docker ps`などのコマンドの権限がないので下記コマンドで権限付与
```
$ sudo chmod 666 /var/run/docker.sock
```

## 参考
- https://qiita.com/katoyu_try1/items/1bdaaad9f64af86bbfb7
- https://timesaving.hatenablog.com/entry/2022/06/25/150000
- https://qiita.com/Nw3965/items/8e75da0012cb7a451cc2

# hostのuid, gidとコンテナ内のuid, gidを一致させる
## Dockerfileで指定
- https://yaruki-strong-zero.hatenablog.jp/entry/docker_container_uid_gid
## docker runで指定(ただし、もともとの環境はもとのuidで作られているので、これは一時的にでも機能しない)
```
$ docker run --rm -u=1000:1000
```
- https://qiita.com/manabuishiirb/items/83d675afbf6b4eea90e4

# コンテナ起動スクリプトサンプル
```
#!/bin/bash
docker run --rm  -it --gpus all \
    -u nvidia \
    -e XMODIFIRES \
    -e NVIDIA_DRIVER_CAPABILITIES=all \
    -e DISPLAY=$DISPLAY \
    -e WAYLAND_DISPLAY=$WAYLAND_DISPLAY \
    -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR \
    -e QT_X11_NO_MITSHM=1 \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v /home/kokkia/k-ws:/home/nvidia/k-ws \
    -v /media:/media \
    -v /dev:/dev \
    -v /tmp/.X11-unix:/tmp/.X11-uni \
    -v /mnt/wslg:/mnt/wslg \
    -w /home/nvidia \
    --add-host localhost:127.0.0.1 \
    --add-host <pc-name:ip-adress> \
    --hostname kokkia \
    --privileged \
    --net host \
    --name ubuntu20_tensorflow \
    --runtime nvidia \
    ubuntu20_tensorflow:latest

```

# tensorflow環境の構築
- [Tensorflow NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorflow)
