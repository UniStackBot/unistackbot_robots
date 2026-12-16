# unistackbot_robots

[UniStackBot](https://github.com/UniStackBot/UniStackBot) 以机器人模型和统一控制契约为基础，以纯 C++ 实时控制为核心。本仓负责多形态模型与命名资源。详见 [v0.0.1 变更记录](CHANGELOG.md)。

**UniStackBot 生态的公共多形态机器人模型资产仓库**：集中维护 4 类典型机器人形态（**单臂、双臂、轮式双臂、双足人形**）的 URDF / Xacro、`ros2_control` 三后端声明、三维网格与 MuJoCo MJCF 物理模型，将大体积几何资产与轻量化控制框架彻底解耦。

本仓库 **无任何内部仓库前置依赖**，既可单独拉取用于 RViz 可视化、运动学检查或 MuJoCo 仿真，也可放进 [UniStackBot](https://github.com/UniStackBot/UniStackBot) 完整工作区中，通过唯一启动入口 `robot.launch.py` 直接在 `mock` / `mujoco` / `gz` 后端上运行闭环控制。

---

## 一、内置四大形态机器人清单

| 机型名（`robot:=`） | 形态分类 | 受控自由度与通道 | 三后端支持 | 模型入口与文档 | 来源与许可说明 |
|---|---|---|---|---|---|
| **`piper`** | 单臂（`arms/`） | **7 轴**（6 旋转关节 + 1 夹爪 + 2 mimic 手指），全位置通道 | `mock` / `mujoco` / `gz` | [piper.urdf.xacro](unistackbot_description/arms/piper/urdf/piper.urdf.xacro) · [piper.xml](unistackbot_description/arms/piper/mujoco/piper.xml) | [AgileX Piper · MIT 与来源说明](unistackbot_description/arms/piper/README.md) |
| **`xarm7`** | 单臂 | 7 轴 | `mock` / `mujoco` / `gz` | [URDF](unistackbot_description/arms/xarm7/urdf/xarm7.urdf.xacro) · [MJCF](unistackbot_description/arms/xarm7/mujoco/xarm7.xml) | [UFACTORY xArm 7 · BSD-3-Clause](unistackbot_description/arms/xarm7/README.md) |
| **`xarm7_dual`** | 双臂 | 14 轴，可按左右各 7 轴分治 | `mock` / `mujoco` / `gz` | [URDF](unistackbot_description/arms/xarm7/urdf/xarm7_dual.urdf.xacro) · [MJCF](unistackbot_description/arms/xarm7/mujoco/xarm7_dual.xml) | [UFACTORY xArm 7 · BSD-3-Clause](unistackbot_description/arms/xarm7/README.md) |
| **`r1_pro`** | 轮式双臂（`mobile_manipulators/`） | **24 轴**（双臂 14 + 躯干 4 + 3 转向位置 + 3 驱动轮**速度**混通道） | `mock` / `mujoco` / `gz` 展开 | [r1_pro.urdf.xacro](unistackbot_description/mobile_manipulators/r1_pro/urdf/r1_pro.urdf.xacro) · [r1_pro.xml](unistackbot_description/mobile_manipulators/r1_pro/mujoco/r1_pro.xml) | [Galaxea R1 Pro · 再分发授权待确认](unistackbot_description/mobile_manipulators/r1_pro/README.md) |
| **`g1`** | 双足人形（`humanoids/`） | **29 轴**（左腿 6 + 右腿 6 + 腰 3 + 左臂 7 + 右臂 7），支持 5 域分治 ↔ 29 轴全身合一 | `mock` / `mujoco` / `gz` 展开 | [g1.urdf.xacro](unistackbot_description/humanoids/g1/urdf/g1.urdf.xacro) · [g1.xml](unistackbot_description/humanoids/g1/mujoco/g1.xml) · [g1_freebase.xml](unistackbot_description/humanoids/g1/mujoco/g1_freebase.xml) | [Unitree 官方来源与版本](unistackbot_description/humanoids/g1/README.md)，随附原版 [BSD-3-Clause LICENSE](unistackbot_description/humanoids/g1/LICENSE) |

> **Unitree G1 MuJoCo 双模型说明**：
> - `mujoco/g1.xml`（默认用于 `backend:=mujoco`）：悬吊台架固定骨盆版，便于无平衡步态算法时直接验证 29 轴全身闭环跟踪、急停保持与恢复；
> - `mujoco/g1_freebase.xml`：保留上游自由浮基座（`freejoint`）与地面接触模型，供外部 RL / 步态控制策略直接使用。

---

## 二、包含的 ROS 2 包

| 目录 / 包名 | 说明 |
|---|---|
| [unistackbot_description/](unistackbot_description/README.md) | 全部 5 款机型的 URDF/Xacro、网格、MuJoCo MJCF 及通用可视化启动器 `display.launch.py` |
| [unistackbot_moveit_config/](unistackbot_moveit_config/README.md) | 历史 Piper MoveIt2 配置文件（SRDF / kinematics / joint limits 归档参考，尚未迁移至 `UnifiedController`） |

---

## 三、独立构建与 RViz 可视化

无需拉取其他 UniStackBot 仓库即可独立编译并预览任意机型：

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select unistackbot_description
source install/setup.bash

share=$(ros2 pkg prefix --share unistackbot_description)

# 任选一款机型在 RViz 中可视化预览（带 joint_state_publisher_gui）
ros2 launch unistackbot_description display.launch.py model:="$share/arms/piper/urdf/piper.urdf.xacro"
ros2 launch unistackbot_description display.launch.py model:="$share/arms/xarm7/urdf/xarm7_dual.urdf.xacro"
ros2 launch unistackbot_description display.launch.py model:="$share/mobile_manipulators/r1_pro/urdf/r1_pro.urdf.xacro"
ros2 launch unistackbot_description display.launch.py model:="$share/humanoids/g1/urdf/g1.urdf.xacro"
```

### 验证三后端 Xacro 展开

Gazebo 模型通过 `controllers_file` 接收启动时生成的参数文件。[模型验证流程](.github/workflows/ci.yml) 可在本仓独立运行。该流程检查五款机型的 15 种组合。

```bash
# 校验 mock / mujoco / gz 三种 ros2_control 后端展开（以 g1 为例）
xacro "$share/humanoids/g1/urdf/g1.urdf.xacro" use_ros2_control:=true use_gazebo:=false > /tmp/g1_mock.urdf
xacro "$share/humanoids/g1/urdf/g1.urdf.xacro" use_ros2_control:=true use_gazebo:=mujoco > /tmp/g1_mujoco.urdf
xacro "$share/humanoids/g1/urdf/g1.urdf.xacro" use_ros2_control:=true use_gazebo:=ign > /tmp/g1_gz.urdf
```

---

## 四、配合主框架运行闭环仿真

在包含 [UniStackBot](https://github.com/UniStackBot/UniStackBot) 的完整多仓工作区中，通过统一入口启动（框架核心对 4 类形态零特判）：

```bash
# 单臂 Piper（mock / mujoco / gz）
ros2 launch unistackbot_bringup robot.launch.py robot:=piper backend:=mock
ros2 launch unistackbot_bringup robot.launch.py robot:=piper backend:=mujoco

# 单臂 xArm 7
ros2 launch unistackbot_bringup robot.launch.py robot:=xarm7 backend:=mujoco

# 双臂 xArm 7（分治 mode:=split 或合一 mode:=single）
ros2 launch unistackbot_bringup robot.launch.py robot:=xarm7_dual backend:=mock mode:=split

# 24 轴轮式双臂 R1 Pro（混通道：位置 + 轮速）
ros2 launch unistackbot_bringup robot.launch.py robot:=r1_pro backend:=mujoco mode:=single

# 29 轴双足人形 Unitree G1（全身合一或五域分治）
ros2 launch unistackbot_bringup robot.launch.py robot:=g1 backend:=mock mode:=split
ros2 launch unistackbot_bringup robot.launch.py robot:=g1 backend:=mujoco mode:=single
```

> 需要接入你自己的私有或新形态机器人？无需修改本仓或框架仓，参见主仓指南：[外部配置零改动接入](https://github.com/UniStackBot/UniStackBot/blob/unistackbot_22.04/docs/guides/getting_started.md) 与 [新机器人导入 SOP](https://github.com/UniStackBot/UniStackBot/blob/unistackbot_22.04/docs/guides/robot_import_sop.md)。

---

## 五、目录结构

```text
unistackbot_robots/
├── LICENSE
├── README.md
├── unistackbot_description/
│   ├── arms/
│   │   ├── piper/                 # 7 轴单臂（urdf / meshes / mujoco）
│   │   └── xarm7/                 # 单臂与双臂共用（urdf / meshes / mujoco）
│   ├── mobile_manipulators/
│   │   └── r1_pro/                # 24 轴轮式双臂（urdf / meshes / mujoco）
│   ├── humanoids/
│   │   └── g1/                    # 29 轴双足人形 Unitree G1（含 BSD-3-Clause LICENSE）
│   └── launch/display.launch.py
└── unistackbot_moveit_config/     # 历史 Piper MoveIt2 参考配置
```

---

## 六、UniStackBot 生态仓库导航

| 仓库 | 定位 |
|---|---|
| [unistackbot_common](https://github.com/UniStackBot/unistackbot_common) | 零 ROS 实时基础组件与 ABI v5 控制算法契约 |
| [unistackbot_interfaces](https://github.com/UniStackBot/unistackbot_interfaces) | ROS 2 消息与服务定义 |
| [unistackbot_hardware](https://github.com/UniStackBot/unistackbot_hardware) | 零 ROS 硬件总线、电机协议与安全状态机 |
| [unistackbot_robots](https://github.com/UniStackBot/unistackbot_robots)（本仓） | 开源多形态机器人 URDF / MuJoCo 模型资产 |
| [UniStackBot](https://github.com/UniStackBot/UniStackBot) | 控制框架主仓（UnifiedController、仿真、统一启动与全栈验收） |
| [unistackbot_algorithms](https://github.com/UniStackBot/unistackbot_algorithms) | 官方通用运动学与参考求解器 |

## 许可证与第三方模型声明

本仓库脚手架与集成文件采用 [Apache-2.0](LICENSE) 许可证；各机器人三维模型与 URDF/MJCF 资产遵循其各自原始上游厂商/社区许可（仓库根目录 `LICENSE` 不覆盖第三方模型原始授权）。

## 机型配置

[五款机型](unistackbot_description/robots) 仅维护模型和 `unistackbot.robot/2` 拓扑清单 robot.yaml。描述包注册 `unistackbot_robots` 资源，启动器自动发现已安装的清单。URDF 提供关节硬限位，`profiles.hardware: default` 由启动器解析到[硬件仓](https://github.com/UniStackBot/unistackbot_hardware/tree/unistackbot_22.04/bus/config/robots)的 `bus/config/robots/<robot>/default.yaml`，总线、RobotSystem 参数、软限位与步长在该仓维护。加载完整工作区后执行 `ros2 run unistackbot_bringup dump_robot_config.py --robot g1 --mode split` 检查五域的绑定。
