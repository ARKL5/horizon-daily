---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10
lang: zh
---

> 从 42 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Meta 开源通用大脑模型 Universal Brain Model](#item-tech-news-1) ⭐️ 8.0/10
2. [VLSI 2026 披露台积电 A16、英特尔 18A-P 与三星 SF2P 制程细节](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 因拒绝特定网站封锁指令从比利时撤回 1.1.1.1 公共 DNS](#item-tech-news-3) ⭐️ 7.0/10
4. [诉讼文件指控 Dario Amodei 曾批准从 LibGen 下载 500 万本图书用于 AI 训练](#item-tech-news-4) ⭐️ 7.0/10
5. [美国众议院提出前沿人工智能联邦监管法案草案](#item-tech-news-5) ⭐️ 7.0/10
6. [Weight Space Labs 发布直接在权重上训练的模型 Theta](#item-tech-news-6) ⭐️ 7.0/10
7. [后量子加密迁移引发对依赖 NSA 标准的争论](#item-tech-news-7) ⭐️ 7.0/10
8. [思科安全邮件网关曝出遭在途利用的未授权 Root 远程代码执行漏洞](#item-tech-news-8) ⭐️ 7.0/10
9. [Fortinet 确认 FortiManager 身份验证绕过漏洞遭在途利用](#item-tech-news-9) ⭐️ 7.0/10
10. [传统 .NET Framework 曝未授权远程代码执行漏洞](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI 联合高校发布文本水印技术 textGrain](#item-tech-news-11) ⭐️ 7.0/10
12. [研究者证明布尔函数对称 q 稳定性猜想并经 Lean 4 验证](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [美联储加息 25 个基点并暗示 2027 年可能继续加息](#item-finance-news-1) ⭐️ 9.0/10
2. [恒大地产破产清算查明债权超万亿元](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Meta 开源通用大脑模型 Universal Brain Model](https://github.com/facebookresearch/universal-brain) ⭐️ 8.0/10

Meta 开源了通用大脑模型（Universal Brain Model），提供了一个兼容五种不同脑监测设备的统一编码器架构。该模型基于跨多种设备的 11.3 万小时脑部活动记录数据训练而成。该项目旨在通过单一架构整合多源神经信号，为脑机接口与神经科学领域的通用表征建模提供开源基础。

hackernews · wondersky · 12月10日 02:39 · [社区讨论](https://news.ycombinator.com/item?id=50832741)

**「背景」** 人类脑活动记录主要依赖脑电图（EEG）、脑磁图（MEG）、颅内脑电（iEEG）、功能性磁共振成像（fMRI）及功能性近红外光谱（fNIRS）等技术，由于各设备的时空分辨率与信号特征差异显著，以往相关模型多针对单一设备独立设计。Meta 开源的 Universal Brain Model 采用掩码自编码器（Masked Autoencoder）架构，旨在联合上述五种采集模态的数据进行统一预训练，构建跨模态的脑信号基础模型。

**「影响」** 神经技术与脑机接口开发者现在可以使用该开源编码器在统一框架下对不同设备的神经 AI 模型进行基准测试；不过需要注意，研究中作为核心基准的最高规格 Large 模型目前尚未开放下载。

**「社区讨论」** 部分技术人员强调应严格区分“脑部活动监测”与“读取思想”，指出从远场偶极子信号反推神经具体活动的欠定性就像通过风扇噪音推测 CPU 具体计算一样困难，不必产生过度恐慌。同时，也有讨论对未来神经接口技术的监管边界及消费级硬件是否具备有效采集能力表达了关切与疑虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/facebookresearch/universal-brain">GitHub - facebookresearch / universal - brain : Universal Brain Model ...</a></li>
<li><a href="https://huggingface.co/facebook/universal-brain-base">facebook/ universal - brain -base · Hugging Face</a></li>
<li>Meta Universal Brain Model: One Open Encoder, 5 Devices | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#brain-computer interfaces`, `#machine learning`, `#neuroscience`, `#foundation models`, `#meta ai`

---

<a id="item-tech-news-2"></a>
### [VLSI 2026 披露台积电 A16、英特尔 18A-P 与三星 SF2P 制程细节](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 8.0/10

在 VLSI 2026 研讨会上，台积电、英特尔与三星公布了全环绕栅极（GAA）半节点衍生制程的技术细节与不同的背部供电设计。台积电计划于 2026 年第四季度量产埃米级 A16 制程，跳过间接供电方案，在逻辑与 SRAM 单元直接引入背面直接接触（DBC）的超级电轨（Super Power Rail）并将硅基底减薄至 0.1 微米以下。英特尔 18A-P 继续以间接 PowerVia 为基准，仅在高性能晶体管上增设背面源极接触；三星 SF2P 则完全维持正面供电，主要依靠材料应变和互连层优化提升性能。

rss · Semianalysis · 12月10日 02:40

**「技术背景」** 随着台积电、英特尔与三星相继将先进制程转向全环绕栅极（GAA）纳米片架构，单纯依靠晶体管尺寸微缩带来的性能红利逐渐收窄。在互补场效应晶体管（CFET）正式商用前，引入背面供电网络（BSPDN）及设计技术协同优化（DTCO）已成为各代工厂在半代衍生节点改善供电压降与布线密度的核心路径。

**「芯片物理设计与热管理权衡」** 代工厂在背部供电架构上的分化，要求 AI 与高性能计算芯片设计团队根据具体晶圆厂的接触方案重构电源分配网络，并在享受正面走线密度的同时专门应对背面超薄硅层的散热瓶颈。

**标签**: `#semiconductors`, `#hardware architecture`, `#intel`, `#tsmc`, `#manufacturing`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 因拒绝特定网站封锁指令从比利时撤回 1.1.1.1 公共 DNS](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 7.0/10

Cloudflare 宣布从比利时境内撤回其 1.1.1.1 公共 DNS 解析服务。该公司表示，与重新架构原本不进行过滤的全局 DNS 系统以满足当地针对特定网站名单的封锁裁决相比，直接撤出比利时所带来的技术与合规负担更小。此举使比利时用户无法继续通过本地网络直接访问该公共 DNS 解析节点。

hackernews · janee · 12月10日 10:10 · [社区讨论](https://news.ycombinator.com/item?id=50836021)

**「背景」** 公共递归 DNS 解析服务通常基于全球统一且未经拦截过滤的架构运行，旨在提供快速、通用的域名解析。然而，近年来欧洲多国法院与监管机构逐步将针对侵权或非法内容的网站封锁禁令，从本地互联网服务提供商扩展至公共 DNS 提供商，要求其按属地法规在特定国家范围内对指定域名实施解析阻断。

**「影响」** 自 2027 年 1 月 2 日起，归属比利时地理位置的 IP 地址将无法继续访问 1.1.1.1 公共解析服务。依赖该服务的比利时境内用户和网络管理员需要切换至其他第三方公共 DNS 或本地运营商解析服务，以防止发生域名解析失败。

**「社区讨论」** 有社区用户认为，Cloudflare 此举的主要考量在于避免开创妥协先例，防止日后陷入更多国家类似的内容审查与封锁诉求。同时，讨论中也提到欧洲法庭针对非法体育直播的严厉打击与版权游说是促成此类封锁判决的重要背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tldr.tech/story/94b4f90b-60e1-493c-90a3-07d4c3bcaaad">Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium | TLDR</a></li>

</ul>
</details>

**标签**: `#DNS`, `#Networking`, `#Cloudflare`, `#Internet Governance`

---

<a id="item-tech-news-4"></a>
### [诉讼文件指控 Dario Amodei 曾批准从 LibGen 下载 500 万本图书用于 AI 训练](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

最新的法庭诉讼文件披露，现任 Anthropic 首席执行官 Dario Amodei 曾批准通过 BitTorrent 从影子图书馆 LibGen 下载约 500 万本受版权保护的图书，用于构建 AI 模型的训练数据集。该指控为当前围绕前沿模型训练数据来源的版权诉讼提供了关键证据，揭示了实验室高管在获取海量文本数据过程中的决策细节。

hackernews · bigwheels · 12月9日 18:43 · [社区讨论](https://news.ycombinator.com/item?id=50826766)

**「背景」** 该指控源于版权方针对 Anthropic 使用受版权保护内容训练 AI 模型的侵权诉讼。音乐出版商在提交的修正起诉状中披露，Anthropic 首席执行官 Dario Amodei 在证据开示程序中承认曾批准通过种子下载盗版书库 LibGen，原告方据此试图追究其个人的直接法律责任。

**「影响」** 该指控直接加剧了针对 Anthropic 的版权侵权指控；鉴于法院裁定将独立下载与存储盗版数据的行为同模型训练本身的合理使用区分对待，Anthropic 最终就使用盗版图书训练 Claude 达成了经联邦法院批准的 15 亿美元集体诉讼和解，按每本书约 3000 美元的标准向涉案作者进行赔偿。

**「社区讨论」** 社区讨论指出，涉事行为发生在 Amodei 任职于 OpenAI 时期，而非 Anthropic 成立之后，应准确区分其当时的企业身份。部分评论探讨了法院是否会像追究普通个人 BT 下载侵权一样追究高管的个人法律责任，同时也有观点借此质疑现有版权体系对大语言模型创新的限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://torrentfreak.com/anthropic-ceo-admitted-approving-libgen-torrenting-music-publishers-say/">Anthropic CEO Admitted He Approved LibGen Torrenting , Music...</a></li>
<li><a href="https://www.authorsalliance.org/2025/09/05/bartz-v-anthropic-a-preliminary-look-at-what-libgen-books-may-be-included-in-the-class-action/">Bartz v. Anthropic: A Preliminary Look at What LibGen Books ...</a></li>
<li><a href="https://apnews.com/article/ai-anthropic-copyright-settlement-claude-books-bartz-74b140444023898aeba8579b6e9f0d63">Judge approves a $1.5B Anthropic settlement over books used ...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#training data`, `#copyright law`, `#ai policy`

---

<a id="item-tech-news-5"></a>
### [美国众议院提出前沿人工智能联邦监管法案草案](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 7.0/10

美国众议院议员提出了一项名为《安全人工智能法案》（SAFE AI Act）的立法提案，拟对前沿人工智能（Frontier AI）模型建立联邦层面的监管体系与严格法律责任规则。草案条款提议对前沿模型开发者实施严格责任制，规定即使开发者已尽到合理审慎义务，若模型造成了可合理预见的第三方损害且该行为并非由最终用户或微调中介故意造成，开发者仍须承担赔偿责任。该法案目前仍处于立法草案阶段，旨在规范先进大模型的研发合规与潜在伤害归责。

hackernews · freakynit · 12月10日 04:24 · [社区讨论](https://news.ycombinator.com/item?id=50833479)

**「立法背景」** 2026 年 11 月底与 12 月初，美国众议员 Sara Jacobs、Celeste Maloy 和 Don Beyer 先后公布了立法框架并发布跨党派《安全人工智能法案》（SAFE AI Act）的讨论草案文本。该法案旨在针对前沿人工智能模型开发者建立联邦层面的监管要求，包括强制执行安全框架、实施事故报告机制及提升透明度。

**「影响」** 若该法案最终通过，前沿 AI 模型开发者（尤其是开源权重发布方）将面临严苛的法律与合规约束：不仅须向 CAISI 提交并执行具备法律约束力的安全框架，在安全争议期间还需冻结模型发布，且无法通过单方面免责声明规避责任，需为下游意外操作或微调版本引发的可预见第三方损害承担严格联邦法律责任。

**「社区讨论」** 社区讨论重点关注草案中的无过错严格责任条款，多位开发者担忧若第三方对开源权重的微调或部署引发不可预见损害仍由原作者负责，将对美国开源模型生态造成严重阻碍；同时有评论指出法案对“人工智能”的法定定义过于宽泛，可能误伤常规自动化软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sarajacobs.house.gov/news/press-releases/jacobs-maloy-beyer-release-outline-for-sweeping-bipartisan-ai-safety-legislation">Jacobs, Maloy, Beyer Release Outline For Sweeping, Bipartisan ...</a></li>
<li><a href="https://sarajacobs.house.gov/news/press-releases/reps-sara-jacobs-celeste-maloy-don-beyer-release-discussion-draft-text-of-bold-bipartisan-ai-safety-legislation">Reps. Sara Jacobs, Celeste Maloy, Don Beyer Release ...</a></li>
<li>Draft SAFE AI Act Would Restrict Open-Weight AI — Chip Dispatch</li>
<li>SAFE AI Act: Bipartisan Draft Sparks Open-Source… · AGI Hunt</li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#ai policy`, `#ai regulation`, `#frontier models`

---

<a id="item-tech-news-6"></a>
### [Weight Space Labs 发布直接在权重上训练的模型 Theta](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Weight Space Labs 推出了名为 Theta 的模型，该模型采用变分自编码器（VAE）架构，直接在神经网络的权重数据上进行训练，旨在探索权重空间（weight space）中的表征学习。开发方宣称通过在潜在空间中采样功能性网络，可能为网络生成提供新途径。目前该成果主要聚焦于权重空间的生成与实验探索，其在更大参数规模模型上的泛化性与实际效果仍有待验证。

hackernews · goatley · 12月9日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=50823377)

**「背景」** 传统机器学习模型通常在文本或图像等外部数据集上通过梯度下降优化参数。而权重空间（weight space）研究则将神经网络自身的参数权重作为数据对象，尝试将其编码至紧凑、可微的潜在空间并解码为可用网络，以探索直接在参数分布层面进行表征与模型生成。

**「开发者影响」** 开发者可通过 Hugging Face 获取 Theta 预训练检查点（最大达 3B 参数），直接在隐空间中对神经网络权重进行嵌入表征、微调或加速新网络训练；但该方法需适配其按行切分的 256 权重 token 结构，且目前其支持和适配的网络规模仍受检查点参数所限。

**「社区讨论」** 部分开发者质疑将权重变分自编码器称为“基础模型”及宣称其可替代传统训练属于营销夸大。此外有评论指出，当前权重空间方法多局限于小模型实验，尚未在超过 30 亿参数（3B）的模型上得到充分验证，在较大参数规模下其实际调整效果往往会明显减弱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/weightspacelabs/theta">weightspacelabs/ theta : Theta - a foundation model of neural ...</a></li>
<li><a href="https://huggingface.co/weightspacelabs/theta-1B">weightspacelabs/theta-1B · Hugging Face</a></li>
<li><a href="https://explainx.ai/blog/weightspace-labs-theta-foundation-model-neural-network-weights-mit-hugging-face-december-2026">Theta by Weight Space Labs: Model of Neural Network Weights ...</a></li>
<li><a href="https://weightspacelabs.ai/theta/">Introducing Theta.</a></li>

</ul>
</details>

**标签**: `#machine learning`, `#deep learning`, `#neural networks`, `#meta-learning`

---

<a id="item-tech-news-7"></a>
### [后量子加密迁移引发对依赖 NSA 标准的争论](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

随着互联网加速向后量子密码学（PQC）过渡，安全研究分析呼吁企业在升级底层加密体系时，不应单纯依赖美国国家安全局（NSA）推荐的算法列表，而应优先参考独立密码学界认可的方案。该观点指出，历史上曾存在情报机构介入标准化进程以保留解密优势或削弱密钥强度的先例，因此在替换现有公钥加密体系时需防范潜在的国家级干预风险。

hackernews · charlieok · 12月9日 18:16 · [社区讨论](https://news.ycombinator.com/item?id=50826306)

**「背景与争议起源」** 随着技术演进与计算能力提升对现行网络加密体系构成潜在冲击，行业正面临向新一代加密标准选型和过渡的必要。在此过程中，技术社区对应当采纳美国国家安全局（NSA）背书的规范，还是坚持采用经独立密码学界全面公开审查的算法，长期存在安全性与信任度上的分歧。

**「社区讨论」** 部分读者回顾了 NSA 曾限制 DES 密钥长度但同时协助优化 S 盒抵御差分分析的历史，指出情报机构在对抗外部威胁时自身也需要稳固的安全防御；另有声音质疑作者的独立密码学资质，认为目前主流学术界普遍认真采纳官方推荐标准，盲目脱离既有路线可能缺乏可靠替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://soghoian.net/blog/internet-needs-new-locks/">The Internet Needs New Locks . Don&#x27;t Let NSA Pick Them.</a></li>
<li><a href="https://t.me/hacker_news_feed/134633">Hacker News – Telegram</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#post-quantum-cryptography`, `#encryption`

---

<a id="item-tech-news-8"></a>
### [思科安全邮件网关曝出遭在途利用的未授权 Root 远程代码执行漏洞](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 7.0/10

思科发布安全通告，警告其 Cisco Secure Email Gateway（安全邮件网关）存在一个未经身份验证的 root 级别远程代码执行（RCE）漏洞，且该漏洞目前正遭到在途利用。远程攻击者无需凭据即可利用该缺陷在底层系统执行任意代码并获取最高 root 权限。鉴于该网关常作为企业边界邮件基础设施部署且已被用于实际攻击，相关运维团队需保持高度警惕。

hackernews · wondersky · 12月10日 00:10 · [社区讨论](https://news.ycombinator.com/item?id=50831338)

**「背景」** Cisco Secure Email Gateway（前身为 Email Security Appliance，ESA）是部署在企业网络边界过滤外部威胁的核心电子邮件安全网关。本次被活跃利用的漏洞编号为 CVE-2026-131530，未经身份验证的外部攻击者可通过向网关发送特制邮件触发代码注入并获取 root 控制权。

**「安全影响与应对」** 由于该未授权远程代码执行漏洞正遭受在途利用，部署 Cisco Secure Email Gateway 的企业面临网关被攻击者获取 root 权限并完全接管的直接风险；安全与网络运维团队需立即核查暴露的邮件网关实例，并依据思科官方安全通告尽快安装补丁或采取防护缓解措施。

**「社区讨论」** 社区讨论指出，这是思科邮件相关产品在一年内被曝出的第四个 root 级别安全漏洞。部分开发者还回顾了该产品（原 IronPort）在被思科收购前后的团队规模变化，认为长期维护人员不足可能导致了此类高危缺陷频发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/b/axojjv6SbAyy8h3B">Cisco исправила уязвимость в почтовом шлюзе Cisco ... | Дзен</a></li>
<li><a href="https://pasqualepillitteri.it/tr/news/41250/cisco-secure-email-gateway-cve-2026-131530-acigi-istismar">Cisco Secure Email Gateway &#x27;deki kritik CVE-2026-131530 açığı...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#vulnerability`, `#cisco`, `#enterprise-software`

---

<a id="item-tech-news-9"></a>
### [Fortinet 确认 FortiManager 身份验证绕过漏洞遭在途利用](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 7.0/10

Fortinet 确认其集中化网络管理平台 FortiManager 存在一个已被在途利用的严重身份验证绕过漏洞，CVSS 评分为 9.6。该漏洞允许攻击者绕过身份验证控制，对企业核心网络基础设施构成直接威胁。官方已通过安全通告确认了该风险，相关管理员需重点排查设备暴露情况并推进安全修复。

hackernews · wondersky · 12月10日 01:10 · [社区讨论](https://news.ycombinator.com/item?id=50831882)

**「背景」** FortiManager 与 FortiAnalyzer 是 Fortinet 用于集中管理网络设备及分析安全日志的企业级运维平台。Fortinet 于 2026 年 12 月发布安全通告 FG-IR-26-290，指出漏洞 CVE-2026-147577 存在于 Web 管理界面中，允许未授权攻击者在无需登录的情况下执行非授权指令。

**「应对措施与影响」** 部署了 FortiManager 的组织需要立即全面排查相关实例，并尽快应用官方安全更新或配置缓解措施；对于暂时无法修复的系统，应切断其互联网暴露或暂停服务，以防止核心网络管理设施遭到未经授权的渗透。

**「社区讨论」** 有评论指出 CVSS 9.6 的评分可能高估了真实环境中的风险，因为合规架构通常要求将 FortiManager 等核心管理系统严格隔离在内网并通过堡垒机访问；但该讨论也提到，类似 FortiAnalyzer 等边缘监控系统在网络安全标准中的特权边界往往较为模糊，可能面临更大的实际敞口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/fortinet-confirms-fortimanager-auth-bypass-exploited-in-the-wild-cvss-9-6--uhspfdrig">Fortinet confirms FortiManager auth bypass exploited in...</a></li>
<li><a href="https://www.rescana.com/post/fortinet-fortimanager-cve-2026-147577-flaw-exploited-to-run-commands-without-logging-in-upgrade-now">Fortinet FortiManager Flaw Exploited to Run Commands Without ...</a></li>
<li><a href="https://nhimg.org/faq/you-patch-mitigate-cve-2024-47575-fortinet-fortimanager-missing-authentication/">How do you patch or mitigate CVE-2024-47575 (Fortinet ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#vulnerabilities`, `#networking`, `#systems-administration`

---

<a id="item-tech-news-10"></a>
### [传统 .NET Framework 曝未授权远程代码执行漏洞](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 7.0/10

传统 .NET Framework 的运行时编译管道被曝存在未授权远程代码执行漏洞，攻击者可直接在对外暴露的 IIS 服务器上执行任意代码。英国国家网络安全中心（NCSC）等安全机构证实该漏洞已出现活跃的在野利用，而现代 .NET Core 及 .NET 5 与后续版本不受影响。使用 IIS 托管服务的环境即使主业务已迁移至新架构，也可能因为 IIS 默认站点开启了旧版 .NET Framework 支持而面临暴露风险。

hackernews · testemailfordg2 · 12月9日 21:03 · [社区讨论](https://news.ycombinator.com/item?id=50828804)

**「背景」** 传统 .NET Framework 的 ASP.NET 运行时编译流水线允许处理 Web 应用的动态编译，但相关逻辑存在的代码注入缺陷使未授权攻击者可通过单次特制请求读取服务器内存。安全研究人员可利用该缺陷窃取 IIS machineKey，进而针对配置了显式 machineKey 的站点执行任意代码或导致 Windows 系统崩溃。

**「影响与应对措施」** 鉴于该漏洞（CVE-2026-142748）已出现野外在途利用，美国网络安全与基础设施安全局（CISA）已将其列入已知被利用漏洞（KEV）清单，暴露在公网的 IIS 服务器运维人员需紧急安装安全补丁，或排查并关闭受影响的旧版 .NET Framework 默认站点支持以阻断攻击路径。

**「社区讨论」** 有运维人员反映，尽管自身应用均运行于 .NET Core，仍因 IIS 默认站点启用了旧版 .NET Framework 而遭到探测利用。开发者同时指出，WCF 和旧版 ASP.NET Razor 页面的迁移成本过高，是大量企业至今仍滞留在传统 .NET Framework 的主要原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce">.NET Framework flaw lets unauthenticated attackers run code ...</a></li>
<li><a href="https://radar.cloudflare.com/zero-wire">Zero Wire | Cloudflare Radar</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-142748-nemesiis-faq-remote-code-execution-in-microsoft-iis-asp-net-framework">NemesIIS (CVE-2026-142748) FAQ: IIS and ASP.NET RCE | Tenable®</a></li>

</ul>
</details>

**标签**: `#.net framework`, `#asp.net`, `#security`, `#iis`, `#vulnerability`

---

<a id="item-tech-news-11"></a>
### [OpenAI 联合高校发布文本水印技术 textGrain](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 7.0/10

OpenAI 联合宾夕法尼亚大学及耶鲁大学研究人员发布论文，推出文本水印技术 textGrain。在针对 GPT-5.4 的测试中，未经编辑的水印文本检测率约为 90%，在随机删除 20% 单词后检测率降至 47.26%，抗扰动表现优于 SynthID-Text 和 TextSeal。目前该技术已在欧盟地区应用于符合条件的 ChatGPT 与 Codex 输出，受支持模型的 API 客户亦可自愿选择开启。

telegram · zaihuapd · 12月10日 06:30

**「背景」** OpenAI 曾在 2026 年 10 月发布技术报告介绍 textGrain，并开始向 API 客户提供该水印的可选配置支持。该方案采用熵校准采样技术，将模型生成过程中的采样熵损失设定为显式可调的预算，以在控制文本输出质量变化的前提下嵌入可检测标识。

**「影响」** OpenAI 已在欧盟地区启用 textGrain 并向 API 开发者开放自愿开启选项，为在当地部署受支持模型的企业和开发者提供了满足《欧盟人工智能法案》关于生成式 AI 输出需嵌入机器可读标识（Article 50\(2\)）的技术合规路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cdn.openai.com/pdf/e9508624-d767-41b6-a26d-e34ca798ada6/textgrain-entropy-calibrated-watermarking-for-language-model-text.pdf">textGrain technical report</a></li>
<li><a href="https://www.alphaxiv.org/abs/2610.textgrain-entropy-calibrated-watermarking">textGrain : Entropy - Calibrated Watermarking for Language... | alphaXiv</a></li>
<li><a href="https://www.edenai.co/post/ai-text-watermarking-llm-apis">AI Text Watermarking in 2026: Which LLM APIs Mark Their Output...</a></li>
<li><a href="https://www.techtimes.com/articles/321174/20260721/eu-finalizes-ai-disclosure-rules-watermarking-mandate-outpaces-technology.htm">EU Finalizes AI Disclosure Rules as Watermarking Mandate ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI Safety`, `#Watermarking`, `#Large Language Models`

---

<a id="item-tech-news-12"></a>
### [研究者证明布尔函数对称 q 稳定性猜想并经 Lean 4 验证](https://arxiv.org/abs/2612.11578) ⭐️ 7.0/10

Adel Javanmard、Vahab Mirrokni 与 David P. Woodruff 在 arXiv 发表论文，宣布证明了布尔函数对称 q 稳定性猜想在参数 q∈\[1/2,9\] 且相关系数 ρ∈\[-1,1\] 时成立。研究团队已使用交互式定理证明器 Lean 4 完成了全套证明的形式化验证，并将验证代码开源于 google-research 的 GitHub 仓库。论文同时指出，q=1/2 与 q=9 两个边界条件均已达到极限，无法再进一步放宽。

telegram · zaihuapd · 12月10日 08:30

**「背景」** 布尔函数的稳定性分析主要研究输入受到噪声扰动时函数输出的相关性与极值特征，其中对称布尔函数的输出仅取决于输入中 1 或 0 的数量。对称 q 稳定性猜想给出了该类函数在特定参数范围内的稳定性界限，而借助 Lean 4 等交互式定理证明器进行形式化验证，能够通过机器检查确保复杂数学推导的绝对严谨性。

**「理论与验证影响」** 该研究确定了对称 q 稳定性猜想在临界端点 q=1/2 与 q=9 处的极值特征并推导出平衡形式的 Courtade–Kumar 不等式，同时在 GitHub 开源了经 Lean 4 内核检查的大规模形式化文件与数值证书，使理论计算机科学与形式化数学研究者能够直接复核该猜想的严谨证明并构建后续工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Symmetric_Boolean_function">Symmetric Boolean function - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2612.11578">[2612.11578] A Proof of the Symmetric q-Stability Conjecture ...</a></li>
<li><a href="https://github.com/jaredec/todayinai/issues/88">Lead: Yu&#x27;s symmetric q-stability conjecture proved on [1/2, 9 ...</a></li>

</ul>
</details>

**标签**: `#Formal Verification`, `#Lean 4`, `#Theoretical Computer Science`, `#Mathematics`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储加息 25 个基点并暗示 2027 年可能继续加息](https://www.cnbc.com/2026/12/09/fed-rate-decision-warshs-press-conference-takeaways.html) ⭐️ 9.0/10

美联储宣布将基准利率上调 25 个基点，并出人意料地释放出 2027 年可能还会加息两到三次的政策信号。美联储主席凯文·沃什（Kevin Warsh）强调控制通胀仍是首要任务，并重申央行决策保持独立，不受白宫降息施压的影响。

rss · CNBC Finance · 12月9日 22:10

**「背景」** 美联储依法独立制定货币政策，通常通过提高基准利率增加借贷成本以抑制通胀，而本次决议前特朗普团队成员曾致信美联储理事施压要求降息。

**标签**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Inflation`, `#Central Bank Independence`

---

<a id="item-finance-news-2"></a>
### [恒大地产破产清算查明债权超万亿元](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 8.0/10

恒大地产破产清算案近日召开首次债权人会议，破产管理人初步查明公司涉及 7481 户已知债权人，债权总额约 1.06 万亿元。恒大地产目前账面货币资金仅 3.84 亿元，清偿覆盖率约为 0.036%，管理人初步判定其已严重资不抵债并计划适时申请宣告破产。

telegram · zaihuapd · 12月10日 07:00

**「背景」** 恒大地产此前因债务危机进入破产清算程序，本次召开的首次债权人会议是核查申报债权与资产底数、评估企业清偿能力并推进后续清算流程的法定环节。

<details><summary>参考链接</summary>
<ul>
<li>恒大地产破产案初核结果出炉：总负债超1万亿，账面货币资金仅剩3.84亿，资不抵债将申请破产，并追收历史分红等违法行为|债权人小组_网易订阅</li>

</ul>
</details>

**标签**: `#Evergrande`, `#bankruptcy liquidation`, `#Chinese real estate`, `#debt restructuring`

---