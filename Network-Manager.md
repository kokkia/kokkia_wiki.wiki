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
$ nmcli device wifi connect $NAME --ask
```
```
$ nmcli device wifi connect $NAME password $PASS
```

## UI利用
```
$ sudo nmtui
```