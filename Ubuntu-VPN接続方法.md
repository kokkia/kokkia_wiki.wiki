# L2TP VPNの設定
デフォルトだとL2TPに対応していないため、パッケージを入れる
```
$ sudo apt install network-manager-l2tp network-manager-l2tp-gnome
```

# デバッグモード
```
$ sudo /usr/lib/NetworkManager/nm-l2tp-service --debug
```

# GUIの設定
1. VPN追加でL2TPを選択
1. ゲートウェイ=IPアドレス、ユーザー名、パスワードを入れる
1. IPsec Settingを開き、Enable IPsec tunnel をチェック
1. Pre-shared keyを入力し、OKを選択
1. 以上

# Ubuntu22.04でのSSHが落ちる問題
- https://zenn.dev/mbs_code/articles/13365f2e1734c4

# 参考
- https://www.seil.jp/doc/index.html#fn/pppac/use/pppac-client/macosx_l2tp.html
- https://zenn.dev/mbs_code/articles/13365f2e1734c4