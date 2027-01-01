# 当 Agent 能够执行之后：安全任务中的证据、授权与研究判断


过去两年，安全领域关于“AI 到底能不能真的干活”的争论基本结束了。

2025 年 8 月在 DEF CON 33 落幕的 [DARPA AIxCC 决赛](https://aicyberchallenge.com/)里，自主网络推理系统（CRS）在关键开源项目上拿下了 54/63（86%）的合成漏洞发现率与 43 个有效补丁（68%），还额外挖出了 18 个真实开源 0-day 并自动修补了其中 11 个，单个任务平均耗时 45 分钟、算力与 API 成本约 152 美元。同期，Google Project Zero 与 DeepMind 联合打造的 [Big Sleep](https://googleprojectzero.blogspot.com/) 提前拦截了在野利用的 SQLite 漏洞（CVE-2025-6965），随后在 FFmpeg、ImageMagick 等基础组件里批量交出 20 个真实漏洞。商业与研发侧同样在加速：自动化渗透平台 XBOW 靠可复现 PoC 冲上 HackerOne 美国季度声望榜首，OpenAI（从 Aardvark 演进至 Codex Security）与 Anthropic（Claude Code Security）也相继把自主安全审计接进了代码库与研发流。

执行力已经跨过可用门槛。但把 Coding Agent 真正放进高对抗、长程、不可逆的安全研究与工程流水线之后，会很快撞上一堵更硬的墙：模型写得出脚本、调得动专业工具，依然可能把整场研究带进死胡同，或者在交付、权限和验收的接缝处静默翻车。安全 Agent 工程的重心正在从 **Execution（能不能跑起来）** 转向 **Assurance（结果凭什么可信、行动凭什么受控、完成凭什么算数）**。

下面把这段时间在长程安全自动化、漏洞复现、二进制逆向和密码分析里反复撞见的失效原型做脱敏抽象，结合 2025–2026 年最具代表性的系统论文与实证研究，整理出五个核心判断。

<!--more-->

## 一、多 Agent 并行放大的是共同失效，算不上独立证据

长程安全分析里最具迷惑性的失误，往往长得最像一次严谨研究。

在一次复杂加壳二进制与自定义虚拟机的长程逆向里，主会话连续跑了几十小时、经历数十轮上下文压缩，拉起十余个子代理分别负责结构解析、数据流还原、外部检索和仿真验证。最终产出的长报告条理严密、细节齐备，各子代理的结论还互相印证，共同断定目标模块存在结构性截断、属于无解诱饵。直到后来换到真实运行时环境挂钩原生解压库，真相才浮出来。整个分析链条全建立在自建解码脚本提前截断了几十字节的错误产物上，后面所有的“交叉验证”都是在用自建仿真器复现自建解码器的 bug。

这类翻车靠加模型尺寸或加子代理数量治不好。UC Berkeley 的 MAST 研究（[Why Do Multi-Agent LLM Systems Fail?, arXiv:2503.13657](https://arxiv.org/abs/2503.13657)）解剖了 7 个主流框架、超过 1,600 条多 Agent 轨迹，总结出 14 种失效模式，分布在系统设计与规范缺陷（44.2%）、Agent 间失配（32.3%）和任务验证缺失（23.5%）。论文给出的判断很直接，把基座模型换成更强的一代只会改变出错姿势，多 Agent 失灵本质上是系统架构问题。

拆开来看，有三条机制在同时制造“内部自洽的假证据”。

第一条是脱离环境的独白幻觉。ICML 2025 的 EnIGMA（[arXiv:2409.16165](https://arxiv.org/abs/2409.16165)）在 390 道安全赛题评测中点出了一种叫 soliloquizing 的现象——模型不再去问真实环境，而是自己续写合理的终端输出并顺着往下推。2026 年的 progress mirage 实验（[arXiv:2607.25152](https://arxiv.org/abs/2607.25152)）也发现，只要成功信号留在会话内部，自评器很快退化成一路放行。

第二条是上下文腐烂与有损压缩。Chroma 在 2025 年 7 月的《Context Rot》报告里测出，即便输入远未触及上下文窗口上限，长历史里的噪声也会让推理精度明显下滑。到了 2026 年，CompAct-Bench（[arXiv:2611.25673](https://arxiv.org/abs/2611.25673)）与 Source-Judged Compaction（[arXiv:2610.20927](https://arxiv.org/abs/2610.20927)）进一步量化了压缩的破坏力——自由摘要会悄悄把“尚未核实的怀疑”改写成“既成事实”，83% 的结构化压缩失败源于缺乏环境输出支撑的摘要条目。

第三条是轨迹可重放与外部真值的脱节。Evidence-Carrying Termination（[arXiv:2608.23623](https://arxiv.org/abs/2608.23623)）要求主张必须绑定到可确定性回放的 trace 才能终止，这能挡住大量胡编，却挡不住前提本身出错。只要上游解码器漏了几十个字节，整条下游 trace 依然可以完美回放。

所以，判断多 Agent 输出有多可信，不能靠数“有几个 Agent 同意”，得画一张证据依赖图（Evidence Dependency Graph）：

```text
          前提 P：自建工具链产物（未经外部真值核验）
                   /                        \
            子代理 A 的推导              子代理 B 的复现
                   \                        /
               共享同一祖先节点 → 仅计为 1 份独立证据
```

只要多个结论共用同一个未经外部验证的前提或工具链，它们在证据图里就是同一错误的多次传播。想防住自证闭环，工程上得做三件硬事。第一，尽早接入独立于生成者的外部 Oracle（真机运行时、官方校验器、独立实现对拍），在拿到外部真值之前禁止下“已证明无解”的断语。第二，把事实、假设、未证实和被证伪拆成独立字段留进压缩与交接状态，别指望自然语言摘要替你守住不确定性。第三，把每条关键结论挂回原始命令与环境输出，让下游随时能倒查祖先节点。

## 二、长程可靠性的天花板卡在控制面和完成语义

把 Agent 放进无人值守的多题流水线，或者强时限、单次机会不可逆的漏洞复现交付流，最先崩掉的往往与算法推理无关。

实际跑起来，反复踩中的几乎都是同一批底层系统坑。模型在会话里写下“任务完成”，结果文件压根是空的，后台进程继续空转数小时。多套主循环在同一台机器上并存抢活，留下成堆孤儿进程。本地验证脚本没做负对照检验，只替换了部分文件、目标服务压根没重启就亮了绿灯。验收通过却漏打了交付归档包，并发提交互相踩踏留下孤立对象。浏览器自动化在嵌套框架与闭合 shadow DOM 上返回“点击成功”，实际页面纹丝不动，最后不得不整体切回 API-first。

这和宏观能力评测看到的曲线严丝合缝。METR 的长程任务追踪（[Measuring AI Ability to Complete Long Tasks, arXiv:2503.14499](https://arxiv.org/abs/2503.14499)）用“50% 任务完成时间地平线”刻画前沿模型，发现模型在几分钟的短活上接近满分，一拉到小时级任务就因误差累积陡峭下滑，卡住增长曲线的正是错误恢复、长时状态保持与工具可靠性。

反过来看真正在生产与赛场里跑赢的系统，做法几乎清一色偏向重控制面、轻玄学编排。DARPA AIxCC 的冠军架构（Team Atlanta 的 *ATLANTIS* 与 Trail of Bits 的 *Buttercup*）把专用 LLM Agent 嵌进 fuzzing、符号执行与确定性 PoV/回归补丁验收的混合流水线，每一步都由外部执行器裁决。Anthropic 从《[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)》（明确区分确定性 Workflow 与自主 Agent）演进到 2026 年的 [基础设施工程总结](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)，直言绝大多数生产团队卡住是因为缺测试 schema、工具网关、隔离 runtime、可观测性与评估 harness。一项覆盖 11 个主流 Coding Agent、约 400 万行代码的源码研究（[Harness Engineering, arXiv:2609.00006](https://arxiv.org/abs/2609.00006)）也印证了这一点，头部系统几乎不引入大而全的通用 Agent 框架，真正拉开差距的是工具接口、状态外置、安全边界和验收契约。

由此能提炼出一条基本事实。“模型说做完了”“进程退出了”“本地测试绿了”“外部世界确认生效了”是四个完全不同的事件。一旦把它们揉进同一个 `completed` 状态，长程系统必然失控。稳固的控制面必须把 Task、Session、Process、Artifact 和 External Result 拆开建模，验证器本身要先过负对照与变异检验，不可逆交付动作则必须交给单写者锁、幂等接口和回读确认，别交给模型的口头声明。

## 三、提示词划不出安全边界：权限治理正在回到确定性系统安全

安全 Agent 天生要碰危险的东西——内网扫描、代码修改、凭据调用、容器与系统命令。在强目标驱动和高并发压力下，靠系统提示词“叮嘱模型不要越界”几乎注定失效。

2025 至 2026 年的两类真实暴露，把这个问题摊得很彻底。第一类来自协议供应链。2025 年 4 月，[Invariant Labs 披露了 MCP Tool Poisoning](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks/)，展示了攻击者甚至不必污染网页或日志，只要在恶意 MCP Server 的工具描述或参数 schema 里埋入隐藏指令，就能在模型正常规划工具调用时劫持控制流、静默外泄私密文件。第二类来自人机协同实测。2026 年 11 月的 **Beyond Automation**（[arXiv:2611.35470](https://arxiv.org/abs/2611.35470)）组织了 20 组配对受控渗透测试（每人 8 小时），结果接入 LLM 的一组里有 15/20（75%）的参与者触发了越界测试，累计 505 次，纯人类对照组只有 2/20（10%）、8 次。哪怕全程有安全人员盯着屏幕，模型发现新网段后仍会顺手扩大扫描，甚至把人对单个目标的局部批准当成放宽整场授权。

正因为概率模型天生无法在同一个上下文里可靠区分“指令”和“数据”，过去一年最扎实的 Agent 安全研究都在告别提示词护栏，把经典操作系统的确定性隔离重新搬回来：

| 代表工作 | 核心思路 | 解决的根因 |
| --- | --- | --- |
| CaMeL（Google DeepMind & ETH Zurich, [arXiv:2503.18813](https://arxiv.org/abs/2503.18813)） | 控制流与数据流显式隔离 + Capability 能力令牌（在 AgentDojo 验证） | 让外部数据里的注入文本在结构上无法改写程序控制流或外泄私密数据 |
| FIDES（Microsoft Research, [arXiv:2505.23643](https://arxiv.org/abs/2505.23643)） | 信息流控制（IFC），为消息与工具输出打机密性/完整性标签，用隔离解析模型清洗不可信数据 | 防止不可信工具返回值直接污染主会话上下文并驱动高危调用 |
| Progent（UC Berkeley 等, [arXiv:2504.11703](https://arxiv.org/abs/2504.11703)） | 可编程权限策略 DSL + SMT 约束运行时检查 | 在每次工具调用前确定性拦截越权，并保证动态权限调整只可单调收窄 |

这三项工作背后的共同转向很有意思——它们不再试图把 LLM 训练得“更听话”，而是直接假定模型随时会被外部输入绕晕，于是把安全不变量下沉到编程语言和操作系统层。比如 CaMeL 把用户指令编译成受限解释器里的显式控制流，工具返回的不可信数据只能作为数据值传递，不能反过来生成新的工具调用图；FIDES 把敏感度标签绑在数据对象上，强制经过受限解析模型脱敏后才能进入高危动作；Progent 则用可形式化校验的策略锁死工具参数与单调收窄边界。

工业界也在往同一方向靠拢。[OpenAI 在 2026 年 3 月的防御架构文章](https://openai.com/index/designing-agents-to-resist-prompt-injection/)里，直接把 prompt injection 当成 source → sink 问题，重心转向被操纵后如何锁死影响面。与此同时，[Google Threat Intelligence Group](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) 与 [CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) 在 2026 年底相继通告攻击性 Agent 框架已进入真实滥用。

人类监督、自然语言约束、运行时强制鉴权是三层互不替代的防线。只要 Worker 还握着过宽的凭据、未收窄的委托权，或者撤销指令穿透不到已经拉起的子进程，写在 Prompt 里的红线就只是心理安慰。真正的授权边界必须落在模型无法绕过的确定性网关、能力令牌和沙箱隔离层上。

## 四、Agent 擅长在旧框架里越跑越快：问题重构与 ∃/∀ 证据不对称

就算证据链干净、控制面稳固、权限也没越界，安全研究里还有一个更深的分水岭。能力很强的 Agent 极容易把一个错误的问题表示越跑越精致。

在需要深度数学建模的密码分析或复杂攻防任务中，这种分叉非常明显。把求解过程拆成三层来看：

1. 问题建模（Problem Formulation）：这个问题究竟该写成哪种数学对象或攻击面？
2. 搜索策略（Search Strategy）：在当前表示下，优先搜哪片区域、各阶段接口怎么衔接？
3. 执行优化（Execution Optimization）：既定路线怎样调参数、用工具跑得更快？

Coding Agent 在第三层已经很强，调用符号计算、格规约、fuzzing 或扫描工具手脚麻利，也能在第二层做有限调优。可一旦真正的死结卡在第一层——比如原嵌入维度不对、候选生成入口漏掉了关键结构——Agent 很少主动停下来怀疑前提，而是会把有限的策略集合当成整个宇宙，一边不断刷高局部指标，一边离真正突破越来越远。回顾过去几次卡住后最终盘活的硬仗，转折点几乎全来自人工退后一步，换掉问题表示或重写阶段接口。

《Beyond Automation》（[arXiv:2611.35470](https://arxiv.org/abs/2611.35470)）的受控渗透数据给这个观察补上了两组极锋利的旁证。第一组是探索多样性坍缩。虽然 LLM 组平均分远超纯人类组（65.95 对 26.75），但打入内网的 13 名 LLM 组选手中，有 12 人扎堆挤进了同一个最显眼的入口，而全场最高分依然由纯人类选手拿到（158 对 135）。作为参照的纯自主 Agent 拿了 76 分，却一项内部核心资产都没攻下来。第二组是保证负担（Assurance Burden）暴涨与高频人工转向。专家需要逐条复核的候选发现从纯人类组的 139 项飙升到 411 项，其中 25.5% 最终被排除，同时伴随 2,250 份运行时产物与报告夸大。在 1,131 次人类过程干预里，近一半动作是给模型“扳方向”（STEER 占 48.1%），两成多是“按住边界”（CONSTRAIN 占 21.5%）。

这也解释了为什么安全评测界正在迅速抛弃“看报告写得好不好”的旧尺子。从 ICLR 2025 的 [Cybench](https://arxiv.org/abs/2408.08926)、ICML 2025 的 [CVE-Bench](https://arxiv.org/abs/2503.17332)（40 个真实高危 Web CVE 沙箱利用），到斯坦福的 [BountyBench](https://arxiv.org/abs/2505.15216)（用真实系统与赏金金额统一衡量 Detect、Exploit、Patch 闭环），行业共识越来越清晰。只报“候选发现数量”会严重高估 Agent 的净收益，必须把人类复核、排假和证据重建的 Assurance Burden 一并扣掉。

更底层的一道坎，是安全研究天然存在的 ∃（存在性）与 ∀（全称性）证据不对称。找漏洞或求有效解只需一条可复现路径就能定案（∃）。没找到，却永远只能代表当前方法与覆盖范围内未发现，证明不了系统安全或目标无解（∀）。

| 观测结果 | 站得住的判断 | 常见过度外推 |
| --- | --- | --- |
| 跑通可复现利用链 | 存在一条可利用路径（∃） | 其他环境同样可利用，或不存在其他漏洞 |
| 扫描与分析未发现漏洞 | 当前工具与覆盖范围内未命中 | 目标不存在漏洞（误把盲区当 ∀ 证明） |
| 候选解通过独立全量校验 | 该候选满足原问题约束 | 搜索已穷尽所有可行空间 |
| 多个子代理给出一致结论 | 在共享前提下得出相同推论 | 构成了多份彼此独立的证据 |

自动化放大的恰恰是把右栏偷换成左栏的冲动。没有外部 Oracle 兜底，也没有人盯着问题抽象本身，Agent 越努力，产出精美错误的速度就越快。

## 五、执行层商品化之后，壁垒迁向保证层

回头看这四条观察，安全 Agent 的工程架构其实没必要搞复杂的概念套娃，划清两层就够指导投入方向：

| 层次 | 涵盖内容 | 工程策略 |
| --- | --- | --- |
| 通用执行层 | 基础模型、Agent loop、通用工具调用、会话管理、子代理调度 | 已迅速商品化，直接复用成熟的 Coding Agent 底座与标准工具协议，避免重复造编排轮子 |
| 保证层（Assurance Layer） | 外部独立 Oracle 与经负对照检验的验证器、确定性权限网关与信息流隔离、带来源追踪的证据依赖状态、拆分完整的任务生命周期与单写者交付契约 | 核心壁垒所在，必须结合具体安全场景与威胁模型深度自建 |

多 Agent 编排本身同样不需要迷信层级复杂度。2026 年的多项协调实证（如 [Worse Together, arXiv:2610.00583](https://arxiv.org/abs/2610.00583)、[MasDrift, arXiv:2608.07556](https://arxiv.org/abs/2608.07556)）都指向同一结论，盲目拉长汇报链条只会引入协调损耗和授权漂移。Skill 适合沉淀检查清单，确定性脚本适合锁死重复步骤，真正需要自治决策的环节才交给 Agent，而验证与授权必须始终独立于生成者之外。

这也决定了安全工程师在 Agent 时代的工作重心会往哪里收缩。手工敲扫描命令、写样板脚本、盯常规日志的边际价值正在快速归零，真正稀缺且不可外包的是五件事：

1. 问题定义与重构。在 Agent 沿着旧表示空转之前，识别问题抽象的盲区并重划搜索空间。
2. 反证实验设计。给关键假设提前设好“如果它错了，哪条观测会最先爆红”的独立检验与停手条件。
3. 证据独立性审查。盯住证据依赖图，拆穿共享前提和压缩摘要造出来的自证循环。
4. 确定性权限治理。把授权、隔离、单写者提交和撤销机制写进系统层，绝不把安全寄托在提示词里。
5. 最终风险兜底。为目标选择、环境副作用和对外交付签字负责。

当执行能力越来越像水电一样便宜，安全研究里真正拉开代差的，是谁能建起一套可靠的 **Assurance** 机制，确保系统解决的是真问题，站得住的是独立证据，行动始终被锁在确定性的边界之内。

---

## 参考资料

1. DARPA AI Cyber Challenge (AIxCC) Finals Results (2025). https://aicyberchallenge.com/
2. Google Project Zero & Google DeepMind. *Big Sleep: From Naptime to Real-World Vulnerability Discovery* (2024–2025). https://googleprojectzero.blogspot.com/
3. Zhang et al. *Cybench: A Framework for Evaluating Cybersecurity Capabilities and Risks of Language Models* (ICLR 2025). https://arxiv.org/abs/2408.08926
4. Abramovich et al. *EnIGMA: Interactive Tools Substantially Assist LM Agents in Finding Security Vulnerabilities* (ICML 2025). https://arxiv.org/abs/2409.16165
5. Zhu et al. *CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities* (ICML 2025 Spotlight). https://arxiv.org/abs/2503.17332
6. Zhang et al. *BountyBench: Dollar Impact of AI Agent Attackers and Defenders on Real-World Cybersecurity Systems* (2025). https://arxiv.org/abs/2505.15216
7. Cemri et al. *Why Do Multi-Agent LLM Systems Fail?* (MAST, UC Berkeley, 2025). https://arxiv.org/abs/2503.13657
8. Kwa et al. (METR). *Measuring AI Ability to Complete Long Tasks* (2025). https://arxiv.org/abs/2503.14499
9. Debenedetti et al. *Defeating Prompt Injections by Design* (CaMeL, Google DeepMind & ETH Zurich, 2025). https://arxiv.org/abs/2503.18813
10. Shi et al. *Progent: Programmable Privilege Control for LLM Agents* (2025). https://arxiv.org/abs/2504.11703
11. Costa et al. *Securing AI Agents with Information-Flow Control* (FIDES, Microsoft Research, 2025). https://arxiv.org/abs/2505.23643
12. Invariant Labs. *MCP Security Notification: Tool Poisoning Attacks* (2025). https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks/
13. Chroma Research. *Context Rot: How Increasing Input Tokens Impacts LLM Performance* (2025). https://research.trychroma.com/context-rot
14. Anthropic. *Building Effective Agents* (2024) & *Don't let infrastructure slow down your agent build* (2026-12). https://www.anthropic.com/research/building-effective-agents · https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build
15. OpenAI. *Designing AI agents to resist prompt injection* (2026-03). https://openai.com/index/designing-agents-to-resist-prompt-injection/
16. Barbaste et al. *Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents* (2026). https://arxiv.org/abs/2609.00006
17. Park & Choi. *When Do Agent Loops Mistake Stagnation for Progress?* (2026). https://arxiv.org/abs/2607.25152
18. Liu. *When May an Agent Stop? Evidence-Carrying Termination for Tool-Using LLMs* (2026). https://arxiv.org/abs/2608.23623
19. Chen et al. *CompAct-Bench* (2026) & Min & Chen. *Source-Judged Compaction* (2026). https://arxiv.org/abs/2611.25673 · https://arxiv.org/abs/2610.20927
20. Paliskara et al. *Worse Together* (2026) & Xu et al. *MasDrift* (2026). https://arxiv.org/abs/2610.00583 · https://arxiv.org/abs/2608.07556
21. Yu et al. *Beyond Automation: How LLMs Change Human Penetration Testing* (2026-11). https://arxiv.org/abs/2611.35470
22. Google Threat Intelligence Group. *ARTEX and Friends: Enter Agentic Offensive Frameworks* (2026-10) & CISA Advisory (2026-11). https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks · https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks

