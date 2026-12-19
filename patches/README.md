# 对 nc 仓库与依赖库的必要修改

以下修改都是为了「接住官方客户端 / 录制 / 代理」而做的实验性改动，按文件列出（nc 仓库内）。

## 1. `third_party/gophertunnel/minecraft/protocol/login/request.go`

放宽网易登录链校验，并修正客户端 ECDH 公钥来源：

```go
// parseLegacyChain 中：
// - 去掉 issuer 必须等于 "Mojang" 的校验（网易链 issuer 不同）
// - 去掉 authenticated 与 XUID 的一致性校验
if err := c.Validate(jwt.Expected{Time: now}); err != nil { ... }

// Parse 中：客户端真正的 ECDH 公钥在 ClientData token 的 x5u 头里
if tok, err := jwt.ParseSigned(req.RawToken, []jose.SignatureAlgorithm{jose.ES384}); err == nil {
    if raw, ok := tok.Headers[0].ExtraHeaders["x5u"]; ok {
        newKey := &ecdsa.PublicKey{}
        if err := parseAsKey(raw, newKey); err == nil {
            key = newKey
        }
    }
}
```

## 2. `third_party/gophertunnel/minecraft/protocol/login/data.go`

放宽网易特有字段（只对入站连接生效）：

- 去掉 XUID 必须为 int64（网易是十六进制串）；
- 去掉显示名长度/字符集限制（中文名、长度 21）；
- 去掉 Identity / PlatformOfflineID / SelfSignedID 的 UUID 校验；
- 去掉 PlatformOnlineID 的 uint64 校验；
- 去掉 DeviceOS / GameVersion / SkinID / UIProfile / PlayFabID 的严格校验。

## 3. `third_party/gophertunnel/minecraft/conn.go`

网易压缩在 NetworkSettings 里必须下发算法 id=2：

```go
compressionAlg := conn.compression.EncodeCompression()
if compressionAlg == 0xff { // 网易压缩的「批次不写算法字节」标记
    compressionAlg = 2
}
conn.WritePacket(&packet.NetworkSettings{
    CompressionThreshold: uint16(conn.compressionThreshold),
    CompressionAlgorithm: compressionAlg,
})
```

监听端使用连续 zlib 压缩：

```go
cfg := minecraft.ListenConfig{
    AuthenticationDisabled: true,
    Compression:            packet.NeteaseCompression,
}
```

## 4. `third_party/gophertunnel/minecraft/listener.go`

可选：把监听端临时私钥写入文件，便于离线验证加密（`NC_LISTENER_KEY`）：

```go
if dumpPath := os.Getenv("NC_LISTENER_KEY"); dumpPath != "" {
    if der, err := x509.MarshalPKCS8PrivateKey(key); err == nil {
        _ = os.WriteFile(dumpPath, der, 0o600)
    }
}
```

## 5. `third_party/go-raknet/listener.go`

排障用：打印每个收到的 UDP datagram（id/长度/十六进制头部）：

```go
if n > 0 {
    hexPreview := b[:min(n, 48)]
    listener.conf.ErrorLog.Debug("rx datagram", "id", fmt.Sprintf("0x%02x", b[0]),
        "len", n, "raddr", addrToStr(addr), "hex", fmt.Sprintf("%x", hexPreview))
}
```

## 6. `internal/dial/dial.go`

### 6.1 录制 S2C 包（`NC_RECORD`）

在 `PacketFunc` 中，入站包（`src == opt.Address`）追加写入：

```go
if recPath := os.Getenv("NC_RECORD"); recPath != "" && src.String() == opt.Address {
    f, _ := os.OpenFile(recPath, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0o644)
    var rh [8]byte
    binary.LittleEndian.PutUint32(rh[0:], h.PacketID)
    binary.LittleEndian.PutUint32(rh[4:], uint32(len(payload)))
    f.Write(rh[:]); f.Write(payload); f.Close()
}
```

### 6.2 代理用回调（`Tap` / `S2CHook`）

```go
// Options 中新增
Tap     func(packetID uint32, payload []byte)
S2CHook func(pk packet.Packet)

// Dialer.PacketHook 内、内部逻辑之前调用
if opt.S2CHook != nil {
    opt.S2CHook(pk)
}
```

> 注意：gophertunnel 该版本的 `Dialer.PacketFunc` 只在「写包」路径被调用，
> 下行包必须走解码层的 `PacketHook`（即上面的 `S2CHook`）。

## 7. `cmd/a/main.go`

### 7.1 保存登录链（供代理上游使用）

```go
if savePath := os.Getenv("NC_SAVE_CHAIN"); savePath != "" {
    keyDER, _ := x509.MarshalPKCS8PrivateKey(key)
    payload := map[string]any{
        "chain": chain, "address": full, "uid": uidNum,
        "display_name": a.displayName,
        "identity": map[string]any{ "DisplayName": identity.DisplayName, ... },
        "key_pem": string(pem.EncodeToMemory(&pem.Block{Type:"PRIVATE KEY", Bytes:keyDER})),
    }
    b, _ := json.MarshalIndent(payload, "", "  ")
    os.WriteFile(savePath, b, 0o600)
    if os.Getenv("NC_SAVE_CHAIN_ONLY") != "" {
        os.Exit(0) // 只取链，不连服务器（链是一次性的，避免提前消费）
    }
}
```

### 7.2 打开 Trace / Dump

```go
Trace:    os.Getenv("NC_TRACE") != "",
DumpPath: os.Getenv("NC_DUMP"),
```

## 8. 新增实验命令

| 命令 | 作用 |
|---|---|
| `cmd/mockserver` | 最小服务端：验证官方客户端能否完成登录握手 |
| `cmd/replay2` | 快照回放服务端：区块请求-响应 + 网易私有通道应答 |
| `cmd/proxy2` | 双进程实时代理：客户端侧 listener + 上游 dial |
| `cmd/recinfo` | 录制包统计（包 ID → 包名 / 大小分布） |
| `cmd/cryptotest` | 离线验证加密密钥推导与解密 |

## 9. 物品 NBT / InventoryContent 相关补丁（2026-12-19）

### 9.1 `third_party/gophertunnel/minecraft/protocol/reader.go`

网易 1.21.130 的 `InventoryContent` 物品编码与旧标准 reader 有两处不一致：

```go
// 空槽在线上用 NetworkID = -1（单字节 0x01）表示，不是 0。
if x.NetworkID == 0 || x.NetworkID == -1 {
    // 按空气处理
}

// Reader.ItemInstance 的 extraData 是 int16(-1)+byte(version=1)+小端 NBT，
// 标准 NBT 解析会报 unexpected buffer end during operation: 'ReadTag'。
// 只需要 ItemType/Count/StackNetworkID 时可跳过 extraData 解析。
r.ByteSlice(&extraData)
if os.Getenv("NC_SKIP_ITEM_NBT") != "" {
    x.NBTData = nil
    x.CanBePlacedOn = nil
    x.CanBreak = nil
    return
}
```

跳过 NBT 后在发送 `UseItem`/`MobEquipment` 时为普通钻石剑补回
`NBTData: {"Damage": int32(0), "RepairCost": int32(0)}`。

### 9.2 `internal/dial/dial.go`：登录后收包泵

gophertunnel `PacketHook` 只在登录阶段拦截内部消费的包，`ContainerOpen` /
`InventoryContent` / `InventorySlot` / `InventoryTransaction` / `ItemStackResponse`
等游戏包进入 `ReadPacket()` 队列。nc 原来没有消费者，导致全部积压。

```go
func (c *Conn) inboundPump() {
    for {
        pk, err := c.inner.ReadPacket()
        if err != nil { return }
        c.dispatchInbound(pk)
    }
}
// Dial 成功返回前：
go c.inboundPump()
```

这条修复会影响本仓库早期所有“按键点击/开容器/开告示牌没有响应”的结论；
需要在修复后的 nc 上重测。

### 9.3 点击与改名相关（待完成验证）

- `MovePlayer` 只接受本机 `EntityRuntimeID`（同会话会收到其他实体 eid 的 MovePlayer，
  原逻辑会把它当成自己的坐标）；
- `NC_USE_EXISTING=1` 时开窗前不再 `clearHand()`（原逻辑会 `replaceitem ... air` 清掉物品）；
- 开窗前先发 `PlayerHotBar/MobEquipment` 选中物品所在热栏槽；
- `UseItem.HeldItem.StackNetworkID=0`、`HasNetworkID=false`；
- `BlockRuntimeID` 用官方抓包的 `2412608681`（调色板 `FindByName("anvil")` 得到 6521 不是同一个值）；
- 改名 `ItemStackRequest`：`Place(29/slot→0/1)`，随后 `CraftRecipeOptional{0,0}+Consume(0/1)+Place(61/50→12/0)`，
  `FilterStrings=[新名字]`、`FilterCause=3`，产出 SN 用 RequestID。
