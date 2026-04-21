# 实验总结

2026-04-21


## 负载设计

### 通用实验参数

除特别说明外，本文结果统一采用下列参数：

| 参数 | 数值 |
|---|---:|
| workers | 16 |
| tasks per worker | 50 |
| 总逻辑任务数 | 800 |
| max retries | 2 |
| branches | 8 / 16 |
| common keys | 8 |
| branch retouch keys | 2 |
| hot buckets | 8 |
| hot keys | 8 |
| task seed | 20260425 |

为保证公平，`baseline` 与 `tree` 使用同一批由 `task_seed` 生成的任务实例；同一组对比中的 key 空间、分支数、热点规模均保持一致。

### 业务语义与场景示例

可以把负载理解为一个“多候选方案生成与落库”的 agent 工作流：

1. `root` 先读取共享上下文，例如用户历史、任务描述、外部约束。
2. 每个 `branch` 再读取自己的 `hint` 与少量 `retouch` key，例如“候选方案提示词”“局部修订依据”。
3. 每个 `branch` 都尝试生成自己认为最优的候选结果，并写入真实业务 key，例如 `plan.hint_key`。
4. 系统通过 `TWINNER` 选出 winner 分支。
5. 只让 winner 在短认证后进入最终提交。

这里的 `retouch` 可以理解为“分支为细化候选方案而额外读取的少量局部上下文”，例如：

- 某个分支为了写“营销文案 A”，会额外读取品牌语气约束。
- 另一个分支为了写“营销文案 B”，会额外读取最新热点词库。

这些 key 不属于 root 共享上下文，但会影响 branch 的候选结果。

### 场景定义

| 场景 | 说明 |
|---|---|
| `traditional_txn` | 普通单路径 OCC 事务基线。 |
| `agent_probing` | root 共享上下文只读一次；各 branch 做 probing；winner 再写入并提交。 |
| `agent_speculative` | 每个 branch 都对真实业务 key 做 speculative write。TREE 中 loser 写只进入 branch 私有写集；baseline 中 loser 写走真实事务写路径再 abort。 |
| `agent_spec_shortcert` | 与上面相同，但 baseline 的 winner final txn 只重读 truly strict 依赖，不再全量 replay。 |
| `agent_tree_ablation` | 只比较 TREE 内部不同 strict 分类方式，分析收益来源。 |

### 协议对比

#### TREE

1. `TSTART`
2. root 读取共享上下文
3. `TBRANCH`
4. 每个 branch 读取 `hint` / `retouch`
5. speculative 场景下，branch 直接对真实业务 key 执行 `TPUT`
6. `TWINNER`
7. winner 对真实 key 做一次 refresh，重绑版本依赖锚点
8. `TCOMMIT` 只严格验证 winner-path 上的 strict read 与 final writes

#### 传统 speculative baseline

1. 每个 probe branch 都启动真实事务：`START -> 读 shared/hint/retouch -> PUT -> ABORT`
2. winner 再启动一个 final txn：重读依赖、再写一次、提交

#### baseline-short-certify

1. probe 阶段与传统 speculative baseline 相同
2. 但 winner final txn 不再重放所有读取，只重读 truly strict 依赖

它的意义不是说“传统事务天然就有 truly strict 分类”，而是人为给 baseline 一个尽量优化后的短认证版，用来回答：

- TREE 相对“传统全 replay”快多少
- TREE 相对“传统尽量优化后的短认证”还快多少

## 评估指标

| 指标 | 含义 |
|---|---|
| `throughput` | 每秒成功完成的逻辑任务数，衡量系统最终交付的有效工作量。 |
| `attempt_tps` | 每秒真实事务尝试数。这个口径更接近 `db_test.py` 中传统 TPS，因为它统计的是物理事务尝试，而不是成功的逻辑任务。 |
| `success%` | 逻辑任务在重试后的最终成功率。 |
| `retries` | 每个逻辑任务的平均重试次数。 |
| `p95_ms` | 逻辑任务端到端延迟的 P95。 |
| `verify` | 最终 key 值校验结果。 |

## 实验结果

### 分支数 = 8

| 场景 | 模式 | tasks | attempt_tps | throughput | success% | retries | p95_ms | verify |
|---|---|---:|---:|---:|---:|---:|---:|---|
| traditional_txn | baseline | 800 | 2174.6 | 885.6 | 77.4 | 0.90 | 25.645 | PASS |
| traditional_txn | tree | 800 | 1647.6 | 785.2 | 85.1 | 0.79 | 32.406 | PASS |
| agent_probing | baseline | 800 | 637.6 | 28.1 | 67.9 | 0.97 | 672.638 | PASS |
| agent_probing | tree | 800 | 183.9 | 139.2 | 98.1 | 0.30 | 234.762 | PASS |
| agent_speculative | baseline | 800 | 612.3 | 24.0 | 65.1 | 1.09 | 709.260 | PASS |
| agent_speculative | tree | 800 | 156.6 | 115.8 | 97.4 | 0.32 | 297.747 | PASS |
| agent_spec_shortcert | baseline_sc | 800 | 651.1 | 37.5 | 76.8 | 0.73 | 595.630 | PASS |
| agent_spec_shortcert | tree | 800 | 159.8 | 118.8 | 97.8 | 0.32 | 288.894 | PASS |
| agent_tree_ablation | tree_def | 800 | 158.5 | 121.2 | 98.8 | 0.29 | 291.731 | PASS |
| agent_tree_ablation | tree_ctxS | 800 | 158.7 | 125.9 | 98.9 | 0.25 | 244.717 | PASS |
| agent_tree_ablation | tree_rtxS | 800 | 159.0 | 118.6 | 97.4 | 0.30 | 294.195 | PASS |
| agent_tree_ablation | tree_allS | 800 | 159.9 | 121.5 | 98.2 | 0.29 | 292.608 | PASS |

### 分支数 = 16

| 场景 | 模式 | tasks | attempt_tps | throughput | success% | retries | p95_ms | verify |
|---|---|---:|---:|---:|---:|---:|---:|---|
| traditional_txn | baseline | 800 | 2191.3 | 921.5 | 79.4 | 0.89 | 25.095 | PASS |
| traditional_txn | tree | 800 | 1660.4 | 796.9 | 85.2 | 0.78 | 32.743 | PASS |
| agent_probing | baseline | 800 | 655.3 | 17.2 | 71.0 | 0.88 | 1199.407 | PASS |
| agent_probing | tree | 800 | 108.9 | 87.5 | 98.9 | 0.23 | 312.508 | PASS |
| agent_speculative | baseline | 800 | 602.5 | 15.0 | 69.9 | 0.91 | 1335.377 | PASS |
| agent_speculative | tree | 800 | 91.3 | 72.0 | 98.9 | 0.25 | 379.340 | PASS |
| agent_spec_shortcert | baseline_sc | 800 | 628.1 | 22.4 | 81.5 | 0.61 | 992.364 | PASS |
| agent_spec_shortcert | tree | 800 | 90.5 | 73.9 | 99.0 | 0.21 | 377.557 | PASS |
| agent_tree_ablation | tree_def | 800 | 91.1 | 74.5 | 99.1 | 0.21 | 362.471 | PASS |
| agent_tree_ablation | tree_ctxS | 800 | 89.9 | 73.1 | 98.8 | 0.21 | 403.036 | PASS |
| agent_tree_ablation | tree_rtxS | 800 | 91.0 | 73.7 | 99.4 | 0.23 | 380.783 | PASS |
| agent_tree_ablation | tree_allS | 800 | 91.2 | 74.7 | 98.8 | 0.21 | 368.388 | PASS |

## 结果汇总

### TREE 对传统 baseline 的提升

#### Agent probing

| 分支数 | 吞吐提升 | 成功率提升 | 重试下降 |
|---|---:|---:|---:|
| 8 | 4.95x | +30.2 个百分点 | 69.1% |
| 16 | 5.09x | +27.9 个百分点 | 73.9% |

#### Agent speculative

| 分支数 | 吞吐提升 | 成功率提升 | 重试下降 |
|---|---:|---:|---:|
| 8 | 4.83x | +32.3 个百分点 | 70.6% |
| 16 | 4.80x | +29.0 个百分点 | 72.5% |

### TREE 对 baseline-short-certify 的提升

| 分支数 | 吞吐提升 | 成功率提升 | 重试下降 |
|---|---:|---:|---:|
| 8 | 3.17x | +21.0 个百分点 | 56.2% |
| 16 | 3.30x | +17.5 个百分点 | 65.6% |

即使给传统方案做了尽量优化的短认证，TREE 仍然有明显优势。


1. TREE 并不是靠“发更多真实事务”取胜。
2. TREE 通过 branch 私有写、winner-path 裁剪、短认证，把大量无效尝试从真实事务路径上拿掉了。
3. baseline 的 `attempt_tps` 高，往往意味着它做了更多 probe 写入、abort 与 replay，物理工作量更大，但有效完成的逻辑任务更少。

## 设计

### winner-aware 短认证

| 设计 | 作用 |
|---|---|
| 读时版本记录 `read_wts` | 为 TREE 读依赖保留可验证的版本锚点。 |
| staged write 的 `base_wts` | 为 update-existing 写建立冲突检测基础。 |
| winner refresh 后重绑锚点 | 避免 winner 继续沿用早期 speculative write 的旧版本依赖。 |
| `tree_commit()` 只验证 winner-path strict reads + final writes | 避免把整个分支树都拉进一个过长的 OCC 时间窗。 |

### speculative private writes

| 设计 | 作用 |
|---|---|
| loser 写只留在 branch 私有写集 | 避免传统 speculative baseline 那种真实写后再 abort 的高成本。 |
| winner-path merge | 只把 winner 的最终写集合并到提交路径。 |
| root 共享上下文只读一次 | 消除多分支对公共上下文的重复 replay。 |

### 更公平的基线与消融

| 设计 | 作用 |
|---|---|
| 同一 `task_seed` 与同一批任务实例 | 保证 baseline / TREE 真正跑的是同一批工作负载。 |
| `baseline_short_certify` | 提供一个更强的传统优化基线。 |
| `tree_strict ablation` | 分析收益来自 private writes 还是依赖分类。 |

## 优化空间

### 协议层

| 方向 | 价值 |
|---|---|
| 显式引入 `certify_ts` | 让 winner 短认证在实现上更接近论文式两阶段协议。 |
| 把 `tree_commit()` 重写为明确的两阶段 certification | 进一步清晰地区分探索期与认证期。 |
| 明确区分 exploratory read 与 certify-time read | 让理论与实现更容易对齐。 |
| 把 refresh 抽象成协议内一等语义 | 避免脚本层过多承担协议表达。 |

### 基准设计层

| 方向 | 价值 |
|---|---|
| 增大 `common_keys` / `retouch_keys` 冲突强度 | 更容易放大 exploratory / strict 分类的收益差异。 |
| 为共享上下文增加后台写入者 | 构造更真实的 certification 压力。 |
| 系统扫参 `branches`、`common_keys`、`retouch_keys` | 更清楚分离 private-write 收益与依赖裁剪收益。 |
| 多个 seed 重复实验并汇报均值/方差 | 提高统计稳定性。 |
| 导出 CSV 原始日志 | 便于后续作图、回归分析与论文复现。 |

### 系统实现层

| 方向 | 价值 |
|---|---|
| 继续降低高分支数下的 retry 成本 | 当前 16 分支相较 8 分支仍有明显吞吐回落。 |
| 优化 winner refresh 与 commit 尾延迟 | `p95_ms` 仍显著高于普通单路径事务。 |
| 增加 abort 原因分类统计 | 便于区分旧锚点冲突、真实写写冲突、strict read 冲突等来源。 |

## 结论

当前结果支持以下判断：

1. TREE 在 agent probing 和 agent speculative 两类负载下，都明显优于传统 baseline。
2. 即使给 baseline 增加 short certify 优化，TREE 仍保留约 3 倍级别的逻辑吞吐优势。
3. `attempt_tps` 表明 TREE 的优势并非来自更高的物理事务发射速率，而是来自减少无效事务尝试、缩短认证窗口、避免 loser 写落地。
4. strict ablation 结果目前差异不算大，说明现阶段收益主要来自 winner-aware 短认证与 private speculative writes；后续可以通过更强冲突负载继续放大分类收益。
