# 机械臂模型来源与回溯

| 机型 | 提取自提交 | 上游来源 |
|---|---|---|
| piper | `94fea82` (新增 Piper 机械臂模型描述) | Piper 社区 ROS 包 |
| xarm7 / xarm7_dual | `34f6b76` / `1b86ece` | [UFACTORY 与 Menagerie 来源和许可](xarm7/README.md) |

Piper 导入时的备份仅保留在模型仓 Git 历史中。当前构建使用 [Piper 描述](piper/urdf/)。在模型仓根目录查看导入时的文件和现行修改记录。

```bash
git show b17d7a7:unistackbot_description/arms/piper/original/piper_macro.xacro
git log --oneline -- unistackbot_description/arms/piper/urdf/
```
