# tensorboard
- tensorboardコマンドが見つからない
```
$ python -m tensorboard.main --logdir=/logs/ --port=8888
```

# sshでtensorboardを使う
portのトンネリング
```
ssh -L <local port number>:localhost:<remote port number> <your name>@192.168.100.210
ssh -L 6006:localhost:6006 username@ipaddress
```