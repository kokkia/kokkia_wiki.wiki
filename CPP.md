# gdbの使い方
## ROS
### build
```
$ catkin_make -DCMAKE_BUILD_TYPE=Debug 
```
### rosrun
同じターミナル内で実行する場合
```
$ rosrun --prefix 'gdb --args' pkg_name node_name
```
### roslaunch
別ウィンドウで実行する場合
```
<launch>
  <node pkg="pkg_name" type="node_name" name="name" launch-prefix="xterm -e gdb --args"/>
</launch>
```
### debug
```
$ run
```
### back trace
```
$ bt
```
## 参考
- https://qiita.com/Nasupl_r/items/7610139628fc59d47cb5
- https://qiita.com/arene-calix/items/a08363db88f21c81d351 
- http://wiki.ros.org/ja/roslaunch/Tutorials/Roslaunch%20Nodes%20in%20Valgrind%20or%20GDB

# ライブラリ
## boost
- https://www.boost.org/

## CGAL
- https://doc.cgal.org/latest/Manual/packages.html#PartPolyhedra

# Ptr
- コンストラクタ内ではthisはshared_ptrに渡されていないので、this->shared_from_this()は使えない
- https://qiita.com/ToshiManaPlus1/items/0d12b573a2ee01ece0c4