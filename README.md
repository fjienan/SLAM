# lightning-lm-ares
这里主要储存我在使用过程中遇到的问题，避免之后有人使用时再遇到同样的问题。
## :tent: 官方文档
请参考[src/lightning-lm/README_zh.md](./src/lightning-lm/README_zh.md)
**建议结合本文档和官方文档进行操作**
## :smile: 常见问题
### 如何编译和运行lightning-lm定位程序
1. 编译
   ```bash
   MAKEFLAGS="-j4" colcon build --packages-select lightning
   ```
   与官方文档不同，这里需要对编译调用的核的数量进行限制。因为**slam仓库本身比较大**，如果不限制核的数量，可能会导致内存不足从而出现在编译过程中卡死的情况。

   具体调用多少个核可以根据自己的电脑配置进行调整。
   我的电脑是**24G内存，8核CPU**，编译时调用4核是比较合适的。
2.运行在线建图程序
    ```bash
    ros2 run lightning run_slam_online --config ./src/lightning-lm/config/default_nclt.yaml
    #后边指定实际使用的yaml配置文件相对于你此时所在路径的位置
    ```
    在另一个终端中发布保存地图的service指令
    ```
    ros2 service call /save_map lightning_msgs/srv/SaveMap "{map_path: './my_map'}"
    ```
    **这里和官方文档不一样，按照这个文档为准**
    **在新终端执行这个service指令之前记得先`source install/setup.bash`,否则终端找不到这个自定义的service类型**
3.运行在线定位程序
   ```bash
   ros2 run lightning run_loc_online --config ./src/lightning-lm/config/default_nclt.yaml
   #后边指定实际使用的yaml配置文件相对于你此时所在路径的位置
   ```

### 如何查看构建的地图
```bash
pcl_viewer ./my_map/global.pcd
```
`pcl_viewer`是PCL库自带的点云查看工具，可以直接查看`.pcd`格式的点云文件。
可以使用`sudo apt install pcl-tools`安装PCL工具包。

### 如何查看定位结果
定位结果以`PoseStamped`形式发布在`slam/pose`话题上，可以使用以下命令查看：
```bash
ros2 topic echo /slam/pose
```