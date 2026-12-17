---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [加拿大通过 C-22 法案允许秘密监控，Windscribe 宣布撤出该国](#item-tech-news-1) ⭐️ 7.0/10
2. [Google 推出 Gemini Live 1 与 Live Duplex 1 实时语音模型及 API](#item-tech-news-2) ⭐️ 7.0/10
3. [iOS 漏洞致应用可绕过权限访问相机](#item-tech-news-3) ⭐️ 7.0/10
4. [Google 推出网络防御前沿模型 Gemini Titanium](#item-tech-news-4) ⭐️ 7.0/10
5. [影子图书馆 Anna&\#x27;s Archive 传出终止运营消息](#item-tech-news-5) ⭐️ 7.0/10
6. [美国四州起诉中美主流 AI 公司要求独立安全监管](#item-tech-news-6) ⭐️ 7.0/10
7. [Oracle 修复存在 24 年的 Oracle24Shell 远程代码执行漏洞](#item-tech-news-7) ⭐️ 7.0/10
8. [吉林大学团队将高压氢基超导转变温度提升至 270K 以上](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [加拿大通过 C-22 法案允许秘密监控，Windscribe 宣布撤出该国](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大立法机构通过了 C-22 法案，引发公民自由组织的强烈抗议。根据加拿大公民自由协会（CCLA）的说明，该法案允许政府在无需司法许可的情况下，秘密命令通讯应用、智能家居设备及手机等数字服务在产品中构建监控工具，并可强制企业记录用户的地理位置、交互对象及应用使用情况达 6 个月。面对该法案的合规要求，加拿大本土 VPN 提供商 Windscribe 宣布拒绝遵守并正式撤出加拿大。

hackernews · slopinthebag · 12月16日 23:44

**「背景信息」** 加拿大 C-22 法案在立法审议期间就已引发广泛争议，谷歌等科技企业与民权机构此前曾公开警告，该法案拟赋予政府通过保密命令强制调取用户数据的广泛权力。批评者一直对缺乏司法授权的秘密指令机制表示担忧，认为强制数字产品内置追踪与监控要求将严重破坏端到端隐私保护并引入安全漏洞。

**「影响」** 在加拿大运营的数字服务与隐私工具提供商将面临强制植入监控机制或关闭加拿大业务的选择，同时消费者也面临常用加密通讯服务因合规冲突撤出该国市场的风险。

**「社区讨论」** Windscribe 团队成员指出 C-22 法案在公众和媒体长期缺乏关注的情况下悄然推进；其他讨论者则担忧法律强制预留的后门会成为严重的安全攻击面，并预测法案核心条款将因涉嫌违反《权利与自由宪章》面临宪法诉讼。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ln24international.com/2026/05/27/google-and-tech-firms-raise-alarm-over-canadas-bill-c-22-surveillance-powers/">Google and Tech Firms Raise Alarm Over Canada ’s Bill C - 22 ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#cybersecurity`, `#tech-policy`, `#surveillance`

---

<a id="item-tech-news-2"></a>
### [Google 推出 Gemini Live 1 与 Live Duplex 1 实时语音模型及 API](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 推出了面向实时语音交互的 Gemini Live 1 与 Gemini Live Duplex 1 模型。开发者可通过 Google AI Studio 和 Gemini API 调用 gemini-live-1 升级生产级语音代理，或通过支持 WebRTC 与 WebSocket 的 Live Interactions API 接入 gemini-live-duplex-1。其中 Duplex 版本支持双工对话、屏幕共享实时反馈、异步工具调用以及 Google 搜索接地能力。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「技术背景」** Google 此前在移动端 Gemini 应用中上线了用于实时对话的 Gemini Live 功能。传统的语音助手多依赖半双工的轮流交互或多阶段流水线处理，而全双工交互要求模型能在持续接收并处理音频与视频输入的同时实时生成语音响应。

**「开发者影响」** 对于构建生产级语音智能体的开发者而言，新模型在支持 WebRTC 与 WebSocket 的同时保持了对既有 Live API 的兼容性，现有系统无需重构即可平滑升级，且新增的缓存支持有助于降低大规模语音调用的运行成本。

**「社区讨论」** 部分在 Google AI Studio 中体验新模型的开发者指出了当前交互的缺陷：有用户反映使用 Duplex 1 数分钟后音频播放开始严重滞后于界面文字转录，另有用户测试发现若不佩戴耳机使用扬声器，模型无法有效过滤自身声音并会陷入自我对话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.talkandroid.com/541090-gemini-live-1-gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 Arrive From Google</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://theresanaiforthat.com/model/gemini-live-1/">Gemini Live 1 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#gemini`, `#voice agents`, `#apis`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [iOS 漏洞致应用可绕过权限访问相机](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

安全研究分析披露了编号为 CVE-2026-86990 的系统漏洞细节，该缺陷存在于 iOS 的 cmcapture 组件中。该漏洞允许第三方应用在用户明确选择“不允许”（Don&\#x27;t Allow）相机权限的情况下，依然绕过系统限制调用相机。苹果公司此前已在 iOS、iPadOS、macOS 以及 visionOS 的多个维护版本中推送了针对该漏洞的安全修复。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「权限校验背景」** iOS 依靠系统守护进程对摄像头等敏感硬件进行权限隔离与访问控制，第三方应用必须在获得用户明确授权后才能接收画面数据流。该漏洞的关键在于守护进程在会话鉴权时未能正确核验调用方身份，攻击者通过在请求中传入系统自带应用（如“测距仪”应用）的 sourceToken，导致守护进程直接复用系统应用的授权状态下发了实时视频帧。

**「影响」** 该漏洞破坏了移动操作系统的核心隐私边界，未更新系统的用户面临在明确拒绝授权后仍被窥探图像数据的风险，需升级至包含安全补丁的系统版本。

**「社区讨论」** 社区讨论聚焦于操作系统权限与硬件指示灯的真实隔离程度，有评论者指出摄像头活动指示（如屏幕绿点）在旧机型和特定高权限进程中并非完全受硬件强制约束，引发了对系统层隐私标识可信度的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/">CVE-2026-86990: A Camera Permission Bypass on iOS - dbg.re</a></li>
<li><a href="https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/">CVE-2026-86990: A Camera Permission Bypass on iOS - dbg.re</a></li>

</ul>
</details>

**标签**: `#ios`, `#security`, `#privacy`, `#vulnerability`

---

<a id="item-tech-news-4"></a>
### [Google 推出网络防御前沿模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 推出专用于网络防御的前沿 AI 模型 Gemini Titanium，称其在网络防御任务中具备业界领先性能。该模型采用门控准入机制，仅通过 Fairwind Program 新增的 Fairwind Beacon 层级向经过额外审查的获批合作伙伴开放。目前该模型已在 Google 内部团队及 Wiz、Mandiant 等安全团队部署测试；在早期测试中，五组研究人员在 48 小时内利用该模型发现并报告了 100 多个零日漏洞。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** Google 此前设立了 Fairwind Program，旨在将专用的 Gemini 网络安全模型提供给关键基础设施运营方、医疗机构和防务团队等高优先级防御者。为管控前沿双重用途模型的滥用风险，Google 在该计划中设立了审查更严格的 Fairwind Beacon 层级作为分发渠道。

**「准入限制与影响」** 由于该模型仅通过 Fairwind Beacon 层级向通过额外审查的受邀合作伙伴开放，普通开发者和中小团队目前无法直接调用其审计代码；这使自动化漏洞挖掘与修补能力初期集中在头部安全机构，获批接入的测试团队（如 Wiz）能在 10 小时内检出通用大模型耗时超 400 小时仍遗漏的代码缺陷。

**「社区讨论」** 社区讨论普遍对其严格的准入审查表达顾虑，认为高度设限的访问机制主要惠及大型机构，将初创团队和独立开发者排除在外。部分技术人员还质疑对逆向工程等防御关键能力的限制倾向，并担忧安全工具被过度集中会阻碍中小型团队保护自身系统的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#cybersecurity`, `#google gemini`, `#large language models`

---

<a id="item-tech-news-5"></a>
### [影子图书馆 Anna&\#x27;s Archive 传出终止运营消息](https://annas-archive.gl/) ⭐️ 7.0/10

知名影子图书馆及数字文献归档项目 Anna&\#x27;s Archive 传出停止运营的消息。该平台长期聚合与索引来自 Sci-Hub、Library Genesis 和 Z-Library 等渠道的海量图书与学术论文资源。由于缺乏更详尽的官方公告正文，目前该项目关停的具体原因和后续数据处置细节仍待进一步披露。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「项目背景」** Anna&\#x27;s Archive 于 2022 年由匿名人士 Anna 创立，是一个聚合各大影子图书馆（shadow library）资源的元搜索引擎\[tool-1-1\]。该项目脱胎于旨在镜像备份影子图书馆的匿名项目“海盗图书馆镜像”（Pirate Library Mirror），曾于 2022 年 9 月完成了对知名电子书库 Z-Library 的全量数据抓取与存档\[tool-1-1\]。

**「潜在影响」** 依赖该聚合检索系统的科研人员与读者失去了跨库一站式获取数字书籍和文献的统一入口，相关检索需求将不得不重新分散至独立的去中心化做种节点或其他镜像项目。

**「社区讨论」** 社区用户对平台关闭深感遗憾，有自建节点做种的用户指出该项目的种子包过去缺乏细致分类导致选择性备份较为繁琐，但也证实核心文献数据仍有分布式副本存留；同时，部分讨论提到了 WeLib 等代码分支与镜像项目作为后续替代渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**标签**: `#digital-preservation`, `#open-access`, `#shadow-libraries`, `#data-archiving`

---

<a id="item-tech-news-6"></a>
### [美国四州起诉中美主流 AI 公司要求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长在罗德岛联邦地区法院提起诉讼，指控 Anthropic、OpenAI、Meta、SpaceX、Alphabet 以及阿里巴巴、DeepSeek、月之暗面和智谱等多家中美科技公司在未妥善解决安全隐患的情况下竞相推进先进模型研发。起诉方要求法院对被告实施强制性独立安全监管，明确模型造成损害时的赔偿责任，并设立举报人保护机制。此外，四州还申请了一项初步禁令，要求相关公司在能证明系统足够安全之前，暂停训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「监管背景」** 目前前沿人工智能开发主要依赖厂商的内部红队测试与自愿性安全承诺，缺乏具有法律强制力的独立第三方审查机制。随着商业竞争加剧，各界对模型带来的潜在公共安全风险日趋警惕，法律界亦在持续探讨将前沿模型研发界定为高度危险活动并追究开发者法律责任的可行性。

**「影响」** 若法院批准该初步禁令申请，涉案科技公司将被迫暂停后续前沿 AI 模型的训练与发布，并须接受法院指定的外部安全监督与强制安全事件披露，直至能举证证明其系统具备充分安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c3pw4glkp202o">US states sue OpenAI , Anthropic and Google to stop &#x27;ultrahazardous...</a></li>
<li><a href="https://tech.yahoo.com/ai/breaking-news/article/states-sue-openai-anthropic-and-other-ai-companies-over-abnormally-dangerous-activity-142741361.html">States sue OpenAI , Anthropic and other AI companies over...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt frontier AI</a></li>

</ul>
</details>

**标签**: `#AI Safety`, `#AI Regulation`, `#Tech Policy`, `#Frontier Models`

---

<a id="item-tech-news-7"></a>
### [Oracle 修复存在 24 年的 Oracle24Shell 远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 7.0/10

Oracle 发布安全更新修复了潜伏约 24 年的远程代码执行高危漏洞 CVE-2026-127507（代号 Oracle24Shell，CVSS 评分为 9.8）。该漏洞位于 Oracle XML DB 组件中，攻击者可利用解析 HTTP 认证头时的整数下溢触发越界写入，无需账号即可通过网络或默认的 1521 数据库监听端口执行系统命令，且不会留下登录失败审计记录。漏洞影响 Oracle Database 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3 等主流版本，已停止支持的老旧版本（如 9.2 和 10.2）也存在同源底层缺陷。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB（XDB）是集成于 Oracle 数据库的原生组件，负责处理 XML 数据存储以及基于 HTTP 等协议的网络通信与身份认证请求。据安全团队 Xint 披露，该组件在处理传入认证头部的解析逻辑中长期存在缺陷，使得攻击者无需有效凭据即可触发内存异常，导致该远程代码执行风险自 20 多年前的早期版本起便一直留存至今。

**「影响与应对措施」** 目前第三方利用代码和技术分析已公开流出，数据库管理员需尽快将 19c 和 23ai 分别升级至 19.33 与 23.26.4 及以上版本，21c 则需安装 12 月安全补丁，并收紧 1521 端口的网络访问权限以降低暴露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24 Shell Database Flaw Lets Attackers Run Server...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#vulnerability`, `#oracle database`, `#database security`

---

<a id="item-tech-news-8"></a>
### [吉林大学团队将高压氢基超导转变温度提升至 270K 以上](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 7.0/10

吉林大学刘广韬与黄晓丽两个团队分别在《自然》同期发表独立研究成果，在高压富氢化合物中观测到 270K 及以上的超导转变，刷新了此前的超导转变温度纪录。刘广韬团队在高压环境下合成了笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中稳定复现了该超导转变；黄晓丽团队则证实了立方结构 La-Sc-H 体系同温区的超导电性，并通过氢氘同位素替换导致转变温度下降约 72K 的实验现象，直接验证了氢原子振动在超导机制中的关键作用。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 在高压环境下探索笼合物型富氢超导体是实现近室温超导的关键路线之一。吉林大学物理团队此前已通过理论计算预测了 LaSc₂H₂₄ 结构的高温超导潜质，为后续在高压条件下实验合成该体系并验证其超导电性提供了设计基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phy.jlu.edu.cn/info/1017/7118.htm">JACS | 刘寒雨、钟鑫、刘广韬在高压强下La-Sc-H三元氢基超导体研究取...</a></li>

</ul>
</details>

**标签**: `#Superconductivity`, `#Materials Science`, `#Physics`, `#Scientific Research`

---