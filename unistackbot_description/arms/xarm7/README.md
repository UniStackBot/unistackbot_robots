# UFACTORY xArm 7

单臂使用 `joint1` 至 `joint7`。双臂在世界坐标的 y = ±0.35 m 固定，关节名分别加 `left_` 与 `right_`。两种安装共用 [9 个 STL](meshes/) 和[臂宏](urdf/xarm7_macro.xacro)，没有夹爪。

## 来源和改动

- [xArm-Developer/xarm_ros2](https://github.com/xArm-Developer/xarm_ros2/tree/34f6b7667a47d8b2b934411701e85e76b6dab239/xarm_description)，humble 提交 `34f6b7667a47d8b2b934411701e85e76b6dab239`，[BSD-3-Clause](LICENSE.xarm_ros2)。展开默认 xarm7 的运动学、惯量与关节限位，将上游 STL 视觉件与末端碰撞件原样集中存放。宏支持前缀、父链接和安装位姿。
- [google-deepmind/mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/1b86ece576591213e2b666ebf59508454200ca97/ufactory_xarm7)，提交 `1b86ece576591213e2b666ebf59508454200ca97`。本模型目录采用 [BSD-3-Clause](LICENSE.mujoco_menagerie)。从 `xarm7_nohand.xml` 派生[单臂](mujoco/xarm7.xml)和[双臂](mujoco/xarm7_dual.xml)，统一基座高度、网格路径、位置伺服和 URDF 范围。固定台架采用重力补偿、零关节干摩擦、1 ms 步长，保留接触检测。

## 位置范围（rad）

各轴速度上限 3.14 rad/s。MJCF 的关节范围和伺服输入范围相同。

| 轴 | 下限 | 上限 |
|---|---:|---:|
| 1、3、5、7 | −2π | 2π |
| 2 | −2.059 | 2.0944 |
| 4 | −0.19198 | 3.927 |
| 6 | −1.69297 | π |

## 启动

在已加载主框架环境的终端任选一行。后端可选 `mock`、`mujoco` 或 `gz`。

```bash
ros2 launch unistackbot_bringup robot.launch.py robot:=xarm7 backend:=mujoco
ros2 launch unistackbot_bringup robot.launch.py robot:=xarm7_dual backend:=mock mode:=split
ros2 launch unistackbot_bringup robot.launch.py robot:=xarm7_dual backend:=mujoco mode:=single
```

[单臂](../../robots/xarm7/robot.yaml)支持内部与外部算法。[双臂](../../robots/xarm7_dual/robot.yaml)默认由 `dual_arm_controller` 合一控制。分治使用 `left_arm_controller` 和 `right_arm_controller`。配套 CAN-FD 接线仅演示混型映射，不适用于原厂控制盒。
