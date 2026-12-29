# storage-kit

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency storage engine foundation for `Lin >= 0.22.0`. Designed as the shared L2 storage kernel for `lindb`, `lin-search`, `lin-mq`, `lin-s3`, `lin-tsdb`, and cross-platform offline caches (native, `x86_64-linux`, `wasm32-wasi`, and `js-none`).

## Core Components

- **Cross-Platform DIP Traits (`PageIo`, `BlockStore`)**:
  - `PageIo` decouples higher-level storage engines from OS/browser page storage (`PageSize`, `PageCount`, `ReadPageInto`, `WritePage`, `Sync`, `Truncate`, `Close`).
  - `MemPageIo` (cross-platform, zero OS dependencies) provides deterministic power-loss & corruption fault injection (`InjectShortWrite`, `CorruptByte`, `TruncateRawBytes`, `FailNextSync`).
  - `FilePageIo` (isolated behind `@file:When(BuildTarget.HAS_FS)`) provides durable random-access page I/O over `std.fs` with strict NUL-byte path rejection and atomic crash-safe truncation.
  - `MemBlockStore` implements `BlockStore` for named blocks with deterministic prefix listing.
- **Bounded 4 KiB / 8 KiB Clock Page Cache (`PageCache[P]`)**:
  - Single flat contiguous backing buffer (`capacity * pageSize` bytes, zero per-page GC heap objects).
  - Pin/Unpin reference counting, dirty-page tracking, Clock (second-chance) eviction, `PoolExhausted` protection when all frames are pinned, `FlushPage`/`FlushAll`/`Evict`, overflow-safe in-page read/write bounds, and thread-safe concurrency (`--race` clean).
- **Castagnoli CRC32C (`crc32c.lin`)**:
  - RFC 3720 / iSCSI polynomial `0x82F63B78` with `@NoGC` Slicing-by-8 `.rodata` table (`0 allocs/op`).
  - Strictly for public storage integrity framing (never for secret-dependent indexing).
- **CRC32C Write-Ahead Log & Crash Recovery (`WalMemoryLog`, `WalWriter`, `RecoverWalBytes`, `RecoverAndTruncateWalFile`)**:
  - Canonical 20-byte little-endian frame header `[magic:4="LWAL"][lsn:8][payloadLen:4][crc32c:4][payload:N]` where CRC32C covers `[lsn][payloadLen][payload]`.
  - Sequential append and group-commit `AppendBatch`, per-record anti-bomb `maxRecordBytes` guard, and crash recovery that accurately distinguishes clean EOF, torn tail headers/payloads (`truncatedTail`), and corruption (`corruptOffset`) without silently swallowing bad records.
- **Zero-GC Flat Byte Arena (`ByteArena`)**:
  - Chunked contiguous byte slabs returning compact value-type `ArenaSlice` handles (zero GC pointers per entry) with `Reset()` slab retention for zero-allocation epoch reuse and hard `maxTotalBytes` budgeting.
- **Immutable Sorted KV Segment & K-Way Compaction (`SegmentWriter`, `SegmentReader`, `CompactSegments`)**:
  - Strictly ascending sorted records with Tombstone markers, sparse tail index, and 32-byte dual-CRC32C footer (`"LSEG"`).
  - Zero-allocation binary search point lookups (`Get`) and newest-first K-way merge compaction with optional Tombstone dropping.

## Quick Example

```lin
import storage_kit

let mem = try storage_kit.MemPageIo.New(storage_kit.PAGE_SIZE_4K)
let pool = try storage_kit.PageCache.New(mem, 64)
let h = try pool.NewPage()
try pool.WriteFrameAt(h.frameId, 0, "hello-storage-kit".Bytes())
try pool.Unpin(h.pageId, true)
try pool.FlushAll()
```

## Benchmarks (`lin bench --samples 5`, `aarch64-macos`)

| Benchmark | Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCrc32c64KB` | `76.8 us` | `814.1 MB/s` | `0 B` | `0` |
| `BenchPageCacheHit4KB` | `205.8 ns` | `18.54 GB/s` | `0 B` | `0` |
| `BenchWalAppendBatch4KB` | `7.3 us` | `535.4 MB/s` | `0 B` | `0` |
| `BenchSegmentLookup` (1,000 keys) | `680.5 ns` | — | `0 B` | `0` |
| `BenchByteArenaAlloc1k` (1,000 × 32B) | `27.7 us` | `1.07 GB/s` | `0 B` | `0` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
