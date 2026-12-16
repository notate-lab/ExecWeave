# ExecWeave
## コンピューティング・I/O・カーネル実行性能の可視化と分析

ExecWeaveは、GPU演算、CPUスケジューリング、ストレージI/O、Linux Kernelの実行特性と最適化の可能性を検証する、ブラウザー上で動作するインタラクティブなシミュレーター群である。

並列実行、プロセッサー間通信、カーネル処理、リソース競合、I/O待機、ワークロードの偏りなど、システム全体の処理効率に影響する要素を可視化し、それぞれの構成が実行時間やリソース利用効率に与える影響を比較する。

個々の演算性能だけでなく、処理の依存関係、データ移動、同期、待機時間を含めた実行構造を分析することを目的としている。

各シミュレーターは独立したHTMLアプリケーションとして構成されており、対応するHTMLファイルをブラウザーで直接開いて利用できる。

---

## プロジェクトの構成

現在、ExecWeaveは以下の3つのシミュレーターで構成されている。

### 1. GPU並列処理シミュレーター

**ファイル：** `gpu_parallel_scaling_simulator.html`

大規模言語モデル（LLM）の推論処理を対象に、GPU並列化方式と実行効率の関係を検証するシミュレーターである。

以下の3つの並列化方式を比較する。

- **Tensor Parallelism（TP）：** モデルの各レイヤーを複数GPUに分割し、GPU間の同期や通信オーバーヘッドを可視化する。
- **Pipeline Parallelism（PP）：** モデルのレイヤーを複数のステージに分割し、マイクロバッチの実行状況やパイプラインの空き時間を可視化する。
- **Data Parallelism（DP）：** GPUごとにモデルを複製し、リクエストの分散や処理時間の偏りによる待機時間を可視化する。

主な機能：

- 2、4、8、16 GPU構成の実行時間を比較
- モデルパラメーター数、レイヤー数、隠れ層の次元数などの変更
- MoEのアクティブ率やKVヘッド数などのモデル特性の設定
- 均一なチャット、RAG、長文推論などのトークン長分布の設定
- GPU間通信遅延や同時バッチ数の影響を分析
- 最適化前後の実行時間と処理効率を比較
- GPUごとのVRAM使用量とOOM発生条件を確認
- 演算時間、通信待機時間、アイドル時間を共通の時間軸で可視化

モデル構造、ワークロード、GPU構成の組み合わせが、LLM推論の実行効率に与える影響を検討できる。

### 2. CPU・I/O可観測性シミュレーター

**ファイル：** `cpu_io_observability-v2.html`

Linux Kernelの処理、CPUスケジューリング、ストレージI/Oがアプリケーションの実行効率に与える影響を検証するシミュレーターである。

主に以下の領域を扱う。

**I/O処理**

- 従来型のepollおよびファイル・ソケットI/O
- io_uringによるSubmission Queue / Completion Queueの利用
- Zero-Copy RxやDMA-BUFを想定した最適化シナリオ
- I/Oブロックサイズ、キュー深度、リクエスト数
- ページキャッシュヒット率、デバイス遅延、負荷の偏り

**CPUスケジューリング**

- Linux標準スケジューリング
- CPU PinningとNUMAローカリティの最適化
- sched_extを利用したスケジューリングシナリオ
- スレッド数、タスク実行時間、依存関係
- cgroup CPUクォータ、スケジューリング周期
- コンテキストスイッチとリソース競合

主な機能：

- 複数の実行方式を共通の時間軸で比較
- ユーザー空間処理、カーネル処理、I/O待機時間を可視化
- ワークロードとインフラ構成のパラメーターを変更
- eBPFで外部収集したJSON形式のトレースデータを取り込み、タイムラインを描画
- 従来構成と最適化シナリオの処理効率を比較

実環境のトレースデータを利用した可視化と、パラメーターに基づくシミュレーションを組み合わせ、CPU・I/O処理のボトルネックを検討できる。

なお、eBPFプログラムの実行やホスト環境からのトレースデータ収集は本シミュレーター自体では行わない。

### 3. Linux Kernel 次世代最適化インパクトシミュレーター

**ファイル：** `notate_lab_nextgen_impact.html`

Linux Kernelの新しい処理方式や最適化技術が、システム全体の実行効率に与える影響を検討するシミュレーターである。

I/O処理とCPUスケジューリングを統合的に扱い、複数の最適化技術を適用した場合の仮想的な改善効果を比較する。

**I/O・Zero-Copy**

- io_uringを利用したI/O処理
- Zero-Copy Rx
- Refill RingおよびDMA-BUFを想定した処理
- カーネル処理とメモリーコピーのオーバーヘッド
- デバイス遅延とI/O待機時間

**CPUスケジューリング・タスク実行**

- Linux Schedulerとsched_ext
- タスク依存関係とWake-up処理
- cgroup CPU帯域制限
- NUMAローカリティとキャッシュ競合
- コンテキストスイッチと実行時間の偏り

主な機能：

- 従来構成と次世代最適化シナリオの比較
- I/O処理とCPUスケジューリングの複合的な影響を分析
- 実行時間、待機時間、カーネル処理負荷を可視化
- eBPFトレースデータを利用したBaselineの入力
- 最適化技術を導入した場合の仮想的な改善予測（What-If）
- 処理時間の短縮率、待機時間の削減量、実行効率を比較

実測トレースを基準として、異なる最適化条件を適用した場合の処理特性を検討できる。

What-Ifの結果は設定されたモデルと仮定に基づく予測値であり、実環境で最適化を適用した際の実測性能を保証するものではない。

---

## 共通の設計思想

### 実行タイムラインの可視化

各処理を時間軸上に展開し、処理時間がどこに費やされているかを確認できるようにする。

シミュレーターに応じて、以下の要素を区別して表示する。

- 演算・タスク実行時間
- GPU間通信・同期時間
- カーネル処理・システムコールのオーバーヘッド
- メモリーコピーとI/O処理
- デバイスおよびキューの待機時間
- アイドル時間と並列実行上のバブル

単純なスループットやレイテンシだけでは把握しにくい、処理過程における無駄やボトルネックを可視化する。

### Baselineと最適化シナリオの比較

従来構成と異なる実行方式、パラメーター、最適化技術を適用したシナリオを比較する。

処理時間の短縮だけでなく、待機時間、通信負荷、リソース利用効率などの変化を確認することを重視する。

### ワークロードとインフラ構成の変更

ワークロードの特性とインフラの条件を変更し、それぞれが実行効率に与える影響を検討できる。

主な設定項目：

- GPU数・CPUワーカー数
- リクエスト数とバッチ構成
- トークン長分布
- I/Oキュー深度とデバイス遅延
- CPUスレッド数とスケジューリング制約
- メモリー・通信オーバーヘッド

### 実測データとシミュレーションの区別

一部のシミュレーターでは、外部で収集したeBPFトレースデータを取り込み、実行タイムラインを可視化できる。

一方、最適化シナリオの結果は、各シミュレーターに実装されたモデルと設定値に基づく推定である。

したがって、シミュレーション上の改善率は実環境における性能向上の実証値ではない。実際の性能は、対象ハードウェア、ソフトウェア構成、ワークロードを用いたベンチマークによって検証する必要がある。

---

## 使い方

各シミュレーターは、独立したHTMLアプリケーションとして動作する。

1. リポジトリをCloneするか、ファイル一式をダウンロードする。
2. 分析対象に応じたHTMLファイルを選択する。
3. Chrome、Edge、Firefox、Safariなどのモダンブラウザーで開く。
4. 各種パラメーターを変更し、実行タイムラインや比較結果を確認する。

eBPFトレースを利用する場合は、別途収集したデータを各シミュレーターが想定するJSON形式で入力する。

### ローカル実行

以下のファイルをブラウザーで直接開く。

- `gpu_parallel_scaling_simulator.html`
- `cpu_io_observability-v2.html`
- `notate_lab_nextgen_impact.html`

スタンドアロンのシミュレーター画面を利用するために、専用のバックエンドサーバーやインストール作業は必要ない。

---

## リポジトリ構成

```text
ExecWeave/
├── README.md
├── tensortiger.jpg
├── gpu_parallel_scaling_simulator.html
├── cpu_io_observability-v2.html
└── notate_lab_nextgen_impact.html
```

| ファイル | 内容 |
|---|---|
| `gpu_parallel_scaling_simulator.html` | GPU並列処理・LLM推論シミュレーター |
| `cpu_io_observability-v2.html` | CPUスケジューリング・Linux I/O可観測性シミュレーター |
| `notate_lab_nextgen_impact.html` | Linux Kernel・Zero-Copy・次世代最適化インパクトシミュレーター |
| `tensortiger.jpg` | プロジェクト画像 |

---

## プロジェクトの位置付け

ExecWeaveは、コンピューティングシステムの実行構造を理解し、性能を左右する要素と最適化の可能性を検討するための実験的なプロジェクトである。

GPU演算、CPUスケジューリング、I/O、Linux Kernelを個別の技術として捉えるだけでなく、それらが相互に作用する実行過程を可視化し、システム全体の処理効率を考察するための分析環境を提供する。

各シミュレーターの結果は、実装されたモデルと設定条件に依存する。実環境での性能評価には、対象システムにおける計測とベンチマークが必要である。

# ExecWeave

## Compute, I/O & Kernel Execution Analysis

ExecWeave is a collection of interactive, browser-based simulators for exploring execution behavior and performance characteristics across GPU computing, CPU workloads, storage I/O, and Linux kernel operations.

The project focuses on how parallel execution, communication overhead, kernel processing, resource contention, and workload characteristics affect overall system efficiency.

Rather than examining compute performance in isolation, ExecWeave makes execution timelines, waiting time, idle periods, and potential optimization effects visible across different system configurations.

Each simulator is provided as a standalone HTML application that can be opened directly in a modern web browser.

---

## Project Overview

ExecWeave currently consists of three complementary simulators.

### 1. GPU Parallel Scaling Simulator

**File:** `gpu_parallel_scaling_simulator.html`

An interactive simulator for exploring GPU parallelization strategies and their impact on large language model (LLM) inference performance.

It compares three parallel execution approaches:

- **Tensor Parallelism (TP):** Distributes model computation across multiple GPUs and illustrates the impact of inter-GPU communication and synchronization.
- **Pipeline Parallelism (PP):** Divides model layers into stages and visualizes pipeline utilization, micro-batch execution, and idle periods.
- **Data Parallelism (DP):** Replicates model execution across GPUs and illustrates workload distribution and processing imbalance.

Key capabilities:

- Compare configurations using 2, 4, 8, and 16 GPUs.
- Configure model characteristics, including parameter size, layer count, hidden dimensions, MoE active ratio, and KV heads.
- Explore token-length distributions for chat, RAG, and long-context reasoning workloads.
- Adjust communication latency and batch size.
- Compare estimated completion time and execution efficiency.
- Visualize computation, communication overhead, synchronization, and idle periods.
- Examine estimated GPU memory requirements and OOM conditions.

The simulator helps explore how model architecture, workload characteristics, and parallelization strategies interact to influence LLM inference efficiency.

### 2. CPU & I/O Observability Simulator

**File:** `cpu_io_observability-v2.html`

An interactive simulator for examining how CPU-side processing, Linux kernel overhead, and storage I/O affect application execution.

It provides configurable workload scenarios, including web log processing, AI data loading, and database transactions.

Key capabilities:

- Configure worker counts and workload characteristics.
- Adjust I/O block size, queue depth, and request volume.
- Configure page-cache hit ratio and device latency.
- Explore syscall and context-switch overhead.
- Examine workload variability and long-tail I/O behavior.
- Visualize compute time, kernel processing, syscall and interrupt overhead, I/O waiting, and idle periods on a common timeline.
- Import externally collected eBPF trace data in JSON format for per-worker execution timeline visualization.

The simulator supports both parameter-driven simulation and visualization of externally collected trace data.

It does not automatically attach eBPF programs to the host or collect kernel traces. Trace collection must be performed separately.

### 3. Linux Kernel Next-Generation Impact Simulator

**File:** `notate_lab_nextgen_impact.html`

An integrated simulator for exploring the potential impact of Linux kernel scheduling and I/O optimization techniques on overall system execution.

It focuses on two major areas:

**I/O and Zero-Copy**

- I/O processing and queue behavior.
- Zero-Copy Rx scenarios.
- Refill Ring and DMA-BUF-related optimization scenarios.
- Kernel processing and memory-copy overhead.
- Device latency and I/O waiting time.

**CPU Scheduling and Task Execution**

- Linux scheduler and sched_ext scenarios.
- Task dependency chains and wake-up relationships.
- cgroup CPU quota and scheduling constraints.
- Context-switch overhead.
- NUMA locality and LLC contention.

Key capabilities:

- Compare baseline and modeled next-generation execution scenarios.
- Examine the combined effects of I/O processing and CPU scheduling.
- Visualize execution time, waiting time, and kernel processing overhead.
- Import externally collected eBPF trace data as a baseline.
- Apply hypothetical optimization parameters through What-If analysis.
- Compare modeled execution time, waiting-time reduction, and resource utilization.

The simulator can use imported trace data as a baseline for exploring alternative execution scenarios.

What-If results are estimates based on the simulator's assumptions and configured parameters. They do not represent measured performance improvements from an actual kernel or infrastructure deployment.

---

## Common Design Principles

### Execution Timeline Visualization

ExecWeave represents processing behavior along a common time axis to help identify where execution time is spent.

Depending on the simulator, the timeline distinguishes:

- Compute and task execution.
- Inter-GPU communication and synchronization.
- Kernel processing and system-call overhead.
- Memory-copy and I/O processing.
- Device and queue waiting time.
- Idle periods and parallel execution bubbles.

This makes it easier to identify bottlenecks that may not be apparent from aggregate throughput or latency figures alone.

### Baseline and Optimization Comparison

The simulators provide ways to compare different execution configurations and modeled optimization scenarios.

The focus is not only on reducing execution time, but also on understanding changes in waiting time, communication overhead, resource utilization, and execution balance.

### Workload and Infrastructure Configuration

Users can modify workload characteristics and infrastructure assumptions to explore their impact on execution behavior.

Examples include:

- GPU count and worker count.
- Model architecture and token-length distribution.
- Request volume and batch configuration.
- I/O block size and queue depth.
- Page-cache hit ratio and device latency.
- CPU scheduling constraints and resource contention.

### Measured Traces and Modeled Scenarios

Some simulators support importing externally collected eBPF trace data for execution timeline visualization.

Other results are generated by parameterized models and hypothetical optimization scenarios.

These two types of output should be interpreted differently: imported traces represent externally measured execution behavior, while modeled results represent estimates under specified assumptions.

Simulation results are not substitutes for controlled benchmarks on the target hardware and software environment.

---

## Getting Started

Each simulator is a standalone HTML application.

1. Clone or download this repository.
2. Select the HTML file corresponding to the analysis you want to perform.
3. Open it in a modern web browser.
4. Adjust the parameters and examine the resulting execution timelines and comparisons.

For eBPF-based analysis, collect trace data separately and import it using the JSON interface provided by the relevant simulator.

### Run Locally

Open any of the following files directly in a browser:

- `gpu_parallel_scaling_simulator.html`
- `cpu_io_observability-v2.html`
- `notate_lab_nextgen_impact.html`

No dedicated backend service or installation process is required to use the standalone simulator interfaces.

---

## Repository Structure

```text
ExecWeave/
├── README.md
├── tensortiger.jpg
├── gpu_parallel_scaling_simulator.html
├── cpu_io_observability-v2.html
└── notate_lab_nextgen_impact.html
```

| File | Description |
|---|---|
| `gpu_parallel_scaling_simulator.html` | GPU parallelism and LLM inference simulator |
| `cpu_io_observability-v2.html` | CPU workload and Linux I/O observability simulator |
| `notate_lab_nextgen_impact.html` | Linux kernel and next-generation optimization impact simulator |
| `tensortiger.jpg` | Project image |

---

## Project Positioning

ExecWeave is an experimental environment for understanding system execution behavior and exploring performance optimization opportunities.

It brings together GPU computation, CPU-side processing, storage I/O, and Linux kernel execution as interconnected parts of overall system performance.

By visualizing execution timelines and comparing alternative configurations, ExecWeave helps investigate how architectural choices, workload characteristics, and system-level overhead influence processing efficiency.

The results are intended for architectural exploration and performance analysis. Actual performance improvements must be validated through measurements and benchmarks on the target environment.


