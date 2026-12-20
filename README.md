# AOCI 完整单文件索引快照 — 黎曼猜想 / GRH 形式化证明（Lean 4）

本分支（`aoci-index`）独立托管 [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) 的 **AOCI（AI-Oriented Coding Index）完整单文件认知索引**，与 `main` 分支及上游 PR 开发完全隔离。

为了方便读者、研究者与 AI Agent 一键打开或下载，本分支将 AOCI `v0.2.0` 的三卷结构（`aoci.txt` + `aoci.meta.txt` + `aoci.code.txt`）**无损合并为单个纯文本 `.txt` 文件**，点击下方永久链接即可直接阅读或下载。

---

## 永久直链（自动追踪最新维护版本）

| 索引版本 | 覆盖范围 | 体积 / Token | 在线直接打开（纯文本 Raw） | 一键直接下载（`.txt`） |
|---|---|---|---|---|
| **全仓完整索引（主版）** | **809 个 Lean 文件**（100% 覆盖，`201adc3011b` 基线） | ~671 KB / ~228k tokens | [在线打开 `riemann-hypothesis-aoci-full.txt`](https://raw.githubusercontent.com/alkor2000/riemann-hypothesis/aoci-index/riemann-hypothesis-aoci-full.txt) | [一键下载 `riemann-hypothesis-aoci-full.txt`](https://github.com/alkor2000/riemann-hypothesis/releases/latest/download/riemann-hypothesis-aoci-full.txt) |
| **核心证明瘦身版（10.75万行）** | **289 个核心证明文件**（~107.5k CODE LOC，0 `sorry`，0 `seal`，纯数学库已解耦） | ~186 KB / ~62k tokens | [在线打开 `riemann-hypothesis-core-100k-aoci.txt`](https://raw.githubusercontent.com/alkor2000/riemann-hypothesis/aoci-index/riemann-hypothesis-core-100k-aoci.txt) | [一键下载 `riemann-hypothesis-core-100k-aoci.txt`](https://github.com/alkor2000/riemann-hypothesis/releases/latest/download/riemann-hypothesis-core-100k-aoci.txt) |

> 网页浏览视图：[riemann-hypothesis-aoci-full.txt](https://github.com/alkor2000/riemann-hypothesis/blob/aoci-index/riemann-hypothesis-aoci-full.txt) ｜ [riemann-hypothesis-core-100k-aoci.txt](https://github.com/alkor2000/riemann-hypothesis/blob/aoci-index/riemann-hypothesis-core-100k-aoci.txt)

---

## 固定版本引用链接（Tag `aoci-2026-12-20`，内容永不漂移）

适用于论文附录、媒体报道与公开基准引用：

- 全仓 809 文件版（在线）：`https://raw.githubusercontent.com/alkor2000/riemann-hypothesis/aoci-2026-12-20/riemann-hypothesis-aoci-full.txt`
- 全仓 809 文件版（下载）：`https://github.com/alkor2000/riemann-hypothesis/releases/download/aoci-2026-12-20/riemann-hypothesis-aoci-full.txt`
- 核心 10.75 万行版（在线）：`https://raw.githubusercontent.com/alkor2000/riemann-hypothesis/aoci-2026-12-20/riemann-hypothesis-core-100k-aoci.txt`
- 核心 10.75 万行版（下载）：`https://github.com/alkor2000/riemann-hypothesis/releases/download/aoci-2026-12-20/riemann-hypothesis-core-100k-aoci.txt`

---

## 文件结构说明

每个 `.txt` 文件均由三部分完整拼接而成，未做任何语义删减：
1. **`[1/3] aoci.txt`（Root Manifest）**：项目范围、全局不变量与分卷声明；
2. **`[2/3] aoci.meta.txt`（Meta & Tag Dictionary）**：仓库架构骨架与语义标签词典；
3. **`[3/3] aoci.code.txt`（Complete File Entries）**：每个 `.lean` 文件的独立 **F（职责）/ R（关系）/ A（对外契约）/ S（高熵约束与设计决策）** 语义条目。

## 更新机制

- **最新追踪链**（`aoci-index` 分支与 `releases/latest/download/`）：链接地址永久不变，后续索引同步维护后直接更新内容；
- **历史快照链**（`aoci-YYYY-MM-DD` Tag）：按阶段打标固化，确保学术与媒体引用长期可复现。
