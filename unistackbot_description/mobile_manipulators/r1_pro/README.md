# Galaxea R1 Pro

[24 轴资源清单](../../robots/r1_pro/robot.yaml)将两条七轴臂、四轴躯干和底盘分为四个控制域。双臂、躯干及三个转向轴共 21 路位置命令，三个驱动轮使用速度命令。`mode:=single` 由全身控制器统一接管，`mode:=split` 按上述四域分治。

可对照 [Galaxea 官方公开模型库](https://github.com/userguide-galaxea/robot_descriptions/tree/a19269bcff8c7924dbdf205184f2934f835d60b8/r1pro_description)。现有 61 个网格中 43 个与该提交中的 Git blob 一致。其余文件来自仓内既有模型，无法据此确定原始版本。

**发布限制** 该上游提交没有随附明确的再分发许可证。公开下载本身不能证明有再分发授权。本仓根许可证不覆盖第三方资产，对外分发前须确认模型、网格及衍生文件的授权。
