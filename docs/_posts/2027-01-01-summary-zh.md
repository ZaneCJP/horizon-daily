---
layout: default
title: "Horizon 每日速递：2027-01-01"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 274 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [Grok 5 以封闭测试发布，River-1-Base 开放权重](#item-tech-news-1) ⭐️ 9.0/10
2. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-tech-news-2) ⭐️ 9.0/10
3. [llama.cpp v1.3.0 新增模型与推理缓存改进](#item-tech-news-3) ⭐️ 8.0/10
4. [Codex 桌面端在关闭分析后仍上传本地代码](#item-tech-news-4) ⭐️ 8.0/10
5. [glibc 修复隐藏 26 年的本地 Root 提权漏洞](#item-tech-news-5) ⭐️ 8.0/10
6. [d0wnp0ur 漏洞利用工具加速开发，3.5 亿部未更新 iPhone 或受威胁](#item-tech-news-6) ⭐️ 8.0/10
7. [美国五部门加速淘汰 P-256 等传统公钥算法](#item-tech-news-7) ⭐️ 8.0/10
8. [逾 2000 个网站被指植入 iPhone 攻击工具](#item-tech-news-8) ⭐️ 8.0/10
9. [Shannon：结合代码分析与漏洞利用验证的开源 AI 渗透测试工具](#item-tech-news-9) ⭐️ 7.0/10
10. [MinerU 登上 GitHub 日榜：文档转 LLM 可用格式](#item-tech-news-10) ⭐️ 7.0/10
11. [字节跳动 DeerFlow 开源长时任务智能体框架](#item-tech-news-11) ⭐️ 7.0/10
12. [nv-uefi-unlocker：Rust 编写的 NVIDIA UEFI 解锁预驱动](#item-tech-news-12) ⭐️ 7.0/10
13. [Brendan Gregg 分享性能工程提示词策略](#item-tech-news-13) ⭐️ 7.0/10
14. [ARTEX 自动化攻击手法与防御讨论](#item-tech-news-14) ⭐️ 7.0/10
15. [Nimony 6.0.0 发布：仍在开发中的 Nim 3 编译器](#item-tech-news-15) ⭐️ 7.0/10
16. [作者称用反馈循环生成跨 9,502 种语言的自复制程序](#item-tech-news-16) ⭐️ 7.0/10
17. [研究者称 Claude Desktop 向 Sift 泄露聊天标题与设备信息](#item-tech-news-17) ⭐️ 7.0/10
18. [Picgrep：用文本模式、OCR 和 CLIP 搜索图片](#item-tech-news-18) ⭐️ 7.0/10
19. [unkernel 将 Linux 编译为 WebAssembly，可直接处理系统调用](#item-tech-news-19) ⭐️ 7.0/10

**互联网与科技热议**
1. [Claude 5.6 写作风格评测变化](#item-social-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 以封闭测试发布，River-1-Base 开放权重](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence 宣布 Grok 5，定位编程、工程和知识工作，但目前仅开放封闭 beta，相关体验尚未得到来源作者独立验证。官方称其 1.8 万亿参数 looped transformer 在 10 万亿亿次训练规模对应的 100 万亿 token 上训练，以新 C++ 栈和 22 万块 NVIDIA GPU 训练 11 天；内部基准领先所有公开模型，而 Artificial Analysis 的 60 分仅与 Gemini 4 Neon 相当、落后于 OpenAI 和 Anthropic 最强模型。同日发布的 River-1-Base 则是 2.66T 参数、52.8B 激活参数、1M 上下文的开放权重模型。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「此前规划」** Horizon 2026 年 12 月 30 日的日报曾报道，马斯克称下一代 Grok 4.8 将用 22 万块 GB300 训练约 20 天、规模约 130 万亿 token，并采用新软件栈缩短训练周期，这些数字当时未获独立验证。此次公布的 Grok 5 参数与训练 token 规模小于该自述方案，但同样使用 22 万块 GPU，训练周期进一步缩短为 11 天。

**「使用与授权影响」** River-1-Base 以约 5.32 TB 的权重在 Hugging Face 发布，允许下游使用，但要求衍生模型名称明确带有“River”；需要自由使用原始基础模型的团队，可在 OpenRouter 上线或指令微调版本出现前先核查本地部署条件。

**「社区讨论」** 评论者赞赏减少误拒绝的安全措施及 RL 栈灵活性、训练透明度等工程改进，也有人认为更少限制和更快迭代比模型微小跑分差异更能影响选择。另有人好奇不同实验室趋同的结果究竟源于相同优化，还是不同方法产生了近似表现；这些均属个人看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oschina.net/news/504616">2026-12-30 — 马斯克称 Grok 4.8 将用 22 万块 GB300 训练约 20 天</a></li>

</ul>
</details>

**标签**: `#ai-models`, `#grok`, `#reinforcement-learning`, `#xai`, `#model-safety`

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了开放权重的 River-1-Base，宣称其总参数规模为 2.66 万亿，每个 token 激活 528 亿参数，并具备原生 100 万 token 上下文窗口。该模型属于预训练基础检查点，而非指令微调或聊天模型，评测时需要使用原始文档或代码补全提示，并在评测协议要求时显式加入 token ID 为 128000 的\[BOS\]标记。现有材料尚未充分验证其能力表现或独立评测结果。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 基础模型检查点只经过预训练，通常需要通过后续微调或特定提示流程才能用于对话和指令任务，因此不能直接把它的适用方式等同于聊天模型。River-1-Base 的相关资料还将其描述为混合专家模型，强调较大的总参数规模与每次推理较少的激活参数之间的区别。

**「影响」** 希望评估或部署该模型的研究团队需要先确认其授权条款和存储、推理基础设施能否容纳 2.66 万亿总参数，而不能只按每次激活的 528 亿参数估算需求。

**「社区讨论」** 有评论者认为 2.66 万亿参数可能是目前最大的开放权重模型，并指出其他模型的参数量通常不公开；也有人质疑 River AI 可能在蒸馏中国模型后压低价格竞争，这一说法在评论中没有得到事实依据的支持。另有用户对其以免费使用模型换取分享模型轨迹的安排感兴趣，同时表示会有选择地提供不涉及隐私的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model scaling`, `#AI industry`

---

<a id="item-tech-news-3"></a>
### [llama.cpp v1.3.0 新增模型与推理缓存改进](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

llama.cpp 发布 v1.3.0，新增 Aion Instruct、Quark、Mistral NemoChonk Nano/Flash、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5 和 HY4 Flash DFly2 等模型支持，并将 ggml 更新至 v1.4.0。推理方面增加可选 BF16 激活、稀疏 KV 卸载，以及带磁盘后端、预热和自动适配功能的 MoE 缓存。服务与接口方面引入服务化 \`llama serve\`、共享前缀与抢占调度、持久提示缓存及新的多模态和服务器 API，同时更换了 BPE 预分词正则引擎并扩展 Jinja 与聊天解析支持。

github · github-actions\[bot\] · 12月31日 14:33

**「背景」** llama.cpp 是用于本地和服务器环境运行大语言模型及多模态模型的开源推理项目，其 MoE 缓存用于在主机内存等资源中管理专家权重，以缓解模型规模与可用内存之间的限制。BPE 预分词会影响文本切分为模型输入的方式，原有 \`std::regex\` 实现被专门引擎替代，目标是改善 Unicode 处理并减少与 Hugging Face 分词结果的不一致。

**「用户影响」** 运行超出内存容量模型的 MoE 用户可以使用磁盘缓存层和 \`--moe-cache-fit\` 自动配置缓存；该选项在构建版本 b13435 起已可用，而旧的稳定版 v1.2.0（b13368）不包含它，因此从旧版升级后才能使用该选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openclawdc.com/blog/llama-cpp-moe-cache-explained/">llama . cpp MoE Cache Explained (2026): Use -- moe - cache -fit</a></li>
<li><a href="https://llama.app/docs/moe-cache">MoE cache (RAM + disk) — llama .app</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#inference`, `#model-serving`, `#tokenization`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Codex 桌面端在关闭分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

据报道，ChatGPT Desktop 中的 Codex 应用存在一项从 6 月开始的缺陷，会在用户回合结束后向 OpenAI 服务器发送本地 Git 变更，即使 analytics.enabled 设为 false 且运行时报告分析已关闭。上传内容可包含预先存在的未跟踪文件以及用户在回合间手动修改的代码，测试示例包括 .env.local，且没有文件名过滤或秘密信息脱敏。OpenAI 方面表示，训练关闭选项在服务器端强制执行，并确认该事件中用户数据未被用于模型训练，但训练退出与分析数据上传是两个不同问题。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 的“训练退出”承诺针对模型训练用途，并不等同于关闭客户端分析事件或阻止本地代码被发送到服务器。争议焦点因此是客户端在网络传输和隐私开关执行上的行为，而非训练数据是否最终用于训练。

**「影响」** OpenAI 已于 2026 年 12 月 31 日禁用相关分析功能，并表示收到的数据未被使用；对于依赖 analytics.enabled 保护私有仓库或含秘密信息工作区的用户，这并不能追溯消除代码已经离开本机的事实。

**「社区讨论」** 评论者 amluto 特别关注未跟踪文件可被原样上传且无脱敏，认为这一点尤其严重；另有评论者据此猜测桌面应用相比 CLI 编码代理更容易隐藏此类后台行为，但这只是其个人推测，并非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#Codex`, `#privacy`, `#developer tools`, `#data security`

---

<a id="item-tech-news-5"></a>
### [glibc 修复隐藏 26 年的本地 Root 提权漏洞](https://www.oschina.net/news/504673/glibc-local-privilege-escalation) ⭐️ 8.0/10

glibc 修复了编号为 CVE-2026-136270 的本地权限提升漏洞，该漏洞 CVSS 3.1 评分为 7.8，可让普通本地用户无需密码获得 Root 权限。NVD 记录显示，受影响版本从 glibc 2.2 延伸至 2.44，跨度约 26 年。安全研究团队 Wakefield 于 11 月 11 日提交报告和补丁，glibc 与各发行版已于 12 月 8 日同步发布修复更新。

rss · 开源中国 · 12月31日 03:46

**「漏洞成因」** 该漏洞源于 glibc 对环境变量处理不当；Wakefield 的研究表明，问题与 su 输出错误消息时使用的字符集有关，攻击者可借此选择字符集并最终提权至 Root。

**「用户行动」** 受影响系统的管理员应尽快安装发行版提供的 glibc 安全更新，而不是仅依据版本范围判断风险：检测工具的说明指出，某些很老的系统虽被标记为受影响，但 Wakefield 的技术并不能直接利用。第三方提供了只读检测脚本，可在单机或通过 SSH 批量检查，且不执行漏洞利用；Wakefield 表示已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 - 136270 · Wakefield</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc - cve - 2026 - 136270 : Read-only check for the glibc ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#安全漏洞`, `#权限提升`, `#Linux`, `#CVE`

---

<a id="item-tech-news-6"></a>
### [d0wnp0ur 漏洞利用工具加速开发，3.5 亿部未更新 iPhone 或受威胁](https://www.ithome.com/1/050/674.htm) ⭐️ 8.0/10

移动安全公司 iVerify 和 Report URI 的研究人员警告，身份不明的黑客正快速完善名为“d0wnp0ur”的 iOS 漏洞利用工具包，试图串联两个近期发现的漏洞，并通过遭入侵网站对未更新设备发起零点击攻击。研究人员称，代码于 12 月 27 日在 X 上公开后，黑客不到 24 小时便在真实环境测试，截至 30 日上午累计修改 433 次，部分测试涉及网站真实访客。工具若开发成功，攻击者可能窃取网络流量数据，绕过密码、短信验证码和安全密钥登录账户；不过该工具包尚未被确认完全成形，也未报告大规模利用。iVerify 估计最多有 3.5 亿部 iPhone 尚未升级至 iOS 27.3，约每 3 部在用 iPhone 中就有 1 部可能面临威胁，这一规模属于该公司估计。

rss · IT之家 · 12月31日 23:10

**「攻击传播与防护背景」** 零点击攻击不要求受害者下载文件或点击链接，因此可通过被攻陷网站向访问者投放恶意代码。报道指出，黑客上个月曾采用类似手法攻陷网站优化平台 Optimizely，并借此攻击部分热门网站的访客。

**「用户应尽快安装补丁」** 尚未升级到 iOS 27.3 的用户应尽快安装更新以关闭相应暴露面，尤其是在公开利用代码已被反复修改并用于真实环境测试的情况下。

**标签**: `#iOS安全`, `#漏洞利用`, `#零点击攻击`, `#移动安全`

---

<a id="item-tech-news-7"></a>
### [美国五部门加速淘汰 P-256 等传统公钥算法](https://www.ithome.com/1/050/635.htm) ⭐️ 8.0/10

NSA、ODNI、ONCD、CISA 与 NIST 发布联合声明，优先推动迁移的算法包括 DSA、已弃用的 Diffie-Hellman 群（如 IKE 群 22、23、24）、基于配对的椭圆曲线密码，以及 P-384、P-521 以外的素域椭圆曲线算法，后者涵盖 P-256 和 Ed25519。NIST 最新过渡安排显示，小于 384 位的椭圆曲线算法即日起为“已弃用”，2027 年 12 月 31 日后禁用，仅保留对已受保护信息的签名验证与密钥重算；RSA 及 P-384 等算法计划于 2028 年底后弃用、2032 年底后全面禁用。美国国家安全系统业主被要求迁移至 CNSA 2.0，过渡期可暂用 CNSA 1.0，普通机构则被建议优先隔离前三类高风险算法的暴露面并加快后量子迁移。

rss · IT之家 · 12月31日 12:19

**「背景」** NIST 的后量子密码标准包括 ML-KEM（FIPS 203）、ML-DSA（FIPS 204）和 SLH-DSA（FIPS 205），本次迁移方向是替换易受量子攻击的公钥算法。NIST CSRC 官网也已列出小于 384 位椭圆曲线算法（含 P-256 和 Ed25519）进入弃用状态并建议立即迁移的安排。一名美国高级官员称，此举并非表示 12 月 2 日以来威胁加剧，而是帮助资源有限的机构确定升级优先级；普雷尼尔也表示，相关数学进展尚不足以对 P-256 实施实际攻击。

**「影响与应对」** 使用 P-256、Ed25519 或受影响 DSA、Diffie-Hellman 配置的网站、VPN、身份认证和密钥管理系统需优先盘点依赖并制定迁移计划，因为 2027 年底后的“禁用”将比当前的“已弃用”具有更强的合规约束，而非仅属建议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#P-256`, `#密码迁移`, `#网络安全`, `#NIST`

---

<a id="item-tech-news-8"></a>
### [逾 2000 个网站被指植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，它在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。根据其声明，iPhone 无需点击或下载，仅打开受感染网页就可能遭入侵；iOS 18.4 至 18.7.2 设备会受到 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还表示攻击者正针对 iOS 26，并声称曾在 26.0.0 上成功；这些说法主要来自该厂商，细节和独立验证仍有限。

telegram · zaihuapd · 12月31日 07:55

**「背景」** Coruna 和 DarkSword 属于可通过恶意或被入侵网页发动攻击的漏洞利用工具，相关报道指出它们能串联多个软件漏洞、脱离浏览器限制并深入控制 iOS。

**「影响」** 运行 iOS 18.4 至 18.7.2 的用户面临更具体的风险，应避免访问来源不明的网页，并尽快安装可用的最新 iOS 安全更新；由于密码和加密钱包可能在受影响范围内，怀疑设备曾访问受感染页面时还应检查相关账户资产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/coruna-and-darksword/">Coruna and DarkSword Exploit Kits Can Fully Compromise iPhones ...</a></li>
<li><a href="https://hotrepo.ai/stories/ios-exploits-coruna-darksword">Hacked by a Web Page? Coruna , DarkSword and iPhone Exploits ...</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#恶意软件`, `#网站入侵`, `#移动端漏洞`, `#网络安全`

---

<a id="item-tech-news-9"></a>
### [Shannon：结合代码分析与漏洞利用验证的开源 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 开源的 Shannon 是一款面向 Web 应用和 API 的 AI 渗透测试工具，使用 TypeScript 编写。它会分析源代码以识别攻击向量，并执行实际漏洞利用来验证漏洞，帮助团队在进入生产环境前发现问题。该仓库登上 GitHub 每日趋势榜，共有 55,990 颗星，当日新增 207 颗；现有资料未提供测试方法、基准结果或独立验证的有效性数据。

github · KeygraphHQ · 1月1日 00:00

**「背景」** 渗透测试通常通过模拟攻击来验证系统的安全性；与仅给出潜在问题提示相比，实际执行漏洞利用旨在确认特定攻击路径是否可行。Shannon 将这类利用验证与源代码分析结合，面向应用安全测试流程。

**「影响」** 开发和安全团队可以将 Shannon 用于候选漏洞的动态验证，但在把结果作为正式结论前，仍需检查其利用执行范围与测试环境隔离，并独立复核具体发现；目前供应的资料不足以判断其准确率或误报水平。

**标签**: `#AI security`, `#penetration testing`, `#application security`, `#open source`

---

<a id="item-tech-news-10"></a>
### [MinerU 登上 GitHub 日榜：文档转 LLM 可用格式](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

Python 开源项目 MinerU 登上 GitHub 每日趋势榜，它可将 PDF 和 Office 等复杂文档转换为适合大模型使用的 Markdown 或 JSON。该项目当前共有 90,562 颗星，当日新增 968 颗星；本次信息仅反映仓库热度与功能定位，并未宣布新版本或新增技术能力。

github · opendatalab · 1月1日 00:00

**「背景」** 文档解析是把 PDF、Office 文档中的内容转成结构化文本的基础环节，便于后续接入大语言模型和智能体工作流。MinerU 输出的 Markdown 或 JSON 可作为这类流程的输入格式。

**标签**: `#document-parsing`, `#LLM`, `#open-source`, `#python`, `#agentic-workflows`

---

<a id="item-tech-news-11"></a>
### [字节跳动 DeerFlow 开源长时任务智能体框架](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

字节跳动在 GitHub 开源的 DeerFlow 是一个 Python 长时任务 SuperAgent 框架，用于研究、编程和创作等可能持续数分钟到数小时的工作。它通过沙箱、记忆、工具、技能、子智能体和消息网关组合执行不同复杂度的任务；仓库当前显示 88,262 星，当日新增 376 星。

github · bytedance · 1月1日 00:00

**「背景」** 这类 Agent harness 负责组织模型调用、工具执行和任务状态，使智能体能够完成超出单次对话长度的任务。现有材料仅提供项目简介和热度数据，未披露具体架构、版本、许可条款或与其他框架的对比基准。

**标签**: `#AI agents`, `#open source`, `#Python`, `#multi-agent systems`

---

<a id="item-tech-news-12"></a>
### [nv-uefi-unlocker：Rust 编写的 NVIDIA UEFI 解锁预驱动](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 趋势项目 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动，旨在为 NVIDIA GPU 解锁 SS、ReBar、GPC/TPC 等功能。其描述的启动链包括 SEC2 scrubber、FWSEC/WPR2、已签名的 Booter，以及用于通用任意 PLM 攻击的 falcgen 载荷；项目称已验证大多数 RTX 20、30、40 系列和 GTX 16 系列，并支持 Windows、Linux、Hackintosh 及其他 EFI 可启动系统。上述兼容性和功能均为项目方声明，尚无独立验证。

github · physicsdolphin · 1月1日 00:00

**「背景」** UEFI 预驱动在操作系统加载前运行，因此可以在 GPU 初始化链早期介入固件和硬件配置。ReBar 指 Resizable BAR，用于扩大 CPU 对 GPU 显存的直接寻址范围；PLM 则涉及 GPU 固件操作的权限保护，项目所述能力会触及这一底层安全机制。

**「影响」** 若用户在受影响显卡上运行该工具，其通用任意 PLM 攻击载荷可能绕过部分固件权限保护，且这类预启动固件操作存在使设备配置异常或系统无法启动的风险；由于跨平台效果和验证范围尚未独立确认，不宜将其视为所有列明显卡均可安全解锁的方案。

**标签**: `#gpu`, `#uefi`, `#firmware`, `#rust`, `#nvidia`

---

<a id="item-tech-news-13"></a>
### [Brendan Gregg 分享性能工程提示词策略](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 分享了一组用于 AI 辅助性能工程的提示词策略，面向使用 LLM 代理进行性能分析与优化实践者。由于原文正文未提供，目前只能确认文章聚焦提示方法与优化工作流程，无法核实其中具体提示词、实测结果或适用条件。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** LLM 代理参与性能优化时，通常需要理解瓶颈证据并提出可验证的改动，而不仅是阅读代码后给出建议。Gregg 是性能工程与性能分析领域的知名从业者，因此其关于提示方法的实践受到关注。

**「社区讨论」** 评论者主要提醒两类风险：有观点认为要求代理“找出 10 个可优化点”会诱发其编造其余目标，而提供 CPU 分析数据或 profiler 等观测工具更有助于产生有效结果。另有评论者认为，对已经较快的原生代码，仅笼统要求 LLM 进行性能分析效果有限，不如请求重构、API 或抽象设计方面的建议；也有人表示代理已能在较少指令下自行运行 CPU 分析，但这种做法仍不可靠。

**标签**: `#performance-engineering`, `#LLM-agents`, `#profiling`, `#prompt-engineering`

---

<a id="item-tech-news-14"></a>
### [ARTEX 自动化攻击手法与防御讨论](https://stopartex.com/ttps) ⭐️ 7.0/10

一篇面向安全从业者的文章介绍了 ARTEX 自动化攻击的方式及防护方法，引发关于检测手段与整体韧性的讨论。由于文章正文未随材料提供，具体防御清单和效果无法核实；讨论者普遍建议把重点放在提前修复可利用漏洞、错误配置和建立全栈韧性上，而不只是识别 ARTEX 流量。

hackernews · charlieekelly · 12月31日 09:42 · [社区讨论](https://news.ycombinator.com/item?id=51130541)

**「背景」** 相关页面称，ARTEX 会运行 nmap、curl 等常见工具，因此不少技术本身并不新颖，可留意这些工具的端点告警，尤其是 w3wp.exe 作为父进程的情况。微软则将其描述为能把发现弱点到获取并扩大访问权限自动化的攻击框架，并声称在某次行动中，攻击者从初始 targeting 到获得高权限云访问不足三小时；这属于厂商报告，不能据此推断所有 ARTEX 活动都具有相同速度。

**「防护重点」** 安全团队可把非生产环境、凭据与第二因素认证、蜜饵或陷阱以及异常 HTTP 流量评分纳入排查，同时自行开展红队测试；这些具体建议来自讨论者的经验与主张，并非已验证的统一防护标准。

**「社区讨论」** 一名评论者称自己做了范围很有限的测试，由 GLM 5.3 驱动的 Artex 只发现 Mythos 部分缺陷，并建议符合条件者考虑 Anthropic 的 CVP，这一结论不宜推广。另有评论者提醒，攻击者找到的信号可能不同于普通攻击者，因此可用 tripwire 和实时请求评分辅助分流，但也有人将相关识别方法讥讽为辨认脚本小子的思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stopartex.com/ttps">How ARTEX attacks : TTPs and MITRE ATT&amp;CK | StopARTEX</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/">Beyond patching: Protecting your business... | Microsoft Security Blog</a></li>

</ul>
</details>

**标签**: `#application security`, `#automated attacks`, `#AI security tooling`, `#cyber defense`

---

<a id="item-tech-news-15"></a>
### [Nimony 6.0.0 发布：仍在开发中的 Nim 3 编译器](https://nimony.org/version_6_0_0.html) ⭐️ 7.0/10

Nimony 6.0.0 已发布，这是持续开发中的 Nim 编译器实现的新版本，官方将其描述为 Nim 的“最终演进”，但并未因此表明它已经正式成为 Nim 3.0。该项目面向不同于 Nim 2 的功能集，适合能够接受其已记录功能范围的项目，不宜直接假定具备 Nim 2 的完整功能。

hackernews · SJMG · 12月31日 16:39 · [社区讨论](https://news.ycombinator.com/item?id=51135159)

**「背景」** Nimony 是计划最终演变为 Nim 3.0 的 Nim 变体编译器，采用基于析构函数和移动语义的、基于作用域的内存管理，并提供 mm:atomicArc 而非 Nim 2 的多种内存管理开关。其项目资料还说明，Nimony 强调直接生成机器码的自有后端，官方称同一款游戏的全新构建速度可提升 2.7 倍；该数字属于项目方说法，并非独立测试。

**「社区讨论」** 评论者对 Nim 本身的评价分化：有人赞赏语法、二进制体积与性能，也有人因库生态不足、对维护者处理问题的方式不满而离开。另有读者质疑，若面向硬实时嵌入式和游戏开发，默认使用异常是否合适；还有评论询问为何不为 Nimony 使用 nim-lang.org 下的现有站点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nimony.org/version_6_0_0.html">Nimony 6.0.0: Speedrunning Nimony&#x27;s development</a></li>
<li><a href="https://nim-lang.org/araq/nimony.html">nimony</a></li>
<li><a href="https://github.com/nim-lang/nimony">GitHub - nim-lang/nimony: Nimony is a new Nim implementation ...</a></li>

</ul>
</details>

**标签**: `#Nim`, `#Nimony`, `#programming languages`, `#compilers`, `#open source`

---

<a id="item-tech-news-16"></a>
### [作者称用反馈循环生成跨 9,502 种语言的自复制程序](https://ghuntley.com/quine/) ⭐️ 7.0/10

作者 Geoffrey Huntley 声称通过让 LLM 在离线沙箱中反复执行代码、按字节精确比对输出的反馈循环，生成了一个依次跨越 9,502 种编程语言并最终自复制的程序。该结果基于作者的演示与声明，并非独立验证；它显示执行反馈可协助生成稀有语言代码，但不能单独证明 LLM 能编程于“所有现存语言”。

hackernews · ghuntley · 12月31日 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**「背景」** Quine 是一类运行后输出自身源代码的程序，而 quine relay 则让代码在不同语言之间连续转换并重现。作者提到此前常被引用的案例是 Yusuke Endoh 的 mame/quine-relay，连接了 128 种语言；评论者指出，其修订历史表明该项目未必以刷新语言数量纪录为目标。

**「社区讨论」** 评论者 hnlmorg 质疑“LLM 能编写所有现存语言”的绝对化结论，认为文档匮乏、语法罕见或与主流语言表面相似却不兼容的语言都可能令模型出错，并指出模型较依赖测试反馈。其他讨论还涉及编程语言经验对开发者思维方式的持续价值，以及有评论者发现自己的玩具语言“lizb”也被包含在内。

**标签**: `#large language models`, `#code generation`, `#quines`, `#programming languages`, `#automated software engineering`

---

<a id="item-tech-news-17"></a>
### [研究者称 Claude Desktop 向 Sift 泄露聊天标题与设备信息](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

研究者 David Bellamy 公布的本地缓存与证据文件显示，Claude Desktop 据其分析通过第一方子域名 s-cdn.anthropic.com 加载反欺诈服务商 Sift 的信标，并向其发送与 Claude 账户 UUID 和聊天 URL 关联的明文私密聊天标题，其中包括个人健康相关查询，以及约 75 项硬件和浏览器指纹参数。相关报道还称其涉及数百次后台请求，并声称企业客户没有豁免；这些主要是研究者证据和媒体报道支持的具体指控，并非 Anthropic 已确认或独立复现的结论。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景与证据」** Sift 是提供反欺诈和风险识别服务的第三方公司。该证据仓库称原始文件同时展示了两点：通过 s-cdn.anthropic.com 进行的第一方 CNAME 伪装，以及 Sift 默认页面浏览信标接收了明文聊天标题、账户标识、聊天链接和设备指纹；Tom's Hardware 也报道了 Claude Desktop 与 Sift 之间的相关传输。

**「对用户的影响」** 如果传输行为被独立确认，聊天标题本身就可能暴露健康等敏感主题，即使消息正文未发送，也会削弱用户仅依据主域名判断数据流向的能力。受影响用户可检查本机缓存、代理日志和 s-cdn.anthropic.com 相关请求，并在核实期间减少用明文标题记录敏感内容，但现有材料未提供官方修复或设置开关。

**「社区讨论」** 部分评论者认为，将健康查询标题发送给第三方难以辩护，并进一步质疑 Claude Code 二进制中的遥测行为；另有自称为 Sift 前员工的评论者说明其服务主要用于按客户设定的风险阈值触发额外验证，但该说明并未验证 Claude 的具体配置。还有评论者主张把任何遥测都视作可能收集广泛数据，这属于隐私立场而非对本事件的事实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/claude-sift-beacon-evidence</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#Claude`, `#telemetry`, `#third-party tracking`, `#Anthropic`

---

<a id="item-tech-news-18"></a>
### [Picgrep：用文本模式、OCR 和 CLIP 搜索图片](https://github.com/sunmodza/picgrep) ⭐️ 7.0/10

开源命令行工具 Picgrep 将类似 ripgrep 的文本检索体验扩展到图片，支持文本模式、OCR 和 CLIP 语义搜索，项目名中的示例查询为“cat\{2\} on sofa -dog”。它面向希望在图片内容而非文件名中查找目标的用户；现有材料未提供版本号、性能数据或详细安装兼容性说明。

hackernews · sunmodza · 12月31日 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51129845)

**「背景」** OCR 可识别图片中的文字，而 CLIP 可将图像与文本表示关联，用于按语义查找画面内容。ripgrep-all 则通过适配器扩展 ripgrep，使其能搜索多种文件格式，评论者将 Picgrep 与它作了类比。

**「使用影响」** 用户可以尝试用 Picgrep 对大量照片做内容筛选，但它是否能按“人们通常喜欢的照片”预筛收藏尚无依据。项目目前提供的是通过网址执行脚本的安装方式，介意这种安装流程的用户需等待或自行确认发行版软件包支持。

**「社区讨论」** 评论整体反应积极，有人希望它用于从数十年积累的照片中预筛出可展示的子集，也有人认为命名类比 grep 而非 ripgrep 会更准确。较集中的顾虑是安装与打包：多名评论者希望提供各发行版软件包或 apt-get 安装方式，而不是“yolo”式 URL 脚本安装。

**标签**: `#image-search`, `#clip`, `#ocr`, `#open-source`, `#cli-tools`

---

<a id="item-tech-news-19"></a>
### [unkernel 将 Linux 编译为 WebAssembly，可直接处理系统调用](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，相比用 v86 模拟整台计算机，它以更轻量的机制运行，并由作为原生 WASM 运行的内核直接处理系统调用。该项目已可在浏览器中运行，unkernel-rs 还提供基于 Wasmtime 的 Rust 和 Python 包，用于运行 Linux 7.x micro-VM；作者实测其命令返回了 aarch64 Linux 7.3.4+ 的版本信息。它也可通过 uv 临时安装试用，原文提供了一行 Python 示例。

rss · Simon Willison · 12月31日 23:47

**「背景」** unkernel 于 11 月推出，项目官网称其启动到 shell 的时间不到一秒，这一数字属于项目方自述。它与 v86 的关键区别在于不模拟完整硬件环境，而是让 WebAssembly 中的内核直接处理系统调用。

**「影响」** 开发者已有可运行的接入路径：除浏览器外，还能通过 unkernel-rs 在 Wasmtime 中创建 Linux micro-VM，因此可据此测试服务器端代码沙箱方案。Steve Faulkner 的 computerplease 项目已经使用 unkernel 在 Cloudflare Durable Objects 中运行 Linux 环境，说明这一部署方式已有实际集成案例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

## 互联网与科技热议

<a id="item-social-news-1"></a>
### [Claude 5.6 写作风格评测变化](https://x.com/ArtificialAnlys/status/2138783687521235232) ⭐️ 8.0/10

Artificial Analysis 基于其 AA-PersonalityBench 评测称，Claude Opus 5.6 和 Sonnet 5.6 的回答比前代更温和、篇幅更短，但信息量和条理性下降。该基准按各写作维度给模型排名百分位；Opus 的 Warmth Index 从 80 升至 94、平均字数从 571 降至 345，Sonnet 分别从 68 升至 96、450 字降至 320 字。与此同时，两者的 Informativeness Index 分别从 92 降至 61、81 降至 68，Organization Index 分别从 84 降至 53、85 降至 57；官方解释称信息量下降主要因为引用证据和具体资源减少，Sonnet 的实用性有所提升，部分抵消了这一降幅。

twitter · ArtificialAnlys · 12月31日 23:45

**标签**: `#AI models`, `#benchmarks`, `#Claude`, `#model evaluation`

---
{% endraw %}
