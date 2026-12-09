# 标准服务器（standard-server）分析

> 状态说明（2026-12）：FastBuilder 用户中心与 auth 服务已关闭，本方案当前不可用。
> 该二进制与源码仅作为 NBT 放置实现（`nbt_assigner`）的参考保留。

## 文件信息

`/storage/emulated/0/standard-server_android_arm64`

| 项 | 值 |
|---|---|
| 格式 | ELF 64-bit AArch64，PIE，带 INTERP |
| 构建 | Go 1.26.0，`GOOS=android`，`GOARCH=arm64`，`CGO_ENABLED=0` |
| 模块 | `github.com/OmineDev/flowers-for-machines/std_server/service` |
| 版本 | v0.0.0-20260815044838-2dc966b15c6b，vcs revision `2dc966b` |
| 符号 | `.symtab` 被剥离，仅保留 `main.main`；Go 函数名仍存在于 pclntab/字符串中 |

二进制内可检索到 `client.LoginRentalServer`、`core/bunker/auth`、`game_control`、`nbt_assigner`、`std_server/service` 等包路径，说明它内置了 flowers-for-machines 的完整客户端与 NBT 放置实现。

## 功能

连接网易租赁服并保持一个机器人会话，同时在本机启动 HTTP 服务（默认 `:8080`），供外部程序调用 NBT 方块读写能力。接口文档见 [标准服务器接口文档(v1.0.0).md](标准服务器接口文档(v1.0.0).md)。

| 接口 | 方法 | 作用 |
|---|---|---|
| `/check_alive` | GET | 检查机器人是否仍能与租赁服通信 |
| `/process_exit` | GET | 机器人退出并关闭 HTTP 服务 |
| `/change_console_position` | POST | 移动操作台（维度 + 中心坐标） |
| `/place_nbt_block` | POST | 在操作台中心放置一个带 NBT 的方块 |
| `/place_large_chest` | POST | 合并大箱子 |
| `/get_nbt_block_hash` | POST | 计算方块的完整/ NBT/集合哈希 |

`/place_nbt_block` 接受方块名、方块状态字符串与小端 NBT 的 base64，返回 `can_fast`（能否直接用命令放置）、`structure_unique_id`/`structure_name`（不能直接放置时保存到结构）以及相邻方块偏移。这说明其内部实现了告示牌、容器、旗帜等方块实体的放置流程。

## 启动参数

从 `std_server/service/main.go` 可确认：

```
-rsn  租赁服服号
-rsp  租赁服密码
-asa  auth server 地址（必填）
-ast  auth server token
-ssp  HTTP 服务端口
-cdi/-ccx/-ccy/-ccz  操作台维度与中心坐标
```

启动流程（`std_server/service/src/runner.go`）：

1. 用 `client.LoginRentalServer(cfg)` 通过 `-asa/-ast` 指向的 auth server 登录租赁服；
2. 每 3 秒发送 `querytarget @s` 检查权限，直到机器人获得管理员权限才继续；
3. 创建操作台、NBT 缓存与 `NBTAssigner`；
4. 启动 HTTP 服务。

## 认证依赖

二进制中的提示信息：

```
Enter your FastBuilder User Center username / password
Unauthorised rental server number, please add it on your FastBuilder User Centre
FastBuilder requires operator privilege
FastBuilder requires gamerule sendcommandfeedback to ...
Omega System is Waiting for OP Privilege
```

结论：标准服务器依赖 **FastBuilder User Centre 账号与对应的 auth server**，并要求：

- 在用户中心绑定/授权目标租赁服服号；
- 机器人在服内获得管理员权限；
- 开启 `sendcommandfeedback`。

它不是一个可完全自托管的独立工具：`-asa` 指向的 auth 服务与用户中心由第三方运营。

## 对本项目的意义

1. **可直接复用的产品化路径**：若 FastBuilder 账号与 auth server 可用，ncbuilder 可通过 HTTP 调用 `/place_nbt_block` 写入告示牌/容器等 NBT，无需自行实现协议。
2. **参考实现**：flowers-for-machines 仓库（`fabeck4112/flowers-for-machines`）是开源的，包含 `client`、`core/bunker/auth`、`game_control`（点击、物品栈、容器）、`nbt_assigner`（方块 NBT 放置）、`nbt_parser`（NBT 解析）等完整代码，可作为 A 路径与容器 NBT 的移植参考。
3. **命令通道差异**：其 `runner.go` 用标准 `CommandRequest`（`CommandOriginAutomationPlayer`）发送 `querytarget @s` 并等待响应，且在租赁服可用；本项目此前的 `cmdws` 发送同类包会被断开，说明差异主要在登录链/会话状态，而非命令包本身。
4. **依赖风险**：第三方用户中心、auth 服务与账号授权；在实际使用前需评估合规性与可用性，不建议未经确认把服号添加到第三方平台。

## 运行可行性

二进制为 Android arm64（`GOOS=android`），可在手机 Android 环境直接运行（非 proot 的 glibc 环境）；但实际使用需要上述 auth server 与用户中心账号。
