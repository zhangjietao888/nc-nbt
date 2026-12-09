# nc-nbt

网易《我的世界》租赁服 **NBT 写入路径**研究记录：开发代码、实验数据、失败与成功的证据。

## 背景

[`ncbuilder`](https://github.com/zhangjietao888/ncbuilder-beta) 是一个 Go 写的网易租赁服建筑导入/导出客户端。
导入需要保留方块实体 NBT（命令方块命令、容器物品、告示牌文字、物品框、唱片机等），
但实测发现：**不同 NBT 通道被服务端区别对待**，大部分会被清洗/拒绝。

本项目把这段时间做的全部尝试、代码和结论存档，方便后续继续研究。

## 结论速览

### 已验证可行
- `CommandBlockUpdate` 包：命令方块的 command / 条件 / 自动等 NBT **可以写入**；
- `replaceitem` 基础物品：容器里放普通物品（name/count/slot）可行，但**没有 NBT 标签**。

### 已验证失败（有证据）
- `BlockActorData` 直写告示牌文字：8 种写法的文字全部被服务端清空；
- 容器物品 NBT（自定义名/附魔）：`replaceitem` 带 NBT 被拒，直接 BlockActorData 被清洗；
- 点击授权（OpenSign / ContainerOpen）：多种点击姿势全部无交互响应，部分姿势被断开（reason=180）；
- `setblock` 带方块状态：本服语法不支持；
- 结构方块 / 结构导出、存档上传：无内容或已排除。

### 待验证候选（优先级从高到低）
1. **合法放置告示牌 → 服务端是否下发 OpenSign 授权**，拿到授权后再写 BlockActorData；
2. **命令通道的组件/NBT 参数**（`/give` / `/replaceitem` 的 JSON 组件），直接生成改名/附魔物品；
3. **命令 `/clone`** 复制一块已写好文字的告示牌（方块实体随克隆复制）；
4. **漏斗/投掷器搬运**带 NBT 的物品进入容器（服务端搬运保留 NBT）。

更完整盘点见 [docs/NBT路径盘点.md](docs/NBT路径盘点.md)。

## 仓库结构

```
docs/
  写入限制.md          # 早期整理的服务端写入限制（命令方块/容器/告示牌）
  代理方案.md          # 抓取官方客户端明文的完整方案与实测结论
  NBT路径盘点.md       # 全部 NBT 路径盘点（可行/失败/待验证）
  私有通道逆向.md      # 网易 id=200 私有通道（msgpack）逆向结果
  尝试记录.md          # 按时间线的实验记录与证据
code/
  cmd_proxy2_main.go   # 双进程实时代理（客户端侧/上游侧分离）
  cmd_replay2_main.go  # 带请求-响应与私有通道应答的快照回放服务端
  cmd_mockserver_main.go # 最小服务端（验证官方客户端能否被接住）
  cmd_recinfo_main.go  # 录制包统计
  cmd_cryptotest_main.go # 加密算法离线验证
patches/
  README.md            # 对 nc 仓库/依赖库的必要修改（含代码片段）
samples/
  README.md            # 样本说明与统计（原始录制不随仓库分发）
```

## 复现环境

- Go 1.25（交叉编译 Android arm64）；
- 依赖打了补丁的 gophertunnel / go-raknet（见 `patches/README.md`）；
- Android 设备 root（KernelSU / Shizuku）：用于抓包与 iptables 透明定向；
- 网络分析工具：自写 AF_PACKET 抓包器 + pcap 解析脚本。

## 关键环境变量

| 变量 | 作用 |
|---|---|
| `NC_SAVE_CHAIN` / `NC_SAVE_CHAIN_ONLY` | 取网易登录链写文件；`ONLY` 表示取完不连服务器 |
| `NC_RECORD` | nc 客户端录制 S2C 原始包（`id+len+payload`） |
| `NC_DUMP` / `NC_TRACE` | 记录完整双向包 / 打印包 ID 与长度 |
| `NC_DUMP_PACKETS` | 按包 ID 各存一份原始载荷 |
| `NC_DUMP_LEVELCHUNK` | 保存 LevelChunk 原始载荷 |
| `NC_ONESHOT` | 服务进程处理完一次连接后退出（配合守护脚本实现干净重启） |

## 时间线（摘要）

1. 实测告示牌/容器 NBT 写入限制，整理 `docs/写入限制.md`；
2. 抓官方客户端直连真实服的 pcap，确认 RakNet + AES 加密（0xfe + 校验和）；
3. 从 `libminecraftpe.so` 确认加密原语（EVP_*、X25519、ECDH_*）；
4. 用打补丁的 gophertunnel 实现本地服务端，放松网易登录链校验后，**官方客户端可完整完成登录握手**；
5. 离线验证加密：`key = sha256(salt || ECDH-X(48B))`，AES-CTR（IV = key[:12]+00 00 00 02），尾部 8 字节校验和；
6. 快照回放：客户端能渲染完整/无限复制地形，但网易私有通道（id=200 msgpack）应答不匹配导致 UI 锁死；
7. 实时代理：客户端/上游双进程转发；上游登录成功、下行可转发，但客户端仍因会话状态不一致卡在「生成世界」；
8. 私有通道逆向：id=200 = `varint + msgpack`，解出 `RequestPermissionState` / `RequestLytraInitState` 等请求，但精确应答 schema 未攻克。

详细证据见 [docs/尝试记录.md](docs/尝试记录.md)。

## 说明

- 本仓库**不包含**任何账号凭据、登录链、token、私钥或完整的登录抓包；
- 所有实验均在自有设备与自有服务器上进行，仅用于协议研究与客户端兼容性验证；
- 请遵守网易游戏用户协议与服务器规则，不要将相关技术用于破坏服务器安全或他人数据。
