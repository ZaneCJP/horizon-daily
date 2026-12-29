---
layout: default
title: "Horizon 每日速递：2026-12-29"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 207 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 注册表疑遭入侵并持续离线](#item-tech-news-1) ⭐️ 8.0/10
2. [40C3 演讲：入侵 Starlink 用户终端与快速修复](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 维护者因资金不足暂停工作](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenSSH 10.7 发布：大量安全修复并加速向后量子密码迁移](#item-tech-news-4) ⭐️ 8.0/10
5. [中国人工智能法草案提请初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 漏洞可在特定 nginx 配置下绕过认证创建管理员](#item-tech-news-6) ⭐️ 8.0/10
7. [NVIDIA Warp 登上 GitHub 趋势榜](#item-tech-news-7) ⭐️ 7.0/10
8. [Lusor：面向 AI 代理的云手机部署项目](#item-tech-news-8) ⭐️ 7.0/10
9. [Agent-Reach 以单一命令行提供多平台免 API 费用访问](#item-tech-news-9) ⭐️ 7.0/10
10. [MinerU 单日新增逾千星，持续受文档解析用户关注](#item-tech-news-10) ⭐️ 7.0/10
11. [Linux 提议为文件描述符添加“封印”以限制共享权限](#item-tech-news-11) ⭐️ 7.0/10
12. [中国通报针对 AI 开发环境的窃密挖矿木马](#item-tech-news-12) ⭐️ 7.0/10
13. [Codex Cloud 支持在 iPhone 上预览和迭代 iOS 应用](#item-tech-news-13) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 对 MAGI-2 的 Day-0 支持](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0：异步强化学习与跨平台训练优化](#item-tech-blog-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 注册表疑遭入侵并持续离线](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

安全公司 Lava 报告称，攻击者自 2026 年 12 月 7 日起入侵 Ansible Galaxy 生产基础设施，并于 12 月 26 日被发现利用零日漏洞实施攻击；Ansible Galaxy 此后一直处于离线状态，Red Hat 已确认收到报告，但这不等同于官方独立证实全部攻击细节。由于可信集合可能被植入恶意更新，Lava 建议自 12 月 7 日以来直接从 Galaxy 或通过镜像、缓存下载集合的组织核验其完整性。

hackernews · Hacker News 精选 · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景与范围」** Ansible Galaxy 是分发 Ansible 集合和角色的官方注册表，攻击者若控制其生产环境，就可能借助既有信任关系分发恶意更新。StepSecurity 称已恢复攻击者上传的内容，其中目标包括 Galaxy 凭据和用户 GitHub OAuth 令牌，并核查了受影响窗口内发布的 1,026 个集合版本；另一份转述也指出，Red Hat 确认了报告，但外界仍不清楚其公开说明复盖了哪些细节。

**「用户应对措施」** 用户不仅需要检查直接下载的集合，也应检查经由镜像或缓存取得的版本，同时排查受影响窗口内安装或更新的版本及相关凭据风险。

**「社区讨论」** 有评论者把此次事件与 AI 降低绕过既有防护的难度联系起来，也有人认为软件包仓库当前风险很高；另有网友补充了用于核对已安装集合和角色的版本、路径、来源及安装时间的检查方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.pk-sharma.com/briefing/ansible-galaxy-offline-lava-says-attack-came-19-days-before-it-was-found">Ansible Galaxy: Lava dates the attack 19 days before ...</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible`, `#software security`, `#package registries`

---

<a id="item-tech-news-2"></a>
### [40C3 演讲：入侵 Starlink 用户终端与快速修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

第 40 届混沌通信大会（40C3）的一场演讲记录了针对 SpaceX Starlink 用户终端的安全研究，并展示了相关漏洞报告及厂商响应。据演讲内容被观众转述，研究人员向 SpaceX 提交报告后，其 TFTP 守护进程在当天得到修复；这些响应细节目前主要来自与会者评论，而非所附页面给出的独立说明。演讲录像已发布在 media.ccc.de，链接位于活动页面描述标题上方。

hackernews · Hacker News 精选 · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 用户终端是 Starlink 用户侧连接卫星网络的关键设备，其中的网络服务若存在缺陷，可能被用于改变设备状态或攻击本地系统。TFTP（简单文件传输协议）是一种常用于网络设备部署与维护的轻量传输协议，相关守护进程因而常成为嵌入式设备安全研究的对象。

**「社区讨论」** 有评论者称 SpaceX 在当天完成修复、支付 10 万美元赏金，并邀请两名学生前往雷德蒙德协助加固其余软件栈；另一名观看录像的评论者则特别提到 TFTP 守护进程当天修复这一点。也有评论质疑研究人员为何向 SpaceX 而非乌克兰方面披露，但现有材料未提供研究者或 SpaceX 对此的回应。

**标签**: `#starlink`, `#hardware-hacking`, `#security-research`, `#embedded-systems`, `#spacex`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 维护者因资金不足暂停工作](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 维护者 Alejandro Colomar 表示，由于无法在经济上继续维持这份工作，他将“暂时且无限期地”停止参与 Linux man-pages 项目和 shadow 项目。因此，变化是维护工作暂停，而非项目被正式宣布永久终止；他同时表示希望新的资金支持能出现，让这项重要工作继续。

hackernews · Hacker News 精选 · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man-pages 提供 Linux 系统调用、库函数和命令等核心接口文档，shadow 项目则维护相关账户与密码管理工具。外部报道还指出，Colomar 在 12 月 24 日于 Linux 内核邮件列表宣布暂停工作，并提到赞助方从五家减少到三家，付款在两年内未曾增加。

**「影响」** 在新维护者或资金到位前，Linux 接口文档和新内核、用户空间变更的同步可能受到影响，依赖 man-pages 的开发者和发行版需要关注后续维护安排。

**「社区讨论」** 部分评论者将此事视为重大损失，并回顾 Michael Kerrisk 在 2004 至 2021 年维护项目的贡献；另有评论围绕 AI 能否替代技术写作争论，有人用 Claude 生成文档的经历称输出质量参差、组织和受众定位不佳，仍需要大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#documentation`, `#open-source`, `#funding`, `#man-pages`

---

<a id="item-tech-news-4"></a>
### [OpenSSH 10.7 发布：大量安全修复并加速向后量子密码迁移](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，项目方称包含“前所未有”的大量错误修复，其中部分具有安全影响；10.6 到 10.7 之间约 2.5 个月内的提交变更数量超过了整个 2025 年。该版本也是项目应对传统密码学不确定性、尤其是有限域密码和 256 位素数域椭圆曲线密码不确定性的初步举措，方向是尽快转向后量子密码、在暂时无法迁移时优先使用安全裕度更大的经典算法，并加速淘汰安全裕度最小的经典算法。更新还引入了新的密码算法并加强整体安全加固，但所给资料未列出具体算法名称或完整兼容性清单。

hackernews · Hacker News 精选 · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码用于应对未来量子计算可能削弱部分公钥密码安全性的风险，因此在迁移条件尚未成熟时，提高传统算法的安全裕度也是一种过渡策略。OpenSSH 是常用的 SSH 实现，算法默认偏好和旧算法弃用节奏会直接影响管理员配置与客户端兼容性。

**「使用影响」** 使用该版本涉及安全修复和算法策略调整，升级前应核对项目完整发布说明，并在测试环境中验证旧客户端、服务器及现有密钥算法是否仍能互通，尤其是依赖被优先淘汰或加速弃用的经典算法的环境。

**「社区讨论」** 有评论者支持在这一层去除压缩，认为这既符合职责分离，也可避开压缩带来的密码学风险；这些属于个人看法，所给正文并未列出压缩变更的具体细节。另有用户询问回归 ECDSA 后是否需再次担心随机数 nonce 重用，以及是否存在仅保留现代密码和认证能力、减少兼容性的精简 OpenSSH 替代实现。

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#release`, `#encryption`

---

<a id="item-tech-news-5"></a>
### [中国人工智能法草案提请初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是首次审议，并非已经通过或施行。草案共 6 章 81 条，定位为人工智能领域的基础性、综合性立法，内容涉及发展、治理和国际合作，并拟建立协调机制、分级分类治理机制以及覆盖全生命周期的安全风险防治体系。草案还规定相关安全责任及不履行安全义务、导致安全风险或严重后果等行为的法律责任，同时为各行业应用预留制度空间。

telegram · zaihuapd · 12月28日 08:18

**「立法进程背景」** 初次审议是全国人大常委会立法审议程序的起点，后续仍可能经历修改、进一步审议和表决等环节。因此，现阶段草案中的制度安排不能直接视为已生效义务，具体适用范围、合规要求和生效时间仍须以后续文本为准。

**「对从业者的影响」** 如果草案按相关方向推进，人工智能研发和部署主体可能需要依据未来的分级分类规则与安全义务建立风险管理制度，而不能只关注具体行业规则。当前企业宜跟踪后续审议文本及责任条款变化，但不应在生效安排明确前把草案当作现行法执行。

**标签**: `#人工智能监管`, `#立法`, `#AI治理`, `#政策`

---

<a id="item-tech-news-6"></a>
### [Cacti 漏洞可在特定 nginx 配置下绕过认证创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 曝出严重认证绕过漏洞，影响 1.2.0 至 1.2.31 版本，评分 9.8，漏洞跟踪编号为 GHSA-qpc4-4j9q-wc9g。当 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户；目前尚无修复版本，概念验证代码已经公开，且没有确认的实际攻击或 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款网络监控工具，管理员账户控制此类系统的核心配置与访问权限。该问题依赖于特定的 nginx 与 PHP-FPM 转发配置，并非所有部署方式都会以相同方式暴露。

**「影响与应对」** 受影响部署目前没有官方修复版本可用，研究人员在实验室复现确认有三种配置可阻止攻击。用户可限制网络访问、为 PHP 位置添加文件存在检查，或设置 cgi.fix\_pathinfo=0，并审查账户和 SNMP 字符串以排查异常。

**标签**: `#Cacti`, `#安全漏洞`, `#nginx`, `#认证绕过`, `#网络监控`

---

<a id="item-tech-news-7"></a>
### [NVIDIA Warp 登上 GitHub 趋势榜](https://github.com/NVIDIA/warp) ⭐️ 7.0/10

NVIDIA 的 Warp 入选 GitHub 每日趋势榜，当日新增 680 颗星，总星数达到 8,758。Warp 是一个用于 GPU 加速仿真、机器人技术和机器学习的 Python 框架；本次榜单信息未说明具体版本更新或新功能。

github · NVIDIA · 12月29日 03:23

**「背景」** Warp 面向需要在 Python 工作流中利用 GPU 进行高性能计算的开发者，覆盖仿真和机器人等场景。GitHub 星数增长反映开发者关注度上升，但不等同于功能发布或独立性能验证。

**标签**: `#gpu-computing`, `#simulation`, `#robotics`, `#machine-learning`, `#python`

---

<a id="item-tech-news-8"></a>
### [Lusor：面向 AI 代理的云手机部署项目](https://github.com/lusor-ai/lusor) ⭐️ 7.0/10

Lusor 是一个使用 TypeScript 编写的开源项目，目标是为 AI 代理批量部署云端真实 iPhone 和 Android 设备。该项目当日登上 GitHub 日趋势榜，新增 920 颗星，总星数达到 2,703；其仓库描述较简略，设备供给方式、定价与稳定性等细节尚不明确。

github · lusor-ai · 12月29日 03:23

**「背景」** 根据项目页面介绍，Lusor 不仅面向云端设备，也支持让用户在自己的手机上操作真实 iOS 和 Android 应用，包括抓取、浏览和页面交互。它还提供 @lusor/sdk 与 npx lusor-ai 命令，可让 Claude、ChatGPT、Cursor、Codex、Grok 等工具或代码驱动应用，而模拟器被定位为用于测试所开发的应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lusor-ai/lusor">GitHub - lusor-ai/lusor: Bring agents to mobile. Deploy real ...</a></li>
<li><a href="https://github.com/lusor-ai">Lusor · GitHub</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#mobile infrastructure`, `#cloud devices`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Agent-Reach 以单一命令行提供多平台免 API 费用访问](https://github.com/Panniantong/Agent-Reach) ⭐️ 7.0/10

开源 Python 项目 Agent-Reach 提供统一 CLI，宣称可让 AI 智能体读取和搜索 Twitter、Reddit、YouTube、GitHub、哔哩哔哩和小红书，且不产生 API 费用。该仓库进入 GitHub 日趋势榜，现有 128,848 颗星，当日增加 2,232 颗星；但“零 API 费用”和跨平台可用性目前均为项目方宣称，材料未提供实现方式、维护状况或技术验证。

github · Panniantong · 12月29日 03:23

**「背景」** 此类工具面向需要通过非官方接口、抓取或转录方式获取内容、又不希望分别集成各平台付费 API 的智能体应用。仓库采用 MIT 许可证，并带有 MCP、Claude Code、Cursor 等集成相关标签，但实际兼容方式和部署要求仍需查阅文档确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Panniantong/Agent-Reach">GitHub - Panniantong/ Agent - Reach : Give your AI agent eyes to see...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#CLI tools`, `#web scraping`, `#Python`, `#open source`

---

<a id="item-tech-news-10"></a>
### [MinerU 单日新增逾千星，持续受文档解析用户关注](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

Python 开源项目 MinerU 登上 GitHub 每日趋势榜，当前累计获得 88,466 个 Star，当日新增 1,071 个。该项目可将 PDF 和 Office 文档等复杂文档转换为适合大语言模型使用的 Markdown 或 JSON，面向 RAG 与智能体工作流。此次信息仅反映仓库热度变化，并未说明新版本发布或功能更新。

github · opendatalab · 12月29日 03:23

**「背景」** 复杂 PDF 和 Office 文档中的版式与结构通常不能直接作为大语言模型的可靠输入，因此需要先解析并整理为 Markdown、JSON 等结构化形式。这类输出可用于检索增强生成、信息提取和智能体调用等下游任务。

**标签**: `#open-source`, `#document-parsing`, `#llm`, `#rag`

---

<a id="item-tech-news-11"></a>
### [Linux 提议为文件描述符添加“封印”以限制共享权限](https://lwn.net/Articles/1114754/) ⭐️ 7.0/10

Josef Bacik 提出一项 Linux 机制，允许文件描述符持有者为描述符附加“封印”（seals），以限制特定操作。该提案旨在跨进程传递描述符时，防止接收者执行重新以其他访问模式打开、调用 ioctl\(\) 或重新绑定套接字等操作。目前这只是提案机制，尚未说明已合入内核或提供稳定接口。

rss · LWN.net · 12月28日 16:15

**「背景」** 在 Linux 中，持有文件描述符通常意味着获得远超读写的操作能力，其具体权限取决于描述符的打开方式。进程间传递描述符时，这些附带能力会一并转移，创建者可能并不信任接收者使用全部能力。

**标签**: `#linux`, `#file-descriptors`, `#security`, `#capabilities`

---

<a id="item-tech-news-12"></a>
### [中国通报针对 AI 开发环境的窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构通报称，境内发现一种针对 Windows 平台人工智能开发环境的木马病毒。该木马会伪装成系统服务，通过延时休眠、反调试等手段规避检测并长期驻留后台，运行 7 款挖矿程序、挖掘 30 余种币种，盗用 CPU 和 GPU 算力。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，以及 Telegram、Discord 和 18 款浏览器中保存的登录凭据，可能导致敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手和集成开发环境通常在本地保存登录凭据，用于访问模型服务和项目相关资源。此类凭据一旦被木马窃取，攻击者不仅可能冒用账户，还可能利用关联的算力配额或造成进一步的信息泄露。

**「影响」** 使用 Windows 环境的开发者除检查异常高负载和可疑系统服务外，还应关注 AI 编程工具、通信软件及浏览器账户的异常登录，并在怀疑凭据泄露时及时轮换相关凭据。

**标签**: `#恶意软件`, `#AI开发工具`, `#凭据窃取`, `#挖矿`, `#网络安全`

---

<a id="item-tech-news-13"></a>
### [Codex Cloud 支持在 iPhone 上预览和迭代 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI 开发者团队 12 月 28 日宣布，Codex Cloud 新增 iPhone 和 iPad 应用实时预览功能，现已面向 ChatGPT Plus、Pro 和 Business 订阅用户开放。用户可在桌面端或移动端用自然语言描述需求，在聊天旁直接预览并迭代应用；演示中，模型修改 Tricks.swift 并为 iOS 游戏新增后空翻按钮。该功能在浏览器中运行，支持 SwiftUI 的部分功能，预览链接不会把应用安装到 iPhone，原生构建、签名和安装仍需要运行 Xcode 的 Mac。

telegram · zaihuapd · 12月29日 02:35

**「背景」** OpenAI 此前已于今年 5 月将 Codex 引入 iPhone 版 ChatGPT，但当时主要是用手机操控 Mac 上的 Codex 任务。Codex Cloud 则由 OpenAI 提供运行任务所需的环境。

**标签**: `#OpenAI`, `#Codex Cloud`, `#iOS开发`, `#AI编程`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 对 MAGI-2 的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散模型，可同时生成视频和立体声音频，但其 463.86B 路由专家参数和超长 token 序列使显存、注意力与权重传输成为服务化难题。

**「方案」** vLLM-Omni 按路由头切分专家，并在专家计算前后做 all-to-all；因先投影再归约，每次交换只需每头每 token 一个 512 维向量。FlashInfer 配合 NVFP4 将八张 B300 上的峰值显存从 173.42 GiB 降至 89.41 GiB，生成时间仅从 113.36 秒变为 111.58 秒，但作者只各测一次，且 RGB 误差从 BF16 的 1.44 增至 7.23，未评估音频质量。Sol-Attn 用块摘要近似部分视频注意力，同时保持音频、文本和参考块稠密；在 93,795 个 token 的合成算子测试中，相对 FlashAttention-2 加速 3.31–3.55 倍，但尚未证明整段视频质量无损。分层卸载通过交错常驻层与流式层预取权重：四张 B300 的测试中，长短片段的拷贝分别有 99.06% 和 94.30% 与计算重叠；更快注意力的 H100 对照则出现预取不及时，说明压缩计算时间可能反过来暴露传输瓶颈。优化版八卡平均耗时还从 131.12 秒降到 120.57 秒，且这些 BF16 稠密对照输出完全一致。

**「启示」** 作者的核心经验是，超大 MoE 视频模型服务需联合设计专家通信、精度、注意力和预取，单项加速可能把瓶颈转移到数据搬运。其量化、Sol-Attn 与部分部署特性仍有输出差异或验证范围限制。

**标签**: `#vLLM-Omni`, `#mixture-of-experts`, `#model parallelism`, `#quantization`, `#weight offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：异步强化学习与跨平台训练优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 大模型强化学习中，训练与推理并行、策略权重频繁更新以及长响应生成，容易造成调度瓶颈、重复计算和大量通信，同时训练端与推理端的概率不一致会干扰策略梯度。

**「方案」** vime v0.4.0 将全异步 rollout 的调度、评分和样本筛选分布到多个 Ray 节点，并由全局调度器动态组批；PipelineRL 在同步权重时暂停而非中止解码，保留 KV 缓存。接入 vLLM 原生权重传输框架后，协调与传输解耦；稀疏增量同步逐位比较权重快照，只发送变化值及索引，在 Qwen3-30B-A3B 上使后三次更新的平均负载减少 99.33%、同步时间减少 60.2%，且与全量检查点的输出和 log 概率一致。在线训练的 DSpark 与 EAGLE3 草稿模型随策略演化，在 30 轮 GRPO 测试中分别使 rollout 加速 2.02×、1.83×，端到端步骤仅加速 1.21×、1.13×，显示生成之外的环节限制了收益；另一项对比中，在线更新草稿模型的接受指标优于冻结模型。可靠性方面，Weight Checker 用校验和及权重置零发现初始同步错误，Trace Replay 固定前缀定位概率首次分歧，另有样本恢复、引擎重启和检查点回滚。统一的 Accelerator 接口也支持 Ascend NPU 原生接入及 AMD ROCm 改进。

**「启示」** 作者的核心思路是把异步调度、权重同步、草稿模型训练与故障恢复作为同一个 RL 系统协同优化，并以端到端步骤而非单项指标衡量收益。

**标签**: `#reinforcement-learning`, `#speculative-decoding`, `#weight-synchronization`, `#distributed-systems`, `#vLLM`

---
{% endraw %}
