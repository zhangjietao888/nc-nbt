# NBT 写入路径盘点

按「已验证可行 / 已验证失败」分类，每条附实测依据。

## 一、已验证可行

| 路径 | 覆盖范围 | 证据 |
|---|---|---|
| `CommandBlockUpdate` 包 | 命令方块的 command / 条件 / 自动等 NBT | 多轮导入实测通过，命令方块内容与朝向正确 |
| `replaceitem` 基础物品 | 容器内普通物品（name/count/slot） | 导入后导出核对通过（无 NBT 标签） |

## 二、已验证失败

| 路径 | 结果 | 证据 |
|---|---|---|
| `BlockActorData` 直写告示牌文本 | 8 种变体（大小端 NBT、含/不含 id、PB 流程等）全部被服务端清空文字 | `docs/写入限制.md` §三 |
| 点击授权（OpenSign / ContainerOpen） | 点击姿势 V1–V3 / Fatalder / face 变体全部无交互响应；部分姿势连接被断开(reason=180) | 本机点击矩阵实验 |
| 容器物品 NBT（自定义名/附魔） | `replaceitem` 带 NBT 被拒；直接 BlockActorData 后被清洗 | §五、`testitem` + 导出核对 |
| `setblock` 带方块状态 | 本服语法不支持（如 `["ground_sign_direction"=0]`） | 实测回执 executeResult=false |
| 结构方块 / structure push | 无内容或流程不可用；结构导出路线已被明确排除 | 历史实验 |
| 存档上传 | 已排除 | — |
| 机器人旁观收包 | 机器人旁路收不到其他玩家编辑的方块实体推送 | 实测 |
| 物品 NBT 组件语法（第一轮） | `itemprobe` 6 种语法全部 `ok=false`（当时 feedback 关闭，结论不充分） | 见「待验证」重新测试 |

## 三、结论

- 稳定可用的 NBT 通道为：**命令方块 NBT** 与 **容器基础物品**；
- 其余已测试路径均失败，结果见上表。
