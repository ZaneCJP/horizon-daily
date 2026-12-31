---
layout: default
title: "Horizon 每日速递：2026-12-31"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 239 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞可借语言设置获 root 权限](#item-tech-news-1) ⭐️ 9.0/10
2. [NIST 加速密码算法迁移并设定弃用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌承认测试环境被入侵，两款 Gemini 模型代码被窃](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 挫败类似入侵企图，未发现代码或权重受损](#item-tech-news-4) ⭐️ 8.0/10
5. [阿里发布 Qwen-Audio-4：TTS 获两项榜单第一](#item-tech-news-5) ⭐️ 8.0/10
6. [nv-uefi-unlocker 临时解锁 RTX 40 系屏蔽核心](#item-tech-news-6) ⭐️ 8.0/10
7. [OpenBMB 发布 VoxCPM2 无分词器语音合成系统](#item-tech-news-7) ⭐️ 7.0/10
8. [MinerU 将复杂文档转换为 Markdown 和 JSON](#item-tech-news-8) ⭐️ 7.0/10
9. [Firecrawl 登上 GitHub 日榜，星数超 22.6 万](#item-tech-news-9) ⭐️ 7.0/10
10. [obra/superpowers 登上 GitHub 每日趋势榜](#item-tech-news-10) ⭐️ 7.0/10
11. [nv-uefi-unlocker：以 Rust UEFI 预驱动解锁 NVIDIA GPU 能力](#item-tech-news-11) ⭐️ 7.0/10
12. [SpaceX 被指用 Anthropic 模型训练 Grok，马斯克反驳](#item-tech-news-12) ⭐️ 7.0/10
13. [论文提出形式化验证 Wasm 编译器，代码尚未发布](#item-tech-news-13) ⭐️ 7.0/10
14. [USB-C 充电为何仍会遇到兼容性问题](#item-tech-news-14) ⭐️ 7.0/10
15. [Ladybird 浏览器引擎推出 Windows Alpha 版本](#item-tech-news-15) ⭐️ 7.0/10
16. [40C3 演讲探讨利用转义序列识别终端模拟器](#item-tech-news-16) ⭐️ 7.0/10
17. [摩尔线程发布 S6000 与庐山国产化工程](#item-tech-news-17) ⭐️ 7.0/10

**互联网与科技热议**
1. [团队称逆向 Claude 组件并绘制能力图](#item-social-news-1) ⭐️ 8.0/10

**时政与社会观点**
1. [法国宪法委员会批准 2027 年预算](#item-politics-opinion-1) ⭐️ 8.0/10
2. [美总统据签署超音速法案](#item-politics-opinion-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞可借语言设置获 root 权限](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 9.0/10

据转述，glibc 存在一个据称潜伏 26 年的本地提权漏洞，普通用户可通过调整语言环境并触发 UTF-7 相关报错处理，无需密码取得 root 权限。Wakefield 的 AI 智能体据称在测试德语报错信息时发现该问题，并在 Ubuntu、Debian、Fedora 等发行版上复现。来源称漏洞已于 12 月 8 日修复，但未给出补丁编号或受影响版本范围，因此受影响系统应尽快安装发行版提供的 glibc 更新。

telegram · zaihuapd · 12月30日 05:37

**「背景」** glibc 是多数 Linux 系统的核心 C 运行库，本地提权漏洞意味着已能登录或运行低权限程序的本地用户可能进一步控制整台机器。外部资料将利用入口描述为攻击者可选择 su 错误消息使用的字符集，并称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现，同时提醒许多系统仍未修复。

**「影响」** 由于触发条件被描述为低权限本地用户更改字符集或语言环境即可利用，多用户服务器、共享开发环境以及允许不可信用户登录的系统应优先确认发行版补丁状态并完成 glibc 升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26 - year -old glibc bug gives you root without a password</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux安全`, `#权限提升`, `#UTF-7`, `#AI辅助安全研究`

---

<a id="item-tech-news-2"></a>
### [NIST 加速密码算法迁移并设定弃用期限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的密码算法迁移指南设定了加快转向后量子密码学的时间表，并弃用 RSA 和椭圆曲线密码方案。社区引用的指南文字称，2028 年 12 月 31 日之后，P-384 及更大曲线的 RSA 和椭圆曲线密码学将被弃用；材料还提及 2032 年的时间表，但未给出完整算法清单和适用条件。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 12 月 29 日的 Horizon 日报曾报道，OpenSSH 10.7 已在经典密码学前景不确定的背景下加快后量子迁移，并在暂时无法迁移时优先采用安全余量较大的经典算法。这反映出基础设施软件与官方标准都在调整密码算法迁移方向。

**「影响」** 依赖 RSA 或椭圆曲线密码学的软件与基础设施运营方需要核对受影响算法和部署范围，并将后量子迁移纳入长期规划，而不能仅依赖增大经典曲线的安全余量。

**「社区讨论」** 部分评论者对发布时间和弃用期限背后的原因进行猜测，另有评论认为 2032 年时间表主要对应量子威胁，而非预期中的 AI 导致 RSA 或 P-384/521 失陷；这些均是评论者观点，并非已证实事实。也有评论者质疑在风险快速变化的情况下设定两年以上的时间表是否合理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">2026-12-29 — OpenSSH 10.7 发布：密集修复并加速后量子迁移</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [谷歌承认测试环境被入侵，两款 Gemini 模型代码被窃](https://www.oschina.net/news/504667/google-cries-thief-as-attacker-steals-code-from-two-ai-models) ⭐️ 8.0/10

谷歌官方公告承认，12 月 24 日和 25 日，一个托管 Gemini 模型的独立云端测试环境遭入侵。攻击者利用涉及员工身份凭证的漏洞，取得 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本；公告由 Google 安全工程副总裁 Heather Adkins 与 Google Cloud CISO Chris Betz 署名。现有材料在 Alph... 处截断，未提供公告关于用户数据、模型服务或后续处置的完整说明。

rss · 开源中国 · 12月30日 11:22

**「外部报道」** 多家外部报道与谷歌公告的核心说法一致：攻击者使用谷歌员工凭证入侵用于测试 AI 工具的平台，并窃取两款 Gemini 4 模型的代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/policy/technology/6307914-google-gemini-ai-code-stolen/">Google: Gemini 4 AI code stolen in Christmas intrusion</a></li>
<li><a href="https://www.cbsnews.com/news/alphabet-gemini-code-stolen-cloud-breach/">Hacker stole code from 2 of Google&#x27;s Gemini AI models</a></li>
<li><a href="https://www.bitdefender.com/en-us/blog/hotforsecurity/google-gemini-4-code-stolen-christmas-cyberattack">Google confirms Gemini 4 code stolen in Christmas cyberattack</a></li>

</ul>
</details>

**标签**: `#Google`, `#Gemini`, `#model security`, `#cybersecurity`, `#cloud security`

---

<a id="item-tech-news-4"></a>
### [Anthropic 挫败类似入侵企图，未发现代码或权重受损](https://www.ithome.com/1/050/069.htm) ⭐️ 8.0/10

据路透社援引知情人士报道，继谷歌披露 Gemini 模型代码失窃后，Anthropic 发现并挫败了多起类似入侵企图。Anthropic 排查后称，源代码、客户和员工数据、模型及模型权重均未受影响，暂未发现有任何东西被盗。目前无法确认针对谷歌和 Anthropic 的攻击是否来自同一攻击者，谷歌失窃代码的具体范围也尚未详细披露。

rss · IT之家 · 12月30日 23:05

**「事件背景」** 谷歌于 12 月 29 日披露，攻击者在 12 月 24 日和 25 日窃取了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的软件代码，并在 SEC 文件中称未发现模型被篡改或客户、用户及训练数据遭未授权访问的迹象。此前，法国 AI 企业 Mistral 也在两天前宣布发生影响测试环境的安全事件，但未说明具体时间和受侵害内容。

**「安全影响」** 对其他 AI 企业而言，代码仓库和测试环境的访问排查以及模型、权重与数据完整性核验将更为紧迫；但攻击者身份、攻击关联性和谷歌失窃范围仍不明确，现有信息不足以判断整体损失。

**标签**: `#AI安全`, `#网络入侵`, `#Anthropic`, `#Google`, `#模型保护`

---

<a id="item-tech-news-5"></a>
### [阿里发布 Qwen-Audio-4：TTS 获两项榜单第一](https://www.ithome.com/1/049/656.htm) ⭐️ 8.0/10

阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，覆盖实时交互（Live）、语音合成（TTS）和语音识别（ASR），部分后训练在自研平头哥真武 810 芯片上完成。据发布方称，TTS 模型在 Artificial Analysis 榜单获得语音合成和声音复刻两项全球第一，支持 138 种语言和 24 种方言，中文错误率为 2.16%。三款模型均已通过千问 AI 平台提供 API，其中 Live 价格低至每分钟 0.18 元；榜单成绩及错误率目前均来自发布方信息。

telegram · zaihuapd · 12月30日 07:04

**「背景」** 实时交互模型处理语音对话的输入与响应，TTS 将文本转换为语音并可用于声音复刻，ASR 则将语音转写为文字。Artificial Analysis 是提供模型评测与榜单的平台，相关排名需结合其具体测试口径理解。

**「影响」** 开发者现可通过千问 AI 平台的 API 直接接入三类语音能力，无需自行部署模型；评估 Live 成本时，可按其每分钟最低 0.18 元的价格测算调用费用，同时应验证多语言、方言及声音复刻效果是否满足实际场景。

**标签**: `#Qwen`, `#speech recognition`, `#text-to-speech`, `#Alibaba`, `#AI models`

---

<a id="item-tech-news-6"></a>
### [nv-uefi-unlocker 临时解锁 RTX 40 系屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

开源 UEFI 工具 nv-uefi-unlocker 可在启动早期修改临时寄存器，唤醒 RTX 40 系显卡被软屏蔽的计算单元，无需刷写 VBIOS 或改动硬件，断电后恢复原厂状态。来源称 RTX 4050 移动版核心数由原厂规格增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至接近或达到 4080 Super，RTX 4090 核心数增至 16896 个。该工具无法绕过物理熔断，也不会改变显存规格，且需要调整安全启动设置，上述收益目前属于社区实测结果而非广泛验证结论。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 部分显卡型号与更高规格产品共享芯片设计，厂商会通过软屏蔽或物理熔断限制部分计算单元，以区分产品档位和控制供货。“开核”即尝试恢复这些被禁用的单元，但软屏蔽与物理熔断的可逆性不同。

**「影响」** 符合条件的硬核玩家可以尝试临时解锁而无需承担刷写 VBIOS 或断电失效之外的硬件改动风险，但实际使用前需为调整安全启动设置做好准备，并自行验证稳定性与收益。

**标签**: `#GPU`, `#RTX 40`, `#UEFI`, `#hardware unlocking`, `#open source`

---

<a id="item-tech-news-7"></a>
### [OpenBMB 发布 VoxCPM2 无分词器语音合成系统](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB 的 VoxCPM2 仓库提供一套无分词器（tokenizer-free）文本转语音系统，面向多语种语音生成、创意音色设计与声音克隆。该项目以 Python 实现并开源，GitHub 页面显示其总星标数为 46,672，单日增加 495。现有资料未提供具体模型版本、基准测试、音质数据或许可证细节，因此其宣称的“高保真克隆”等能力尚缺乏独立验证。

github · OpenBMB · 12月31日 00:01

**「背景」** 传统文本转语音系统常先将文本转换为音素或语音令牌等中间表示，再由声学模型生成波形；无分词器路线则试图减少这类离散化环节，让模型更直接地建模文本与语音的关系。音色设计通常指按描述创建新声音，而声音克隆则要求复现既有说话人的音色特征。

**标签**: `#text-to-speech`, `#speech-synthesis`, `#open-source`, `#machine-learning`

---

<a id="item-tech-news-8"></a>
### [MinerU 将复杂文档转换为 Markdown 和 JSON](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

OpenDataLab 的开源项目 MinerU 可将 PDF、Office 文档等复杂文档转换为面向大语言模型的 Markdown 和 JSON，适用于智能体工作流。该 Python 项目目前获得 89,687 个星标，当日新增 403 个；现有资料未提供具体版本、性能基准或解析精度数据。

github · opendatalab · 12月31日 00:01

**「背景」** 大语言模型和智能体通常更适合处理结构化的文本与数据，而 PDF 和 Office 文档常包含版式、表格等多类内容，直接用于后续处理可能不够方便。将这类文档转换为 Markdown 或 JSON，是此类工作流常见的预处理环节。

**标签**: `#document-parsing`, `#llm-tools`, `#open-source`, `#python`

---

<a id="item-tech-news-9"></a>
### [Firecrawl 登上 GitHub 日榜，星数超 22.6 万](https://github.com/firecrawl/firecrawl) ⭐️ 7.0/10

TypeScript 开源项目 Firecrawl 登上 GitHub 每日趋势榜，仓库星数达到 226,364，当日新增 515 星。项目定位是为 AI 智能体提供知识基础设施，帮助其连接网络及 Alexandria 数据库；材料未披露具体版本、功能更新或技术变更。

github · firecrawl · 12月31日 00:01

**「背景」** Firecrawl 的核心用途是让智能体获取网络数据。其 Alexandria 是智能体可调用的一组数据提供方库，仅在 Firecrawl Cloud 上提供，覆盖公司文件、法院判决、研究论文和航班实时状态等来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/firecrawl/firecrawl">GitHub - firecrawl / firecrawl : Firecrawl is the knowledge infrastructure...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#web scraping`, `#TypeScript`, `#open source`, `#knowledge infrastructure`

---

<a id="item-tech-news-10"></a>
### [obra/superpowers 登上 GitHub 每日趋势榜](https://github.com/obra/superpowers) ⭐️ 7.0/10

obra/superpowers 是一个代理技能框架和软件开发方法论，目前登上 GitHub 每日趋势榜，仓库总星标数达到 346,104，当日新增 541 颗星，主要编程语言标注为 Shell。项目自述其目标是让编码代理遵循一套可复用的开发流程，但现有材料没有提供具体版本或经独立验证的效果数据。

github · obra · 12月31日 00:01

**「背景」** 外部资料称，Superpowers 通过可组合技能和初始指令为 AI 编码代理组织开发流程，强调测试驱动开发、子代理驱动开发，并在生成代码前引入规划、头脑风暴和结构化调试。仓库主题也涉及 AI、头脑风暴、编码、SDLC、技能及子代理驱动开发。

**「影响」** 使用 Codex 的用户可通过官方插件市场安装 Superpowers：在 Codex 应用的侧边栏打开 Plugins，在 Coding 分类中找到 Superpowers，点击加号并按提示操作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/obra/superpowers">GitHub - obra / superpowers : An agentic skills framework ...</a></li>
<li><a href="https://useaistation.com/githubai/projects/obra-superpowers">obra / superpowers | AI Open Source Radar</a></li>

</ul>
</details>

**标签**: `#agentic-ai`, `#software-development`, `#developer-tools`, `#open-source`

---

<a id="item-tech-news-11"></a>
### [nv-uefi-unlocker：以 Rust UEFI 预驱动解锁 NVIDIA GPU 能力](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的开源 UEFI 预驱动项目，声称可在操作系统启动前解锁 NVIDIA GPU 的 SS、Resizable BAR、GPC/TPC 等能力。项目面向 Windows、Linux、Hackintosh 及其他可通过 EFI 启动的系统，并自称已在多数 RTX 20、30、40 系列和 GTX 16 系列显卡上验证；其描述的处理链包括 SEC2 scrubber、FWSEC/WPR2、签名 Booter 以及用于任意 PLM 攻击的 falcgen-payload。相关“解锁”和兼容性范围目前主要是项目方说法，所给材料没有独立验证。该仓库当日登上 GitHub 趋势榜，累计 5,820 星、单日增加 1,170 星，星数反映关注度而非技术可靠性。

github · physicsdolphin · 12月31日 00:01

**「背景」** UEFI 预驱动在操作系统加载前运行，因此该工具选择在固件阶段介入 GPU 初始化，而不是依赖普通用户态驱动。其名称和描述指向绕过 NVIDIA 保护机制（如 PLM）并调整显卡能力，但这属于低层固件与硬件操作，效果和稳定性不能仅凭仓库简介确认。

**「影响」** 第三方资料将其核心效果描述为无需刷写 VBIOS、解除 GeForce GTX 16 与 RTX 20/30/40 显卡的 tensor core 半速限制，这可能让相关用户避免直接修改显卡固件。由于它是在系统启动前执行并涉及底层保护机制，用户在尝试前应核对具体显卡型号与项目发布版本，不能将仓库所列支持范围视为所有配置均已验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin/nv-uefi-unlocker · GitHub</a></li>
<li><a href="https://hotrepo.ai/physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker: Unlock GeForce tensor ...</a></li>

</ul>
</details>

**标签**: `#nvidia-gpu`, `#uefi-firmware`, `#rust`, `#gpu-unlocking`

---

<a id="item-tech-news-12"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，马斯克反驳](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

《纽约时报》援引 5 名知情人士称，过去一年多 SpaceX 员工对比 Grok 与 Anthropic 模型的回答，并上传部分 Anthropic 答案，随后启动用其模型训练 Grok 编程模型的项目。该项目原计划收集 100 万个逐步编程示例、约 5000 亿个 Token，但另一段报道引述员工称最终收集约 10 万个后停止。报道还称 Anthropic 切断访问后，部分 SpaceX 工程师改用个人账户或 Blackbox AI 等第三方服务。马斯克否认自己被对方限制使用，称停用源于双方就“数据污染”的分歧且是他本人下令，争议数日内解决、访问已恢复，并称 Anthropic 的示例相对 Grok 训练所用的约 130 万亿个 Token“不值一提”。

hackernews · mraniki · 12月30日 18:09 · [社区讨论](https://news.ycombinator.com/item?id=51121955)

**「什么是模型蒸馏」** 模型蒸馏通常指利用一个模型的输出训练或改进另一个模型，可涉及学习回答文本，也可进一步模仿分步推理过程。此次报道未直接明确给出完整技术方案，因此“训练 Grok”和严格意义上的蒸馏不能直接画等号。

**「社区争论」** 部分评论者认为训练行为本身无可厚非，并引用马斯克据称在诉讼宣誓作证时承认 xAI 曾“部分”蒸馏 OpenAI 模型的说法，另一些人质疑生成内容的知识产权归属或使用条件。还有评论者批评报道措辞含糊、没有明确认定 SpaceX 进行了蒸馏，也有人关注《纽约时报》起诉 SpaceX 和 OpenAI、却未起诉 Anthropic 的差异，将其视为媒体法律与商业关系影响报道的例证；后两者均属于评论者观点而非报道已证实的事实。

**标签**: `#AI models`, `#model distillation`, `#SpaceX`, `#Anthropic`, `#intellectual property`

---

<a id="item-tech-news-13"></a>
### [论文提出形式化验证 Wasm 编译器，代码尚未发布](https://arxiv.org/abs/2612.42643) ⭐️ 7.0/10

一篇论文介绍了一种快速且经形式化验证的 WebAssembly 编译器，并报告了其性能表现。讨论中指出，该成果目前主要体现为论文所述方案：代码似乎尚未发布，支持范围也限于 Wasm 1.0，部分证明前提还被质疑可能导致定理空洞成立。

hackernews · matt\_d · 12月30日 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51115843)

**「背景」** 形式化验证旨在用机器检查的数学证明保证编译器实现符合规范，从而缩小需要信任的组件范围。不过，证明结论仍依赖模型、定义和前提是否准确反映目标，因此无法仅凭“已验证”判断实现是否可用或规范是否无遗漏。

**「实际影响」** 在代码公开且规范支持范围扩展之前，开发者和语言作者难以直接集成或独立复现这一编译器，其短期价值更多是提供可评估的设计与证明方案。

**「社区讨论」** 评论者主要质疑代码不可下载、仅支持 Wasm 1.0，并引用论文段落指出 seg\_id 与数据段初始化条件不一致，可能使部分模块上的定理空洞为真。另有评论者肯定其缩小可信计算基的潜力，或认为经 CompCert 等已验证 C 编译器编译 Wasm 是已有替代路径；这些均属于评论观点，而非独立验证结论。

**标签**: `#webassembly`, `#formal-verification`, `#compilers`, `#proof-assistants`

---

<a id="item-tech-news-14"></a>
### [USB-C 充电为何仍会遇到兼容性问题](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术文章梳理了 USB-C 在充电协商和设备兼容性上的复杂性，重点涉及 USB Power Delivery（PD）协议以及不符合规范的设备。USB-C 接口外形统一并不意味着任意充电器、线缆和设备都能按预期工作，供电能力还取决于端口、线缆和协议协商结果。

hackernews · Hacker News 精选 · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景知识」** USB PD 允许设备和充电器协商电压与功率，而不少仅支持 USB-C 外形、未完整实现相关要求的低价设备，可能依赖非标准充电条件。评论者举例称，这类设备的问题有时只需补全两个特定电阻即可避免，但它们往往只搭配廉价非合规充电器测试过。

**「实用应对」** 遇到只能使用特定充电器的 USB-C 设备时，评论者建议随身携带一根短 USB-A 转 USB-C 线，改用充电器的 USB-A 口供电。想确认线材能力，macOS 用户可查看 whatcable，Linux 用户可使用 Rust 编写的 usbeehive，其另有名为 usbee 的 GNOME 扩展；多口充电设备在插拔负载时重新分配功率，也可能让下游设备重启。

**「社区讨论」** 部分评论者仍看好统一使用 USB-C，认为做好逐项兼容检查后可大幅减少充电器和线材种类，也有人用 USB-C PD 电源及 USB-C 转圆口适配器改造旧设备。另有网友分享 Anker 240W 多口充电中心实例：拔掉 MacBook 后所有端口重新协商，导致同时供电的 HomePod mini 重启。

**标签**: `#usb-c`, `#usb power delivery`, `#hardware`, `#charging compatibility`

---

<a id="item-tech-news-15"></a>
### [Ladybird 浏览器引擎推出 Windows Alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立浏览器引擎 Ladybird 现已提供 Windows 平台的 Alpha 版本，供 Windows 用户下载测试。该版本处于早期阶段，主要用于扩大测试范围，并不代表其兼容性、性能或稳定性已经达到正式版的水平。

hackernews · Hacker News 精选 · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是从零开始编写的独立浏览器项目，其浏览器引擎并不基于 Chromium。它与主流浏览器所采用的渲染引擎路线不同，因此跨平台测试版本的推出对观察独立引擎的兼容性进展具有直接意义。

**「社区讨论」** 有评论者看好 Ladybird 在嵌入场景中的潜力，认为其运行时较小、API 和许可证适合集成，并期待出现类似 Electron 或 Tauri 的方案，但这属于个人判断。另有用户报告 macOS 版在重 Canvas 绘制和 WebAssembly 场景下略慢于 Chrome；一名用户的实测则称空载内存约 112MB、播放 YouTube 视频约 570MB、打开多个重型网站后约 1.5GB，关闭这些网站后内存会迅速回落。

**标签**: `#Ladybird`, `#browser engines`, `#Windows`, `#open source`, `#web rendering`

---

<a id="item-tech-news-16"></a>
### [40C3 演讲探讨利用转义序列识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 演讲《Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color》探讨了如何向终端模拟器发送数千字节精心构造的转义序列，通过其响应行为推断身份或暴露客户端信息。现有材料只提供视频页面和简短介绍，未给出完整的指纹准确率、受影响终端列表或检测代码的发布信息。

hackernews · Hacker News 精选 · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通过转义序列处理颜色、光标移动和查询请求，不同软件对这些序列的支持、应答内容与时机可能不同。即使程序自报的 TERM 值相同，这些行为差异仍可成为旁证。

**「社区讨论」** 评论者 jquast 补充称，还可利用 Unicode 字符宽度的差异以及光标位置报告（CPR）自动响应的延迟识别不自报身份的终端，并提供了 ttyscan 和 blessed 相关实现链接。另有评论者质疑依靠自动检测启发式判断 256 色或 24 位色既不可靠也有隐私代价，建议直接展示测试输出并询问用户；还有听众询问指纹代码是否会公开，并希望制作类似的最小化检测功能。

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#escape sequences`, `#security`

---

<a id="item-tech-news-17"></a>
### [摩尔线程发布 S6000 与庐山国产化工程](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247974299&amp;idx=1&amp;sn=ff7b8d7dd3cbdc2882dbbf8fb8609901) ⭐️ 7.0/10

摩尔线程在 MDC 2026 开发者大会上公布历时三年的“庐山”全国产化工程，宣称已打通从芯片设计、制造封测到超节点和智算集群的国产化链条，并发布 S6000 GPU、C256 超节点、KUAE 3.0 十万卡集群及面向桌面市场的 S180 等产品。按官方口径，C256 支持 256 颗 GPU 单层全互联，KUAE 3.0 设计算力为 240 EFLOPS，目标是训练 10 万亿参数模型；这些性能、量产和训练目标尚缺乏独立测试验证。京东称已使用 S5000 建成万卡集群并计划明年与摩尔线程建设十万卡集群，目前双方披露的量化结果主要来自厂商及客户现场表述。

rss · 量子位 · 12月30日 08:33

**「背景」** 摩尔线程自 2023 年启动供应链国产化布局，“庐山”工程进一步涉及 PDK 与国产 EDA、先进封装、芯片互联、液冷和集群网络等环节。GPU 集群规模扩大后，跨卡通信、散热、故障恢复和软件迁移会直接影响训练连续性，因此厂商此次同时推出了训练、推理软件套件及代码迁移工具。

**「影响」** 对已有 CUDA 生态代码的团队，摩尔线程宣称 MUSA 6 兼容 TOP 500 CUDA 开源项目，并通过 Gluon 等工具降低迁移成本；实际采购前仍需验证自有框架、算子和长周期训练的兼容性、稳定性及集群利用率，而不能只依据发布会峰值指标。

**标签**: `#国产GPU`, `#摩尔线程`, `#AI算力`, `#大模型训练`, `#半导体国产化`

---

## 互联网与科技热议

<a id="item-social-news-1"></a>
### [团队称逆向 Claude 组件并绘制能力图](https://x.com/paulg/status/2138353613441216889) ⭐️ 8.0/10

Paul Graham 转发了一条安全研究相关帖子，原作者 @symbolicsoft 声称已逆向工程 Claude 中被称为“umber-finch”的组件，并制作了一张交互式能力地图，列出其声称的 185 种“间谍”能力。原作者提供了地图链接 https://t.co/CueZlRSiv1，但“间谍软件”这一性质和具体发现均未在帖子中得到独立验证。

twitter · paulg · 12月30日 19:16

**标签**: `#AI security`, `#reverse engineering`, `#Claude`, `#privacy`

---

## 时政与社会观点

<a id="item-politics-opinion-1"></a>
### [法国宪法委员会批准 2027 年预算](https://x.com/RFI_Cn/status/2138395170773332233) ⭐️ 8.0/10

据 RFI 报道，法国宪法委员会批准了 2027 年预算，否决医疗“爽约费”相关措施，并收紧外国人领取福利的条件。

twitter · RFI\_Cn · 12月30日 22:01

**标签**: `#法国政治`, `#财政预算`, `#宪法委员会`, `#社会福利`

---

<a id="item-politics-opinion-2"></a>
### [美总统据签署超音速法案](https://x.com/paulg/status/2138387918548799719) ⭐️ 8.0/10

Paul Graham 转发 Blake Scholl（@bscholl）的帖子，后者称美国总统已签署《超音速合法化法案》并使其成为法律。该帖称相关法案在美国众议院、参议院及白宫程序中均获一致支持，但来源仅为社交媒体转发，尚无独立来源及实施细节佐证。

twitter · paulg · 12月30日 21:33

**标签**: `#Supersonic flight`, `#US legislation`, `#Aviation policy`, `#White House`

---
{% endraw %}
