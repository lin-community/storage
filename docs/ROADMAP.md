# storage Roadmap

## Current Status (`v0.1.5` — Grade `A`)

- **Toolchain**: Verified on `Lin 0.22.0` (`aarch64-macos`), zero external dependencies, pure Lin (`native`, `x86_64-linux`, `wasm32-wasi`, `js-none`).
- **Benchmarks (`Lin 0.22.0 --opt speed --time 100ms --samples 3`, `aarch64-macos`)**:
  - `BenchCrc32c64KB`: `5.6 us` (`10.99 GB/s`, `0 B / 0a`)
  - `BenchPageCacheHit4KB`: `194.8 ns` (`19.58 GB/s`, `0 B / 0a`)
  - `BenchPageCacheZeroCopyRead4KB`: `137.8 ns` (`27.68 GB/s`, `0 B / 0a`)
  - `BenchPageCacheZeroCopyWriteDeferredSeal4KB`: `161.5 ns` (`23.61 GB/s`, `16 B / 1a`)
  - `BenchWalAppendBatch4KB`: `3.2 us` (`1.19 GB/s`, `0 B / 0a`)
  - `BenchSegmentLookup` (1,000 keys): `532.0 ns` (`0 B / 0a`)
  - `BenchByteArenaAlloc1k`: `29.1 us` (`1.02 GB/s`, `0 B / 0a`)

## Evolution Stages & Dependency Prerequisites

| Stage | Target Scope | Dependency Prerequisites |
| :--- | :--- | :--- |
| **Stage 1 (Done · `0.1.x`)** | `PageIo`/`BlockStore` DIP, `MemPageIo` fault injector, `FilePageIo`, 4KB/8KB `PageCache[P]`, `@NoGC` CRC32C, `LWAL` WAL + crash recovery, `ByteArena`, `LSEG` sorted segment + K-way compaction | `Lin >= 0.22.0` (`core.cpu` / `std.fs`) |
| **Stage 2 (Next · `0.2.0`)** | Bloom filter block in `LSEG` segments for fast negative point lookups; sharded `PageCache` stripe locks for multi-core scalability; optional hardware CRC32C acceleration with portable Slicing-by-8 fallback | `semver-check 0 breaking` on `0.1.x` DIP traits (`PageIo`, `BlockStore`) |
| **Stage 3 (Pre-1.0 · `0.3.x`)** | Streaming multi-segment manifest + leveled compaction scheduler reusable by `lindb` and time-series/search engines | `lindb` & `lin-s3` workload feedback |

## Quality Tier Exit Criteria (S / A / B / C)

- **Grade C (Prototype)**: Basic in-memory cache and WAL structs compile; no fault injection or crash-recovery verification.
- **Grade B (Usable)**: `FilePageIo`, `PageCache`, WAL recovery, and `Segment` tests pass; lacks sanitizer/cross-target or benchmark discipline.
- **Grade A (Current · `0.1.5`)**: Zero external deps, `0` FFI, `<= 600L` per non-test file, `100%` `// SAFETY:`, `fmt`/`check --deny-warnings --include-tests`/`test` (def/`--opt speed`/`--race` + `--ubsan` if `unsafe`), `semver-check 0 breaking`, `publish --dry-run` pass, Tier 2 four-piece docs complete.
- **Grade S (Flagship Target)**: All Grade A criteria plus >=60s multi-worker concurrent `PageCache` + WAL + `Segment` stress & power-loss/corruption fault-injection soak (`MemPageIo` + file-backed) with 0 data loss/errors/leaks and bounded RSS.
