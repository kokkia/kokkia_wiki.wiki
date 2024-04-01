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
.xprofileに記述すればデフォルトで起動できる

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
## 参考
- https://qiita.com/katoyu_try1/items/1bdaaad9f64af86bbfb7
- https://timesaving.hatenablog.com/entry/2022/06/25/150000

# hostのuid, gidとコンテナ内のuid, gidを一致させる
## Dockerfileで指定
- https://yaruki-strong-zero.hatenablog.jp/entry/docker_container_uid_gid
## docker runで指定
```
$ docker run --rm -u=1000:1000
```
- https://qiita.com/manabuishiirb/items/83d675afbf6b4eea90e4