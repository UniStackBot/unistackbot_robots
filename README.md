# unistackbot_robots

[模型包](unistackbot_description/README.md)提供 URDF、xacro、网格和仿真模型，另含 [MoveIt 配置](unistackbot_moveit_config/README.md)。模型来源和许可按资产分别核验。仓库根 LICENSE 不替代第三方授权。

| 机型 | 受控自由度 | 来源与许可 |
|---|---:|---|
| piper | 6 轴臂 + 1 夹爪 | [Piper 社区来源记录](unistackbot_description/arms/original_README.md)，未见独立许可文件 |
| stationlite | 12，左右臂各 6 | [Lumos StationLite](unistackbot_description/arms/stationlite/README.md)，许可待核实 |
| r1_pro | 24，含 3 转向与 3 驱动轮 | XHT 历史模型，许可待核实 |
| g1 | 29，双腿、腰和双臂 | [Unitree 来源与版本](unistackbot_description/humanoids/g1/README.md)，[BSD-3-Clause](unistackbot_description/humanoids/g1/LICENSE) |

## 可视化

在 ROS 2 Humble 工作区根目录运行，需要图形桌面和 RViz。

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select unistackbot_description
source install/setup.bash
share=$(ros2 pkg prefix --share unistackbot_description)
ros2 launch unistackbot_description display.launch.py model:="$share/arms/piper/urdf/piper.urdf.xacro"
```

完整工作区从 [主框架](https://github.com/UniStackBot/UniStackBot) 的 robot.launch.py 启动。mock 用于运动学验证，mujoco 用于物理跟踪，gz 需安装 Gazebo 插件。G1 的 MuJoCo 默认使用固定骨盆台架，Gazebo 验收覆盖描述展开。
