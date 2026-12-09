# 实验代码说明

这里的文件是 nc 仓库中实验用命令的**快照**，方便对照阅读（不保证可独立编译，依赖 nc 的 internal 包与补丁）。

| 文件 | 对应命令 | 作用 |
|---|---|---|
| `cmd_mockserver_main.go` | `cmd/mockserver` | 最小服务端：`AuthenticationDisabled + NeteaseCompression`，日志打印 Login/包 ID，用于验证官方客户端能否完成登录 |
| `cmd_replay2_main.go` | `cmd/replay2` | 快照回放服务端：按客户端 `RequestChunkRadius`/`SubChunkRequest` 回放录制数据，并可返回网易私有通道应答 |
| `cmd_proxy2_main.go` | `cmd/proxy2` | 双进程实时代理：`-mode=listen` 接官方客户端，`-mode=dial` 连真实服，通过本机 TCP 管道转发原始包 |
| `cmd_recinfo_main.go` | `cmd/recinfo` | 统计 `NC_RECORD` 录制文件：包 ID → 包名/数量/大小，并解码 SubChunk 结构 |
| `cmd_cryptotest_main.go` | `cmd/cryptotest` | 用 mock 私钥 + 客户端登录包 + 握手 JWT，离线验证 `sha256(salt\|\|ECDH-X)` + AES-CTR 解密 |

## 关键设计点

- **双进程**：gophertunnel 的网易连续 zlib 流是进程级全局状态，同一进程里同时做 listener 和 dial 会互相污染；拆成两个进程、用本机 TCP 管道转发原始包可以避开。
- **原始包转发**：两端各自由库完成加密/压缩；中间只传「完整 Bedrock 包字节」（varint ID + payload），不做解码转换。
- **C2S 抓取**：在 listener 的 `PacketHook` 里拿解码后的包，重新编码后转发；`PacketFunc` 在该版本只覆盖写路径，不能用来抓 C2S。
- **S2C 抓取**：在上游 dial 的 `PacketHook` 里注入 `S2CHook`，从连接建立起转发所有下行包；需要过滤登录阶段重复包。
