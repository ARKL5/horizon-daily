---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 开源 abc 猜想与拓展黎曼猜想的形式化 Lean 证明](#item-tech-news-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi 驱动曝漏洞，可绕过 WPA2 与 WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者利用 GPU 图像匹配流程揭露阿尔茨海默病论文图片造假](#item-tech-news-3) ⭐️ 7.0/10
4. [麻省理工学院学者推进广义黎曼猜想的形式化验证项目](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant 发布 2026.12.2 紧急安全更新](#item-tech-news-5) ⭐️ 7.0/10
6. [SECOM 随机数种子缺陷致百万张证书序列号缺乏随机性](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [软件 Bug 本质上是一种社会建构](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 开源 abc 猜想与拓展黎曼猜想的形式化 Lean 证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在其 GitHub 数学仓库发布了多篇预印本论文及配套的 Lean 形式化证明代码，声称解决了数论领域的重大开放问题，包括 abc 猜想、拓展黎曼猜想（ERH）以及沙努尔猜想（Schanuel&\#x27;s conjecture）。仓库中排除 mathlib 后的形式化代码总量约 10 万行，其中 abc 猜想实现占约 2.7 万行，超越性证明占约 7 万行。OpenAI 表示该解法揭示了数论与张量欧几里得几何之间的深层联系，并提供了供形式化验证系统直接检验的完整代码。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** 2026 年 11 月，数学家 Levent Alpöge 宣布借助 Anthropic 的 Claude 完成了黎曼猜想的形式化证明，并于 12 月初公开了包含 abc 猜想在内的多项数论问题的 Lean 形式化命题陈述，但当时未公布完整证明细节。这引发了人工智能实验室利用模型结合交互式定理证明器攻克核心数学未解难题的竞逐。

**「社区讨论」** 社区讨论高度关注拓展黎曼猜想在短时间内出现的两套独立机器证明，并提及数学家 Levent Alpöge 此前曾宣布借助 Claude 取得了同类问题的部分进展。多名开发者通过检查代码库确认，此次发布的 Lean 代码规模约达 10 万行，对机器证明在顶尖数论研究中的工程落地规模表示惊叹。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge &#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.nacionale.com/en/articles/has-abc-conjecture-been-proved-levent-alpoge-claude-claim-lean-statements">abc conjecture : Alpöge claims proof, details withheld</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#formal verification`, `#lean`, `#mathematics`, `#openai`

---

<a id="item-tech-news-2"></a>
### [联发科 Wi-Fi 驱动曝漏洞，可绕过 WPA2 与 WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员在 oss-security 邮件列表中披露了联发科 mt\_wifi 驱动程序中的严重安全漏洞。在 GL.iNet GL-MT6000 路由器上的测试表明，攻击者无需预共享密码即可绕过 WPA2 或 WPA3 认证直接接入网络、恢复 WPA3 会话密钥，甚至在未经身份认证前触发路由器崩溃重启。研究人员表示，其测试时所检查的受影响设备固件均未修复这些漏洞。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「技术背景」** 联发科专有的无线驱动 mt\_wifi 广泛内置于多款无线路由器与网络设备中，负责处理 Wi-Fi 连接建立以及 WPA2 和 WPA3 协议的认证流程。安全研究员 Mohammed al-Ramadany 将针对该驱动安全隐患的分析命名为“SAEnguine”，并在安全社区公开了涉及身份验证绕过等多组底层协议实现缺陷。

**「潜在影响」** 采用联发科闭源 mt\_wifi 驱动的无线路由器面临未授权接入与无线拒绝服务攻击风险，在相关厂商发布修复固件之前，受影响设备在物理无线信号覆盖范围内缺乏有效的加密接入保护。

**「社区讨论」** 社区讨论指出联发科芯片在消费级路由器及 OpenWrt 社区中部署极为广泛，潜在波及面巨大；部分评论者还将该问题与历史上即使禁用 WPS 仍能被绕过的认证漏洞以及博通协议栈缺陷进行了类比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://dzen.ru/a/ax4i5chpqGXsSxv_">В драйвере MediaTek mt _ wifi нашли обход защиты... | Дзен</a></li>
<li><a href="https://webmasto.com/mediatek-wi-fi-surucusunde-acik-bulundu-bazi-modemlere-sifre-olmadan-baglanilabiliyor">MediaTek Wi - Fi sürücüsünde açık bulundu, bazı... - Webmasto</a></li>
<li><a href="https://joho-todai.com/en/gl-mt6000-wifi-authentication-bypass-mediatek-driver-vulnerability/">MediaTek Driver Flaw Lets Devices Bypass Wi-Fi Authentication ...</a></li>

</ul>
</details>

**标签**: `#wi-fi security`, `#vulnerabilities`, `#mediatek`, `#embedded systems`, `#networking`

---

<a id="item-tech-news-3"></a>
### [研究者利用 GPU 图像匹配流程揭露阿尔茨海默病论文图片造假](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 利用基于 GPU 的图像匹配管线，在阿尔茨海默病研究文献中检测到了跨论文重复使用与篡改的图片。该流程在同一研究人员的论文图表中进行子区域比对，能够识别裁剪、缩放、旋转、镜像、重新着色以及对比度反转等像素级修改手段。整个分析基于单张 GPU 仅耗费数天及不足 100 美元的算力成本，验证了低成本计算机视觉工具筛查学术不端的可行性。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 生物医学研究领域长期受到实验图像重复利用与篡改等学术诚信问题的困扰，但以往跨论文排查主要依赖调查人员的人工肉眼比对，效率低且难以规模化。此次测试针对 PubMed Central 数据库中约 1.47 万篇开源论文的约 8.6 万张图表文件展开，旨在验证利用单张消费级 GPU 与计算机视觉技术自动化检测图像欺诈的可行性。

**「社区讨论」** 部分读者提出，鉴于该方案单卡运行成本不足百元且耗时极短，学术期刊理应将其作为投稿审查的标准环节。也有阿尔茨海默病研究者强调，尽管涉事论文存在严重的图像篡改问题，但这并不意味着淀粉样蛋白假说本身被证伪，该领域核心机理仍有大量独立的重复实验支撑。

<details><summary>参考链接</summary>
<ul>
<li>$100 AI audit flags reused figures in 17 top Alzheimer&#x27;s labs | MLQ.ai</li>

</ul>
</details>

**标签**: `#computer-vision`, `#image-processing`, `#scientific-integrity`, `#research`

---

<a id="item-tech-news-4"></a>
### [麻省理工学院学者推进广义黎曼猜想的形式化验证项目](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

麻省理工学院数学家 Andrew Sutherland 发布了关于广义黎曼猜想（Extended Riemann Hypothesis）形式化验证的项目页面，展示了基于 Lean 定理证明系统推进高深数学成果形式化的进展。该项目旨在通过形式化框架系统性检验相关数学推导，但当前摘要中仍包含 5 处代表尚未完全形式化闭合的“sorry”占位标记。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**「背景」** 广义黎曼猜想（ERH）是数论中最核心的未解命题之一，近年来数学界正探索借助交互式定理证明器 Lean 对高级数学证明进行机器形式化验证。此前，麻省理工学院研究员 Andrew Sutherland 等人已开始利用 Lean 与 Claude Code 等 AI 工具对黎曼猜想相关的前沿证明展开形式化校验。在 Lean 系统中，只有通过微内核校验的证明才算成立，尚未完成形式化推导的步骤通常会被标注为“sorry”占位符。

**「社区讨论」** 技术社区针对形式化验证的完整性与 AI 辅助数学的认知价值展开了讨论。有读者指出证明中残留的“sorry”标记说明验证仍未彻底完成，而支持者则强调多内核验证机制能提供极高的确定性；同时也有观点质疑，若高度依赖自动化工具，这类机器生成的证明是否还能像传统推导那样帮助人类数学家增进对问题的深层理解。

<details><summary>参考链接</summary>
<ul>
<li>RH Lean proof: verification files - MIT Mathematics</li>

</ul>
</details>

**标签**: `#formal verification`, `#lean`, `#mathematics`, `#artificial intelligence`, `#theorem proving`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 发布 2026.12.2 紧急安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

开源智能家居平台 Home Assistant 正式发布 2026.12.2 紧急安全更新，旨在修复底层 orjson 库缺陷引发的严重安全漏洞。该漏洞由安全机构 Trail of Bits 等披露，涉及潜在的未修补严重风险与远程访问安全问题。官方已向所有用户推送修复版本，并敦促管理员尽快升级以保护本地及远程连接环境的安全。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 安全研究团队 Trail of Bits 于 2026 年 12 月公开披露了 Python 高性能解析库 orjson 中的严重安全漏洞，攻击者可借此实现代码执行。由于上游维护者未确认并修复该漏洞，Trail of Bits 推出了包含修复补丁的分支版本 meteorjson，而依赖 orjson 处理数据的 Home Assistant 因此受到波及。

**「影响」** 作为防范措施，Nabu Casa 已针对运行 2026.12.1 及更早版本的实例禁用了通过 Home Assistant Link（原 Home Assistant Cloud）的远程访问功能；受影响用户必须尽快升级至 2026.12.2 或更新版本以恢复远程连接。

**「社区讨论」** 社区用户多对 Home Assistant 完善的一键备份与平滑升级机制表示认可，但讨论也确认了该安全隐患源于底层的 orjson 依赖缺陷。此外有用户提醒，若从较早版本（如 2026.9）跨版本升级，需特别留意配置迁移规则，以防遭遇设备名称丢失等兼容性问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant ... - Home Assistant</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026.12.2: orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant ... - Home Assistant</a></li>
<li><a href="https://www.nabucasa.com/news/2026-12-10-remote-access-security-update/">Update Home Assistant to keep remote access | Nabu Casa</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerabilities`

---

<a id="item-tech-news-6"></a>
### [SECOM 随机数种子缺陷致百万张证书序列号缺乏随机性](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 披露日本证书颁发机构 SECOM Trust Systems 存在配置漏洞，其部分签发环境使用系统启动时间作为随机数生成器的种子，导致生成的证书序列号随机性不足且可被复现，波及超过 101 万张证书。该问题由第三方研究人员发现，SECOM 已于 11 月 5 日更换生成器并移除了基于启动时间的种子逻辑，新签发的证书不再受影响。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 根据 CA/浏览器论坛（CA/Browser Forum）的基准要求，证书颁发机构签发的 X.509 证书序列号必须包含至少 64 位的不可预测随机数熵，以防范哈希碰撞和证书伪造攻击。若随机数生成器采用可预测的种子（如系统启动时间），生成的序列号熵值会大幅降低并违背合规标准。

**「受影响范围」** 截至 11 月 30 日，仍有 143,179 张存在序列号复现风险的缺陷证书在公网处于有效状态，相关站点与服务运营方需加速证书轮换以符合 Web PKI 规范。

**标签**: `#Web PKI`, `#Cryptography`, `#Computer Security`, `#Mozilla`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件 Bug 本质上是一种社会建构](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 很多开发者习惯将 Bug 视为代码中客观存在的缺陷，如同运行速度或内存占用一般具有物理事实属性。作者指出，程序是否存在 Bug 实际上并不取决于程序本身，而是取决于软件与使用、维护它的人类之间的关系。

**「方案」** 作者认为 Bug 的核心是“程序行为与人类预期的落差”：精心设计的功能可能被用户当成故障反向投诉，缺失的功能会被视为缺陷，而即便是程序崩溃等显见问题，也仅是因为所有人在此类场景下碰巧达成了一致共识。不仅如此，裁定什么算作 Bug 的主体还会随软件生命周期发生位移：个人项目取决于开发者自身意图，成长中的产品受制于各色用户的预期冲突，而大型企业则由管理者与核心付费客户的利益来决定。由于人类不同群体间永远无法在软件诉求上达成完全一致，因此即便是顶尖程序员或超级 AI，也无法编写出真正“零 Bug”的代码。

**「启示」** 追求绝对无 Bug 的软件在概念上如同画一个有四个角的圆，消除技术层面的崩溃固然关键，但软件维护的本质始终是在不同人类群体的冲突预期中寻找权衡。

**标签**: `#software engineering`, `#product management`, `#software quality`, `#philosophy of technology`

---