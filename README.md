# nc-nbt

网易《我的世界》租赁服 NBT 写入路径与客户端协议研究记录。

主项目：[ncbuilder](https://github.com/zhangjietao888/ncbuilder-beta)（Go 实现的网易租赁服建筑导入/导出客户端）。

本仓库记录导入时保留方块实体 NBT 相关的实验代码、工具、复现步骤与结论。

> **2026-12-19 重大修订**：后续发现 nc 在登录完成后没有消费 `ReadPacket()`，
> 早期所有“点击后服务端没有回 `ContainerOpen` / `OpenSign` / 背包不更新”的结论
> 都可能受此影响、需要修复收包后重测。最新物品 NBT 线上编码、`InventoryContent`
> 解码修复与铁砧改名请求见 [docs/2026-12-19-物品NBT与收包修复.md](docs/2026-12-19-物品NBT与收包修复.md)。

## 研究范围

ncbuilder 导入建筑时需要写入方块实体 NBT，包括：

- 命令方块：命令、条件、自动；
- 容器：物品、自定义名称、附魔、Lore；
- 告示牌：正反面文字、颜色、发光；
- 物品框、唱片机、床、旗帜等。

实测表明服务端对不同写入口径的处理不同，多数入口存在清洗或拒绝。

## 使用工具

| 工具 | 用途 |
|---|---|
| ncbuilder（Go 1.25） | 客户端主体：登录、进服、导入/导出、REPL、数据包 Hook |
| 补丁版 gophertunnel / go-raknet | Bedrock 协议、RakNet、登录链、加密、压缩 |
| `cmd/mockserver` | 本地服务端，验证官方客户端连接流程 |
| `cmd/replay2` | 快照回放服务端（按客户端请求回放录制数据） |
| `cmd/proxy2` | 双进程实时代理（客户端侧 listener + 上游 dial） |
| `tools/sniffer_android.go` | Android AF_PACKET 抓包（root，输出 pcap） |
| `tools/pcap_analyze.py` / `tools/pyrpc_decode.py` | pcap 流分析、网易私有通道解码 |
| KernelSU/Shizuku root + iptables | 游戏 UDP 18073 透明定向 |
| nc 的 naccount 模块 | 网易登录、登录链、进服地址 |

## 研究方法

### 1. 客户端直接写入

使用 nc 机器人连接真实服，测试 `CommandBlockUpdate`、`replaceitem`、`BlockActorData` 与多种点击姿势，记录服务端处理结果。

### 2. 官方客户端流量抓取

使用 AF_PACKET 抓包器获取官方客户端与真实服通信 pcap。流量为 UDP RakNet，Bedrock 批次以 `0xfe` 标记并加密。`libminecraftpe.so` 中的加密符号为 `EVP_*`、`X25519`、`ECDH_*`，对应标准 ECDH + AES 方案。缺少客户端临时私钥，被动解密不可行。

### 3. 本地服务端与快照回放

使用补丁版 gophertunnel 实现本地服务端，放宽网易登录链校验并修正网易连续 zlib 压缩。官方客户端可完成完整登录握手。使用 mock 服务端私钥离线验证加密算法。录制真实服下行包并实现 `cmd/replay2`，客户端可进入世界并渲染地形，但界面因私有通道应答不完整而锁定。

### 4. 实时代理与私有通道

`cmd/proxy2` 采用双进程结构：客户端侧接收官方客户端，上游侧以 nc 登录真实服，双向转发原始 Bedrock 包。已解出网易私有通道格式（包 ID 200，`varint + MessagePack`），包含心跳、权限与界面初始化事件。应答 schema 尚未完整确定。

## 结论

### 可用

- `CommandBlockUpdate`：命令方块 NBT；
- `replaceitem`：容器内基础物品（不含 NBT 标签）。

### 不可用

- `BlockActorData` 直接写告示牌文字：全部变体被清空；
- 容器物品 NBT（自定义名称/附魔）：被拒绝或清洗；
- 点击授权（OpenSign / ContainerOpen）：无响应，部分姿势导致断开；
- `setblock` 方块状态：服务端不支持；
- 结构方块与存档上传：无内容或已排除。

路径明细见 [docs/NBT路径盘点.md](docs/NBT路径盘点.md)。

## 仓库结构

```
README.md
docs/
  写入限制.md              服务端 NBT 写入限制
  NBT路径盘点.md           全部路径分类与状态
  尝试记录.md              实验记录与证据
  协议细节.md              RakNet/Bedrock/加密/区块/私有通道
  工具与环境.md            环境、工具、变量与限制
  可复现步骤.md            各实验的命令与预期输出
  网络与抓包.md            Android 抓包、iptables 定向、conntrack
  标准服务器与FastBuilder.md  standard-server 二进制与 HTTP 接口分析
  二进制静态分析.md        standard-server 的 GoReSym/objdump 逆向结果
  标准服务器接口文档(v1.0.0).md  第三方标准服务器接口文档
  NeOmega与周边工具.md      NeOmega 启动器与 neomega-core 参考实现
  私有通道逆向.md          网易 id=200 MessagePack 通道
  代理方案.md              官方客户端明文获取方案
code/                     实验命令源码快照
patches/                  对 nc 与依赖库的修改
tools/                    抓包、分析、定向工具
samples/                  样本统计与重新生成方法
```

## 快速入口

- 复现实验：[docs/可复现步骤.md](docs/可复现步骤.md)
- 协议格式：[docs/协议细节.md](docs/协议细节.md)
- 抓包与定向：[docs/网络与抓包.md](docs/网络与抓包.md)
- NBT 路径：[docs/NBT路径盘点.md](docs/NBT路径盘点.md)

## 外围工具调研（2026-12）

为寻找 NBT 写入的可行路径，额外分析了两类第三方产物：

### 1. NeOmega 启动器与 neomega-core

- `neomega-launcher`（Go，linux-arm64）只是下载器；NeOmega 无 arm64 产物，手机端无法直接运行；
- 通过启动器定位到开源实现 `Hazelmeow/neomega-core`，其中 `minecraft/protocol/packet/py_rpc.go`
  给出了 PyRpc 的固定常量（`Send=0x05db23ae`、`Recv=0x0094d408`）与 msgpack 载荷结构；
- `neomega/modules/bot_action`、`cmd_sender`、`supported_nbt_data/sign_block.go` 可作为方块放置与
  告示牌 NBT 的参考实现。

详见 [docs/NeOmega与周边工具.md](docs/NeOmega与周边工具.md)。

### 2. flowers-for-machines 标准服务器

- `standard-server_android_arm64` 是 flowers-for-machines 的 `std_server/service` 构建产物；
- 内置完整客户端与 NBT 放置实现，通过本地 HTTP 接口提供 `/place_nbt_block`、`/place_large_chest`、
  `/get_nbt_block_hash` 等能力；
- 依赖 FastBuilder User Centre 账号与外部 auth server（`-asa/-ast`），并要求机器人在服内获得管理员权限；
- 依赖 FastBuilder 用户中心与 auth 服务；该服务已关闭，因此本方案当前不可用，仅保留其源码作为 `nbt_assigner` 参考实现。

详见 [docs/标准服务器与FastBuilder.md](docs/标准服务器与FastBuilder.md) 与 [docs/二进制静态分析.md](docs/二进制静态分析.md)。

## 2026-12-19：物品 NBT 线上编码与收包修复

- **早期结论修订**：gophertunnel 的 `PacketHook` 只在登录阶段拦截内部消费的包；
  登录完成后的 `ContainerOpen`、`InventoryContent`、`InventorySlot`、`InventoryTransaction`、
  `ItemStackResponse` 等都在 `ReadPacket()` 队列里等待读取。nc 原来没有后台读包协程，
  导致这些包全部积压，形成“服务端没回包/背包不更新”的假阴性。修复为 `inboundPump()` 后已能实时收到。
- **网易 1.21.130 的 InventoryContent 物品编码**：
  - 空槽用 `NetworkID = -1`（单字节 `0x01`），不是 0；标准 reader 只把 0 当空气会 EOF；
  - 钻石剑 ItemInstance 实测：`NetworkID=348`（zigzag `b8 05`）、`Count=1`、`Metadata=0`、
    `hasNetID=true`、`StackNetworkID` 动态（示例 566，zigzag `ec 08`）、`BlockRuntimeID=0`；
  - `extraData` 长度 28：`int16(-1) + byte(version=1) + NBT(TAG_Compound, TAG_Int "Damage"=0)`；
    标准 NBT 读取报 `unexpected buffer end during operation: 'ReadTag'`，当前用 `NC_SKIP_ITEM_NBT=1`
    跳过 extraData，发 `UseItem/MobEquipment` 时为普通钻石剑补 `Damage/RepairCost`。
- **/give 后确有 InventoryContent**：实测 7 秒内原始 S2C 记录增长 5960 字节，新增
  `InventoryTransaction(30)`、`InventoryContent(49)×5`、`id 48` 等；`WindowID=0` 共 36 格，
  钻石剑在 `slot 0`，`StackNetworkID` 随会话变化（见过 516/520/533/566/593 等）。
  `WindowID 120/124/127/119` 是装备/扩展/副手等空窗口。
- **官方 1.21.130 改名抓包**：`FilterStrings=["1122"]`、`FilterCause=3`；铁砧输入 `0/1`、
  产出 `61/50`、放回 `12/0`；改名请求含 `CraftRecipeOptional + Consume(0/1, 真实SN) + Place(61/50, SN=-RequestID → 12/0)`。
  官方点击 `BlockRuntimeID=2412608681`（不是调色板里的 6521），`HeldItem.StackNetworkID=0`。
- **当前状态**：已修复收包与物理解码，能拿到背包快照；仍未收到 `ContainerOpen`，
  点击后偶发空 `InventoryContent` 覆盖背包，改名尚未成功。下一步按 flowers-for-machines v1.7.2
  的 `bot_click.go` / `Renaming.Make` 与 1.21.130 抓包逐字段对齐。

完整数据、字节布局、复现环境变量和证据文件见
[docs/2026-12-19-物品NBT与收包修复.md](docs/2026-12-19-物品NBT与收包修复.md)。

## 说明

- 本仓库不含账号凭据、登录链、token、私钥或完整登录抓包；
- 原始录制文件与 mock 私钥仅本地保留，可按文档重新生成；
- 所有实验在自有设备与自有服务器上完成，用于协议研究与兼容性验证；
- 使用相关技术时需遵守网易游戏用户协议与服务器规则。
