# unistackbot_description

机器人描述横切层：URDF/Xacro 模型 + mesh 资源 + RViz 配置。被所有层经 URDF/TF 消费，不依赖任何其他功能包。

## 目录约定（2026-10-14 起按本体形态分类）

```
arms/<robot>/                  固定基座机械臂
mobile_manipulators/<robot>/   带移动底盘的操作机器人
humanoids/<robot>/             人形机器人（双足 G1）

<任一类别>/<robot>/urdf/       模型文件
<任一类别>/<robot>/meshes/     visual/ + collision/ 两套网格
<任一类别>/<robot>/mujoco/     MJCF 资产（MuJoCo 链; URDF 惯量/结构改动后须再生成, 见其 README）
<任一类别>/<robot>/ik/         IK 种子库等生成资产（生成器在 unistackbot_algorithm/dls_ik/test/）
```

当前入口读取 [五款机型清单](robots)，由 robot.yaml 指定模型路径。网格使用 package:// URI。外部产品可通过 config:= 指定自己的清单。

## 机型登记表（当前仓库保留模型; 详录在各机型目录 README）

> 本仓不内置 MOS 模型。xArm 7 单双臂使用相同的关节名后缀和限位。

| 机型 | 类别 | 形态 | 开源来源 | 导入日期 | License |
|---|---|---|---|---|---|
| [piper](arms/piper/README.md) | arms/ | 六轴臂和夹爪 | AgileX piper_ros | 2026-09 | [MIT](arms/piper/LICENSE) |
| [xarm7](arms/xarm7/README.md) | arms/ | 单臂 7 轴 | UFACTORY、MuJoCo Menagerie | 2026-12 | BSD-3-Clause |
| [xarm7_dual](robots/xarm7_dual/robot.yaml) | arms/ | 双臂 14 轴 | 共用 xarm7 网格 | 2026-12 | BSD-3-Clause |
| [r1_pro](mobile_manipulators/r1_pro/README.md) | mobile_manipulators/ | 24 轴轮式双臂 | Galaxea R1 Pro | [Apache-2.0](mobile_manipulators/r1_pro/LICENSE) | [来源及 NOTICE](mobile_manipulators/r1_pro/README.md) |
| [g1](humanoids/g1/README.md) | humanoids/ | 29 轴双足人形 | [Unitree ROS](https://github.com/unitreerobotics/unitree_ros/tree/42af0795621533717003885bdcbe1c88266a1ce4/robots/g1_description) `42af079` | 2026-12-14 | [BSD-3-Clause](humanoids/g1/LICENSE) |

> 新机型接入时**本表必须同步登记**（来源 URL + 提取提交/日期 + License 三要素）——
> 各机型目录记录来源、适用版本和许可范围。

## Piper（参考模型, 新机型照此抄）

| 文件 | 职责 |
|---|---|
| `piper.urdf.xacro` | 顶层入口，声明五个 arg：`use_gripper` / `use_ros2_control` / `use_world` / `use_gazebo` / `headless`（mujoco 链专用） |
| `piper_macro.xacro` | `piper_arm` 宏（base_link → link6）；`use_world:=true` 时加 world 并固定 |
| `piper_gripper_macro.xacro` | 夹爪宏：prismatic `gripper` 关节 + 两个 mimic 手指 |
| `piper_ros2_control.xacro` | `<ros2_control>` 块，插件随 `use_gazebo` 四态切换 |
| `piper.urdf`、`piper_with_gripper.xacro` | 平坦（非宏）变体，备用 |

## 用法

```bash
# 可视化（默认 ros2_control 关闭, joint_state_publisher_gui 拖关节）
# model 必填（机型无默认值）, 指向对应机型的 xacro 入口
ros2 launch unistackbot_description display.launch.py \
    model:=$(ros2 pkg prefix --share unistackbot_description)/arms/xarm7/urdf/xarm7.urdf.xacro
# 参数: model:=<xacro>(必填) use_gripper use_ros2_control use_world gui rviz
```

## 注意事项

- `use_gazebo` 是四态：`false` → SimControlHardware（mock）；`true`/`classic` → Gazebo Classic（链已删，仅惰性保留）；`ign` → Gazebo Sim (Fortress)；`mujoco` → mujoco_ros2_control（MJCF 资产路径经 `mujoco_model` 参数）。
- `gripper_link` 虽近乎空载也必须保留 `<inertial>` —— Gazebo 会丢弃无惯量 link，连带删掉控制器配置依赖的 `gripper` 关节。
- 关节 / 接口改动时，同步 `<robot>_ros2_control.xacro`（限位、`max_velocity`、mimic 参数）和本包拓扑 `robots/<robot>/robot.yaml`，并核对[硬件仓](https://github.com/UniStackBot/unistackbot_hardware/tree/unistackbot_22.04/bus/config/robots)中的总线、软限位和步长。改了惯量/结构还要再生成 MJCF（机型目录 `mujoco/README.md` 有命令）。
- gz 链注意：关节静置压在限位上会被 ODE 限位约束咬死（上游 gz_ros2_control #165）——ign 分支易冻关节的 state_interface 已加 `initial_value` 略离限位线；运行时仍避免命令关节精确停限位静置。
- xArm 7 的两种安装方式见[模型说明](arms/xarm7/README.md)。
