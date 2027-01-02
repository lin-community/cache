# cache

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency concurrent in-memory cache with LRU / W-TinyLFU admission, deterministic TTL, hard capacity limits, statistics, and Singleflight request coalescing.

- **Zero dependencies**, **pure Lin** (no `std.ffi` / `@Extern` / `@Link` in non-test source), **0 `unsafe`**, compatible with **Lin 0.22.0** (`0.2.6`).
- **Fixed `String` key `Cache[V]`** backed by `Map[String, I32]` mapped to flat arena slots (no `K: Eq + Hash` generic boilerplate).
- **Flat Arena `I32` doubly linked LRU** (`src/lru.lin`) — no `^Node` pointer graph.
- **W-TinyLFU admission** backed by a `@NoGC` 4-bit Count-Min Sketch with periodic right-shift decay (`src/sketch.lin`).
- **Monotonic clock defaults & deterministic TTL**: `Get`/`Set` use `time.NowNanos() / 1_000_000` (immune to NTP/DST jumps) with an atomic `hasExpiring` fast path that skips clock syscalls when no TTL entries exist; `GetAt(key, nowMs)` / `SetAt(key, val, ttlMs, weight, nowMs)` provide deterministic testing (Pattern P7).
- **Concurrency**: adaptive spin+yield `CacheLock` backed by `core.atomic.Bool` (zero closure allocations on hot paths; no-op lock on single-threaded targets) plus lock-striped **`ShardedCache[V]`** (default 32 shards, up to 256) to eliminate single-lock contention across cores.
- **Singleflight** coalesces concurrent loader calls per key; failures are propagated to current waiters and never cached.

## Quickstart

```lin
import cache
import std.testing

fun Demo(t: ^testing.Test) {
	let opts = CacheOptions{ capacity: 256; policy: .TinyLfu }
	let c = match Cache[I64].New(opts) {
		.Ok(v) => v
		.Err(e) => panic ("cache new failed: " + e.ToString())
	}
	match c.SetAt("answer", 42, 1000, 1, 0) {
		.Ok(_) => .()
		.Err(e) => panic ("set failed: " + e.ToString())
	}
	// nowMs == expiresAt (1000) is expired.
	match c.GetAt("answer", 999) {
		.Some(v) => t.Equal(v, 42, "live value")
		.None => t.Fail("unexpected miss")
	}
	match c.GetAt("answer", 1000) {
		.None => .()
		.Some(_) => t.Fail("should expire at nowMs == expiresAt")
	}
	let s = c.Stats()
	t.Equal(s.hits, 1, "hits")
	t.Equal(s.expirations, 1, "expirations")
}

fun Coalesce(t: ^testing.Test) {
	let sf = Singleflight[I64].New()
	let loader: () -> I64 ! CacheError = () => .Ok(7)
	match sf.Do("cold-key", loader) {
		.Ok(v) => t.Equal(v, 7, "loader value")
		.Err(e) => t.Fail("singleflight failed: " + e.ToString())
	}
}
```

## API Reference

### Errors (`cache.CacheError`)

`CacheErrorKind`: `.InvalidConfig`, `.LimitExceeded`, `.Closed`, `.Internal`.

`CacheError.New(kind, message)` / `err.Kind()` / `err.ToString()`.

### Options & Types (`cache.CacheOptions`, `CacheStats`, `EvictionPolicy`)

```lin
pub struct CacheOptions {
	pub capacity: I64 = 1024        // must be > 0
	pub maxWeight: I64 = 0          // 0 = only entry count is limited; negative rejected
	pub policy: EvictionPolicy = .Lru // .Lru | .TinyLfu
	pub sketchWidth: I64 = 0        // 0 = auto from capacity (clamped)
}
```

Convenience constructors: `CacheOptions.Default()`, `.New(capacity)`, `.Lru(capacity)`, `.TinyLfu(capacity)`. `Validate()` returns `Unit ! CacheError` with `.InvalidConfig` on bad values.

`CacheStats`: `hits`, `misses`, `evictions`, `expirations`, `len`, `weight` (`I64`). `CacheStats.Zero()` returns all zeros.

`EvictionPolicy`: `.Lru` or `.TinyLfu`; `ToString()` returns `"lru"` / `"tiny-lfu"`.

### `Cache[V]`

A `Cache[V]` handle uses fixed `String` keys (`Map[String, I32]`) and is shareable across coroutines (boxed state guarded by `CacheLock`).

| Method | Description |
| --- | --- |
| `Cache[V].New(opts: CacheOptions) -> Cache[V] ! CacheError` | Validate options and create an empty cache. |
| `Get(key) -> ?V` | Monotonic-clock lookup (`time.NowNanos() / 1_000_000`). |
| `GetAt(key, nowMs) -> ?V` | Deterministic lookup; expired when `nowMs >= expiresAt`. |
| `Set(key, val, ttlMs) -> Unit ! CacheError` | Insert/overwrite with unit weight using the monotonic clock. |
| `SetAt(key, val, ttlMs, weight, nowMs) -> Unit ! CacheError` | Deterministic insert/overwrite with explicit weight. |
| `Delete(key) -> Bool` | Remove key; returns `true` if it was present. |
| `DeleteAt(key, nowMs) -> Bool` | Deterministic expiry-aware delete; returns `true` for a live entry, or removes an expired entry, increments `expirations`, and returns `false`. |
| `PurgeExpiredAt(nowMs) -> I64` | Remove all entries expired at `nowMs`; returns count. |
| `Clear()` | Drop all entries and reset the sketch; cumulative stats remain. |
| `Len() -> I64` | Current live entry count. |
| `Stats() -> CacheStats` | Snapshot of cumulative counters plus current `len` and `weight`. |

#### TTL semantics

- `ttlMs == 0` means **never expire**.
- `ttlMs < 0` returns `.Err(.InvalidConfig)` and leaves the entry unchanged.
- `ttlMs > 0` sets `expiresAt = nowMs + ttlMs` (saturating at `I64_MAX`). An entry is expired when `nowMs >= expiresAt`, so `nowMs == expiresAt` is expired.
- Expired entries are removed lazily on `GetAt` (counted as `expirations` + `misses`) or eagerly by `PurgeExpiredAt`.

#### Capacity and weight limits

- `capacity` is a hard limit on live entries (`> 0`). Every insert enforces `Len() <= capacity`.
- `maxWeight` is an optional hard limit on the sum of entry weights (`0` = unlimited). `Set` uses a default weight of `1`; use `SetAt` for explicit weights.
- A single entry with `weight > maxWeight` is rejected with `.Err(.LimitExceeded)` before allocation; `weight < 0` returns `.Err(.InvalidConfig)`.
- Under `.Lru`, inserts evict the least-recently-used tail until both limits hold.
- Under `.TinyLfu`, when a new key would exceed capacity or weight, its 4-bit sketch estimate is compared with the LRU tail victim; the candidate is admitted only when its estimate is strictly greater. Rejected candidates and evicted victims increment `evictions`.
- Sketch dimensions: auto width `max(64, min(capacity * 4, 65536))` when `sketchWidth == 0`, fixed depth `4`; every `width * 10` accesses all 4-bit counters are right-shifted by one (halving frequencies).

### `ShardedCache[V]`

Lock-striped concurrent cache partitioning keys across independent `Cache[V]` shards (`DEFAULT_SHARD_COUNT = 32`, `MAX_SHARD_COUNT = 256`).

| Method | Description |
| --- | --- |
| `ShardedCache[V].New(opts) -> ShardedCache[V] ! CacheError` | Create a sharded cache with up to 32 stripes (clamped to `capacity` / `maxWeight`). |
| `ShardedCache[V].WithShards(opts, shardCount) -> ShardedCache[V] ! CacheError` | Create a sharded cache with `shardCount` in `[1, 256]`, distributing capacity and weight evenly. |
| `ShardCount() -> I64` | Active number of lock stripes. |
| `Get` / `GetAt` / `Set` / `SetAt` / `Delete` / `DeleteAt` | Routed by mixed key hash to the owning shard. |
| `PurgeExpiredAt(nowMs) -> I64` / `Clear()` / `Len() -> I64` / `Stats() -> CacheStats` | Aggregate maintenance and snapshot across all shards. |

### `Singleflight[V]`

| Method | Description |
| --- | --- |
| `Singleflight[V].New() -> Singleflight[V]` | Create a coalescing group. |
| `Do(key, loader: () -> V ! CacheError) -> V ! CacheError` | Leader runs `loader` outside the lock; concurrent callers for the same key register a waiter `Sender` and receive the same result. |
| `InFlightCount() -> I64` | Number of keys currently in flight. |
| `WaiterCount(key) -> I64` | Number of registered waiters for `key`. |

Failures are broadcast to all current waiters and the in-flight key is removed immediately, so the next call retries `loader`. Successful results are **not** cached by `Singleflight`; once the leader completes, a later call invokes `loader` again (compose with `Cache` for result caching).

### `CountMinSketch` and `Lru[V]`

`CountMinSketch` exposes `New(width, depth)`, `Width`, `Depth`, `SampleSize`, `Adds`, `Estimate(hash)`, `Add(hash)`, `Decay()`, `Reset()`; `Add`, `Estimate`, `Decay`, `Reset` are `@NoGC`. `Lru[V]` is the public flat-arena list used internally (`New`, `AllocNode`, `Remove`, `MoveToFront`, `KeyAt`, `ValAt`, `ExpiresAt`, `WeightAt`, `PrevAt`, `NextAt`, `SetVal`, `SetExpires`, `Clear`, `Len`, `TotalWeight`, `Head`, `Tail`).

## Performance Baselines

Measured with the official **Lin 0.22.0** toolchain on `aarch64-macos` (`cache 0.2.6`, `--opt speed`):

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | Median | ± | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchCacheGetHit` | 88.0 ns | 0.9% | 87.6 ns | 0 B | 0 |
| `BenchCacheSetEvict` | 637.6 ns | 4.5% | 639.0 ns | 0 B | 0 |
| `BenchTinyLfuMix10k` | 2.0 ms | 1.3% | 2.0 ms | 0 B | 0 |
| `BenchPurgeExpired10k` | 2.9 ms | 1.2% | 2.9 ms | 0 B | 0 |

Notes: `BenchTinyLfuMix10k` runs 10,000 mixed get/set operations per iteration over 1,024 rotating keys with capacity 512; `BenchPurgeExpired10k` measures a full cycle of filling 10,000 TTL-1 entries plus purging them at `nowMs == expiresAt`. Results vary by host load and compiler codegen; these are real local measurements from a representative run, not hard-coded targets.

### S-Tier Concurrent Stress & Fault-Injection Summary (`0.2.6`)

Verified with a standalone `62.155 s` wall-clock concurrent stress and fault-injection harness on `aarch64-macos` (`lin 0.22.0 --opt speed`, 6 mixed workers + 1 fault coordinator spawning 8-way Singleflight stampede bursts across `Cache` LRU/TinyLFU, 32-shard `ShardedCache`, and `Singleflight`):

- **Throughput**: `40,946,688` total ops (`658,783 ops/s`, `63.94 MB/s` payload+key throughput)
- **Latency** (`638,148` sampled ops): `p50 = 1.01 us`, `p95 = 2.01 us`, `p99 = 5.01 us`
- **Memory**: `16.52 MiB` peak RSS (`17,317,888 B`), `0` page faults/swaps, `0` leaks
- **Fault Injection & Recovery**: `384` fault waves (`768` 8-way Singleflight stampede collapses including `384` injected loader failures cleanly propagated and recovered; `384` capacity-thrash scan floods with W-TinyLFU maintaining `99.95%` hit rate; `1,702,851` expired entries purged; `1,701,542` negative-TTL / oversized-weight faults rejected cleanly), **`0` unexpected errors or panics**
- **Scope note**: Run locally on `aarch64-macos`; a 24h `x86_64-linux` soak was not executed on macOS.

## Test Coverage

- **Layer 1**: LRU eviction order, overwrite ordering, exact TTL boundary (`nowMs == expiresAt`), TTL 0 never-expire, Delete/Clear/Purge, W-TinyLFU scan resistance (8/8 hot retained vs 0/8 for LRU), stats, monotonic defaults, sketch saturation/decay, `ShardedCache` bounds and atomic `hasExpiring` transitions.
- **Layer 2 (adversarial)**: `capacity <= 0`, negative `maxWeight`/TTL/weight/sketch width, oversized weight, empty keys, clock rollback, 10,000-key mass expiry purge, config bounds.
- **Layer 3**: 300-step differential against a naive array LRU reference (values, presence, length, weight, and all stats compared every step); 100,000-operation mixed stress with `Len() <= capacity` and `weight <= maxWeight`; 8-coroutine Singleflight coalescing (`loaderCalls == 1`, all 8 get the same value); 4-coroutine failure propagation + retry; 6-coroutine & 8-coroutine mixed read/write/delete/evict concurrency on `Cache` and `ShardedCache` passing `--race`.
- **Layer 3+ (S-tier golden fault-injection, `src/cache_s_fault_test.lin`)**: 24-caller Singleflight thundering-herd stampede collapse (`loaderCalls == 1` + cache-aside hit); 16-caller injected error propagation + immediate recovery wave + multi-key fault isolation; LRU vs W-TinyLFU & `ShardedCache` capacity-thrash scan-pollution resistance with oversized/negative-weight fault rejection and `Stats()` monotonicity; TTL boundary/saturation/overwrite-refresh/negative-TTL edge cases and 8-worker concurrent TTL expiration storm + `PurgeExpiredAt` sweepers under `--race`.
- **Layer 4**: 4 `@Bench` benchmarks with `b.Keep` result consumption and no dead-code elimination.

## Known Limitations

- **In-memory only**: no persistence (use `kv`) and no distributed/cluster cache (use `redis`).
- **Exact-key Singleflight**: `Singleflight` only coalesces exact `String` keys; a loader that recursively calls `Do` for the *same* key on the same thread/coroutine will deadlock waiting on itself.
- **Loader panics**: `Singleflight` does not catch loader panics; an uncaught panic aborts the call and leaves the in-flight key registered. Keep loaders non-panicking or use `spawn recover` at the call site.
- **No result caching in Singleflight**: successful values are not stored by `Singleflight`; wrap with `Cache` if repeated calls should hit a cache.
- **W-TinyLFU variant**: admission uses a single flat LRU list plus the 4-bit Count-Min Sketch (no separate window/probation segments). Scan resistance is verified by tests; exact hit ratios differ from segmented W-TinyLFU implementations.
- **Default weight**: `Set` accounts weight `1` per entry; use `SetAt` for explicit weights.
- **Monotonic default clock**: `Get`/`Set` use `time.NowNanos() / 1_000_000` (immune to NTP/DST jumps); use the `*At(nowMs)` variants for deterministic testing.
- **`Clear` preserves stats**: entries and sketch are reset, cumulative `CacheStats` are retained.
- **Single-instance lock vs sharding**: all operations on one `Cache` instance serialize through a single `CacheLock`. For high multi-core write concurrency, use `ShardedCache[V]` (default 32 lock stripes, up to 256).
- **Fixed `String` keys**: `Cache[V]` and `Singleflight[V]` use fixed `String` keys (`Map[String, I32]`) to avoid `K: Eq + Hash` boilerplate.

## License

Apache-2.0. See [LICENSE](LICENSE).
