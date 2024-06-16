## Installation
```
$ sudo apt install network-manager
```

## wifi on / off
```
$ nmcli radio wifi on / off
```

## 利用可能なwifiリスト表示
```
$ nmcli device wifi list
```

## wifi接続
```
$ sudo nmcli device wifi connect $NAME --ask
```
```
$ sudo nmcli device wifi connect $NAME password $PASS
```

## UI利用
```
$ sudo nmtui
```

## network managerの再起動
```
$ sudo systemctl restart network-manager
```