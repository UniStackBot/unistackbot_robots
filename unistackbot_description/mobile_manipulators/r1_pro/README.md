# Galaxea R1 Pro

[24 轴资源清单](../../robots/r1_pro/robot.yaml)将两条七轴臂、四轴躯干和底盘分为四个控制域。双臂、躯干及三个转向轴共 21 路位置命令，三个驱动轮使用速度命令。`mode:=single` 由全身控制器统一接管，`mode:=split` 按上述四域分治。

## 来源与许可

36 个网格来自 [GalaxeaManipSim 的 R1 Pro 资产](https://github.com/OpenGalaxea/GalaxeaManipSim/tree/abe7f5161eeaa150e6eaffdf443af5df7f23f356/galaxea_sim/assets/r1_pro)。每个网格均为该提交同路径的原字节，未重编码。随附上游 [Apache-2.0 LICENSE](LICENSE) 和 [NOTICE](NOTICE)，均保留原文。

## UniStackBot 适配声明

[URDF/Xacro](urdf/r1_pro.urdf.xacro) 及其 [模型宏](urdf/r1_pro_macro.xacro)、[底盘宏](urdf/r1_pro_wheels.xacro)、[ros2_control 配置](urdf/r1_pro.ros2_control.xacro) 是为 UniStackBot 修改和维护的配置，不是上游原文件。它们描述 24 轴资源、位置和速度通道，以及 Mock、MuJoCo 和 Gazebo 的接口装配。[MuJoCo 台架 MJCF](mujoco/r1_pro.xml) 是基于 R1 Pro URDF 的仿真适配，包含同一套关节定义与仿真执行器。衍生配置的修改声明同时保留在文件中。
