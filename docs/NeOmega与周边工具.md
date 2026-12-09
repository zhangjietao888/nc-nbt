# NeOmega 启动器与周边工具

## `/storage/emulated/0/neomega` 分析

| 项 | 值 |
|---|---|
| 格式 | ELF 64-bit AArch64（Linux） |
| 构建 | Go 1.26.2，`GOOS=linux`，`GOARCH=arm64`，`CGO_ENABLED=0`，`-trimpath` |
| 模块 | `neomega-launcher`，vcs revision `2496a7e581ae`，dirty |
| 符号 | 未剥离，`go tool nm` 可用 |

它是 NeOmega 的启动器/下载器，不是 NeOmega 本体：

1. 从产品服务获取元数据；
2. 下载 brotli 压缩的运行时；
3. 解压并执行选中的产品。

二进制内提取到的产品地址：

```
http://omega.2401pt.com/productions/${productionRequiredType}.json?hashedIdentifier=...&system=...&arch=...
https://omega-1259160345.cos.ap-nanjing.myqcloud.com/productions/${productionRequiredType}.json
https://omega-1259160345.cos.accelerate.myqcloud.com/productions/${productionRequiredType}.json
```

在 proot Ubuntu（linux-arm64）中运行：菜单可正常显示（neOmega Stable / neOmega Beta），但下载阶段失败：

```
无法从服务器获取最新产品信息，尝试仅启动 neOmega Stable
no provider for this architecture
无法从下载服务器获取产品，无法启动 neOmega Stable (系统架构: linux-arm64)
```

NeOmega 没有 linux-arm64 产物，因此在手机端无法直接使用。

## 从启动器定位到的开源实现

启动器本身没有协议逻辑，但它引用的模块路径指向 NeOmega 的 Go 实现仓库：

- `Hazelmeow/neomega-core`（683 个文件）：网易 MCPE 交互核心；
- `CMA2401PT/neomega-nbt`：NBT 库；
- `CMA2401PT/neomega-blocks`：方块映射/转换库。

`neomega-core` 中与本项目直接相关的文件：

| 文件 | 内容 |
|---|---|
| `minecraft/protocol/packet/py_rpc.go` | PyRpc 包实现 |
| `neomega/modules/bot_action/*` | 方块放置与交互动作 |
| `neomega/modules/cmd_sender/*` | 命令发送通道 |
| `neomega/modules/player_interact/*` | 玩家交互处理 |
| `neomega/supported_nbt_data/sign_block.go` | 告示牌 NBT 结构 |
| `neomega/blocks/nemc.br` | 网易方块运行时 ID 映射 |
| `minecraft/protocol/block_actors/sign.go` | 告示牌方块实体 |
| `minecraft/protocol/block_actors/test/mcstructure/sign/*` | 告示牌样本（mcstructure + SNBT） |

`minecraft/protocol/packet/py_rpc.go` 中的固定常量：

```go
const (
    PyRpcOperationTypeSend = 0x05db23ae
    PyRpcOperationTypeRecv = 0x0094d408
)

type PyRpc struct {
    Value         any    // msgpack
    OperationType uint32
}
```

## 对本项目的意义

- 可作为 **PyRpc/私有通道** 的参考实现，用于补全回放端的私有通道应答；
- `bot_action` 与 `cmd_sender` 可作为 A 路径（告示牌放置）与 C 路径（命令通道）的交叉验证；
- `supported_nbt_data/sign_block.go` 与 mcstructure 样本可用于校验告示牌 NBT 结构；
- 使用代码前需确认仓库 License 与协议兼容性；目前仅做只读对照。
