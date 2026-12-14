---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 33 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Gravity Linux 发布 M4 Mac 支持并适配 Vulkan 1.4](#item-tech-news-1) ⭐️ 7.0/10
2. [Dropbear SSH 曝出时序侧信道漏洞，可致 ECDSA 主机私钥泄露](#item-tech-news-2) ⭐️ 7.0/10

**科技博客**
1. [在 Atlas 950 SuperPoD 上使用 vLLM Ascend 部署 DeepSeek-V4.1-Flash](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [中国自 2027 年起将小汽车等消费税改在零售环节征收](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Gravity Linux 发布 M4 Mac 支持并适配 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux 宣布推出支持苹果 M4 Mac 设备的新版本，并带来了 Vulkan 1.4 图形支持。该版本引入了内联 DSP 音频安全组件 beatdropd，通过直接处理输出采样并监控传感器数据来保护扬声器。这为希望在最新 Apple Silicon 硬件上运行 Linux 的用户提供了新的系统选择。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「背景」** Gravity Linux 是一个基于 Fedora Remix 构建的开源操作系统，致力于为现代 Apple Silicon Mac 硬件提供桌面 Linux 支持。由于苹果芯片采用专有硬件架构与接口，在 Linux 环境下实现高性能图形 API 支持与专用扬声器安全控制一直是第三方移植工作的核心技术挑战。

**「社区讨论」** 社区讨论重点对比了其与 Asahi Linux 的架构差异，有开发者评价 Gravity 采用内联 DSP 处理音频采样的做法在安全性上优于 Asahi 的带外监控方案 speakersafetyd。同时，用户也普遍表达了将相关驱动工作推向上游通用内核的期望，并指出目前在 Apple 硬件上仍无法彻底摆脱底层的 macOS 依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/">Gravity Linux — Linux for modern Apple Silicon Macs</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Operating Systems`, `#Reverse Engineering`

---

<a id="item-tech-news-2"></a>
### [Dropbear SSH 曝出时序侧信道漏洞，可致 ECDSA 主机私钥泄露](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 7.0/10

Dropbear SSH 曝出编号为 CVE-2026-146431 的时序侧信道漏洞，攻击者可通过测量响应时间差异提取服务器的 ECDSA 主机私钥。该漏洞主要影响采用 Dropbear 的嵌入式系统及 IoT 设备，攻击者在获取主机私钥后可伪造服务器身份进行中间人攻击。漏洞的触发条件依赖于启用了 ECDSA 密钥认证的配置，未开启该特性的服务实例则不受直接威胁。

hackernews · cyphar · 12月14日 00:31 · [社区讨论](https://news.ycombinator.com/item?id=50883369)

**「背景说明」** Dropbear 是一款广泛部署于路由器与物联网等嵌入式设备中的轻量级 SSH 服务端。在 2026.95 之前的版本中，Dropbear 依赖 libtomcrypt 库执行密码学运算，其 ECDSA 签名实现未消除执行耗时差异，从而引入了可被网络探测的时序侧信道风险。

**「潜在影响」** 攻击者可利用泄露的主机私钥对受影响设备实施服务器仿冒，而大量嵌入式与网络硬件因缺乏持续的固件更新维护，可能长期处于易受攻击状态。

**「社区讨论」** 社区开发者指出，OpenWrt 的现有稳定发行版默认均禁用了 ECDSA 支持，因而绝大多数普通路由器用户未受波及。此外有分析强调，该漏洞仅泄露主机私钥并导致服务器伪造风险，并不等同于攻击者能借此直接获取系统的未授权登录权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cystack.net/vulnerability-database/cve/CVE-2026-146431">CVE-2026-146431: Dropbear SSH Observable Timing Discrepancy</a></li>
<li><a href="https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-146431">2595553 – (CVE-2026-146431) CVE-2026-146431 dropbear ...</a></li>

</ul>
</details>

**标签**: `#security`, `#cryptography`, `#embedded systems`, `#ssh`, `#vulnerabilities`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [在 Atlas 950 SuperPoD 上使用 vLLM Ascend 部署 DeepSeek-V4.1-Flash](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** 在大规模 NPU 集群上服务超大 MoE 模型时，随着解码步长缩短与专家并行度（EP）扩大，专家负载集中、跨节点通信延迟以及主机端调度抖动极易成为吞吐扩展的核心瓶颈。

**「方案」** vLLM Ascend 团队在 64 卡 Atlas 950 SuperPoD 上对 DeepSeek-V4.1-Flash 展开评测，通过 DEP64 架构将单卡物理路由专家数降至 7 个，在 32 并发下实现单卡 6,604.65 tok/s 输出吞吐，平均解码步长由 DEP8 的 30.13 ms 压降至 15.80 ms。在框架层面，团队通过共享注意力元数据与异步准备降低主机开销，将引擎线程绑定至 NUMA 本地 CPU 独立池以减少算子下发抖动，并在数据并行组内对注意力输出投影与 LM Head 实施细粒度张量并行（TP）。在底层核心链路，MegaMoE 采用 W4A4 优化，使两次分组矩阵乘（GMM）均以 FP4×FP4 运行，并在 Vector 核心融合 SwiGLU、路由权重与重调重量化；在输出汇聚时，系统借助 URMA 远程直接写入接收缓冲区，配合 Data-as-Flag 机制在向量流中重叠等待与累加，显著削减了访存和同步耗时。

**「启示」** 该实践表明，大规模分布式 MoE 推理的极致加速不仅依赖硬件互连提供的宽专家并行红利，更取决于从主机调度、细粒度张量切分到低精度显存直写的全链路软硬件深度协同协同设计。

**标签**: `#LLM Inference`, `#Mixture of Experts`, `#Distributed Systems`, `#Hardware Acceleration`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国自 2027 年起将小汽车等消费税改在零售环节征收](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 8.0/10

财政部、海关总署与税务总局宣布，自 2027 年 1 月 1 日起，小汽车、摩托车、游艇及部分贵重首饰和珠宝玉石的消费税将由生产（进口）环节后移至零售环节征收，消费者无需办理纳税申报。同时，烟花爆竹消费税调整为在生产（进口）和批发环节分别按 10%和 5%征收，合计 15%的税率保持不变。

telegram · zaihuapd · 12月14日 09:34

**「背景」** 此前小汽车等应税商品主要在生产制造或海关进口环节缴纳消费税，将征收环节后移至消费零售端是近年来完善地方税体系、深化财税体制改革的既定方向。

**「潜在影响」** 计税环节后移至零售端将扩大消费税税基，有望直接增加消费与人口大省的地方财政收入，并促使地方政府改善消费环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://auto.cnr.cn/2015xc/20260913/t20260913_527812441.shtml">小 汽 车 征 收 环 节 或率先 后 移 _央广网</a></li>
<li><a href="https://www.jwview.com/jingwei/html/03-13/302911.shtml">高档手表等 消 费 税 征 收 环 节 后 移 ，你要多花钱了吗？ -中新经纬</a></li>
<li><a href="https://news.pku.edu.cn/xwzh/6c952e8ad00a4901892f2e4b856f65df.htm">北大经院两会笔谈 | 刘怡： 消 费 税 征 收 环 节 后 移 改革——前景与挑战</a></li>

</ul>
</details>

**标签**: `#消费税`, `#财税改革`, `#汽车产业`, `#财政政策`

---