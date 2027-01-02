# storage

[English](README.md) | 简体中文

面向 `Lin >= 0.22.0` 的纯 Lin、零外部依赖 L2 存储引擎底座库，为 `lindb`、`lin-search`、`lin-mq`、`lin-s3`、`lin-tsdb` 及跨端离线缓存（原生、`x86_64-linux`、`wasm32-wasi`、`js-none`）提供共享底层存储原语。

## 核心模块

- **跨端 DIP 存储契约（`PageIo`、`BlockStore`）**：
  - `PageIo` 通过依赖倒置解耦上层引擎与底层存储介质（`PageSize`、`PageCount`、`ReadPageInto`、`WritePage`、`Sync`、`Truncate`、`Close`）。
  - `MemPageIo`（零 OS 依赖，全目标可用）内置确定性故障注入（半写断电 `InjectShortWrite`、字节翻转 `CorruptByte`、非对齐截断 `TruncateRawBytes`、`FailNextSync`）。
  - `FilePageIo`（严格隔离于 `@file:When(BuildTarget.HAS_FS)`）基于 `std.fs` 提供随机页持久化、NUL 路径拦截与临时文件原子截断。
  - `MemBlockStore` 实现 `BlockStore` 命名块读写与有序前缀列举。
- **4 KiB / 8 KiB 有界 Clock 缓冲池（`PageCache[P]`）**：
  - 单块扁平连续字节池（`capacity * pageSize`，零单页 GC 托管对象）。
  - 支持 Pin/Unpin 引用计数、Dirty 脏页追踪、Clock 二次机会淘汰、全 Pin 时明确返回 `PoolExhausted`、`FlushPage`/`FlushAll`/`Evict`、无溢出减法页内边界校验与 `--race` 并发安全。
- **Castagnoli CRC32C（`crc32c.lin`）**：
  - RFC 3720 / iSCSI 多项式 `0x82F63B78`，`@NoGC` Slicing-by-8 `.rodata` 查表实现（`0 allocs/op`），仅用于公开存储帧完整性校验。
- **CRC32C 预写日志与崩溃恢复（`WalMemoryLog`、`WalWriter`、`RecoverWalBytes`、`RecoverAndTruncateWalFile`）**：
  - 严格 20 字节小端帧头 `[magic:4="LWAL"][lsn:8][payloadLen:4][crc32c:4][payload:N]`，CRC32C 覆盖 `[lsn][payloadLen][payload]`。
  - 支持顺序追加与组提交 `AppendBatch`、单帧 `maxRecordBytes` 防炸弹上限，恢复期精确识别正常 EOF、尾页半写截断（`truncatedTail`）与位翻转/魔数/LSN 回退损坏（`corruptOffset`），绝不静默吞坏数据。
- **零 GC 扁平字节 Arena（`ByteArena`）**：
  - 分块连续字节池，返回紧凑值类型句柄 `ArenaSlice`（零 GC 指针），`Reset()` 保留已分配分块实现零分配复用，并强制 `maxTotalBytes` 硬预算。
- **不可变有序 KV Segment 与多路归并压缩（`SegmentWriter`、`SegmentReader`、`CompactSegments`）**：
  - 严格升序键值写入与 `Tombstone` 删除标记、尾部稀疏索引与 32 字节双 CRC32C Footer（`"LSEG"`）。
  - 稀疏二分零分配点查（`Get`）及按「新→旧」优先级多路归并压缩（可选清除或保留 `Tombstone`）。

## 实测基准（`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3`，`aarch64-macos`）

| 基准项 | 中位数 | 吞吐 | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCrc32c64KB` | `5.6 us` | `10.99 GB/s` | `0 B` | `0` |
| `BenchPageCacheHit4KB` | `194.8 ns` | `19.58 GB/s` | `0 B` | `0` |
| `BenchPageCacheZeroCopyRead4KB` | `137.8 ns` | `27.68 GB/s` | `0 B` | `0` |
| `BenchPageCacheZeroCopyWriteDeferredSeal4KB` | `161.5 ns` | `23.61 GB/s` | `16 B` | `1` |
| `BenchWalAppendBatch4KB` | `3.2 us` | `1.19 GB/s` | `0 B` | `0` |
| `BenchSegmentLookup`（1,000 条） | `532.0 ns` | — | `0 B` | `0` |
| `BenchByteArenaAlloc1k`（1,000 × 32B） | `29.1 us` | `1.02 GB/s` | `0 B` | `0` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
