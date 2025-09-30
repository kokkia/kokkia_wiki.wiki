# Installation
- https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

# time
## unix time確認
```
$ date +%s
```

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

