# Installation
- https://docs.sylabs.io/guides/3.9/user-guide/quick_start.html#

# docker imageからimage作成
version指定してubuntuをbuild
```
$ sudo singularity build -s ubuntu.img docker://ubuntu:20.04
$ sudo singularity shell --writable ubuntu.img # rootでログイン
```
writableモードでないとapt install等ができない
# --writableモードでbindする方法
```
$ sudo singularity shell --writable --bind {$path}:/mnt ubuntu.img # rootでログイン
```

# イメージの利用 
```
$ singularity shell ubuntu.img # rootでログイン
```
- ユーザーを作ればユーザーでログイン可能
- .bashrcをsourceするとshellが通常のubuntuと同じになる（理由は調査中）
