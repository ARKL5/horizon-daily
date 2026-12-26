---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [谷歌发现 Debian anacron 软件包存在后门](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM 发布 v0.36.0 版本](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 发布 1.0 版本：基于 Rust 与 WebAssembly 的去中心化网络](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发现 Debian anacron 软件包存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队在审计 Debian 软件包时发现系统工具 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本。该后门自 2025 年 12 月起隐藏在一项错误修复代码中，允许攻击者以 root 权限执行特定的 4 KB 载荷。谷歌已在本地验证该后门的可用性，并于 12 月 23 日通报 Debian；目前具体载荷内容尚不明确，推测用于进一步加载代码。

telegram · zaihuapd · 12月25日 04:40

**「背景」** Anacron 是 Linux 系统中用于定期执行任务的定时调度工具，常用于在非全天开机的主机上补跑错过的计划任务，通常以 root 权限运行。

**「受影响范围与处置建议」** 虽然该后门可被利用以 root 权限执行恶意载荷，但 Debian 稳定版（stable）以及 Ubuntu LTS 等长期支持发行版并未受到波及。使用测试版或已安装 2.3-46 至 2.3-53 版本的系统管理员需尽快核查 anacron 软件包版本并执行回滚或更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Debian`, `#Security Vulnerability`, `#Supply Chain Security`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

开源大语言模型推理引擎 vLLM 发布 v0.36.0 版本，包含来自 427 位贡献者的 1,055 次提交。该版本新增了对 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 多模态及 Cohere Transcribe 2.0 等模型的架构支持，跨越 NVIDIA、AMD ROCm 和 Intel XPU 等多款硬件后端。在核心引擎方面，新版本通过 FlashAttention 4 在 Hopper SM90 上引入了原生 FP8-KV 注意力，支持 NVFP4 与 FP8 混合 KV 缓存，并新增了 FlashInfer Cake FMHA（\`--attention-backend CAKE\`）及 Intel XPU 专属的 \`XPU\_ATTN\` 注意力后端。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的高吞吐、低内存占用大语言模型推理与服务引擎，最初通过 PagedAttention 算法优化注意力机制中的键值缓存（KV Cache）管理。随着新型模型架构向混合专家（MoE）演进以及上下文长度不断增长，支持低精度 KV 缓存量化格式与跨 NVIDIA、AMD、Intel 等异构硬件的原生算子优化成为推理系统提升吞吐量的核心方向。

**「影响分析」** 部署低比特推理和新型 MoE 模型的开发者可在 Hopper 及 AMD MI350 系列显卡上利用 NVFP4 缓存和专用解码内核降低内存占用并提升吞吐，同时预构建的 Python wheel 标签更新为 \`cp311-abi3\`，默认运行时已同步锁定至 CUDA 13.2 和 PyTorch 2.14。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm-project/vllm: A high-throughput and memory ... Previous Releases - vLLM vllm-project/vllm on GitHub | Release Alert vLLM v0.36.0 runtime: 1,055 commits from 427 contributors vLLM releases v0.36.0 on GitHub - muum.ai vLLM</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#open-source`, `#machine-learning-systems`

---

<a id="item-tech-news-3"></a>
### [Freenet 发布 1.0 版本：基于 Rust 与 WebAssembly 的去中心化网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

去中心化点对点网络平台 Freenet 正式发布 1.0 版本。该版本采用 Rust 与 WebAssembly 技术栈构建底层架构，旨在为去中心化应用提供运行与分发环境。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「项目沿革」** Freenet 最初由 Ian Clarke 设计，是一个旨在保障言论自由的去中心化网络项目。为了将资源集中在全新架构的开发上，原有的经典项目被更名为 Hyphanet，而采用全新架构重构的去中心化平台则继续沿用 Freenet 这一名称。

**「社区反馈」** 社区讨论指出当前的 Freenet 并非早期的 Java 版同名项目（原项目已更名为 Hyphanet），而是由原作者基于 Rust 重写的新分支；此外，有早期测试者反映其客户端存在后台服务难以彻底退出以及卸载时残留高权限软链接等侵入性问题。

<details><summary>参考链接</summary>
<ul>
<li>Hyphanet - Wikipedia</li>
<li>Freenet&#x27;s History | Freenet</li>
<li>Ian Clarke (computer scientist) - Wikipedia</li>

</ul>
</details>

**标签**: `#peer-to-peer`, `#decentralized-web`, `#rust`, `#webassembly`, `#open-source`

---