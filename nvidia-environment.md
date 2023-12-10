# nvidia-driver
## インストール
1. ubuntu-driversをインストールし、推奨ドライバーを調べる
```
$ sudo apt install -y ubuntu-drivers-common
$ ubuntu-drivers devices
```
1. recommendが付いているバージョンをインストール(openがついてない方がいいらしい？)、その後再起動
```
$ sudo apt install -y nvidia-driver-535
$ sudo reboot now
```
1. 確認
```
$ nvidia-smi
```
## エラー対処
### NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.  
BIOSからsecure bootをoffにする

### docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].
1. nvidia-container-runtimeを入れ直す
```
$ sudo apt-get install nvidia-container-runtime
$ curl -s -L https://nvidia.github.io/nvidia-container-runtime/gpgkey |   sudo apt-key add -
$ distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
$ curl -s -L https://nvidia.github.io/nvidia-container-runtime/$distribution/nvidia-container-runtime.list |   sudo tee /etc/apt/sources.list.d/nvidia-container-runtime.list
$ sudo apt-get update
$ sudo apt-get install nvidia-container-runtime
$ service docker restart
```
参考
- https://qiita.com/murakamixi/items/5f6cf5c1ab6b4090f64a
　


