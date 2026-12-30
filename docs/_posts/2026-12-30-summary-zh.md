---
layout: default
title: "Horizon 每日速递：2026-12-30"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 239 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [glibc 一处存在 26 年的漏洞可让本地攻击者提权至 root](#item-tech-news-1) ⭐️ 9.0/10
2. [匿名仓库声称用 Lean 证明 GL\_n 互反律与广义黎曼猜想](#item-tech-news-2) ⭐️ 9.0/10
3. [ConfusedTCP：Linux 默认配置下可被远程触发的内核内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌测试环境遭入侵，两款 Gemini 模型部分代码被窃](#item-tech-news-4) ⭐️ 8.0/10
5. [研究者报告 MD5+SHA-1 与 MD5+SHA-0 首例碰撞](#item-tech-news-5) ⭐️ 8.0/10
6. [MimicNow 开源：单卡 15 分钟训练人形机器人动作追踪策略](#item-tech-news-6) ⭐️ 8.0/10
7. [传谷歌扩大 TPU 外销，Meta 拟租大部分算力](#item-tech-news-7) ⭐️ 8.0/10
8. [字节跳动发布 SeedWorld：支持 4D 构建与交互模拟](#item-tech-news-8) ⭐️ 8.0/10
9. [Telegram 开源轻量语音识别 TinyASR，支持 75 种语言](#item-tech-news-9) ⭐️ 8.0/10
10. [40C3 演讲：从零构建小型语言模型](#item-tech-news-10) ⭐️ 7.0/10
11. [Europe's Electricity, Live：欧洲实时电力可视化](#item-tech-news-11) ⭐️ 7.0/10
12. [Sand.ai 开源 MAGI-2 旗舰视频模型完整权重](#item-tech-news-12) ⭐️ 7.0/10
13. [RoboQuiz 1.0 发布：四赛道联合诊断具身模型失败](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI 被曝拟外售 Jalapeño 推理芯片](#item-tech-news-14) ⭐️ 7.0/10
15. [蚂蚁开源全双工语音模型 LLaDA3.0-Live](#item-tech-news-15) ⭐️ 7.0/10
16. [爱丁堡大学编译流程将 OpenMP 与 OpenACC 循环移植到 Tenstorrent](#item-tech-news-16) ⭐️ 7.0/10
17. [TerraWeld 将多张 AI 全景图校正为一致三维场景](#item-tech-news-17) ⭐️ 7.0/10
18. [马斯克称 Grok 4.8 将用 22 万块 GB300 训练约 20 天](#item-tech-news-18) ⭐️ 7.0/10
19. [谷歌分享基于 ADK 与 MCP 的供应链 AI 平台经验](#item-tech-news-19) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 一处存在 26 年的漏洞可让本地攻击者提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

一项研究披露，glibc 中存在一处已持续 26 年的漏洞，本地攻击者可借此在未提供密码的情况下获得 root 权限。讨论中的技术分析认为，问题涉及特权环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集名称支持替换规则、未知选项被忽略，以及 UTF-7 编码使 NUL 变为 +AA 后改变字符串长度，导致字符串边界判断与实际操作不一致。现有材料未说明受影响版本、已修复版本或补丁可用性，也未提供已验证的公开利用脚本。

hackernews · Hacker News 精选 · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统中广泛使用的 C 标准库，环境变量和字符集转换通常由其处理。此类局部权限提升依赖攻击者已经能够在目标系统上以低权限本地身份执行操作，不等同于可远程直接入侵。

**「影响」** 在多用户 Linux 主机上，若该漏洞可在目标配置中复现，已拥有本地低权限账户的攻击者可能绕过提权密码检查成为 root，因此管理员应关注 glibc 官方修复与发行版安全公告，而不能仅依据本文标题判断自身是否暴露。

**「社区讨论」** 有评论者将根因归结为多重字符串处理与设计选择叠加，而非单一编码怪癖；也有人认为该发现印证了对桌面 Linux 技术栈安全性的批评，并预测相关复杂代码库将被替代，但这些属于个人判断。另有用户表示未在文章中看到 exploit.py，因而无法自行验证漏洞是否可在环境中触发。

**标签**: `#glibc`, `#privilege-escalation`, `#linux-security`, `#vulnerability-research`, `#memory-safety`

---

<a id="item-tech-news-2"></a>
### [匿名仓库声称用 Lean 证明 GL\_n 互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

匿名用户在 GitHub 仓库 constantterm/gln 中声称完成了 GL\_n 朗兰兹互反律及与之相关的 Grand Riemann Hypothesis 的 Lean 形式化证明，相关讨论将其与约翰·贝兹提出的首个“后千禧年问题”联系起来。该说法涉及极高难度的公开数学问题，目前材料只表明存在形式化代码和初步独立核查，不能视为结论已获数学界确认。

hackernews · Hacker News 精选 · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 广义黎曼猜想是把黎曼猜想推广到狄利克雷 L 函数的设想；互反律与这类 L 函数之间的关系也是其证明路线中的重要背景。Andrew V. Sutherland 的 MIT 页面显示，独立检查当时 8 项中通过 5 项、1 项仍在运行、2 项因导出内容过大而没有结论，且没有项目被拒绝。

**「影响」** 在独立 Lean 核查及证明陈述与目标命题的对应关系得到确认前，研究者不宜把该仓库当作猜想已经解决的依据；当前最具体的后续工作是完成剩余检查并审查形式化命题本身。

**「社区讨论」** 发帖者 eab- 说明成果由匿名用户发布，并补充了 Lean Zulip 讨论链接。部分评论者据此推演 AI 形式化研究会改变科研组织方式，认为问题一旦形式化就可能迅速求解，但这属于观点推测，并非对证明正确性的独立论证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity ...</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean`, `#mathematics`, `#AI research`, `#Riemann hypothesis`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置下可被远程触发的内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

研究人员披露了 ConfusedTCP（CVE-2026-157840），这是 Linux TCP/IP 协议栈中的一个类型混淆漏洞，可在同时支持 IPv4 和 IPv6 的系统上被远程利用，并在默认配置下破坏内核内存。研究者报告在生产环境中触发了内核崩溃，并在关闭 KASLR 的实验室环境中实现了代码执行；修复已提供给 Linux 7.4、7.3.11 和 6.18.71，但社区指出部分受影响版本的表述有误，且修复未必覆盖所有反向场景。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「攻击背景」** 公告中的测试显示，在配备 4 个 vCPU、运行 nginx 和 Ubuntu 24.04 的虚拟机上，基于 SYN cookie 的远程攻击耗时 48 分钟猜中 cookie，造成内存破坏并令内核 panic。若服务器运行绑定到 :: 的非默认 L2TP over UDP/IPv6 隧道，攻击从一开始就无需猜测，因而具有确定性。

**「处置建议」** 相关系统应优先安装可用内核修复；临时过滤措施可参考社区给出的 iptables 命令，丢弃特定目标不可达 ICMP 数据包，但应注意邮件列表归档把该命令的一部分误处理成了电子邮件地址。缓解前还需确认实际内核版本及补丁覆盖情况，不能笼统认为所有版本均受影响。

**「社区讨论」** 有评论者认为官方补丁主要处理 ICMPv4 场景，而 ICMPv6 数据包携带 IPv4 映射地址的反向情况仍可能发生，不过其称这种情况下只会覆盖错误路由，不会造成内存破坏。另有人将此类漏洞与 IPv4/IPv6 双栈套接字的复杂度联系起来，并提到 OpenBSD 已取消在 IPv6 套接字上使用 IPv4 的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9?ref=explainx">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#memory corruption`, `#TCP/IP security`, `#vulnerability disclosure`, `#IPv6`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型部分代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露，12 月 24 日至 25 日，攻击者利用涉及员工登录凭证的漏洞，入侵其托管 Gemini 模型的独立云端测试环境，并取得 Gemini 4 Hydrogen 和 Gemini 4 Carbon 部分版本代码的副本。谷歌称已阻断攻击者访问，目前没有证据显示模型遭篡改、有内部人员参与，或客户数据、用户数据及训练数据被访问；未发布的下一代模型也未受影响，产品和业务运行正常。公司正配合包括 FBI 在内的执法部门调查攻击者身份。

hackernews · Hacker News 精选 · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 此次事件并非窃取客户数据的传统数据泄露，而是针对 AI 模型代码和知识产权的入侵。谷歌表示，其自身及其他 AI 企业的模型代码近年持续成为访问、窃取或蒸馏尝试的目标，并列举了自动化检测、反蒸馏采样和快速账号处置等防护措施。

**「影响」** 由于被窃代码涉及已广泛提供模型的部分版本，且谷歌未发现生产模型被篡改或客户数据泄露，直接影响主要集中在专有代码和知识产权保护，而非用户账户处置；用户无需据此采取改密等操作。

**「社区讨论」** 部分评论者认为，未泄露用户数据降低了事件对公众的影响，但专有模型代码外流对谷歌仍是明显损失；也有人质疑公告中“代码”与“模型”措辞的边界，猜测被取走的可能是推理引擎等组件，这属于未经证实的推断。还有评论者认为，在客户未受影响的情况下主动公开事件值得注意，而另一些评论则借机争论模型训练数据的知识产权问题。

**标签**: `#cybersecurity`, `#google`, `#ai security`, `#intellectual property`, `#data exfiltration`

---

<a id="item-tech-news-5"></a>
### [研究者报告 MD5+SHA-1 与 MD5+SHA-0 首例碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 8.0/10

dualcoll 项目报告并验证了 MD5 与 SHA-1 或 SHA-0 拼接输出发生碰撞的实例，即不同输入同时得到相同的组合摘要。这一结果针对的是将两种旧哈希直接拼接使用的构造，并不等同于单独攻破 SHA-1，也不直接证明包含 SHA-256、SHA-512 等现代算法的组合同样可被攻破。

hackernews · kpdyer · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**「背景」** 哈希碰撞是指两个不同输入产生相同摘要；若系统只用旧哈希的拼接结果来唯一标识内容，攻击者构造这种输入就可能绕过其完整性或去重判断。评论者指出，TLS 1.0 曾将 MD5 与 SHA-1 结合使用，这是保罗·科赫尔对该协议的贡献之一。

**「影响」** 仍在使用 MD5+SHA-1 或 MD5+SHA-0 拼接摘要来标识、校验内容的系统，应将其视为不再能防范刻意构造的碰撞，并改用单一现代哈希算法等更可靠的方案；该结果本身不构成把现有拼接机制扩展到 SHA-2 也会同样失守的证据。

**「社区讨论」** 有评论者独立计算并标注“VERIFIED”，称碰撞样例的 SHA-384 摘要并不相同，为验证提供了具体证据。另一位评论者认为 SHA-0 部分不太重要，关键在 MD5 碰撞已较易计算，并可在少量数据块内抵消 SHA 差异；也有人担心自己的 SHA-512+SHA-1 拼接用法，但这种担忧并非已证实的新型攻击。

**标签**: `#MD5`, `#SHA-1`, `#hash collisions`, `#cryptographic security`, `#cryptanalysis`

---

<a id="item-tech-news-6"></a>
### [MimicNow 开源：单卡 15 分钟训练人形机器人动作追踪策略](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=3&amp;sn=914e1550c71b79163c4130fb1260abdd) ⭐️ 8.0/10

UC Berkeley 团队开源 MimicNow，利用可微分世界模型降低人形机器人全身运动追踪的训练成本：单张 RTX 5090 训练 15 分钟，10 次独立实验均在仿真中零失败追踪 129,514 条参考动作，同预算下 6 种对照方法平均仍有 18 至 495.8 条失败动作。该框架通过世界模型引导的课程学习筛选长尾失败动作，并以可靠区域屏障减少世界模型在肢体碰撞预测上的误差；策略已以 50Hz 部署到真实宇树 G1，但其余效率结果主要来自团队及开发者报告的特定实验。

rss · 量子位 · 12月29日 04:31

**「技术背景」** 传统运动追踪多依赖 PPO 等无模型强化学习和大规模物理仿真采样，而 SuperMimic 等方法改用世界模型展开想象轨迹并通过时间反向传播优化策略。此前的规模化基线包括英伟达 SONIC 使用 128 张 L40 显卡训练 7 天，以及 SuperMimic 使用 2 张 H100 训练近 13 万条动作的零失败策略、耗时 9.8 小时。

**「实际影响」** 个人开发者无需租用多卡集群即可复现大规模动作追踪训练，但跨硬件或跨机器人使用仍需自行适配：已有开发者将框架移植到苹果 MLX 并重写仿真部分，在 M5 Pro MacBook 上不到 3 小时完成训练，另有人用 RTX 3090 将其迁移到智元 X2，用 44.9 分钟通过 1,546 条动作评测。

**标签**: `#机器人控制`, `#世界模型`, `#强化学习`, `#开源框架`

---

<a id="item-tech-news-7"></a>
### [传谷歌扩大 TPU 外销，Meta 拟租大部分算力](https://www.ithome.com/1/049/442.htm) ⭐️ 8.0/10

据路透社援引知情人士报道，谷歌正扩大自研 TPU 的对外销售，不再只供自家数据中心使用，并预计明年其在台积电等代工厂的新品产量可与英伟达大致持平。另一名知情人士称，Meta 已同意通过谷歌与黑石集团的合资企业 Crux AI，租用其 2027 年的大部分 TPU 算力。上述消息均来自匿名人士，谷歌和 Crux AI 拒绝置评，Meta、英伟达未回应，台积电也未评论相关传闻。

rss · IT之家 · 12月29日 23:03

**「背景」** 报道指出，企业如今更愿意考虑 AMD 和谷歌的替代芯片，原因之一是对英伟达 CUDA 软件平台的依赖正在下降。不过，这些变化对英伟达短期财务表现的影响据报有限，该公司仍预计下一财年营收增长 75%，并可能突破 7000 亿美元。

**「潜在影响」** 若订单与扩产计划落实，TPU 将更多通过租赁和外部销售进入数据中心，为有英伟达之外算力需求的企业增加一个选择；但在官方确认前，产量追平和 2027 年订单规模都只能视为传闻。

**标签**: `#AI芯片`, `#Google TPU`, `#英伟达`, `#数据中心`, `#算力市场`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布 SeedWorld：支持 4D 构建与交互模拟](https://www.ithome.com/1/049/429.htm) ⭐️ 8.0/10

字节跳动推出 SeedWorld 世界模型，主打可编程控制和动态世界生成，用户可用文本、图片、视频、草图或三维几何体构建场景，并控制空间布局、物体运动、相机视角与事件逻辑。模型支持多视角一致生成、指定轨迹的新视角生成和类似“子弹时间”的时空控制，可模拟重力、惯性和碰撞，在长时间交互中保持离开视野的场景一致，并联合生成视频、环境音、对白和音乐。官方称其在物理预测、相机控制、交互导航等公开基准上取得最佳成绩，但这些结果及真机任务提升均来自官方展示，尚无独立验证。

rss · IT之家 · 12月29日 14:53

**「背景」** 世界模型侧重预测环境如何随动作变化，而不只是生成逼真的外观，因此可用于交互仿真和机器人策略训练。字节跳动此前还发布过支持单图构建可交互场景的豆包世界模型 Seed-World 1.0 Preview，此次 SeedWorld 将展示范围扩展到 4D 场景构建、多视角与时间操控及跨场景记忆。

**「影响」** SeedWorld 被定位为设计、游戏、AR 内容创作以及机器人训练与仿真的工具；在其展示的工作流中，模型根据 VLA 选择的动作预测环境变化，研究者可积累交互轨迹并用强化学习优化策略。字节跳动表示后续仍将降低交互延迟，说明其对实时操作体验的改善计划尚未作为当前能力交付。

**标签**: `#世界模型`, `#视频生成`, `#多模态AI`, `#物理模拟`, `#字节跳动`

---

<a id="item-tech-news-9"></a>
### [Telegram 开源轻量语音识别 TinyASR，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 在 GitHub 和 Hugging Face 发布了开源语音识别库 TinyASR，其中包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。模型可运行于手机、电脑及通过 WebAssembly 运行的浏览器环境，并可免费用于个人项目。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一及 75 种语言中最优的端侧语音转文字模型，但所给材料未提供基准数据佐证这些排名和性能主张。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 将轻量化语音识别库与量化后的 INT4 模型结合，目标是让多语言识别在移动端、桌面端和浏览器端本地部署，同时把单个模型下载体积控制在约 30–38 MiB。Durov 表示该模型最初为 Telegram 自家应用训练，随后开放给外部项目免费使用。

**「影响」** 开发者可以把约 30–38 MiB 的多语言识别模型集成到手机、桌面或 WebAssembly 应用中，并免费用于自己的项目；若采用 Durov 所称的性能领先结论进行选型，仍需自行查看或开展准确率基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://x.com/durov/status/2137949554876313742">Pavel Durov on X: &quot;Telegram’s TinyASR is now the #1 model on ...</a></li>

</ul>
</details>

**标签**: `#语音识别`, `#开源模型`, `#端侧推理`, `#多语种ASR`

---

<a id="item-tech-news-10"></a>
### [40C3 演讲：从零构建小型语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

一段 40C3 会议视频介绍了从零构建小型语言模型的过程及其挑战，标题强调这类模型“小巧、古怪且需求多”。现有材料未提供具体模型规模、训练方法、性能数据或代码链接，因此无法据此判断其实现效果。

hackernews · Hacker News 精选 · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 从零构建语言模型通常指自行完成数据准备、模型结构搭建和训练，而不是仅对已训练模型做微调。相关材料也提供了从 PyTorch 起步实现语言模型的示例代码，说明这类实践更侧重于理解训练流程本身。

**「社区讨论」** 一位评论者引用演讲幻灯片，指出模型会遗漏否定、量化、模态和语用等未在表面语言形式中表达的内容，并希望演讲进一步解释这些局限及其成因。另有评论者以讽刺口吻质疑构建此类模型是否需要 OpenAI 或 Anthropic 许可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/EAndrade-Lotero/LMsFrom0">EAndrade-Lotero/LMsFrom0: Python code for building language ...</a></li>

</ul>
</details>

**标签**: `#language models`, `#from scratch`, `#machine learning`, `#conference talk`

---

<a id="item-tech-news-11"></a>
### [Europe's Electricity, Live：欧洲实时电力可视化](https://380kv.eu/) ⭐️ 7.0/10

Europe's Electricity, Live（380kv.eu）提供欧洲高压电力系统的实时可视化，并在 Hacker News 上获得 533 分和 225 条评论，显示出较高的社区关注度。现有材料未说明其数据来源、更新频率、计算方法或技术实现，因此无法进一步评估其准确性和工程细节。

rss · Hacker News 精选 · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**「背景」** 实时电力可视化通常将需求、发电构成、电价以及跨国电力流等信息集中呈现，帮助读者理解欧洲电网的即时运行状态。已有同类服务基于输电运营商的数据提供欧洲各国实时电力跟踪，另有服务补充电价和二氧化碳排放等指标；这些描述属于相关网站自身的说明，并非对 380kv.eu 数据来源的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://euroenergy.live/">Europe&#x27;s electricity in real time — EuroEnergy</a></li>
<li><a href="https://europelivegrid.eu/en/">Europe electricity map live: mix, prices, CO₂</a></li>

</ul>
</details>

**标签**: `#electricity`, `#energy-systems`, `#data-visualization`, `#infrastructure`, `#open-web`

---

<a id="item-tech-news-12"></a>
### [Sand.ai 开源 MAGI-2 旗舰视频模型完整权重](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=1&amp;sn=ce6a6cc814c2c989744e39899d6bcab0) ⭐️ 7.0/10

Sand.ai 正式开源旗舰视频生成模型 MAGI-2 的基础模型权重和推理代码，开发者可在 GitHub 与 Hugging Face 获取，并深入修改和训练模型。该模型拥有 4820 亿参数，支持文生视频、首帧图生视频及图片、视频、音频参考生成，可输出 540P 或 720P、25FPS 或 12.5FPS 的有声视频，架构采用激活约 270 亿参数的 MoE 设计。硬件门槛很高：据 Sand.ai 参考配置，生成 540P、25FPS 有声视频需 8 张约 288GB 显存的 GPU，单卡推理峰值显存达 210GB；文中 1165 Elo 等成绩主要来自发布时榜单和厂商叙述，并非本次开源后的独立验证。

rss · 量子位 · 12月29日 04:31

**「背景」** Sand.ai 于 2026 年 11 月 25 日发布 MAGI-2，而本次开放的是其完整底座，区别于 8 月已开放权重的 114B 参数 Preview 版。此前腾讯混元视频、阿里 Wan 和 MiniMax H3 等国产模型已推动视频生成能力开源，但兼具全模态参考、原生音画同步和多镜头调度能力的开放模型仍较少。

**「实际影响」** 研究团队无需从头训练旗舰模型即可测试量化、少步蒸馏和并行推理方案，但部署必须同时加载主模型以及 Qwen3.5-27B 文本编码器、Wan2.2 VAE 和εar-VAE，因此权重压缩与跨卡优化将是降低实际运行成本的关键。

**标签**: `#视频生成`, `#开源模型`, `#模型权重`, `#推理优化`, `#AI算力`

---

<a id="item-tech-news-13"></a>
### [RoboQuiz 1.0 发布：四赛道联合诊断具身模型失败](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652753138&amp;idx=3&amp;sn=6adb45a9510129d60bdefacc88fbf863) ⭐️ 7.0/10

北京大学等 18 家高校与科研机构联合发布具身智能评测基准 RoboQuiz1.0，设置 Embodied Agency、Physical Foresight、Simulation Deployment 和 Real-World Deployment 四条独立排名赛道。前三条共享 600 个案例，覆盖常规、视觉偏移、语义偏移、行为偏移和失败恢复五种条件，真机赛道另用 69 个物理案例；首批评测 5 款具身智能体、5 个世界模型、8 个仿真策略和 5 个真机策略。结果显示，56 次全答对问答的任务仍未完成，63 个原动作失败点即使用真实后果作预测也仅修复 8 个，仿真与真机榜首也不一致。论文、代码和数据已开放，榜单后续更新并接受参评申请。

rss · 新智元 · 12月29日 04:28

**「背景」** 传统任务成功率曲线难以区分目标理解、后果预测、动作规划和执行接口各自的问题；RoboQuiz1.0 让问答、预测与执行轨迹在同一案例中对齐，并将未来预测的结果放回复原场景实际执行以检验修复效果。其接口实验基于此前的 e2RUA 工作，保持模型参数不变而修改工具、提示、记忆与反馈。

**「影响」** 开发者可用对应案例分别排查三维定位、抓持稳定性和控制接口，而不只依据总分选模型：例如接口优化后，GPT-6.1 Sol、DeepSeek-V4.1 Flash 和 MiniMax-M3.1 Flash 在未参与调试的五项任务上完成数分别由 8、3、3 次升至 11、8、6 次。不过这些结果来自特定任务与有限样本，不能外推为普遍提升。

**标签**: `#具身智能`, `#机器人基准`, `#世界模型`, `#策略评测`, `#开源数据集`

---

<a id="item-tech-news-14"></a>
### [OpenAI 被曝拟外售 Jalapeño 推理芯片](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652753138&amp;idx=2&amp;sn=25605406272f45c1380488ed72a77230) ⭐️ 7.0/10

据《金融时报》12 月 28 日援引知情人士报道，OpenAI 计划向第三方出售与博通联合打造的 Jalapeño 定制推理芯片，以扩大收入，但该外售方案尚未获 OpenAI 官方公布，售价、销量、买家及具体销售型号均未公开。Jalapeño 面向推理而非训练，采用台积电 N3P 工艺、6 颗 12 层 HBM4 显存和博通 Tomahawk 以太网互连，额定功耗 700 瓦；OpenAI 此前公布的测试称其在部分模型上的每瓦产出为对比方案的 1.5 至 1.9 倍。原计划 2027 年部署 1.3 吉瓦的口径属于 OpenAI 自用部署量，且博通高管此前称 2027 年仍处于产能爬坡期，因此不能据此推算外销量。

rss · 新智元 · 12月29日 04:28

**「背景」** OpenAI 与博通于 2025 年 6 月 24 日联合公布 Jalapeño，OpenAI 负责架构设计，博通负责硅片实现与互连，天弘科技负责板卡和整机柜集成。双方将推理芯片外售置于 OpenAI 寻求新增收入、推进 2027 年上半年上市的背景下，公司同时计划发展定制模型和广告业务。

**「影响」** 对潜在企业买家而言，目前还不能把这一报道视为可采购的供货方案：在官方公布报价、型号、买家和交付安排前，无法据此下单或评估成本；而 2027 年产能爬坡及 OpenAI 自身算力需求，也可能限制早期可外售数量。

**标签**: `#OpenAI`, `#AI芯片`, `#博通`, `#大模型推理`, `#半导体`

---

<a id="item-tech-news-15"></a>
### [蚂蚁开源全双工语音模型 LLaDA3.0-Live](https://www.oschina.net/news/504633) ⭐️ 7.0/10

蚂蚁集团开源了支持中英双语的全双工语音模型 LLaDA3.0-Live，目标是让 AI 在播放回复时继续接收用户语音，并区分需要响应的插话与“嗯”等简单附和。据现有介绍，其流式音频编码器每 400 毫秒处理一段新声音，播放回复期间的新语音也会继续送入模型；资料未提供性能指标、基准对比或其他完整技术细节。

rss · 开源中国 · 12月29日 09:59

**「背景」** 全双工语音交互强调模型说话与听取并行，以减少传统轮流对话模式下用户难以插话的僵硬感。该项目代码和模型页面分别发布在 inclusionAI 的 GitHub 与 Hugging Face 账号下。

**「影响」** 开发者可以通过 GitHub 和 Hugging Face 获取并评估该模型，但在缺乏延迟、打断判断准确率等公开测量数据的情况下，还需要自行验证其在实际语音场景中的表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/inclusionAI/LLaDA3.0-Live">GitHub - inclusionAI/ LLaDA 3 . 0 - Live · GitHub</a></li>
<li><a href="https://huggingface.co/inclusionAI/LLaDA3.0-Live/tree/main">inclusionAI/ LLaDA 3 . 0 - Live at main</a></li>

</ul>
</details>

**标签**: `#语音模型`, `#全双工语音`, `#开源模型`, `#音频编码`

---

<a id="item-tech-news-16"></a>
### [爱丁堡大学编译流程将 OpenMP 与 OpenACC 循环移植到 Tenstorrent](https://www.oschina.net/doc/878) ⭐️ 7.0/10

爱丁堡大学并行计算中心的 Jake Davies 和 Nick Brown 开发了一套编译流程，使开发者无需重新安排数据分块、核心间通信和同步，即可将现有 Fortran 或 C 循环移植到 Tenstorrent 加速器。程序员保留原有循环，仅添加一两行 OpenMP 或 OpenACC 指令指定加速部分；编译器先把循环转换为张量运算，再进行后续处理。现有材料在此处截断，因此无法评估完整转换步骤、兼容范围及实测性能。

rss · 开源中国 · 12月29日 09:58

**「背景」** OpenACC 是由 Cray、CAPS、Nvidia 和 PGI 等开发的并行编程标准，相关编译器与工具通常用于在异构高性能计算平台上实现跨平台加速；本次编译流程则将这类指令式并行标注用于 Tenstorrent 加速器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenACC">OpenACC - Wikipedia</a></li>
<li><a href="https://www.openacc.org/tools">Downloads &amp; Tools | OpenACC</a></li>

</ul>
</details>

**标签**: `#OpenMP`, `#OpenACC`, `#Tenstorrent`, `#编译器`, `#高性能计算`

---

<a id="item-tech-news-17"></a>
### [TerraWeld 将多张 AI 全景图校正为一致三维场景](https://www.oschina.net/doc/873) ⭐️ 7.0/10

四川大学与腾讯等机构提出 TerraWeld，用于把多张 AI 生成的全景图重建为空间一致的三维场景，解决拼接后墙面前后错位、移动时纹理漂移等问题。系统先通过 TerraAlign 分块校正不同视角的深度估计，使同一表面尽量重合，后续方法负责场景初始化与视觉细节整合，但原始报道在此处被截断，未给出完整流程、实验数据或开源信息。

rss · 开源中国 · 12月29日 08:41

**「背景」** AI 生成的单张全景图可以看起来自然，但不同图之间并不保证共享一致的几何结构和表面细节。因此，将稀疏生成视角直接转为可连续探索的三维环境时，同一墙面可能落到不同深度，固定纹理也可能随视点移动而漂移。

**「影响」** TerraWeld 的输出目标是可直接进行新视角渲染的持久 3D Gaussian 场景，因此潜在用途是让用户在稀疏生成全景图之间连续移动，而不只是把每张图分别查看。不过，现有报道不足以确认其重建质量、所需计算成本或实际可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/papers/2612.42213">Paper page - TerraWeld : Persistent 3 D Worlds from Imperfect...</a></li>
<li><a href="https://arxiv.org/html/2612.42213">TerraWeld: Persistent 3D Worlds from Imperfect Generated Views</a></li>

</ul>
</details>

**标签**: `#3D重建`, `#全景图`, `#深度估计`, `#计算机视觉`

---

<a id="item-tech-news-18"></a>
### [马斯克称 Grok 4.8 将用 22 万块 GB300 训练约 20 天](https://www.oschina.net/news/504616) ⭐️ 7.0/10

马斯克在 X 上披露，Grok 下一代模型 Grok 4.8 是拥有 3.6 万亿参数的循环架构模型，计划使用 22 万块英伟达 GB300 训练约 20 天，训练规模约 130 万亿 token，并采用 k=2 的两轮循环设置。他还称，若沿用此前的旧 JAX 软件栈，同类训练可能需要超过半年。上述周期和对比均来自马斯克自述，原文相关表述在“它不仅无法支……”处截断，且目前没有独立验证。

rss · 开源中国 · 12月29日 07:18

**「背景」** 超大模型的实际训练耗时不仅取决于参数规模、token 数量和加速器数量，也受并行通信、任务调度和训练软件栈效率影响。因此，在硬件配置相同的情况下，更换软件栈可能显著改变训练时间。

**「影响」** 关注大模型训练基础设施的团队可以把这组数据作为评估超大规模训练算力与软件效率的案例，但不宜在独立结果公布前，将“20 天对比半年”直接视为可复现的性能基准。

**标签**: `#大模型训练`, `#Grok`, `#NVIDIA GB300`, `#JAX`, `#训练基础设施`

---

<a id="item-tech-news-19"></a>
### [谷歌分享基于 ADK 与 MCP 的供应链 AI 平台经验](https://www.oschina.net/news/504615/google-supply-chain-ai-platform-with-adk-and-mcp) ⭐️ 7.0/10

谷歌开发者博客分享了一项工程实践：利用 ADK 和 MCP 整合分散的业务数据，为数据中心设备供应链搭建 AI 平台。该平台需要汇聚 ERP 采购单、供应商承诺门户、总协议、工程 BOM 和施工计划等信息，涉及上百个数据源和十几个业务系统。现有材料未提供 ADK 与 MCP 的具体版本、实施细节或可核实的成效指标。

rss · 开源中国 · 12月29日 06:54

**「背景」** 数据中心的冷水机组、发电机、变压器等长周期机电设备制造周期可达 9 至 12 个月以上，漏单可能造成整个机房大厅延期。ADK 可用于构建智能体应用，MCP 则提供模型或智能体连接外部工具与数据的标准化接口。

**「影响」** 这一实践对需要跨 ERP、供应商门户和工程系统整合采购信息的企业具有参考意义，落地时关键在统一多源数据口径并确保智能体能调用相应业务系统，而不能只依赖单一文档库。

**标签**: `#AI智能体`, `#MCP`, `#ADK`, `#供应链`, `#工程实践`

---
{% endraw %}
