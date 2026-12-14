# Unitree G1 双足人形模型

模型来自 [Unitree 官方 ROS 仓库](https://github.com/unitreerobotics/unitree_ros) 的 [robots/g1_description](https://github.com/unitreerobotics/unitree_ros/tree/42af0795621533717003885bdcbe1c88266a1ce4/robots/g1_description)，提取版本为 `42af0795621533717003885bdcbe1c88266a1ce4`。随附上游 [BSD-3-Clause 许可原文](LICENSE)。36 份 STL 均由模型引用，保持原文件名和内容。

## 模型选择

- [URDF 入口](urdf/g1.urdf.xacro) 将上游 `g1_29dof.urdf` 封装为 xacro，移除 MuJoCo 编译器配置，网格改用 package URI。通过 `use_world` 控制固定关节。mock、MuJoCo 和 Gazebo 共用 [29 轴接口](urdf/g1.ros2_control.xacro)。
- [默认台架](mujoco/g1.xml) 基于上游 `g1_29dof.xml`。骨盆固定在 0.90 m，保留重力、连杆质量与惯量、碰撞和躯干及骨盆 IMU。采用 1 ms 隐式快速积分、关节附加转动惯量 0.02 和阻尼比 1 的位置伺服。腿腰、肩肘、腕部增益分别为 6000、2000、450。关节和指令范围按 URDF 对齐，包括腕部完整精度。
- [浮基座模型](mujoco/g1_freebase.xml) 仅调整相对网格目录。保留自由关节、地面、上游精度和力矩执行器。开展步态实验需另配平衡控制和力矩接口。默认台架验收只覆盖悬吊工况。

## 关节拓扑与限位

骨盆连接左右腿（各 6 轴）和腰（3 轴），躯干连接左右臂（各 7 轴）。[机型清单](https://github.com/UniStackBot/UniStackBot/blob/unistackbot_22.04/unistackbot_bringup/config/robots/g1/robot.yaml) 默认 `mode:=single`，由 `whole_body_controller` 控制全部 29 轴。显式指定 `mode:=split` 后五域分别控制。两种模式均使用位置指令、位置与速度观测及逐轴 `hold_position`。

| 关节 | 下限 (rad) | 上限 (rad) | 速度上限 (rad/s) |
|---|---:|---:|---:|
| left_hip_pitch_joint | -2.5307 | 2.8798 | 32 |
| left_hip_roll_joint | -0.5236 | 2.9671 | 32 |
| left_hip_yaw_joint | -2.7576 | 2.7576 | 32 |
| left_knee_joint | -0.087267 | 2.8798 | 20 |
| left_ankle_pitch_joint | -0.87267 | 0.5236 | 30 |
| left_ankle_roll_joint | -0.2618 | 0.2618 | 30 |
| right_hip_pitch_joint | -2.5307 | 2.8798 | 32 |
| right_hip_roll_joint | -2.9671 | 0.5236 | 32 |
| right_hip_yaw_joint | -2.7576 | 2.7576 | 32 |
| right_knee_joint | -0.087267 | 2.8798 | 20 |
| right_ankle_pitch_joint | -0.87267 | 0.5236 | 30 |
| right_ankle_roll_joint | -0.2618 | 0.2618 | 30 |
| waist_yaw_joint | -2.618 | 2.618 | 32 |
| waist_roll_joint | -0.52 | 0.52 | 30 |
| waist_pitch_joint | -0.52 | 0.52 | 30 |
| left_shoulder_pitch_joint | -3.0892 | 2.6704 | 37 |
| left_shoulder_roll_joint | -1.5882 | 2.2515 | 37 |
| left_shoulder_yaw_joint | -2.618 | 2.618 | 37 |
| left_elbow_joint | -1.0472 | 2.0944 | 37 |
| left_wrist_roll_joint | -1.972222054 | 1.972222054 | 37 |
| left_wrist_pitch_joint | -1.614429558 | 1.614429558 | 22 |
| left_wrist_yaw_joint | -1.614429558 | 1.614429558 | 22 |
| right_shoulder_pitch_joint | -3.0892 | 2.6704 | 37 |
| right_shoulder_roll_joint | -2.2515 | 1.5882 | 37 |
| right_shoulder_yaw_joint | -2.618 | 2.618 | 37 |
| right_elbow_joint | -1.0472 | 2.0944 | 37 |
| right_wrist_roll_joint | -1.972222054 | 1.972222054 | 37 |
| right_wrist_pitch_joint | -1.614429558 | 1.614429558 | 22 |
| right_wrist_yaw_joint | -1.614429558 | 1.614429558 | 22 |
