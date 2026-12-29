# cache

[English](README.md) | 简体中文

纯 Lin、零依赖的并发内存缓存：支持 LRU / W-TinyLFU 准入、确定性 TTL、容量硬上限、统计信息与 Singleflight 请求合并。

- **零依赖**、**纯 Lin**（非测试源码零 `std.ffi` / `@Extern` / `@Link`）、**0 `unsafe`**。
- **固定 `String` 键 `Cache[V]`**：使用 `Map[String, I32]` 映射至 Arena 槽位，无需 `K: Eq + Hash` 泛型样板。
- **扁平 Arena `I32` 双向链表 LRU**（`src/lru.lin`）——零 `^Node` 指针图。
- **W-TinyLFU 准入**：`@NoGC` 4-bit Count-Min Sketch + 周期右移衰减（`src/sketch.lin`）。
- **单调时钟默认入口与确定性 TTL**：`Get`/`Set` 使用 `time.NowNanos() / 1_000_000`（免疫 NTP/DST 跳变）；`GetAt(key, nowMs)` / `SetAt(key, val, ttlMs, weight, nowMs)` 供确定性单测（模式 P7）。
- **并发安全**：实例级 `Channel[Bool]` 信号量互斥——禁用 `atomic` 自旋锁。
- **Singleflight**：同 key 并发 loader 仅执行一次；失败广播给当前等待者且不缓存。

## 快速开始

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
	// nowMs == expiresAt (1000) 即判定过期。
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

## API 参考

### 错误（`cache.CacheError`）

`CacheErrorKind`：`.InvalidConfig`、`.LimitExceeded`、`.Closed`、`.Internal`。

`CacheError.New(kind, message)` / `err.Kind()` / `err.ToString()`。

### 配置与类型（`cache.CacheOptions`、`CacheStats`、`EvictionPolicy`）

```lin
pub struct CacheOptions {
	pub capacity: I64 = 1024        // 必须 > 0
	pub maxWeight: I64 = 0          // 0 = 仅按条目数限制；负数拒绝
	pub policy: EvictionPolicy = .Lru // .Lru | .TinyLfu
	pub sketchWidth: I64 = 0        // 0 = 按 capacity 自动选择（有上限）
}
```

便捷构造：`CacheOptions.Default()`、`.New(capacity)`、`.Lru(capacity)`、`.TinyLfu(capacity)`。`Validate()` 返回 `Unit ! CacheError`，非法配置返回 `.InvalidConfig`。

`CacheStats`：`hits`、`misses`、`evictions`、`expirations`、`len`、`weight`（`I64`）；`CacheStats.Zero()` 返回全零。

`EvictionPolicy`：`.Lru` / `.TinyLfu`；`ToString()` 返回 `"lru"` / `"tiny-lfu"`。

### `Cache[V]`

`Cache[V]` 使用固定 `String` 键（`Map[String, I32]`），句柄可在协程间共享（boxed 状态由 `Channel[Bool]` 锁保护）。

| 方法 | 说明 |
| --- | --- |
| `Cache[V].New(opts: CacheOptions) -> Cache[V] ! CacheError` | 校验配置并创建空缓存。 |
| `Get(key) -> ?V` | 按单调时钟查询（`time.NowNanos() / 1_000_000`）。 |
| `GetAt(key, nowMs) -> ?V` | 确定性查询；`nowMs >= expiresAt` 即过期。 |
| `Set(key, val, ttlMs) -> Unit ! CacheError` | 使用单调时钟与单位权重 `1` 写入/覆盖。 |
| `SetAt(key, val, ttlMs, weight, nowMs) -> Unit ! CacheError` | 确定性带权重写入/覆盖。 |
| `Delete(key) -> Bool` | 删除键；存在返回 `true`。 |
| `DeleteAt(key, nowMs) -> Bool` | 确定性带过期感知的删除；存活条目返回 `true`，已过期条目会移除并计入 `expirations` 后返回 `false`。 |
| `PurgeExpiredAt(nowMs) -> I64` | 清理 `nowMs` 时刻已过期条目，返回清理数量。 |
| `Clear()` | 清空条目并重置 Sketch；累计统计保留。 |
| `Len() -> I64` | 当前存活条目数。 |
| `Stats() -> CacheStats` | 累计统计快照及当前 `len` / `weight`。 |

#### TTL 语义

- `ttlMs == 0` 表示**永不过期**。
- `ttlMs < 0` 返回 `.Err(.InvalidConfig)`，不修改已有条目。
- `ttlMs > 0` 计算 `expiresAt = nowMs + ttlMs`（饱和到 `I64_MAX`）。当 `nowMs >= expiresAt` 判定过期，因此 `nowMs == expiresAt` 即过期。
- 过期条目在 `GetAt` 时惰性删除（计入 `expirations` 与 `misses`），或由 `PurgeExpiredAt` 主动清理。

#### 容量与权重硬上限

- `capacity` 是存活条目数硬上限（`> 0`），每次写入后保证 `Len() <= capacity`。
- `maxWeight` 是可选总权重硬上限（`0` = 不限制）。`Set` 默认权重为 `1`；需要显式权重请用 `SetAt`。
- 单条 `weight > maxWeight` 在分配前即返回 `.Err(.LimitExceeded)`；`weight < 0` 返回 `.Err(.InvalidConfig)`。
- `.Lru` 策略：写入后从 LRU 尾部持续淘汰直到条目数与权重均满足上限。
- `.TinyLfu` 策略：新 key 将超出容量或权重上限时，比较候选 key 与 LRU 尾受害者的 4-bit Sketch 估算值，仅当候选估算值严格大于受害者时准入；被拒候选与淘汰受害者均计入 `evictions`。
- Sketch 维度：`sketchWidth == 0` 时自动取 `max(64, min(capacity * 4, 65536))`，固定深度 `4`；每 `width * 10` 次访问对所有 4-bit 计数器右移一位衰减（频率减半）。

### `Singleflight[V]`

| 方法 | 说明 |
| --- | --- |
| `Singleflight[V].New() -> Singleflight[V]` | 创建请求合并组。 |
| `Do(key, loader: () -> V ! CacheError) -> V ! CacheError` | Leader 在锁外执行 `loader`；同 key 并发调用者注册等待者 `Sender` 并接收同一结果。 |
| `InFlightCount() -> I64` | 当前在途 key 数量。 |
| `WaiterCount(key) -> I64` | 指定 key 已注册等待者数量。 |

失败结果广播给所有当前等待者并立即移除在途 key，后续调用会重新执行 `loader` 重试。成功结果**不会**被 `Singleflight` 缓存；leader 完成后下一次调用会再次执行 `loader`（如需结果缓存请与 `Cache` 组合）。

### `CountMinSketch` 与 `Lru[V]`

`CountMinSketch` 提供 `New(width, depth)`、`Width`、`Depth`、`SampleSize`、`Adds`、`Estimate(hash)`、`Add(hash)`、`Decay()`、`Reset()`；其中 `Add`/`Estimate`/`Decay`/`Reset` 为 `@NoGC`。`Lru[V]` 是内部使用的公开扁平 Arena 链表（`New`、`AllocNode`、`Remove`、`MoveToFront`、`KeyAt`、`ValAt`、`ExpiresAt`、`WeightAt`、`PrevAt`、`NextAt`、`SetVal`、`SetExpires`、`Clear`、`Len`、`TotalWeight`、`Head`、`Tail`）。

## 性能基线（实测）

隔离官方 Lin 0.20.2 工具链，`aarch64-macos`：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准 | Median | ± | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchCacheGetHit` | 1.1 us | 7.4% | 1.1 us | 0 B | 0 |
| `BenchCacheSetEvict` | 4.7 us | 12.2% | 4.4 us | 11 B | 0 |
| `BenchTinyLfuMix10k` | 22.0 ms | 395.8% | 49.0 ms | 0 B | 0 |
| `BenchPurgeExpired10k` | 31.7 ms | 23.9% | 35.0 ms | 0 B | 0 |

说明：`BenchTinyLfuMix10k` 每轮在 1,024 个轮转 key、容量 512 的 W-TinyLFU 缓存上执行 10,000 次混合 get/set；`BenchPurgeExpired10k` 测量写入 10,000 条 TTL=1 条目并在 `nowMs == expiresAt` 时刻全部清理的完整周期。数据为当前机器代表性实测，受主机负载与编译器代码生成影响。

## 测试覆盖

- **Layer 1**：LRU 淘汰顺序、覆盖写入排序、精确 TTL 边界（`nowMs == expiresAt`）、TTL 0 永不过期、Delete/Clear/Purge、W-TinyLFU 抗扫描污染（热点保留 8/8，LRU 为 0/8）、统计计数、单调时钟默认入口、Sketch 饱和/衰减。
- **Layer 2（对抗）**：`capacity <= 0`、负 `maxWeight`/TTL/weight/sketch 宽度、超大权重、空 key、时钟回拨、10,000 键集中过期清理、配置边界。
- **Layer 3**：300 步与朴素数组 LRU 参考模型逐步对拍（值、存在性、长度、权重与全部统计 100% 一致）；100,000 次混合操作压测保持 `Len() <= capacity` 与 `weight <= maxWeight`；8 协程 Singleflight 同冷 key（`loaderCalls == 1` 且 8 路同值）；4 协程失败传播 + 重试；6 协程混合读写通过 `--race`。
- **Layer 4**：4 个 `@Bench` 用例，均消费 `b.Keep` 防 DCE。

## 已知限制

- **仅内存**：不支持持久化（请用 `kv`），不支持分布式集群（请用 `redis`）。
- **精确键 Singleflight**：仅按精确 `String` key 合并；loader 内对**同一 key** 递归调用 `Do` 会等待自身而死锁。
- **Loader panic**：`Singleflight` 不捕获 loader panic；未捕获 panic 会中止调用并留下在途 key 记录。请保持 loader 不 panic，或在调用侧使用 `spawn recover`。
- **Singleflight 不缓存结果**：成功值不会由 `Singleflight` 保存；若需后续调用命中缓存请与 `Cache` 组合。
- **W-TinyLFU 变体**：使用单一扁平 LRU 链表 + 4-bit Count-Min Sketch 准入（未拆分 window/probation 段）；抗扫描污染已由测试验证，具体命中率与分段式 W-TinyLFU 会有差异。
- **默认权重**：`Set` 按每条权重 `1` 计；显式权重请使用 `SetAt`。
- **单调默认时钟**：`Get`/`Set` 使用 `time.NowNanos() / 1_000_000`（免疫 NTP/DST 跳变）；确定性测试请使用 `*At(nowMs)`。
- **`Clear` 保留统计**：清空条目与 Sketch，但累计 `CacheStats` 保留。
- **单实例全局锁**：同一 `Cache` 实例的所有操作通过单个 `Channel[Bool]` 信号量串行化；无数据竞争且实现简单，但极热单实例可能成为争用点，可按 key 分片到多个 `Cache` 实例。
- **固定 `String` 键**：`Cache[V]` 与 `Singleflight[V]` 使用固定 `String` 键（`Map[String, I32]`）以避免 `K: Eq + Hash` 样板。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
