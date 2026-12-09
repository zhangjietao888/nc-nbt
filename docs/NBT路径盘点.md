# NBT 写入路径盘点

按「已验证可行 / 已验证失败 / 待验证」分类，每条附实测依据。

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

## 三、待验证候选（按优先级）

### A. 合法放置告示牌 → OpenSign 授权
- 之前点击实验的目标是「打开箱子和编辑已有告示牌」；
- 未测试：机器人手持告示牌物品，通过合法的 `InventoryTransaction` 放置一块**新告示牌**，观察服务端是否下发 `OpenSign` 授权；
- 若授权成立，后续 `BlockActorData` 可能不再被清洗。

### B. 命令通道的组件/NBT 参数
- Bedrock 1.20+ 的 `/give`、`/replaceitem` 支持 JSON 组件（`minecraft:custom_name`、`minecraft:enchantments` 等）；
- 若租赁服命令通道接受组件参数，可直接生成改名/附魔物品，绕过 BlockActorData 清洗；
- 测试时需临时打开 `sendcommandfeedback` 才能看到失败原因（之前因 feedback 关闭导致结论不可用）。

### C. 命令 `/clone` 复制方块实体
- Bedrock 的 `/clone` 通常会连同方块实体（含告示牌文字）一起复制；
- 先在服务端手动写一块带文字的告示牌，再用命令通道 `/clone` 复制到目标位置；
- 限制：只能复制**相同文字**的告示牌。

### D. 漏斗/投掷器搬运 NBT 物品
- 先用 B 生成带 NBT 的物品，再用漏斗把物品搬进目标容器；
- 服务端搬运通常保留物品 NBT，不需要容器 UI 授权。

### E. 成书 / 物品帧 NBT
- 若 `ItemStackRequest` 写入书页内容被接受，说明存在「客户端来源物品 NBT」通道；
- 对建筑导入意义有限，但能界定清洗边界。

### F. `CommandBlockUpdate` 伪装
- 把包内方块类型伪装成告示牌/容器，观察服务端是否只校验 NBT 而不校验方块类型；
- 成本低，值得一试。

### G. 官方客户端会话透传（理论最优，工程不可行）
- 透明代理需要在客户端侧终止加密，再用客户端自己的 Login 连真实服；
- 客户端登录链里的公钥是它自己的临时密钥，换连接后密钥对不上，服务端会拒绝；
- 没有客户端私钥就无法做同会话透传；需要进程注入获取私钥（本机 frida 受 SELinux/内核限制，未成功）。

## 四、结论

- 目前稳定的 NBT 通道只有：**命令方块 NBT** 与 **容器基础物品**；
- 最值得优先验证的是 **A（放置授权）** 与 **B（命令组件 NBT）**；
- 建议在 ncbuilder 中加入「NBT 能力探测」：进服后自动测试 A/B/C，按服务器能力降级并记录日志。
