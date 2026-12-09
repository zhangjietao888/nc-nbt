# 样本说明

原始抓包/录制文件体积较大且可能包含登录链等敏感信息，**不随仓库分发**。

## 本地样本（未上传）

| 文件 | 大小 | 说明 |
|---|---|---|
| `/tmp/rec.bin` | ≈2.3MB | nc 机器人连接真实服录制的 S2C 包（`NC_RECORD` 格式：`uint32 id + uint32 len + payload`） |
| `/tmp/join.dump` | ≈3.9MB | nc 机器人完整登录双向包（`NC_DUMP` 格式：`方向 id len hex`），含登录链，**不可公开** |
| `/tmp/listener_key.der` | 185B | mock 服务端临时私钥（PKCS8），仅用于离线加密验证 |
| `/tmp/login.bin` | ≈49KB | 官方客户端 Login 包（含网易登录链） |

## 录制包统计（`/tmp/rec.bin`）

- 共 1938 包；
- `0x3a LevelChunk`：917 个，全是 40 字节空壳（缓存/子区块引用）；
- `0xae SubChunk`：357 个，平均 3593 字节（真实地形）；
- `0x79 NetworkChunkPublisherUpdate`：306 个；
- `0x0b StartGame`、`0xa2 ItemRegistry`、`0x34 CraftingData`、`0x4c AvailableCommands` 等注册表包各 1 个；
- 另有 `0xbe/0xc8(200)/0xcb` 等网易私有包。

## 加密样本（可公开的最小片段）

官方客户端第一个加密 datagram（来自 mock 服务端日志）：

```text
8408000060006008000003000000fe943849dc254cec77b97a3c
```

离线解密结果（明文）：`ff 01 04`（网易批次：`0xff` + 批次 `[0x01, 0x04]` = ClientToServerHandshake）。

密钥推导（已验证）：

```text
sharedX = ECDH(serverPriv, clientPub) 的 X 坐标，左侧补零到 48 字节
key     = sha256(salt || sharedX)
AES-CTR: IV = key[:12] + 00 00 00 02，解密从 0xfe 后的字节开始
checksum = sha256(counter(LE8) || 明文) 的前 8 字节（在解密数据尾部）
```

## 私有通道样本（已解码，无敏感信息）

见 [../docs/私有通道逆向.md](../docs/私有通道逆向.md)。

## 如何重新录制

```bash
# 1) 录 S2C 包
NC_RECORD=/tmp/rec.bin nc -c <服号> -p <密码> -u <账号> -P <密码>

# 2) 录完整双向包（会包含登录链，注意保密）
NC_TRACE=1 NC_DUMP=/tmp/join.dump nc -c <服号> -p <密码> -u <账号> -P <密码>

# 3) 统计
go run ./cmd/recinfo /tmp/rec.bin
```
