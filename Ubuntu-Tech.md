## Power save mode
powertopを入れて、auto-tuneを実行
```
$ sudo apt install powertop
$ sudo powertop --auto-tune
```

## Dual bootでWindowsの時間がずれる問題の対処
Linuxでハードウェアクロックの時間をlocal timeに設定する
```
$ sudo timedatectl set-local-rtc 1
```
- 参考：https://qiita.com/Juice/items/63279e93f818ba74312d

## gitのlocal branch 一括削除
```
$ git branch | grep {$name} | xargs git branch -d
```

## Ubuntuのwifiアイコンが消えてwifiに接続できないときの対処法
- dual bootの場合、windowsにログインし、wifi off、正常にshutdownした場合に復活した。
- networkをsystemctlから再起動
```
$ sudo systemctl restart network-manager
```

## Screenshot
```
$ gnome-screenshot
```
--window, --areaなどのオプション選択可能

## .bashrcの復元
```
$ cp /etc/skel/.bashrc .
```

## リダイレクトによる上書き禁止
```
$ set -o noclobber
```

## shellscriptから.bashrcが読み込まれない原因
- https://qiita.com/takaram/items/17e739e9b7d4d7b6de42

## graphic boardまわりの問題でGUIがうまく起動しない
```
$ sudo systemctl restart gdm3.service
```
## CPU, memory, GPU確認
- CPU
```
$ cat /proc/cpuinfo
```
- Memory
```
cat /proc/meminfo
```
- GPU
```
$ lspci | grep VGA
```

## ssh
- connection refused
```
$ sudo service ssh restart
```

## 外部SSDが認識されない場
### error mounting .....unknown error when mounting
- USBの接続先を探す(ex, /dev/sda1)
```
$ ls /dev/sda*
$ sudo ntfsfix /dev/sda1
```
- https://qiitacom/minh33/items/dfcfb1e3f81ff7595da9

## 外部SSDの接続先確認コマンド
```
$ lsusb # 識別名
$ lsblk # マウント先確認(ex, /dev/sda, /dev/sdb)
$ sudo fdisk -l # 物理情報
``` 


### Error mounting system-managede device \dev/sdb1 read superblock on
\dev/sdb1(udisks-error quark,,0)
```
$ ls /dev/sda*
$ sudo fsck -y /dev/sda1
```
## conkeyによるシステムモニタリング
- https://gihyo.jp/admin/serial/01/ubuntu-recipe/0391

## ブラウザがロックされた場合の対処
### google-chrome
```
$ cd .config/google-chrome/
$ rm Singleton*
```

### chromium
```
$ cd snap/chromium/common/chromium/
$ rm Singleton*
```


