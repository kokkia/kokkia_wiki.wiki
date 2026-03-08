# Installation
- https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

# time
## unix time確認
```
$ date +%s
```
## tf2
- tf_bufferを定義したあとに必ずtf_listenerを定義する
- tf_listenerのコンストラクタが呼ばれないと、tf_bufferがスタートしない
```
tf_buffer_ = std::make_unique<tf2_ros::Buffer>(this->get_clock());
tf_listener_ = std::make_shared<tf2_ros::TransformListener>(*tf_buffer_);
```
- https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Cpp.html

# CMakefiles
## 静的ライブラリの作成
- ament_auto_add_library()
　以下の物をまとめて、ライブラリの生成を行います。
  - add_library()
  - target_include_directories()
  - target_link_libraries()
  - ament_target_dependencies()

## 参考
- https://qiita.com/kccs_kazushi-uchida/items/f72542d232edcd9dfa64

# Foxglove
- https://docs.foxglove.dev/docs/getting-started/frameworks/ros2?modality=live




