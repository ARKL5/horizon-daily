---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Chrome 拟于 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [Superlogical 正式向所有用户开放终端环境 Rex](#item-tech-news-2) ⭐️ 7.0/10
3. [开放权重模型与闭源前沿模型的差距评估](#item-tech-news-3) ⭐️ 7.0/10
4. [MiniMax 发布原生多模态 MoE 模型 M4 技术报告](#item-tech-news-4) ⭐️ 7.0/10
5. [通义千问开源 Qwen4-35B-A3B 模型](#item-tech-news-5) ⭐️ 7.0/10
6. [研究人员在单张 RTX 4090 上运行未修改的 748B DeepSeek 模型](#item-tech-news-6) ⭐️ 7.0/10
7. [以太坊应对量子突发危机的硬分叉方案探讨](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-8) ⭐️ 7.0/10
9. [欧洲大模型项目 OpenEuroLLM 发布全开源模型 Prelude 9B](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloudflare 计划于 2027 年全面过渡至后量子加密](#item-tech-news-10) ⭐️ 7.0/10
11. [亚马逊计划外售 Annapurna 芯片并公布 Trainium3 评测与新品](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 推理与强化学习优化](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [美国签署法案放宽能源基础设施监管](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 拟出台新规收紧预测市场营销与奖励机制](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普媒体集团获加密企业 4.5 亿美元贷款以偿付到期债务](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 拟于 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 安全团队宣布，计划自 2027 年 3 月 15 日起停止信任采用 ECDSA P-256 密钥的证书颁发机构（CA）。证书链挂载在相关 CA 下的网站届时若未及时换证，用户访问时将收到浏览器的全屏安全警告。同日，Mozilla 也因应后量子密码迁移建议调整了 Firefox 的密钥共享配置，规定在无法使用混合后量子方案时优先采用 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）长期以来是 Web 公钥基础设施中广泛应用的数字签名标准，大量证书颁发机构依赖该椭圆曲线签发和验证 TLS 证书。随着行业对传统公钥算法安全裕度的担忧上升以及后量子密码学迁移需求的紧迫化，主流浏览器正加快淘汰易受潜在威胁影响的算法，推动网络生态转向更高强度的加密方案。

**「影响」** 证书链挂在 ECDSA P-256 根证书或中间证书机构下的网站管理员必须在 2027 年 3 月 15 日前更换证书，改用非 ECDSA P-256 密钥的 CA 签发，否则用户在 Chrome 访问时将面临全屏安全警告拦截。

**「社区讨论」** 社区讨论高度关注该变动背后的密码学原因，有用户引用密码学家 Bruce Schneier 的传闻推测 P-256 曲线可能在理论分析或暴力破解层面出现了实质性削弱。此外，也有开发者讨论了混合后量子方案的选型差异，探究为何主流浏览器普遍选择 X25519 混合算法而非美国国家安全局推荐的 P-384 方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://www.comss.ru/page.php?id=23235">Chrome с 15 марта 2027 года перестанет доверять...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#web security`, `#google chrome`, `#pki`

---

<a id="item-tech-news-2"></a>
### [Superlogical 正式向所有用户开放终端环境 Rex](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 宣布面向所有用户公开发布终端环境 Rex。该产品采用客户端-服务器（client-server）架构，专为多智能体（multi-agent）与并行工作流设计，其 Windows 和 Linux 服务端已推出 1.0 正式版本。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景」** Rex 是 HashiCorp 联合创始人兼 Ghostty 终端作者 Mitchell Hashimoto 创立 Superlogical 后的首款产品。它基于 libghostty 构建，是一个采用客户端与服务端架构的终端及多路复用器（multiplexer），此前一直处于定向邀请测试阶段。

**「社区讨论」** 部分开发者表示尚不清楚 Rex 相较于 tmux 或现有终端工具的具体使用场景与定位，希望能看到更直观的实际工作流演示。同时，有用户对其闭源属性提出顾虑，认为将所有终端输入交付给非开源软件存在安全与信任风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://goremy.ai/blog/articles/rex-terminal-superlogical-mitchell-hashimoto">What Is Rex ? Ghostty Creator&#x27;s Terminal for AI Agents Explained</a></li>

</ul>
</details>

**标签**: `#developer-tools`, `#ai-agents`, `#terminal`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [开放权重模型与闭源前沿模型的差距评估](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 发布分析文章，系统评估了开放权重模型与闭源专有模型在基准测试表现和开发节奏上的技术差距。分析探讨了当前开源模型追赶顶尖商业系统的延迟时间及评估标准中的偏差。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 在过去几年中，业界通常以基准测试得分为指标，衡量开源权重模型与顶尖闭源前沿模型之间的技术代差。Sebastian Raschka 通过梳理 2024 年至 2026 年间主流大语言模型的发展轨迹，量化评估了开源模型追平此前闭源模型基准性能所需的时间滞后。

**「社区讨论」** 社区对单纯依赖基准评分衡量差距提出了质疑，多位开发者指出模型存在针对基准特异性优化的现象，而在实际工程中，稍早版本的开放权重模型已具备极高性价比并能满足多数应用。另有评论估算领先开源模型相较闭源前沿约有 6 至 7 个月的技术滞后，但同时指出闭源实验室也在持续吸收开源社区提出的创新架构与训练方法（如 DeepSeek 提出的 GRPO）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#machine learning`, `#open-source AI`, `#benchmarking`

---

<a id="item-tech-news-4"></a>
### [MiniMax 发布原生多模态 MoE 模型 M4 技术报告](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态混合专家（MoE）模型 M4。该模型总参数量达 2.74 万亿，每 token 激活 660 亿参数，并支持 100 万 token 的上下文窗口，但目前模型权重尚未正式公布。官方宣称其在华为升腾 950DT 上的单芯片解码吞吐量达 1589 tps、每用户输出速度达 100 tps，称在推理吞吐效率上优于在英伟达 GB300 上运行的更小开源模型。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax（稀宇科技）此前主要研发涵盖文本与多模态能力的专有通用基础模型系列，并通过开放平台向开发者和企业提供模型能力与服务。

**「社区讨论」** 部分开发者对 M4 在升腾等国产芯片上展现出的吞吐与推理能效比表示惊叹；但也有用户提醒称，MiniMax 此前的 M2 和 M3 模型在真实编码场景中曾表现出基准过拟合的问题，其实际长周期任务能力仍有待后续独立评估验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/MiniMax_Group">MiniMax Group - Wikipedia</a></li>
<li><a href="https://www.minimax.io/">MiniMax</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#mixture of experts`, `#open source ai`, `#machine learning hardware`

---

<a id="item-tech-news-5"></a>
### [通义千问开源 Qwen4-35B-A3B 模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

Qwen 团队在 Hugging Face 上发布了开源权重模型 Qwen4-35B-A3B，采用 Apache 2.0 许可证。第三方基准评测平台 Artificial Analysis 的数据显示，该模型在 AA 智能指数 v5.0.2 中获得 25 分，接近评分 26 的 Mistral Large 4。目前社区已提供相关量化版本，Unsloth 等工具也已发布其 GGUF 格式权重以供本地部署。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen 系列开源模型以宽松的开源许可和高可调性著称，其前代规格在开发者社区中积累了成熟的微调与本地部署生态。根据 Hugging Face 页面信息，Qwen4-35B-A3B 属于图文多模态（Image-Text-to-Text）模型，旨在兼顾多模态理解能力与端侧或工作站环境下的推理运行效率。

**「社区讨论」** 社区测试反馈显示，该模型在配备 NVFP4 与 DFlash2 的工作站硬件上能实现极高吞吐量，且在图片转 HTML 构建等本地多模态任务中表现良好；但也有开发者指出，其在复杂任务下的提示词依从性和工具调用表现相比顶尖闭源模型或前代轻量主力模型仍有不足。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#large language models`, `#open source ai`, `#machine learning`

---

<a id="item-tech-news-6"></a>
### [研究人员在单张 RTX 4090 上运行未修改的 748B DeepSeek 模型](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

研究人员展示了在单张消费级英伟达 RTX 4090 显卡上运行未经修改的 748B DeepSeek-v4.1-Flash 模型的方法。该方案通过大规模系统主机内存（RAM）卸载技术加载权重，实现了超大参数模型在单卡环境下的推理执行。这一成果展示了极端显存卸载工程的基准极限，但其实际运行依赖数百吉字节的高容量主机内存支持。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景」** 像 7480 亿参数这类超大规模模型在发布原始精度下通常需要多张数据中心 GPU 组成的集群才能加载运行，而消费级显卡 RTX 4090 仅具备 24 GB 显存。Axel Labs 开发了 Axel Engine 推理引擎，旨在探索将绝大多数模型权重卸载至系统主机内存的架构下，单机单卡运行完整模型的可行性。

**「社区讨论」** 社区讨论普遍指出该测试依赖超过 500GB 的大容量系统内存，配置成本较为昂贵，部分开发者认为进一步优化 NVMe 固态硬盘卸载或采用多卡配置在实际团队部署中更为可行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#llm-inference`, `#hardware`, `#deepseek`, `#gpu-computing`

---

<a id="item-tech-news-7"></a>
### [以太坊应对量子突发危机的硬分叉方案探讨](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

该研究提案探讨了在量子计算意外取得突破并破解椭圆曲线密码学（ECC）时，以太坊如何通过协议层硬分叉保护用户资产。其核心思路包括在检测到大规模盗窃后将链回滚至攻击开始前的区块，并暂停交易或转换账户验证机制。该提议旨在为突发性后量子密码学漏洞提供一套极端场景下的应急灾难恢复策略。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 以太坊等主流区块链依赖椭圆曲线签名验证交易，一旦量子计算实现突发突破，攻击者便能通过链上公开的公钥反推私钥并盗取资产。虽然以太坊长期规划通过账户抽象引入 STARK 或 Winternitz 等抗量子签名方案，但在基础设施尚未完全升级前面临突发威胁时，网络需要应急预案以应对大范围资金安全风险。

**「社区讨论」** 社区讨论质疑了紧急回滚在当下的可行性，评论指出以太坊生态如今承载了庞大的衍生代币与金融应用，追溯性取消交易将引发复杂的跨链资产损失与法律纠纷；此外，也有用户指出账户一旦发起过交易，其公钥便已公开暴露，在量子算力突破时私钥将面临直接被逆向破解的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>

</ul>
</details>

**标签**: `#blockchain`, `#cryptography`, `#quantum computing`, `#ethereum`, `#computer security`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 在其发布的 v1.106 版本中引入了后量子临时密钥交换机制。该更新旨在保护网络流量免受“先收集后解密”（Harvest Now, Decrypt Later）攻击，防止攻击者保存当前截获的加密流量以待未来量子计算机破解。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 基于 WireGuard 协议构建，其默认采用的 X25519 传统密钥交换面临“先收集、后解密”（HNDL）的潜在量子计算威胁。为此，安全通信协议正逐步采用混合密码学方案，在标准握手流程中引入 ML-KEM-768 等抗量子算法来共同生成会话密钥，以抵御未来的解密风险。

**「潜在影响」** 用户可以通过 Tailscale 隧道传输尚未支持后量子密码学（PQC）的应用程序流量，在无需修改上层应用的情况下抵御传输链路上的先收集后解密风险。

**「社区讨论」** 技术社区讨论指出，该更新提供了抗量子的临时密钥交换以应对流量窃听解密，但并没有使 WireGuard 协议底层 Noise 握手的全部安全属性都达到抗量子级别；不过，这种防护已足以覆盖非主动中间人攻击场景下的数据长期保密需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#tailscale`, `#networking`, `#security`

---

<a id="item-tech-news-9"></a>
### [欧洲大模型项目 OpenEuroLLM 发布全开源模型 Prelude 9B](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲开源项目 OpenEuroLLM 宣布推出 90 亿参数的开源语言模型 Prelude 9B，并基于 Apache 2.0 许可证开放了全套资产。本次发布不仅包含基础模型权重，还完整公开了训练数据、配置与训练代码、退火前后及各阶段的中间检查点、W&amp;B 训练日志和评估结果。指令微调（Instruct）版本目前仍在准备中，项目方同时公开了后续 32B 模型的训练进度监测界面。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 联盟旨在推动欧洲本土在开源大语言模型领域的研究与技术自主。Prelude 9B 是该联盟推出的首个官方多语言实验性基座模型，旨在通过开放训练数据、配置与完整检查点，解决业界主流模型普遍欠缺全流程透明度与可复现性的问题。

**「实际影响」** 全套代码、数据、中间检查点与训练日志的全面开源，为 AI 研究人员提供了极高透明度的可复现参考，降低了开发者深入分析与复现大模型训练过程的门槛。

**「社区讨论」** 社区普遍赞赏其做到完全开源与训练过程公开可观测，并将其视为欧洲借助 EuroHPC 超算推动技术自主性的积极信号。不过也有观点对其能产生的行业实际影响力持观望态度，并对欧洲部分科研项目的资金导向动机表示担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#large language models`, `#open source`, `#machine learning`, `#artificial intelligence`

---

<a id="item-tech-news-10"></a>
### [Cloudflare 计划于 2027 年全面过渡至后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 正式发布 Project Quantum Leap，宣布计划在 2027 年前将其整个网络和各项基础设施服务全面迁移至后量子密码学（PQC）。该路线图旨在应对传统 RSA 及椭圆曲线加密算法面临的潜在安全风险。该公告属于厂商公布的长期技术演进计划，具体功能仍需在未来数年内分阶段改造与落地。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 传统公钥加密体系在量子计算威胁下面临被破解的风险，促使网络安全行业加速推进后量子密码学（PQC）标准的制定与迁移。Cloudflare 此前已在其边缘网络中较早展开后量子加密试验与部署，为尚未完成自身迁移的用户流量提供前置安全防护。

**「影响」** Cloudflare 将强制要求其关键供应商采用后量子密码学来保护数据；同时，依赖其网络基础设施的企业与开发者需要着手调整加密配置与通信协议，以适配向 NIST 后量子密码标准的全面迁移。

**「社区讨论」** 社区讨论对该举措的防护针对性与标准化算法安全性表达了疑虑，部分用户质疑专为抗量子设计的算法是否能防御日益强大的 AI 密码分析。同时，有开发者呼吁未采用 Cloudflare 的外部项目也应自主跟进后量子迁移，避免在核心网络安全上对单一中心化服务商产生过度依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.notebookcheck.net/Do-not-ignore-this-Cloudflare-CEO-urges-move-off-RSA-and-elliptic-curve-encryption-now.1466377.0.html">&quot;Do not ignore this&quot;: Cloudflare CEO urges... - Notebookcheck News</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#network security`, `#cloudflare`, `#encryption`, `#internet infrastructure`

---

<a id="item-tech-news-11"></a>
### [亚马逊计划外售 Annapurna 芯片并公布 Trainium3 评测与新品](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis 报道，亚马逊计划从 2027 年开始对外独立销售由 Annapurna 团队研发的自研芯片，不再局限于通过 AWS 提供算力租赁。在 Re:Invent 2026 期间公布的微基准测试显示，Trainium3 芯片在 InferenceX 平台上展现出优于英伟达 GB300 的性价比，同时亚马逊还公布了基于 SRAM 的低延迟解码芯片 Trainium3SR 及 1.1 万亿参数的开源模型 Ergo。该商业化举措依托于 2025 年底的组织调整，Annapurna 芯片业务已从 AWS 拆分并作为独立盈亏部门直接向集团 CEO Andy Jassy 汇报。

rss · Semianalysis · 12月4日 04:01

**「背景与组织调整」** 此前，亚马逊自研的 Trainium AI 芯片与 Graviton CPU 均仅作为 AWS 算力资源供租用，并不对外直接销售裸片或硬件。2025 年 12 月，亚马逊将芯片设计部门 Annapurna 从 AWS 拆分为独立团队并直接向集团 CEO Andy Jassy 汇报，为其脱离云服务单一渠道、以商用芯片模式独立外销铺平了组织架构基础。

**「业务影响」** 若亚马逊正式开放硬件外售，外部客户将能够直接采购 Trainium 加速器与 Graviton 处理器并部署在自有数据中心，在摆脱对 AWS 独占绑定的同时对传统商业芯片供应商的高溢价形成定价压力。

**标签**: `#AI Hardware`, `#Custom Silicon`, `#Amazon Trainium`, `#Machine Learning Accelerators`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 推理与强化学习优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** 千问发布的 Qwen4-35B-A3B 采用混合同步架构，总参数量达 35B 但活跃参数仅为 3B，同时包含 20B 的 N-gram 嵌入表并原生支持 1M 长上下文。对于仅有 3B 激活参数的轻量级计算步骤，GPU 算力耗时被极度压缩，导致 CPU 调度、内核启动间隙以及采样过程等固定开销成为了主要的推理延迟瓶颈。

**「方案」** vLLM 团队通过软硬件协同优化实现了全流程加速与内存精简。首先，通过将 20B 的 N-gram 表卸载至主机固定内存并在前一层计算时通过侧流异步预取，结合 Gated DeltaNet 固定状态与 NVFP4 稀疏注意力（QSA），使单张 GPU 即可容纳 1M 上下文并将 KV 缓存降至 8 GiB。其次，针对极度暴露的系统开销，团队将 MTP 草稿生成的后续步骤合并为单个 CUDA 图在 GPU 端原地更新元数据，并跨流处理器（SM）并行化 Top-k/Top-p 采样掩码，同时引入程序化依赖启动（PDL）使门控残差与线性循环链上的连续短内核重叠执行。此外，团队上线了批次不变性模式（VLLM\_BATCH\_INVARIANT=1），在开启 NVFP4 KV 缓存、MTP 草稿和 CUDA 图的前提下，实现了强化学习 Rollout 推理与 Megatron-LM 训练间绝对零位差的对齐，吞吐量依然能保持标准 Rollout 的 92.7%。

**「启示」** 当模型架构向超低激活参数和混合注意力演进时，推理系统的核心矛盾已从单纯的张量算力竞争转向内存层次卸载与运行时微内核调度的开销消除；同时，零位差 Rollout 证明了高吞吐推理优化不必以牺牲强化学习的训练精确性为代价。

**标签**: `#LLM Inference`, `#GPU Optimization`, `#vLLM`, `#Reinforcement Learning`, `#Mixture of Experts`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国签署法案放宽能源基础设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽对发电厂、输电网和管道等基础设施的环境审查与审批监管以加速建设，并要求数据中心运营商全额承担相关输电费用。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 近年来人工智能技术发展推动数据中心用电需求激增，但美国能源与电网基础设施长期面临繁杂的环境审查和许可审批，导致新电力项目建设与并网周期普遍耗时数年。

**「影响」** 法案在加快电力与电网审批的同时强制数据中心全额承担输电成本，将直接推高人工智能等高耗能科技企业的运营开支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/11/20/g-s1-154579/senate-bipartisan-energy-bill">Senate passes bipartisan energy bill amid environmental ... : NPR</a></li>
<li><a href="https://www.nytimes.com/2026/11/16/climate/permitting-bill-data-centers-electricity-rates.html">Permitting Bill Would Charge Data Centers Billions for Power - The...</a></li>

</ul>
</details>

**标签**: `#US Policy`, `#Energy Infrastructure`, `#Data Centers`, `#Environmental Regulation`

---

<a id="item-finance-news-2"></a>
### [CFTC 拟出台新规收紧预测市场营销与奖励机制](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）提议制定新规，以约束预测市场平台的误导性营销并收紧散户奖励计划。该提案要求平台对第三方推广承担责任、禁止宣传衍生品交易适合所有人，并将交易所奖励方案从原先的“自行认证”改为须经 CFTC 事先审查，以遏制保底收益或弥补亏损等促销手段。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 预测市场允许散户投资者就现实事件的结果买卖衍生品合约。此前交易平台推出的开户与交易激励方案通常仅需向监管机构自我认证备案，但随着散户参与度激增以及平台误导性营销问题曝光，监管方开始转向事前实质审查。

**「影响」** 此举将直接增加 Kalshi 和 Polymarket 等平台的监管合规成本，并限制其通过高额补贴和达人推广快速吸引散户的扩张方式。

**标签**: `#CFTC`, `#prediction markets`, `#financial regulation`, `#derivatives`

---

<a id="item-finance-news-3"></a>
### [特朗普媒体集团获加密企业 4.5 亿美元贷款以偿付到期债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

特朗普媒体科技集团通过质押比特币，从加密货币公司 Coinbase 与 Blockchain.com 的附属机构借入共计 4.5 亿美元，以协助偿还投资者要求提前退回的 8.835 亿美元到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体此前为购买加密资产发行的无息可转债因币价下跌遭遇投资者全额行权索还，而本次提供过桥资金的两家借款方均为特朗普阵营的重要政治捐资方且正处于联邦监管调整期。

**「影响」** 该笔融资不仅使受联邦监管的加密机构直接成为总统控股公司的债权人，也令特朗普媒体集团承担起定期付息义务以及质押比特币被清算的潜在财务风险。

**标签**: `#Trump Media`, `#Coinbase`, `#Cryptocurrency`, `#Corporate Debt`, `#Financial Regulation`

---