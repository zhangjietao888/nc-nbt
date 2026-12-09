# 工具说明

这些是为了研究网易租赁服协议/NBT 写入而写的辅助工具，**不是 ncbuilder 的生产代码**。

| 工具 | 语言 | 用途 |
|---|---|---|
| `sniffer_android.go` | Go | Android AF_PACKET 抓包器（绑定 ifindex=0 抓所有网卡，输出 classic pcap，需要 root/CAP_NET_RAW） |
| `build_android.sh` | bash | 交叉编译所有实验命令（android/arm64 + 主机版） |
| `net_redirect.sh` | Android sh | 用 `iptables -m owner --uid-owner <游戏uid>` 把游戏的 UDP 18073 定向到本机代理，避免代理自身流量被重定向 |
| `pcap_analyze.py` | Python | 解析 classic pcap：以太网帧 + raw IP（VPN/tun）双兼容；统计 TCP/UDP 流、搜字符串、导出指定端口 UDP 载荷 |
| `pyrpc_decode.py` | Python | 解码网易私有通道（包 ID=200，varint+MessagePack）帧，输出事件名与内容 |
| `dbg_decode.go` | Go | 从 `NC_RECORD` 录制文件里解码 StartGame / ChunkRadiusUpdated / NetworkChunkPublisherUpdate 等关键包 |

## 典型用法

```bash
# 1) 交叉编译
./build_android.sh

# 2) Android root shell：抓包（30 秒）
setsid sh -c '/data/local/tmp/sniffer_arm64 /data/local/tmp/cap.pcap >/dev/null 2>&1 & \
  P=$!; sleep 30; kill -INT $P; cp /data/local/tmp/cap.pcap /sdcard/Download/'

# 3) 分析 pcap（手机/PC 均可）
python3 pcap_analyze.py /sdcard/Download/cap.pcap
python3 pcap_analyze.py cap.pcap --dump-udp 18073 --out frames.bin

# 4) 抓取/解码网易私有通道
#    先用 nc 录双向包：NC_TRACE=1 NC_DUMP=/tmp/join.dump nc ...
python3 pyrpc_decode.py /tmp/join.dump

# 5) 录制包统计+结构解码
go run ./cmd/recinfo /tmp/rec.bin
go run ./tools/dbg_decode.go /tmp/rec.bin
```

## 抓包环境要点

- Android 上 AF_PACKET 需要 root 或 `CAP_NET_RAW`；
- 官方客户端窗口设置了 `FLAG_SECURE`，无法截屏/读屏，只能靠 pcap 与日志；
- 如果手机开着 VPN/加速器，包会走 `tun`，pcap 里可能没有以太网头——`pcap_analyze.py`
  会自动识别「raw IP」帧，避免误判为「抓不到流量」。
