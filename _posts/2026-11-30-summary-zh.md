---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 34 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [TrojanMaxxing：无需梯度下降直接在权重空间向 VLM 植入后门](#item-tech-news-1) ⭐️ 7.0/10
2. [Cloudflare Radar 追踪全网后量子加密采用率](#item-tech-news-2) ⭐️ 7.0/10
3. [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](#item-tech-news-3) ⭐️ 7.0/10
4. [阿斯麦与台积电拟将 EUV 光掩模尺寸翻倍以提升曝光效率](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [亚马逊计划对外直接销售自研 AI 芯片](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TrojanMaxxing：无需梯度下降直接在权重空间向 VLM 植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

研究提出了名为“TrojanMaxxing”的攻击技术，展示了如何利用权重空间编程（weight-space programming），在无需标准梯度下降训练的情况下一次性直接向视觉语言模型（VLM）植入后门。该方法可直接修改模型的权重参数，诱导其在遭遇特定触发输入时输出攻击者预设的结果，同时仍能保持正常的基准处理能力。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「技术背景」** 传统深度学习模型的行为修改与后门植入通常依赖优化器通过梯度下降反复迭代权重。而“权重空间编程”（Weight-Space Programming）则将网络权重视为可直接读取与编辑的程序代码，探索在不依赖优化器训练的情况下直接修改模型权重以改变其计算逻辑。

**「影响」** 该技术突显了第三方和开源模型供应链的安全脆弱性，要求开发者将下载的模型权重视同不受信任的二进制程序，并在投产前增加针对权重篡改和触发式异常的验证措施。

**「社区讨论」** 社区用户指出，前沿大模型已展现出无需梯度下降即可直接修改其他模型权重以达成特定目标的能力，这反映了模型操控方式的重要变化；另有评论强调，该攻击需要对模型文件拥有写入权限，意味着团队在引入外部开源权重时必须严格执行防篡改与完整性校验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight - Space Programming : LLMs can natively read...</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Vision-Language Models`, `#Machine Learning`, `#Model Tampering`

---

<a id="item-tech-news-2"></a>
### [Cloudflare Radar 追踪全网后量子加密采用率](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

Cloudflare Radar 设立了后量子加密（PQC）采用情况的专属追踪页面，提供全网抗量子加密协议普及进程的实时遥测指标。该功能持续监控客户端与源站之间抗量子密钥交换等协议的协商数据，呈现当前互联网向新一代密码学标准迁移的实际比例与部署进展。

hackernews · mfiguiere · 11月29日 23:31 · [社区讨论](https://news.ycombinator.com/item?id=50693569)

**「背景」** 后量子加密旨在抵御未来量子计算对现行公钥体系的破解威胁，当前主流落地实践采用结合经典算法与抗量子算法的混合密钥交换方案（如 X25519MLKEM768）。该技术的实际普及必须依赖客户端浏览器与服务端源站的双向适配，Cloudflare 先前已在其网络服务的所有域名上启用了混合后量子密钥协商。

**「影响与考量」** 对于网站运营者与基础设施团队而言，Cloudflare Radar 提供的检测工具可直接发起 TLS 握手测试目标主机是否支持后量子密钥协商，便于开发者验证源站对 X25519MLKEM768 等混合算法的兼容情况，以此防范“先窃取后解密”（Harvest Now, Decrypt Later）的长期安全风险。

**「社区讨论」** 社区讨论中，有用户对指标显示的源站支持率（约 28.7%）偏低感到意外，质疑进度迟缓究竟是少数大型服务商尚未跟进，还是大量长尾站点使用过时系统所致。另有站点维护者分享部署经验表示，在实际生产环境中强制使用抗量子混合加密后，除自动化爬虫外，绝大多数常规客户端均能正常完成协商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://radar.cloudflare.com/post-quantum">Post-Quantum Encryption Worldwide | Cloudflare Radar</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum/us">Post-Quantum Encryption in the United States | Cloudflare Radar</a></li>
<li><a href="https://developers.cloudflare.com/ssl/post-quantum-cryptography/">Post-quantum cryptography (PQC) · Cloudflare SSL/TLS docs</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum">Post-Quantum Encryption Worldwide | Cloudflare Radar</a></li>
<li><a href="https://technologychecker.io/blog/post-quantum-encryption-statistics">Post-Quantum Encryption Stats 2026: 71% of Human Traffic</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#security`, `#networking`, `#tls`

---

<a id="item-tech-news-3"></a>
### [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

蚂蚁集团旗下 inclusionAI 正式以 MIT 协议开源 60 亿参数的视觉设计模型 Ming-Image-0.2-Design，主要面向电商主图、UI 设计稿与空间效果图等场景。该版本重点提升了复杂构图、光照和文字渲染能力，并在 Artificial Analysis 文生图榜单初步评测中以 1095 Elo 位列开放权重模型首位。此外，支持将人物图像按部件拆分为独立图层的配套分层模型计划于次周开源。

telegram · zaihuapd · 11月29日 13:08

**「背景」** inclusionAI 此前曾推出 Ming-Image-0.1-Design 系列模型，主打视觉设计生成与可编辑图层分解能力，该系列同样包含两款 60 亿参数规模的模型。

**「应用影响」** 宽松的 MIT 开源协议使得设计团队与开发者能够直接将该模型整合至商用素材生成管线中，后续配套分层模型的加入还将进一步简化图像分层与模块化编辑流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/inclusionAI/Ming-Image">GitHub - inclusionAI / Ming - Image · GitHub</a></li>

</ul>
</details>

**标签**: `#Generative AI`, `#Computer Vision`, `#Open Source`, `#Machine Learning`

---

<a id="item-tech-news-4"></a>
### [阿斯麦与台积电拟将 EUV 光掩模尺寸翻倍以提升曝光效率](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 7.0/10

阿斯麦与台积电正合作推动将极紫外（EUV）光刻设备所用的光掩模尺寸从 6 英寸见方扩大至 6 英寸 × 12 英寸，按尺寸推算有望将曝光工序的生产效率提升至原来的两倍。这是光掩模规格 30 多年来的首次更新，预计将面向 2 纳米之后的先进制程制造。双方计划在 2031 年前建立大型光掩模试制线，并力争在 2033 年前实现新型曝光设备的实用化落地。

telegram · zaihuapd · 11月30日 06:42

**「背景」** 在半导体制造中，光掩模承载着芯片电路设计图案，由极紫外（EUV）等光刻设备将其微缩投影至晶圆表面。三十多年来，芯片制造行业一直沿用 6 英寸见方的标准掩模规格，随着先进制程电路日趋复杂，掩模尺寸已成为制约曝光吞吐量与芯片制造效率的关键因素之一。

**标签**: `#semiconductors`, `#lithography`, `#hardware`, `#TSMC`, `#ASML`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [亚马逊计划对外直接销售自研 AI 芯片](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

据彭博社报道，亚马逊计划从以往主要出租芯片使用权转为直接向外部企业销售自研 AI 芯片。首席执行官安迪·贾西预计该业务年规模可达 500 亿美元，创始人贝索斯认为其有望成为公司第四大核心业务支柱。

telegram · zaihuapd · 11月30日 05:55

**「背景」** 亚马逊此前主要在自家的云计算平台中向客户出租 Trainium 等自研芯片的算力，并未将实体芯片作为独立硬件直接对外销售。

**「行业影响」** 这一转变将使亚马逊直接进入外部硬件销售市场，与主导 AI 芯片的英伟达和 AMD 争夺数据中心客户，并为寻求降低算力成本的企业提供新的芯片替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/promptpartner_amazon-plans-roughly-200-billion-in-ai-spending-activity-7449261154109050880-AP4i">Amazon plans roughly $200 billion in AI spending, CEO Andy Jassy ...</a></li>
<li><a href="https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/">Amazon snaps up Decart&#x27;s AI optimization tech for... | TechCrunch</a></li>
<li><a href="https://www.theaustralian.com.au/business/technology/amazon-builds-25bn-custom-chip-business-to-challenge-nvidia-dominance-in-ai-market/news-story/ca40f6b90a51bc20f6be12d02549f2d9">Amazon builds $25bn custom chip business to challenge Nvidia ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/11/30/news-amazon-reportedly-pushes-direct-ai-chip-sales-to-rival-nvidia-tsmc-3nm-capacity-could-pose-a-challenge/">[News] Amazon Reportedly Pushes Direct AI Chip Sales to Rival ...</a></li>

</ul>
</details>

**标签**: `#Amazon`, `#AI Chips`, `#Semiconductors`, `#Cloud Computing`

---