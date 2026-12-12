---
title: "单张 RTX 2080 Ti 跑 Qwen4-35B-A3B：184 tok/s、256K 上下文与 NVMe 缓存调优"
pubDate: '2026-12-06T08:16:00+08:00'
modDate: 2026-12-12T08:35:00+08:00
draft: false
tags: ["LLM", "Qwen4", "Strata", "DFlash2", "CUDA", "RTX 2080 Ti", "256K", "OpenZL"]
description: "用 22 GiB RTX 2080 Ti 和 94 GiB 内存部署 Qwen4-35B-A3B：从 DFlash2、BF16 PLE 和 256K 上下文，到 NVMe 缓存恢复提速 28%–38% 的实测。"
---

一张扩容到 22 GiB 的 RTX 2080 Ti，配上 94 GiB 内存和几块机械硬盘，能把 Qwen4-35B-A3B 跑到多快？在这台 Ubuntu 22.04 服务器上，四个固定任务的平均解码速度从 **130.7 提升到 183.8 tok/s**，其中数学样例达到 **246.6 tok/s**。最关键的一步是换成更小的草稿模型，把显存腾给主模型的专家权重。

## 32 GB 权重怎么装进 22 GiB 显存

我选了 `UD-IQ4_XS` GGUF。Abliterated 主分片来自 [SC117](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)，与主分片配套的 PLE 表和视觉编码器在这次部署里复用了 [Unsloth 量化原版](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) 的文件。两套权重分目录存放，便于切回原版。复用其他版本的分片前要确认它们确实兼容。

| 放在哪里 | 放什么 |
| --- | --- |
| 显存 | 主干和全部 10,240 个路由专家，另留空间给草稿模型和常驻 KV 缓存 |
| 主机内存 | 约 10.7 GiB 的 PLE 查表，以及超过 32K 常驻窗口的 KV 和对话缓存 |
| CPU | 视觉编码器，用 8 个线程运行 |
| 机械硬盘 | 保存权重，启动时读入 |

这台机器一次冷启动观察到约 **7 分钟**才报告可以生成。日常解码时把 PLE 放进内存，避免反复从机械硬盘读表。

## DFlash2 为什么能提速

1. **先缩小草稿模型。** 从 Q8_0 MTP 换成 Q4_0 DFlash2 后，草稿占用从 1,954 MiB 降到 326 MiB。路由专家由 9,686 个驻留增加到全部 10,240 个，Strata 日志也报告启用了专家全部驻留时的 CUDA Graph 路径。
2. **再优化 Turing 的验证窗口。** [Strata #7927](https://github.com/Niko1221/Strata/pull/7927) 为 Qwen4 的 `q4_lite` 路径引入 CUDA DFlash2。[Strata #5137](https://github.com/Niko1221/Strata/pull/5137) 优化了 `sm_75` 上 5 到 8 列窗口的交错 MMVQ。草稿提出候选 token，主模型在一次前向中并行验证。
3. **草稿侧用 55K 词表，KV 保留 INT8。** 草稿头从约 398 MiB 降到 89 MiB，保留了常用中文、英文和代码 token。更小的 42K 词表在混合任务里反而较慢。这个改动只作用于草稿侧。KV 则选了实测更快的 INT8，代码改写还可以利用 Suffix/Lookup 复用历史片段。

## 实测结果

以下是原始实验记录里的单机数据，单位为 tok/s。四项使用相同的目标权重和测试任务，关闭思考，`temperature=0`。

| 方案阶段 | 中文长文 (`zh_long`) | 代码生成 (`code`) | 6.3K 找针 (`ctx5k`) | 数学推理 (`math`) | **4 项均值** | 相对基线增益 | 短提示首字延迟 | 剩余显存 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 官方 Strata `0.1.75.1`（原 MTP s2） | 118.1 | 125.3 | 111.2 | 130.3 | **121.2** | -7.3% | 0.49 s | 699 MiB |
| 原基线 Strata `0.1.74`（原 MTP s2） | 118.7 | 135.8 | 126.4 | 142.0 | **130.7** | 基准 | 0.48 s | 697 MiB |
| 调优 MTP（`0.1.75.1` + s3 + 55K 词表） | 121.8 | 142.3 | 130.1 | 154.1 | **137.1** | +4.9% | 0.42 s | 681 MiB |
| DFlash2 Q8_0（PR `#7927` + 96K 词表） | 125.5 | 174.2 | 155.5 | 222.6 | **169.4** | +29.6% | 0.29 s | 987 MiB |
| DFlash2 Q4_0（PR `#7927` + 96K 词表） | 130.8 | 176.8 | 157.0 | 224.0 | **172.2** | +31.8% | 0.31 s | 1,289 MiB |
| **最终版：DFlash2 Q4_0 + PR `#5137` + 55K + Suffix** | **131.8** | **191.2** | **165.8** | **246.6** | **183.8** | **+40.6%**（比 `0.1.75.1` **+51.7%**） | **0.28 s** | **1,315 MiB** |

代码重构样例跑到 **235.3 tok/s**，草稿接受率为 **85.3%**。另一项 16.7K 上下文找针测试的预填充为 **1,825.6 tok/s**，解码为 **165.3 tok/s**。开启高强度思考后，把温度从 0 改为 0.7，两个样例的吞吐降幅约为 6%。

这些速度只代表这台机器和这组提示词。**246.6 tok/s 是单项成绩，183.8 tok/s 是四项平均**。128K 是启动配置的上限，文中列出的找针测试只覆盖到 16.7K。推测解码由主模型验证候选，这组实验记录的是速度，没有做系统的生成质量或逐 token 等价性评估。

## 构建与启动

下面保留实验时的源码分支和参数。复现时建议记录实际 checkout 的提交，因为分支和补丁内容会随上游更新。

### 编译 sm_75 引擎


```bash
# 1. 拉取含 Qwen4 CUDA DFlash2 的 PR #7927 分支
git clone --depth 1 --branch feat/cuda-dflash2-qwen4 \
  https://github.com/ferstar/Strata.git strata-dflash2
cd strata-dflash2

# 2. 叠加 PR #5137（Turing sm_75 5~8 列交错 MMVQ）
curl -fsSL https://github.com/Niko1221/Strata/pull/5137.patch -o pr5137.patch
git apply --exclude='docs/*' --exclude='engine/src/kernels/mmvq_il_parity.cpp' pr5137.patch

# 3. 仅编译 sm_75 + q4_lite 几何体
cmake -S engine -B engine/build-q4lite-sm75 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_GEOMETRY=q4_lite \
  -DSTRATA_ENABLE_CUDA=ON \
  -DSTRATA_NATIVE_EXPERTS=ON \
  -DSTRATA_Q6K_EXPERTS=ON \
  -DCMAKE_CUDA_ARCHITECTURES="75-real"
cmake --build engine/build-q4lite-sm75 --target strata -j 28
```

### 2. 下载并打包 Q4_0 DFlash2 草稿模型（国内镜像）

```bash
export HF_ENDPOINT=https://hf-mirror.com
hf download RadixArk/Qwen4-35B-A3B-Dflash2 --local-dir ~/models/Qwen4-35B-A3B-Dflash2

python3 terminal/tools/dflash2_pack.py \
  ~/models/Qwen4-35B-A3B-Dflash2/model.safetensors \
  ~/models/Qwen4-35B-A3B-Dflash2/config.json \
  ~/models/Qwen4-35B-A3B-Dflash2/qwen4-dflash2.q4_0.pack \
  --q4_0 --q4_0-selector
```

### 3. 生产关键启动参数（初始 128K + 量化 PLE 版）

```text
--kv int8 --max-context 131072 --kv-resident 32768 --prefill 4096
--draft dflash2
--draft-model ~/models/Qwen4-35B-A3B-Dflash2/qwen4-dflash2.q4_0.pack
--draft-fallback none
--draft-tap block-input
--spec 6 --draft-conf 0.35
--mtp-draft-vocab ~/models/Qwen4-35B-A3B-Dflash2/draft_vocab_zh_55k.bin
--vision
```

---

## 后续无损深化优化：BF16 N-gram、256K 上下文与多级前缀缓存

在跑通 `DFlash2 Q4_0 + 55K` 后，这台主机继续做了一轮**不牺牲输出质量**的系统级调优，核心目标有三个：用大内存把 N-gram 表升回无损精度、把上下文拉到 256K，以及用缓存把超长上下文的二次等待降到亚秒级。

### 硬件平台底座（为什么能塞下近百 GB 常驻表与缓存）

这套方案之所以不靠昂贵的大显存工作站卡也能跑出完整体验，底气主要来自低成本的 X99 双路大内存平台：

| 组件 | 规格 | 在部署中的作用 |
| --- | --- | --- |
| **主板** | **华南金牌（HUANANZHI）X99-F8D PLUS（V1.4）** | 双路 LGA2011-3，提供 **8 条 DDR4 内存槽**与多条 PCIe 3.0 x16，是支撑大容量 ECC 内存扩展的核心底座 |
| **处理器** | **双路 Intel Xeon E5-2680 v4 @ 2.40GHz** | 2 颗共 **28 核 56 线程**（2 个 NUMA 节点），负责视觉编码器及主机侧调度 |
| **内存** | **6 × 16 GB DDR4-2400 Multi-bit ECC**（系统可用 `94 GiB`） | 8 槽插满 6 条（仍余 2 条空槽可继续扩充），足够同时锁住 `38.15 GiB` BF16 N-gram 表、`16.25 GiB` 专家池和 `23.5 GiB` 对话热缓存 |
| **显卡** | **RTX 2080 Ti 魔改 22 GiB**（原厂 `250 W` 功耗墙） | 全部 `10,240` 个专家常驻显存，加上 DFlash2 与 32K KV 窗口 |
| **存储（此阶段）** | **SATA 机械硬盘**（尚未安装 SSD） | 存放模型权重与高达 `384 GiB` 的持久化会话溢出缓存 |

### 1. PLE（N-gram）表无损升级为 BF16 并锁入物理内存

最初部署使用的是从 `UD-IQ4_XS` 拆出的约 `10.7 GiB` 量化 PLE 表。既然主机有 `94 GiB` 内存，实际上可以直接挂载 Unsloth 原版仓库中未量化的 **`BF16` 第 3 分片**（`Qwen4-35B-A3B-BF16-00003-of-00003.gguf`，体积 `38.15 GiB`，`160,003,584` 行）。

- **无需改包、原生兼容**：Strata 引擎的 `PleTable::open` 原生支持在 `--ple-gguf` 参数中直接读取 `BF16` 或 `Q8_0` 权重，主干与 `experts.bin` 完全无需重切。
- **解除 memlock 上限**：通过 `/etc/security/limits.d/` 与启动脚本内的 `prlimit --memlock=unlimited`，将整张 **`38.15 GiB` BF16 PLE 表锁定在物理内存中**（实测引擎进程 `VmLck: 40,000,900 kB`），防止长时间运行或被高内存页缓存挤出到机械盘。同时 `experts.bin` 保持按需分配而不强行锁死，加上 `16.25 GiB` 专家区与流式 KV 后，系统仍留有约 **`29 GiB` 可用内存**。

同套 4 项无思考任务（`reasoning_effort=off`）实测对比：

| 指标 | 量化 PLE 基线 | 无损 BF16 PLE（锁内存） |
|---|---:|---:|
| 中文长文 (`zh_long`) | 131.8 tok/s | **130.1 tok/s** |
| 代码生成 (`code`) | 191.2 tok/s | **189.6 tok/s** |
| 6.3K 找针 (`ctx5k`) | 165.8 tok/s | **158.3 tok/s**（预填充 `1,790.5 tok/s`） |
| 数学推理 (`math`) | 246.6 tok/s | **221.8 tok/s** |
| **4 项均值** | **183.8 tok/s** | **175.0 tok/s** |

解码均值仅微降约 `4.8%`，换来的是完全无损的 N-gram 查表精度（开启高强度思考时也维持在 ~`155 tok/s` 区间）。

### 2. 上下文翻倍至 256K（`262144`）与极限长度实测

直接将 `--max-context` 从 `131072` 提到 **`262144`（256K）**，显存里的常驻窗口 `--kv-resident` 保持 `32768`（INT8）：

- **资源增量很克制**：主机侧 Pinned KV 从 `1.29 GiB` 翻倍至 **`2.58 GiB`**；显存仅多占约 **`198 MiB`**（10,240 个路由专家依然 **100% 驻留显存**，全套模型与 CUDA Graph 加载完占 `21,056 / 22,528 MiB`，空余 **`~1.1 GiB`**）。
- **~248K 真实异构源码实测**：构造一份 **`247,554` tokens**（`cached_tokens = 0`）的无重复 C++ 源码并在前段 25K 处埋入随机 Needle，开启思考请求生成 `1,200` tokens（总上下文推至 **`248,754` tokens**）：
  - **长程召回**：100% 准确命中并定位 25K 处埋入的测试标记；
  - **冷预填充（Prefill）**：**`1,689.6 tok/s`**（TTFT `146.88 s`）；
  - **输出解码（Decode）**：客户端流式实测 **`128.99 tok/s`**，引擎 `/v1/status` 统计 **`129.9 tok/s`**（DFlash2 + suffix 接受率 **`655 / 1,096` ≈ `59.8%`**）；
  - **KV Streaming 表现**：虽然绝大部分 KV 放在主机内存里，稀疏索引器仍达到 **`89.93%`–`91.27%`** 的显存块命中率，有效控制了 PCIe 回拉开销。

### 3. 不降质下的 Prefill 瓶颈剖析与缓存体系

面对 250K 冷读约两分半的耗时，我用引擎的 `STRATA_PREFILL_TIMING=1` 做了阶段拆解（46K tokens）：**91% 以上耗时都落在 GPU 纯矩阵与注意力算力上**（专家 `gemm gate/up` 占 `33.8%`，Hyper-Connection 占 `27.6%`，QSA 注意力占 `16.4%`，GDN 线性递归占 `13.6%`），而主机 KV 传输准备只占 **`1.1%`（`248 ms`）**。

虽然 Turing（`sm_75`）还提供了 `STRATA_BF16_TC=1` / `STRATA_PA_FAST=1` 等走 FP16 Tensor Core 的加速开关，但它们会改变截断与舍入顺序；为了**不降低生成质量**且兼顾老硬件安全（维持原厂 **`250 W`** 功耗墙，不拉升至 `280 W`），最终只保留了**100% 比特级无损**且聚焦**前缀与边界复用**的方案：

1. **开启异步 KV 预取（`STRATA_KV_PREFETCH=1`）**：将跨内存读取 KV 的 DMA 上传放到独立流与计算重叠（实测将 `kv stage` 压缩至 `0 ms`，在 64-token 贪心等价校验下输出完全一致）。
2. **开启消息边界快照（`STRATA_CACHE_MESSAGE_BOUNDARY=1`）**：针对 Agent 或对话仅微调最后一条提问的场景，在上一轮边界强制保留快照，避免十几万 token 的公共历史重算。实测约 20K 长前缀改发新提问时，首轮冷读 `10.07 s`，次轮命中 `19,819` tokens 仅重算末尾 `16` tokens，**耗时降至 `0.43 s`**；248K 测试第二段复用 `248,241` tokens 也仅用 **`77 ms`**。
3. **防短对话污染与持久化机械盘二级缓存**：
   - 在 `23.5 GiB` 内存对话缓存（`--conversation-cache-mib 24064`）中将槽位放到 **`--conversation-cache-slots 16`**，并加上 **`--conversation-cache-min-tokens 2048`**——实测 `41` tokens 的短请求会直接打印 `skip parking` 跳过停靠，不挤占长上下文槽位；
   - 即使服务器当前没有配备 SSD，对溢出目录所在机械盘实测 `O_DIRECT`（绕过系统页缓存）顺序写入 **`177 MB/s`**、顺序读取 **`178 MB/s`**——冷盘捞回一份 `~2.6 GiB` 256K 缓存也只需十余秒，比 GPU 重算 `146.4 s` 快近一个数量级；
   - 进一步打开 **`--conversation-spill-mib 393216`（`384 GiB` 上限）** 与 **`--conversation-spill-persist`**，既能按需在硬盘里接力容纳 **128 个以上接近满载的 256K 长会话**，又能在重启推理服务后直接继承已有磁盘索引。

至于多路并发能力：目前生产端依然保持 **`total_slots = 1`**（FIFO 排队 + 16 槽内存热缓存 + 384 GiB 持久化溢出层）。虽然 Strata 单卡支持 `--batch` 最多 `8` 并发（`PARALLEL_MAX = 8`），但在 22 GiB 显存、全专家已占 `16.25 GiB` 且仅余 `~1.1 GiB` 的状态下，强开多槽会挤出常驻专家、拖慢整体吞吐；对个人或小团队多会话交替使用而言，单路全速配合多级缓存体感最佳。

---

## 第三轮升级：Strata 0.1.76、Turing 融合 Prefill 与 OpenZL / io_uring 缓存

2026 年 12 月 8 日，Strata 上游 `Niko1221/Strata` 发布 `v0.2.28` / Engine `0.1.76` 超级整合更新（[PR #8211](https://github.com/Niko1221/Strata/pull/8211)），正式收编了此前我们自编译使用的 Qwen4 CUDA DFlash2（`#7927`），同时补入了 Turing `sm_75` 的 65 KB 共享内存 GDN 分块修复（`#8467`）、DFlash2 复用 `--prefill-head-alias`（`#8480`）、`ShadowSam` / `UBTree` 与 `STRATA_NV8211=1` 可选开关。

趁着这次上游主线更新，我将生产引擎从 `0.1.74.2` 升级到了 **`0.1.76` 底座 + `sm_75` 社区专项 PR + 持久化 NVMe 缓存层**（提前为后续加装 NVMe SSD 做好准备）。

### 1. 源码底座与完整 Commit ID 溯源

本轮在 `ferstar/Strata` 的 `feat/nvme-l3-openzl` 分支（已合并上游 `0.1.76`，并集成 [PR #8512](https://github.com/Niko1221/Strata/pull/8512) `io_uring` 异步 L3 恢复与 [PR #8529](https://github.com/Niko1221/Strata/pull/8529) OpenZL 快照压缩）之上，干净 cherry-pick 了三组面向 `sm_75` 与 256K 长上下文的社区优化：

| 阶段 / 来源 | 说明 | 上游 / 原 Commit ID | 本地构建分支 Commit ID |
| --- | --- | --- | --- |
| 升级前旧基线 | `ferstar/Strata` `feat/cuda-dflash2-qwen4`（含 `#7927` + `#5137`） | `f07b03f4704e725cae695115e5400d3afb6d0309` | 保留升级前的可回滚构建 |
| 上游主线 `0.1.76` | `Niko1221/Strata` `main`（合入 `#8211`、`#7927`、`#8467`、`#8480` 等） | `7f7dda380ce302f21439c5ad7f94d854f6048afd` | 已包含在底座 |
| NVMe L3 + OpenZL 底座 | `ferstar/Strata` `feat/nvme-l3-openzl`（合并 `7f7dda38` + `#8512` + `#8529`） | `e51ede5188272d275cd67512e1bac5bcd2237df5` | 底座 HEAD（前置 `f01d620e30ab173cae158189620bf38e408f7900`、`71ae13e5701b63919a12b506dc7e42b58ddd70ce`） |
| `facebook/openzl` 依赖 | `#8529` 对应的 OpenZL 固定源码版本 | `d456607d5593b2cf080a97e7aae5edeaa9f7e831` | 静态编译至 `~/.local/opt/openzl` |
| [PR #5137](https://github.com/Niko1221/Strata/pull/5137) | Turing `sm_75` 5–8 列交错 MMVQ | `fdf8c7c6eaacebb06f7be61755b6b7ccf8a03ed9` | `33429d0a33b8e574c1ccb1f2a22e5062663157e9` |
| [PR #8661](https://github.com/Niko1221/Strata/pull/8661) | Turing `sm_75` 融合 Prefill Down 核（`IQ3_S`/`IQ4_XS`/`Q4_K`/`Q5_K`/`Q6_K`） | `22d81e90f817ec96ce86df00320922d5880d61f8`..`2f35d083946a679a2abf718c4d25e9db37c90a55` | `a0c5059313e90d1147003023e5496a788f595f0f`、`5f8e843cf0d2bf4507c50398516864740ad8e870`、`e16c3732c203f532fb9047ef142f9686987e5657`、`f21f5305d1d68a22ac168ba9acea0d4d9842f6c3`、`08e51d1b91f6d05c7388e474fdc9870d70a20280` |
| [PR #8516](https://github.com/Niko1221/Strata/pull/8516) | 全 CUDA 构建放开 `STRATA_SELECT_LONG` 256K 选块 | `19a4d9ceff82d10c37869371359d978d6e45f789` | `775c2715d8dd61c87e91b47471e4e7f2a9db5e75` |
| [PR #8527](https://github.com/Niko1221/Strata/pull/8527) | `sm_70+` `__match_any_sync` 直方图与 `NQ=16` DX | `fa49bd8ec980d00937f6b7f5bd74c31127ec0e0a` | `a7ca0ea5c610dfe93f9442ebf13713c6f387ea0f` |
| 本地兼容性修复 | 适配 Ubuntu 22.04 `liburing 2.1` | — | `94d881cfb6c6915d21d6162963ae44fddf992268` |

### 2. 编译依赖与 Ubuntu 22.04 适配说明

- **系统依赖**：安装 `liburing-dev`、`libssl-dev`、`libzstd-dev`、`liblz4-dev`，并将 `facebook/openzl`（`d456607d`）静态安装到 `~/.local/opt/openzl`，构建 Strata 时通过 `-DCMAKE_PREFIX_PATH="$HOME/.local/opt/openzl"` 与 `-DSTRATA_NVME_L3_OPENZL=ON` 启用 `STRATA_SESSION_URING`、`STRATA_SESSION_OPENZL` 和 `STRATA_SESSION_SHA256`。
- **`liburing 2.1` 编译兼容**：Ubuntu 22.04 官方源自带 `liburing 2.1`，不包含 `liburing 2.2+` 新增的 `io_uring_sqe_set_data64` / `io_uring_cqe_get_data64`。在 `engine/src/core/conversation_read_ahead.hpp` 中将其替换为直接读写 `sqe->user_data` 和 `event->user_data`（提交 `94d881cf`），即可顺利编译通过。
- **同步更新 `terminal/` 运行时脚本**：除了替换 `strata` 二进制，还将配套的 `terminal/` 目录一并部署，确保 `0.1.76` 的服务器路由参数与自定义 GGUF 识别（`#8092` / `#8472`）与引擎保持匹配。

### 3. 升级后同机热缓存 A/B 实测

升级后引擎日志明确打印：

```text
strata: prompt kernels: chunks of 1024 tokens or more run 40 of 40 layers on the fused kernels; shorter chunks run 40 on the staged fused entry.
```

此前旧版 `UD-IQ4_XS` 只有 `40 of 40 layers on the int8 kernels`，叠加 `#8661` 后 **40/40 层全部命中 Turing 融合 Prefill 内核**。使用同一套 `bench_qwen4.py`（`effort=off`，`temperature=0`）在同机热页缓存下对比升级前后：

| 测试项 | 升级前 `0.1.74.2` | 升级后 `0.1.76` 融合版 | 变化幅度 |
| --- | ---: | ---: | ---: |
| `ctx5k_needle` Prefill（6,312 tokens） | `1,834.6 tok/s`（TTFT `3.44 s`） | **`2,077.2 tok/s`**（TTFT **`3.04 s`**，引擎内 `2,133.8 tok/s`） | **+13.2%** |
| `math_check` Decode | `225.9 tok/s` | **`250.1 tok/s`** | **+10.7%** |
| `code` Decode | `190.1 tok/s` | **`192.0 tok/s`** | **+1.0%** |
| `zh_long` Decode | `131.9 tok/s` | `131.8 tok/s` | -0.1% |

几点客观说明：
- **长上下文融合红利更明显**：在 `6.3K` 找针里已经录得 `+13.2%` Prefill 提升；按 `#8661` 的 Turing 实测规律，进入 16K–60K+ 上下文后融合路径的收益通常还会继续放大。
- **首次冷启 SHA-256 校验**：启用 `STRATA_SESSION_SHA256` 后，新版第一次启动会对模型主干与 `38.15 GiB` BF16 PLE 等文件做一次 SHA-256 指纹校验并写入 `~/conversation-spill/deployment.hashes`，后续重启直接复用索引；同时生成了新的部署命名空间目录用于存放 OpenZL 压缩会话。
- **先上特性、后换硬件**：当前服务器仍暂用机械盘，但 `io_uring` 与 OpenZL 开关已经提前跑通；待后续换上 NVMe SSD 后，重启恢复超长历史对话无需再重新编译引擎。

### 0.1.76 阶段的启动配置

```text
--kv int8 --max-context 262144 --kv-resident 32768 --prefill 4096
--ple-gguf ~/models/Qwen4-35B-A3B/BF16/Qwen4-35B-A3B-BF16-00003-of-00003.gguf
--draft dflash2
--draft-model ~/models/Qwen4-35B-A3B-Dflash2/qwen4-dflash2.q4_0.pack
--draft-fallback none --draft-tap block-input
--spec 6 --draft-conf 0.35
--mtp-draft-vocab ~/models/Qwen4-35B-A3B-Dflash2/draft_vocab_zh_55k.bin
--vision
--conversation-cache-mib 24064 --conversation-cache-slots 16
--conversation-cache-min-tokens 2048
--conversation-spill-mib 393216 --conversation-spill-persist
```

配套环境变量（写入启动配置 JSON 的 `env`）：

```json
{
  "STRATA_KV_PREFETCH": "1",
  "STRATA_CACHE_MESSAGE_BOUNDARY": "1",
  "STRATA_NV8211": "1",
  "STRATA_SELECT_LONG": "1",
  "STRATA_SESSION_READ": "async",
  "STRATA_SESSION_COMPRESS": "openzl"
}
```

> 注：`STRATA_PF_FUSED`、`STRATA_PF_FUSED_SM75`、`STRATA_PF_FUSED_KQ`、`STRATA_PF_FUSED_SM75_DN` 与 `STRATA_SM75_PERF` 在该无 MMQ 构建中默认自动开启，无需手动再写一遍。

## 第四轮：换上 NVMe 后，哪项优化真正值得上线？

加装 NVMe 后，模型与持久化会话缓存迁到 SSD，部署升级为 [Strata v0.2.29 / Engine 0.1.77](https://github.com/Niko1221/Strata/releases/tag/v0.2.29)。源码基线是 `3c18849d`，在其上保留了 [NVMe L3 / OpenZL 补丁栈](https://github.com/Niko1221/Strata/pull/8512)，包括 `cee96822`（流式恢复 OpenZL 张量块）和 `b90822b8`（流式快照前清理延迟的 GDN 状态）。后续分支上另外两个提交分别与这两项运行时改动等价，没必要重复叠加。

模型仍是 `UD-IQ4_XS`、BF16 PLE、Q4_0 DFlash2，保持 **250 W**、**256K** 上下文、**32K 常驻 INT8 KV** 和单路生成。视觉缓存保留上限从 64 增至 **512 张**，这是缓存保留上限，不是单次请求的输入额度。

### 上线：把 NVMe 读取队列从 4 调到 8

我把同一份约 90K token 的会话快照复制到各组独立的测试缓存目录，重启引擎后发同一个续聊请求。所有组都复用了 **90,397 tokens**，不用重算整段上下文。两轮颠倒 QD4 与 QD8 的执行顺序，降低固定先后顺序带来的偏差。

| 配置 | 第一轮首字延迟 | 反顺序复测 | 页锁定读取缓冲 |
| --- | ---: | ---: | ---: |
| `io_uring`，队列深度 4 | 2.830 s | 2.801 s | 16 MiB |
| 同步 `pread`，队列深度 4 | 2.233 s | — | 16 MiB |
| **`io_uring`，队列深度 8** | **1.742 s** | **2.022 s** | 32 MiB |

两轮首字延迟分别降低 **38%** 和 **28%**。反顺序复测中，引擎记录的恢复流水线等待从 **588 ms** 降到 **126 ms**。代价是恢复时多用 **16 MiB 主机页锁定内存**；没有换量化、没有改 KV 精度，也没有提高 GPU 功耗上限。已上线的唯一额外调参是：

```json
{
  "STRATA_SESSION_READ": "async",
  "STRATA_SESSION_READ_QD": "8",
  "STRATA_SESSION_COMPRESS": "openzl"
}
```

上线后检查了模型已加载、原有 **303 个持久化会话**被重新接管，以及真实短请求能生成。这是同一份合成快照的单机 A/B，不是生产 P95。已经在内存中命中的续聊不用读 NVMe，首字约 `0.14–0.16 s`，调整队列对它几乎没有影响。

### 测过，但没有上线

| 候选 | 这台卡的结果 | 取舍 |
| --- | --- | --- |
| 预填充分块 `4096 → 8192` | 三个约 17K–49K 的冷请求首字合计 `39.377 → 37.020 s`（降约 6%）；另一次约 90K 冷请求 `40.645 → 37.368 s`（降约 8%）。短请求未见收益。 | 文本检索、工具调用和看图样本一致，但不能据此保证任意提示等价，保留 `4096`。 |
| [Turing QSA #9295](https://github.com/Niko1221/Strata/pull/9295) | 固定开关时通过本卡逐位验证，但三个冷请求合计 `39.377 → 39.763 s`，没有整机收益；从关闭切到开启 `V2T` 则改变了 3 组注意力输出哈希。 | 不叠加补丁，不开 `V2T`。 |
| 显式开启原版 SM75 专家路径 / [W8 #9283](https://github.com/Niko1221/Strata/pull/9283) | 原版开关没有额外收益；W8 的参考测试超时，未完成逐位验证。 | 两者都不改；超时不等于 W8 算错。 |
| DFlash2 草稿长度 `6 → 8` | 同一个 192-token 样本由 `169.3` 降为 `165.2 tok/s`，草稿接受率由 `64.2%` 降至 `61.1%`。 | 保留 `6`。 |

最值得记住的不是哪条内核快几个百分点，而是**有没有命中长会话缓存**：同一条 90K 提示，冷跑约 **40.65 s**，重启后走 NVMe 约 **3.04 s**，进程内热续聊约 **0.21 s**。先避免重算，再优化恢复路径，收益更直接。

## 参考

- [Qwen4-35B-A3B 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Unsloth Qwen4-35B-A3B GGUF 仓库（含 BF16 PLE 拆分文件）](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- [SC117 Qwen4-35B-A3B Abliterated UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
- [DFlash2 草稿权重](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2)
- [Strata 引擎上游仓库（Niko1221/Strata）](https://github.com/Niko1221/Strata)
- [Strata v0.2.28 / Engine 0.1.76 发布说明](https://github.com/Niko1221/Strata/releases/tag/v0.2.28)
- [Strata v0.2.29 / Engine 0.1.77 发布说明](https://github.com/Niko1221/Strata/releases/tag/v0.2.29)
- [Strata #8211 Qwen4 CUDA 超级整合 PR](https://github.com/Niko1221/Strata/pull/8211)
- [Strata #8661 Turing 融合 Prefill Down 核](https://github.com/Niko1221/Strata/pull/8661)
- [Strata #8516 / #8527 256K QSA 选块优化](https://github.com/Niko1221/Strata/pull/8516)
- [Strata #8512 / #8529 NVMe L3 io_uring 与 OpenZL 快照](https://github.com/Niko1221/Strata/pull/8529)
- [Strata DFlash2 与 NVMe 缓存分支（ferstar/Strata）](https://github.com/ferstar/Strata)
- [Strata 草稿词表调优讨论](https://github.com/Niko1221/Strata/pull/7957)
- [Strata 长上下文异步 KV 预取文档（KV_PREFETCH）](https://github.com/Niko1221/Strata/blob/main/docs/KV_PREFETCH.md)
- [Strata 对话边界缓存文档（MESSAGE_BOUNDARY_CACHE）](https://github.com/Niko1221/Strata/blob/main/docs/MESSAGE_BOUNDARY_CACHE.md)
