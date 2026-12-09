# nc-nbt

网易《我的世界》租赁服 **NBT 写入路径**与客户端协议研究记录：工具、代码、实测步骤、失败与成功的证据。

- 主项目：[ncbuilder](https://github.com/zhangjietao888/ncbuilder-beta)（Go 写的网易租赁服建筑导入/导出客户端）
- 本仓库目的：把「导入时如何保留方块实体 NBT」相关的全部尝试沉淀下来，方便复现与继续研究

## 我们研究什么

ncbuilder 导入建筑时需要写入方块实体 NBT，例如：

- 命令方块的命令/条件/自动；
- 容器里的物品（自定义名、附魔、Lore）；
- 告示牌正反面文字、颜色、发光；
- 物品框、唱片机、床、旗帜等带 NBT 的方块实体。

实测发现：服务端对不同 NBT 通道路径区别对待，**大部分会被清洗/拒绝**，只有少数通道可用。

## 我们用了什么工具（详见 [docs/工具与环境.md](docs/工具与环境.md)）

| 工具 | 用途 |
|---|---|
| `ncbuilder`（nc，Go 1.25） | 客户端主体：登录、进服、导入/导出、REPL、包 Hook |
| patched `gophertunnel` / `go-raknet` | Bedrock 协议、RakNet、登录链、加密、压缩 |
| 自写 `mockserver` | 本地冒充网易服务端，验证官方客户端能否被接住 |
| 自写 `replay2` | 快照回放服务端（录制包按请求回放 + 私有通道应答） |
| 自写 `proxy2` | 双进程实时代理（客户端侧 listener + 上游 dial） |
| 自写 `sniffer_android.go` | Android AF_PACKET 抓包器（root，pcap） |
| Python `pcap_analyze.py` / `pyrpc_decode.py` | pcap 流分析 / 网易私有通道 MessagePack 解码 |
| Android root（KernelSU/Shizuku）+ `iptables` | 把游戏 UDP 18073 透明定向到本机代理 |
| `nc` 的 `naccount` | 网易登录、取登录链、进服地址 |

## 我们做了什么（四条路线）

### 路线 1：机器人直接写 NBT
- 用 nc 机器人进真实服，尝试 `CommandBlockUpdate`、`replaceitem`、`BlockActorData`、各种点击姿势；
- 测出哪些 NBT 能写、哪些被服务端清洗（`docs/写入限制.md`）。

### 路线 2：抓官方客户端直连真实服的包
- 自写 AF_PACKET 抓包器抓 pcap；
- 确认走 UDP RakNet + `0xfe` 加密批次；
- 从 `libminecraftpe.so` 确认加密原语（EVP/X25519/ECDH）；
- 结论：标准 ECDH + AES，**被动解密不可行**（`docs/网络与抓包.md`、`docs/协议细节.md`）。

### 路线 3：本地服务端 + 快照回放
- 用 patched gophertunnel 做本地服务端，放松网易登录链校验、修正网易连续 zlib 压缩；
- 官方客户端可以完整完成登录握手（`docs/尝试记录.md` 阶段 3）；
- 用 mock 私钥离线验证了加密算法（`code/cmd_cryptotest_main.go`）；
- 录制真实服 S2C 包并实现 `replay2`：客户端能进世界、地形完整，但 UI 锁死
  （网易私有通道应答不完整）。

### 路线 4：实时代理 + 私有通道逆向
- `proxy2` 双进程代理：客户端侧接住官方客户端、上游侧用 nc 登录真实服，中间转发原始 Bedrock 包；
- 解出网易私有通道：包 ID 200，`varint + MessagePack`，包含心跳/权限/UI 初始化等事件；
- 官方客户端加载时会每秒请求 `RequestPermissionState` / `RequestLytraInitState`，
  精确应答 schema 暂未攻克（`docs/私有通道逆向.md`）。

## 结论速览

### 已验证可行
- `CommandBlockUpdate`：命令方块 NBT；
- `replaceitem`：容器里放基础物品（无 NBT 标签）。

### 已验证失败
- `BlockActorData` 直写告示牌文字：8 种变体全部被清空；
- 容器物品 NBT（改名/附魔）：被拒绝/清洗；
- 点击授权（OpenSign/ContainerOpen）：全部无响应，部分姿势断开(reason=180)；
- `setblock` 带方块状态：本服不支持；
- 结构方块/存档上传：无内容或已排除。

### 待验证候选（详见 [docs/NBT路径盘点.md](docs/NBT路径盘点.md)）
1. 合法放置告示牌 → 服务端是否下发 OpenSign 授权；
2. 命令通道的组件/NBT 参数（`/give`、`/replaceitem` 的 JSON 组件）；
3. 命令 `/clone` 复制带文字的告示牌方块实体；
4. 漏斗搬运带 NBT 的物品进容器。

## 仓库结构

```
README.md                 总览（本文件）
docs/
  写入限制.md             服务端 NBT 写入限制整理（早期）
  NBT路径盘点.md          全部 NBT 路径盘点（可行/失败/待验证）
  尝试记录.md             按时间线的完整实验记录与证据
  协议细节.md             RakNet/Bedrock/加密/区块/私有通道协议细节
  工具与环境.md           我们用的工具、环境、踩坑与限制
  可复现步骤.md           每个实验的具体命令与预期输出
  网络与抓包.md           Android 抓包、iptables 定向、conntrack 坑
  私有通道逆向.md         网易 id=200 MessagePack 通道逆向结果
  代理方案.md             抓官方客户端明文的方案与实测结论
code/
  cmd_mockserver_main.go 最小服务端
  cmd_replay2_main.go    快照回放服务端
  cmd_proxy2_main.go     双进程实时代理
  cmd_recinfo_main.go    录制包统计
  cmd_cryptotest_main.go 加密离线验证
patches/
  README.md              对 nc/依赖库的全部必要修改（含代码片段）
tools/
  sniffer_android.go     Android AF_PACKET 抓包器
  build_android.sh       交叉编译脚本
  net_redirect.sh        iptables 透明定向脚本
  pcap_analyze.py        pcap 分析（以太网/raw IP 双兼容）
  pyrpc_decode.py        网易私有通道 MessagePack 解码
  dbg_decode.go          录制包关键包解码
samples/
  README.md              样本统计、加密验证片段、重新录制方法
```

## 快速开始

- 想复现某个实验：看 [docs/可复现步骤.md](docs/可复现步骤.md)
- 想了解协议格式：看 [docs/协议细节.md](docs/协议细节.md)
- 想抓包/定向：看 [docs/网络与抓包.md](docs/网络与抓包.md)
- 想继续找 NBT 路径：看 [docs/NBT路径盘点.md](docs/NBT路径盘点.md)

## 时间线（摘要）

1. 实测告示牌/容器 NBT 写入限制（`docs/写入限制.md`）；
2. 抓官方客户端 pcap，确认 RakNet + AES 加密；
3. 本地服务端接住官方客户端（放宽网易登录链校验 + 网易连续 zlib）；
4. 离线验证加密：`sha256(salt||ECDH-X)` + AES-CTR；
5. 快照回放：世界可渲染，UI 因私有通道锁死；
6. 实时代理：上游登录成功、下行可转发，但客户端会话状态不一致卡世界生成；
7. 私有通道逆向：id=200、varint+msgpack、`RequestPermissionState` 等事件；
8. 汇总 NBT 路径与下一步候选（ACF 等）。

详细证据见 [docs/尝试记录.md](docs/尝试记录.md)。

## 说明

- 本仓库**不包含**任何账号凭据、登录链、token、私钥或完整的登录抓包；
- 原始录制（`rec.bin`/`join.dump`）与 mock 私钥仅在本地保留，需要时按文档重新生成；
- 所有实验均在自有设备与自有服务器上进行，仅用于协议研究与兼容性验证；
- 请遵守网易游戏用户协议与服务器规则，不要将相关技术用于破坏服务器安全或他人数据。
