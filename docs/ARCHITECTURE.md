# storage Architecture (`v0.1.5`)

## 1. Position in the Lin Ecosystem DAG

`storage` is the **Tier 2 Data / Compute** shared L2 storage engine foundation with **zero external dependencies** (`[pure]`, `Lin >= 0.22.0`). It underpins `lindb`, `lin-redis`, `lin-s3`, and cross-platform caches across `native`, `x86_64-linux`, `wasm32-wasi`, and `js-none`.

```text
Upper Engines (lindb, lin-redis, lin-s3, lin-search, lin-tsdb)
  └── storage (0 external deps, pure Lin)
        ├── Layer 1 · Constants, Bounds & Integrity:
        │     src/types.lin (PAGE_SIZE_4K/8K, StorageError, ValidatePageSize, PathHasNul),
        │     src/crc32c.lin (@NoGC Castagnoli 0x82F63B78 Slicing-by-8)
        ├── Layer 2 · Cross-Platform Storage DIP & Fault Injection:
        │     src/page_io.lin (PageIo, BlockStore, MemPageIo, MemBlockStore),
        │     src/file_page_io.lin (@file:When(BuildTarget.HAS_FS) FilePageIo)
        ├── Layer 3 · Memory & Buffer Management:
        │     src/arena.lin (ByteArena, ArenaSlice — flat zero-GC byte slabs),
        │     src/page_cache.lin, src/page_cache_ops.lin (PageCache[P] Clock pool)
        └── Layer 4 · Durability & Immutable Sorted Storage:
              src/wal.lin (LWAL 20B frame codec, WalMemoryLog, RecoverWalBytes),
              src/wal_file.lin (@file:When(BuildTarget.HAS_FS) WalWriter, RecoverAndTruncateWalFile),
              src/segment.lin (LSEG dual-CRC32C sorted KV segment + K-way CompactSegments)
```

## 2. Core Contracts & Invariants

- **DIP Traits (`PageIo` & `BlockStore`)**:
  - `PageIo` abstracts random-access fixed-size pages (`PageSize`, `PageCount`, `ReadPageInto`, `WritePage`, `Sync`, `Truncate`, `Close`). `MemPageIo` supports deterministic crash & corruption fault injection (`InjectShortWrite`, `CorruptByte`, `TruncateRawBytes`, `FailNextSync`).
  - `FilePageIo` (compile-gated on `BuildTarget.HAS_FS`) rejects NUL bytes in file paths (`PathHasNul`) and enforces crash-safe truncation.
- **Flat Contiguous `PageCache[P]` (Clock Eviction)**:
  - Allocates a single flat `capacity * pageSize` backing byte buffer (`MIN_PAGE_SIZE = 512`, `MAX_PAGE_SIZE = 65536`, `MAX_POOL_FRAMES = 1_048_576`) so buffer frames create zero per-page GC heap objects.
  - Enforces pin/unpin reference counting, dirty-page tracking, second-chance Clock eviction, and `--race`-clean synchronization.
- **CRC32C WAL Framing (`LWAL`)**:
  - Canonical 20-byte LE frame header: `[magic:"LWAL"][lsn:8][payloadLen:4][crc32c:4][payload:N]`, where CRC32C covers `[lsn][payloadLen][payload]`.
  - `RecoverWalBytes` distinguishes clean EOF, torn tail headers/payloads (`truncatedTail`), and mid-log corruption (`corruptOffset`) without silently swallowing bad records.
- **Flat `ByteArena` & Immutable Sorted `Segment` (`LSEG`)**:
  - `ByteArena` allocates compact value-type `ArenaSlice` handles inside contiguous chunks (`DEFAULT_ARENA_CHUNK_BYTES = 64 KiB`, `DEFAULT_ARENA_MAX_BYTES = 256 MiB`) with `Reset()` slab retention.
  - `SegmentWriter`/`SegmentReader` store strictly ascending KV records + Tombstones with a sparse tail index (`DEFAULT_SEGMENT_INDEX_INTERVAL = 16`) and 32-byte dual-CRC32C `"LSEG"` footer for zero-alloc binary search `Get` and newest-first K-way `CompactSegments`.

## 3. Failure Modes & Degradation

| Failure Mode | Handling / Degradation |
| :--- | :--- |
| All buffer frames pinned during page fetch | Returns `StorageError` (`PoolExhausted`) instead of evicting pinned frames or deadlocking. |
| Torn WAL tail after crash | `RecoverWalBytes` / `RecoverAndTruncateWalFile` returns all valid prefix records and explicitly reports `truncatedTail` for deterministic truncation. |
| Bit-flipped WAL frame or corrupted `LSEG` footer | Rejected fail-closed via CRC32C mismatch (`corruptOffset` / `StorageError`) before exposing corrupted bytes. |
| Oversized WAL record or arena exhaustion | Bounded pre-allocation via `maxRecordBytes` (`DEFAULT_MAX_WAL_RECORD_BYTES = 16 MiB`), `DEFAULT_MAX_SEGMENT_ENTRY_BYTES = 16 MiB`, and `ByteArena` `maxTotalBytes`. |
| Non-FS targets (`wasm32-wasi`, `js-none`) | `file_page_io.lin` and `wal_file.lin` are gated behind `@file:When(BuildTarget.HAS_FS)`; memory/cache/WAL-codec/arena/segment APIs work everywhere. |

## 4. Explicit Non-Goals

- **No SQL parser, B+Tree, or MVCC transaction manager**: Higher-level indexing and transactions live in `lindb` on top of `storage`.
- **No secret-dependent hashing**: `crc32c.lin` is strictly for public storage integrity framing, never cryptographic MACs or secret-indexed tables.
- **No OS-specific `io_uring` / `O_DIRECT` FFI**: `storage` stays 100% zero-dependency pure Lin.
