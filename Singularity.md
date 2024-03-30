# Installation
- https://docs.sylabs.io/guides/3.9/user-guide/quick_start.html#

# docker imageからimage作成
- version指定してubuntuをbuild
  ```
  $ sudo singularity build -s ubuntu.img docker://ubuntu:20.04
  ```