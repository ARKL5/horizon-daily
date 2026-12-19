---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> 从 48 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布支持全双工实时视频的 GPT-Live-1.2 模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Rattle 解析器被曝存在三个缺陷](#item-tech-news-2) ⭐️ 7.0/10
3. [Meta 发布开源多模态模型 Muse Glimmer 1.5 30B](#item-tech-news-3) ⭐️ 7.0/10
4. [Google 推出 LiteRT 桌面加速器，大幅提升 Gemma 4 运行速度与能效](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 确认 GitHub 账户遭劫持导致软件包签名密钥泄露](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 发布 Gemini Helium：面向高吞吐与多步骤任务](#item-tech-news-6) ⭐️ 7.0/10
7. [chonk.cpp 实现单张 RTX 3090 运行 95B 模型达 107.9 tok/s](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 开源实验性形式化验证语言 Rattle](#item-tech-news-8) ⭐️ 7.0/10
9. [CockroachDB 未来新版本将完全转向闭源](#item-tech-news-9) ⭐️ 7.0/10
10. [libjpeg-turbo 维护者呼吁企业资助以保障项目可持续性](#item-tech-news-10) ⭐️ 7.0/10
11. [剖析当前 AI 基准评测的方法论缺陷与失真风险](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [纽约联储主席威廉姆斯称 AI 投资或加剧通胀并需进一步加息](#item-finance-news-1) ⭐️ 7.0/10
2. [英伟达据报拟向海外云服务商推行服务器分成模式](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布支持全双工实时视频的 GPT-Live-1.2 模型](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI 正式发布多模态语音模型 GPT-Live-1.2，让 ChatGPT 能够在持续语音对话中同时处理摄像头实时视频和手机屏幕共享。Plus、Pro、Business 和 Enterprise 订阅用户在 iOS 与 Android 客户端默认启用该模型，Free 和 Go 用户则默认使用轻量版本 GPT-Live-1.2 Quip。此外，该模型及视频流功能已在 API 中面向开发者开放，ChatGPT 同时也新增了 15 种语音选项，使语音总数达到 41 种。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「背景」** OpenAI 于 2026 年 7 月推出了专用于低延迟连续交互的 GPT-Live 架构，通过将即时会话与后台深度推理或检索任务解耦来维持对话流畅。此次 1.2 版本在该实时交互架构的基础上，进一步扩展了对摄像头全双工视频流与屏幕共享的处理能力。

**「应用影响」** 开发者能够直接通过 API 接入低延迟实时视频与屏幕流，无需自行截帧或拼接多阶段模型即可构建游戏辅助等实时多模态智能体。

**「社区讨论」** 部分开发者分享了将 H.264 视频流接入游戏助手的成功体验，认为其实时响应表现出色；但也有用户指出“全双工视频”的命名存在误导，因为当前交互并非用户与 AI 之间真正的双向视频流传输。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Multimodal AI`, `#OpenAI`, `#Computer Vision`

---

<a id="item-tech-news-2"></a>
### [Anthropic Rattle 解析器被曝存在三个缺陷](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

一项技术分析披露了 Anthropic 的 Rattle 编译器项目解析器中存在的三个缺陷，探讨了在形式化软件验证中确立“正确性规范”的实际困难与局限。该案例表明，软件规范面临繁复的边缘情况与语义盲区，即便代码经过形式化验证流程，规范本身的偏差或遗漏仍会导致实际实现中出现解析漏洞。

hackernews · modulovalue · 12月18日 23:17 · [社区讨论](https://news.ycombinator.com/item?id=50958822)

**「背景」** Anthropic 于 2026 年 12 月以研究预览形式开源了类 Rust 编程语言 Rattle，旨在为 AI 生成的代码提供形式化验证支持。该项目随附了专门的证明助手 AnTT，且其解析器声称已通过基于 AnTT 编写的契约与数学证明实现了形式化验证。

**「社区讨论」** 讨论指出软件形式化验证远比数学定理证明繁琐，规范本身很容易出现疏漏或在自动生成时偏离真实意图；同时有开发者指出 Rattle 官方文档早已将源码到 MIR 的前端编译标注为未定义完整语义的“受信”组件（trusted），这意味着解析器本身当前可能并未包含在严格的形式化证明范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>
<li><a href="https://quantum.or.id/en/articles/three-bugs-in-anthropics-verified-rattle-parser-what-we-can-learn">Three Bugs in Anthropic&#x27;s Verified Rattle Parser: What We Can ...</a></li>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic &#x27;s Rattle : A Language for Proven AI Code | CellCog</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#compilers`, `#anthropic`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [Meta 发布开源多模态模型 Muse Glimmer 1.5 30B](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta 推出了开源权重模型 Muse Glimmer 1.5 30B，并在 Hugging Face 上公开发布。该版本重点提升了逻辑推理以及针对屏幕界面与文档图像的多模态视觉解析能力。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** Meta 此前发布了初代 Muse Glimmer 30B 模型，这是一款支持图文输入的多模态（Image-Text-to-Text）开源权重模型。该系列旨在让用户能够在本地设备上运行，针对智能体协作与代码任务优化 30B 规模下的运行效率与多模态能力。

**「社区讨论」** 早期测试者反映该模型在编程推理任务中表现出色，屏幕结构识别也比 1.0 版本明显改善；但作为 30B 稠密模型其本地推理速度相对较慢，且图像转代码等精细布局还原能力仍有待完善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.meta.ai/models/muse-glimmer">Muse Glimmer 1.5 | Meta</a></li>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta-models/Muse-Glimmer-30B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#open source models`, `#large language models`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [Google 推出 LiteRT 桌面加速器，大幅提升 Gemma 4 运行速度与能效](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google 针对桌面处理器推出了全新的 LiteRT 加速器，为本地运行 Gemma 4 等模型提供速度与能效优化。在搭载 M4 Pro 芯片的 MacBook Pro 上，利用 Apple Neural Engine（ANE）运行便携式 Gemma 4 E2B 模型进行文档摘要时，其运行速度比 LiteRT 的 GPU 方案快 1.5 倍，能耗降低了 13.2 倍。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「技术背景」** LiteRT 是 Google 面向端侧与边缘设备打造的轻量级模型推理框架，支持在移动设备与桌面端跨芯片部署小型模型。此前在桌面设备上运行本地大语言模型主要依赖默认的 GPU 后端，在处理长文本预填充等重度推理任务时往往面临较高的功耗与发热负担。

**「实际影响」** 开发者可以在主流消费级桌面设备上以显著降低的功耗本地运行端侧轻量大模型，在不依赖独立 GPU 的情况下更高效地处理文档摘要等实际任务。

**「社区讨论」** 社区讨论指出，长文本摘要测试主要偏重预填充（prefill）负载，这恰好切中了 NPU 的能效长板，而在解码（decode）阶段 GPU 可能依然更具性能优势。有用户建议，在统一内存设备上可尝试将 NPU 用于输入预处理、GPU 负责输出解码的混合计算分工。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://developers.googleblog.com/building-real-world-on-device-ai-with-litert-and-npu/">Building real-world on-device AI with LiteRT and NPU</a></li>

</ul>
</details>

**标签**: `#LiteRT`, `#Gemma`, `#Edge AI`, `#Hardware Acceleration`, `#Machine Learning`

---

<a id="item-tech-news-5"></a>
### [Redis 确认 GitHub 账户遭劫持导致软件包签名密钥泄露](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis 官方证实其 GitHub 账户遭到劫持并发生未授权访问，导致其软件包签名密钥泄露。为应对此次供应链安全风险，团队已紧急执行密钥轮换，更新了用于验证软件包完整性的公钥。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**「事件背景」** 此次入侵始于 2026 年 12 月 13 日，攻击者利用泄露的访问密钥渗透了 Redis 的测试结果管理服务并读取了内部凭据。随后攻击者劫持了两名 Redis 工程师的 GitHub 账号，借由自动化工作流深入访问了存放 Linux 软件包签名密钥的构建系统。

**「影响」** 由于 Redis 正在紧急轮换其 APT 仓库的软件包签名私钥并重新对包进行签名，依赖旧公钥的自动化部署和构建脚本可能会出现验证错误；安全机构建议运维人员暂停 Redis 的自动升级流程，在官方完成新签名密钥部署与发布审查之前，暂时维持使用 12 月 14 日之前的版本。

**「社区讨论」** 部分开发者反映因公钥地址变更导致既有服务器构建脚本异常中断；社区观点普遍认为 CI/CD 流程中的机密信息已成高发攻击面，呼吁在软件包发布及部署等敏感写操作中强制推行多因素二次验证标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://cypro.co.uk/insights/cyber-bulletins/redis-development-breach-exposes-customer-data/">Redis Development Breach Explained | CyPro</a></li>
<li><a href="https://tifon.dev/materia/95c94db2-80fd-4de6-b42f-41cb072ffab7">Redis rotates package signing key after attacker abuses...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>

</ul>
</details>

**标签**: `#security`, `#supply chain security`, `#redis`, `#devops`, `#github`

---

<a id="item-tech-news-6"></a>
### [Google 发布 Gemini Helium：面向高吞吐与多步骤任务](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google 推出新模型 Gemini Helium，主打高吞吐量工作负载、并行子智能体和复杂多步骤任务。该模型支持 100 万 token 上下文窗口，API 定价为每百万输入 token 1.50 美元、输出 token 7.50 美元。Google 称其在默认思考设置下可达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%，并已即日起在 Gemini API、Google AI Studio 以及 Pro/Ultra 订阅渠道上线。

hackernews · \_hmj · 12月18日 16:33 · [社区讨论](https://news.ycombinator.com/item?id=50953587)

**「背景」** 在 Gemini 系列模型中，Google 先前推出了 Hydrogen 模型，其基准定价为每百万输入 token 1.50 美元、输出 token 7.50 美元。随着多智能体协作与高吞吐量工作流对执行延迟及成本控制提出更高要求，Google 推出 Helium 接替 Hydrogen，旨在维持相同基准定价的同时显著降低输出 token 开销并提升处理效率。

**「影响分析」** 构建并行智能体系统或对延迟敏感工作流的开发者，可在维持高推理能力的同时降低 20% 至 30% 的思考与生成成本，从而减少多步骤执行中的 token 消耗与延迟等待。

**「社区讨论」** 多位用户批评 Google 频繁采用元素代号的命名方式过于晦涩，增加了横向对比不同模型的认知负担。不过也有开发者在长程多智能体基准测试中指出，Helium 在速度与智能之间的平衡使其成为目前表现最佳的 Google 模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/18/gemini-helium/">Google announces Gemini Helium to replace Hydrogen</a></li>

</ul>
</details>

**标签**: `#artificial-intelligence`, `#large-language-models`, `#google-gemini`, `#machine-learning`

---

<a id="item-tech-news-7"></a>
### [chonk.cpp 实现单张 RTX 3090 运行 95B 模型达 107.9 tok/s](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

开发者 V3sr 开源了推理引擎 chonk.cpp，展示了在单张 24GB 显存的 RTX 3090 显卡上运行 95B 参数的 Mistral 5 Nano 模型，最高实现 107.9 tok/s 的推理速度。根据作者发布的 v1.1 更新测试，在 32K 上下文、Q8\_0 量化和 MTP-2 配置下，该项目的预填充速度达到 1,625.37 tok/s，解码速度达到 79.33 tok/s。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「技术背景」** Mistral 5 Nano 是一个总参数量为 95B 的混合专家（MoE）模型，但单次推理仅激活约 7B 参数。在 24GB 显存的消费级显卡上运行该量级模型通常受制于显存容量与 PCIe 传输带宽，而 chonk.cpp 通过将专家权重存放在系统主机内存、结合异步 PCIe 预取与热专家缓存等机制化解了这一传输瓶颈。

**「社区反馈」** 社区讨论聚焦于硬件兼容性与复现表现，有用户反馈在 RTX 4090 上运行测得约 70 tok/s 的解码速度。其他开发者则探讨了跨平台支持情况，以及利用系统内存卸载 MoE 参数以适配消费级硬件的可行性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/V3sr/chonk.cpp">GitHub - V3sr/chonk.cpp: Mistral 5 Nano (95B) at 107.9 tok/s ...</a></li>
<li><a href="https://huggingface.co/V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF">V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF · Hugging Face</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**标签**: `#llm-inference`, `#machine-learning`, `#gpu-computing`, `#open-source`

---

<a id="item-tech-news-8"></a>
### [Anthropic 开源实验性形式化验证语言 Rattle](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic 研究人员在 GitHub 上以 Apache 2.0 许可证开源了名为 Rattle 的 Rust 风格依赖类型语言，目前该项目仅作为早期研究产物公开，暂不维护也不接受外部代码贡献。Rattle 主打端到端形式化验证能力，支持一直验证至目标处理器上执行的最终机器字节。该语言的设计目标是将调试构建速度提升至 Rust 的 10 倍，并在增量模式下实现 100 毫秒内完成从代码修改到生成二进制文件。

hackernews · guybedo · 12月18日 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**「背景」** 在低层系统编程中，Rust 等语言虽然通过所有权与借用检查保证了内存安全，但长时间的编译和调试构建速度一直是开发者面临的痛点。此外，常规编译型语言通常无法直接证明生成的机器指令与源代码语义在数学上完全等价，形式化验证领域通常需要专门的交互式定理证明器或定制的精化验证编译器来实现端到端保证。

**「社区讨论」** 社区开发者在查阅编译器的精化定理（refinement theorem）设计时指出，当前文档主要罗列了暂不支持的边界特例，而缺少对基础理论假设（如并发公平性模型）的清晰界定，这使得外界难以准确评估其形式化验证的实际适用范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>

</ul>
</details>

**标签**: `#Programming Languages`, `#Compilers`, `#Formal Verification`, `#Anthropic`

---

<a id="item-tech-news-9"></a>
### [CockroachDB 未来新版本将完全转向闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs 宣布 CockroachDB 的后续新版本将不再公开源代码，正式转为完全闭源模式。该分布式数据库自 2019 年起采用商业源码许可证（BSL）等源码可用模式分发，此次调整意味着外部团队将无法再获取或审计官方新版本的源代码。

hackernews · aghuang · 12月18日 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**「背景」** CockroachDB 与底层存储引擎 Pebble 此前一直公开源代码并采用源码可用等许可模式。Cockroach Labs 随后决定将后续代码转入私有化闭门开发，不再对公众发布新版本的源码仓库 \[tool-1-1\]。

**「影响分析」** 依赖自建部署或定制源码的企业将无法同步升级至最新功能，需要评估是转为官方闭源商业版本，还是继续停留在旧版本或社区与商业公司维护的历史分支上。

**「社区讨论」** 开发者重点关注现有开源分支的走向，指出 Oxide 仍在维护 22.1 分支，而 Cloudflare 也已公开招聘工程师维护自身分支以支撑其基础设施服务；部分开发者则认为闭源主要是出于商业利益驱动，并怀疑代码隐藏在 AI 辅助逆向工程面前的效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>

</ul>
</details>

**标签**: `#databases`, `#cockroachdb`, `#open source`, `#software licensing`

---

<a id="item-tech-news-10"></a>
### [libjpeg-turbo 维护者呼吁企业资助以保障项目可持续性](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

基础图像编解码库 libjpeg-turbo 的核心维护者在 GitHub 发布项目未来规划讨论，呼吁从中广泛受益的企业客户提供可持续的资金支持。维护者表示自身拥有该代码库长达 17 年的维护经验，但目前项目面临商业资助匮乏和维护不可持续的现实困境。若无法建立稳定的资助渠道，这一关键基础设施的后续维护可能被迫调整，甚至面临陷入分叉竞争的风险。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**「背景」** libjpeg-turbo 是在 2010 年独立成项的高性能开源 JPEG 编解码库，通过 SIMD 指令集加速，其编解码速度通常是标准 libjpeg 的 2 到 6 倍。作为现代操作系统、主流浏览器及众多图像应用广泛依赖的关键基础设施，该项目长期由独立维护者主导，主要依靠赞助和资助开发来维持日常维护与技术支持。

**「潜在影响」** libjpeg-turbo 广泛应用于主流操作系统、浏览器和图像处理管线中，其维护状态的动荡将直接影响整个下游生态获取性能更新与安全漏洞修复的响应周期。

**「社区讨论」** 讨论区普遍对基础开源库难以获取商业回报的现状感到无奈，部分开发者建议效仿 SQLite 模式限制外部随意贡献并将测试集等增值服务商业化；也有评论探讨了维护者在处理安全报告与外部补丁协作时存在的沟通差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg-turbo/libjpeg-turbo: Main libjpeg-turbo ... libjpeg-turbo | Main / libjpeg-turbo libjpeg - Wikipedia May 2016, “Community Choice” Project of the Month – Libjpeg ... Darrell C. - Self-Employed | LinkedIn About / FUD - libjpeg-turbo</a></li>

</ul>
</details>

**标签**: `#open-source`, `#software-engineering`, `#infrastructure`, `#sustainability`

---

<a id="item-tech-news-11"></a>
### [剖析当前 AI 基准评测的方法论缺陷与失真风险](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

该分析探讨了当前人工智能领域主流基准测试（Benchmarks）在评估大语言模型时普遍存在的方法论缺陷、不可靠性及刷榜投机现象。文章指出，现行评估标准难以客观反映模型在真实场景下的复杂能力，成为评估前沿模型实际表现的关键瓶颈。针对评价结果失真问题，分析呼吁工程界审视现有指标的有效性，建立更严谨的评估方法以指导实际应用。

hackernews · matt\_d · 12月18日 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**「背景」** 在大语言模型与前沿 AI 系统研发中，标准化基准测试与公共排行榜长期被用作评估模型能力与产品宣传的核心依据。然而，随着训练集数据污染、针对指标测试用例的过度优化以及评估噪声等问题的蔓延，公开跑分与实际生产环境表现脱节的现象引发了业界对基准测试有效性的普遍担忧。

**「社区讨论」** 社区讨论普遍认同公开跑分已脱离实际，有开发者指出前沿模型能力特长各异，只有结合具体工作流亲自测试才能明确其适用性。部分工程师则认为应提升评测的实验科学严谨性，例如通过分析同一问题在多次运行中的评分方差（信噪比）来量化并剔除低质量测试的干扰。

**标签**: `#artificial intelligence`, `#machine learning`, `#benchmarks`, `#model evaluation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储主席威廉姆斯称 AI 投资或加剧通胀并需进一步加息](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

纽约联储主席约翰·威廉姆斯（John Williams）表示，人工智能相关的投资与支出正在带来持续的需求冲击并推高价格，未来几年可能需要进一步提高基准利率以使供需保持平衡。这一偏鹰派表态与白宫希望美联储尽早降息的立场形成明显分歧。

rss · CNBC Finance · 12月18日 19:54

**「背景」** 美联储通常通过提高基准利率来增加借贷成本，从而抑制过热需求并平抑物价；在此次表态前，美国通胀率已连续近六年高于美联储 2%的长期目标，决策层也刚在当月完成了自 9 月以来的第二次加息。

**标签**: `#Federal Reserve`, `#Monetary Policy`, `#Inflation`, `#Interest Rates`, `#Artificial Intelligence`

---

<a id="item-finance-news-2"></a>
### [英伟达据报拟向海外云服务商推行服务器分成模式](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

彭博社援引知情人士报道，英伟达正向海外云服务商提出一项新商业模式，计划保留美国以外数据中心服务器的所有权，并按每小时租赁费分享相关收入。知情人士透露，该提议要求云服务商作出多年期合作承诺，并部署英伟达最新的 Vera Rubin 200 芯片。

telegram · zaihuapd · 12月18日 05:00

**「背景」** 以往英伟达主要通过向云服务商直接一次性出售芯片与服务器硬件获利，客户需自行承担庞大的前期采购成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/nvidia-revenue-sharing-cloud-providers/">Nvidia proposes revenue-sharing terms with cloud providers ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Cloud Computing`, `#Artificial Intelligence`, `#Semiconductors`

---