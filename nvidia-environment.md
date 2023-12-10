# nvidia-driver
## インストール
1. ubuntu-driversをインストールし、推奨ドライバーを調べる
> ```
> $ sudo apt install -y ubuntu-drivers-common
> $ ubuntu-drivers devices
> ```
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
- NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.　　
　BIOSからsecure bootをoffにする
　


