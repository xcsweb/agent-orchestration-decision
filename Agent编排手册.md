# Agent 编排手册：任务该单干，还是拆开？

> 一张可以直接照着做决定的判定表。先走 5 个「是 / 否」问题，再对号入座；每一行都写了为什么，以及别人踩过的坑。
>
> 覆盖 8 种编排方式 · 10 类任务 · 23 条证据

## 一分钟看懂

1. 这份文档解决一个问题：一个任务到底该交给一个 AI 智能体（agent，能自己调用工具、分多步干活的 AI 程序）从头做完，还是拆给多个 agent 并行。
2. 结论是：只有「拆得开、互不踩同一份文件或状态、还能自动判对错」的窄带任务值得并行，其余情况单线程更便宜也更稳。
3. 真要多开 agent 时，先管住本机资源——浏览器只开一个、重活排队、内存设硬上限——否则先崩的是你的电脑，不是模型。

## 30 秒速判

1. 能拆成互不依赖的块，而且不碰同一份文件 / 数据 → **拆开并行**。
2. 拆了会互相踩（同一份代码、同一份状态、后一步靠前一步）→ **单线程**，最多加个计划。
3. 有自动判卷老师（测试 / 编译 / 复算）→ **多写几版让它挑**；没有 → **少写几版，让人挑**。

## 目录

- 01 判别树
- 02 判定表
- 03 成本
- 04 黑名单
- 05 证据
- 06 脚手架 vs 模型
- 07 上下文与交接
- 08 规范文件
- 09 采样与验证器
- 10 多 Agent 边界
- 11 本机并发
- 12 拆穿三个说法
- 13 落地顺序

---

## 01 判别树：按顺序回答，遇到「是」就停

不懂技术也能用：每题只回答是或否，跟着箭头走。

**Q1 小到一个人几十分钟能做完，而且人看一眼就能验收？**

- 是 → 单线程，别编排（编排本身的开销大于收益）
- 否 → 继续 Q2

**Q2 能拆成几块，彼此不需要共享同一份上下文（模型一次能看到的全部信息）？**

- 否 → 单线程（或规划 / 执行分离）
- 是 → 继续 Q3

**Q3 拆开后，会不会改同一份文件 / 同一份数据 / 同一个账号？**

- 是 → 单线程，或串行流水线（别并行写）
- 否 → 继续 Q4

**Q4 有确定性检查器（测试、编译、公式复算、格式校验，能自动判对错）？**

- 是 → 多版本竞标 + 验证器（verifier，自动判卷的检查程序），或并行 + 测试筛选
- 否 → 继续 Q5

**Q5 单次产出有硬上限（视频时长、字数、上下文窗口）？**

- 是 → 流水线分阶段
- 否 → 看错了的代价：大 → 独立评审（reviewer）+ 人工审核关卡；小 → 单线程 + 抽检

**维度对应：** 并行度 → Q2；耦合度 / 写冲突 → Q3；可验证性 → Q4；上下文规模 → Q2 注（拆不动又超过窗口，用压缩记忆或按来源切块）；长度墙 → Q5；创造性 → Q4（没有检查器就转 Q5）；验收成本 → Q1 / Q5。

---

## 02 判定表：任务类别 → 推荐编排 → 为什么 → 典型失败

拿不准时，找最像的一行照做；最后一列是这类任务最常见的翻车方式。

| 任务类别 | 推荐编排 | 为什么 | 典型失败案例 |
| --- | --- | --- | --- |
| **小修小改**（单文件 bug、改文案、格式转换） | 单线程 | 规模小、验收快；加一层编排就是纯开销。单个 agent 在简单任务上已经够用。[7] | × 上 5 个 agent、花 10 倍 token，结果和一次对话差不多。 |
| **多个互不相干的 bug**（同一仓库、不同模块） | 单线程 × N 个隔离副本（worktree 独立工作副本 / 分支隔离） | 子任务独立，且有测试当验证器；关键是隔离写入，而不是让 agent 互相聊天。[2][5] | × 多个 agent 在同一分支并发改 → 合并冲突、互相覆盖。 |
| **大型重构**（跨文件改接口、迁移框架） | 单线程 + 规划 / 执行分离 | 高耦合、隐式决定多；各自独立的多个 agent 会把单个环节的错误放大 17.2 倍。[2][3] | × 两个子 agent 各自改接口 → 集成时编译不过、代码风格分裂。 |
| **广度调研**（竞品扫描、多来源核查、超长资料） | 并行调研再汇总（总调度 orchestrator + 3–5 个执行者） | 子问题独立、天然可并行；Anthropic 内部评测提升 90.2%，但 token 用量约为聊天的 15 倍。[1] | × 重复搜同一批来源、覆盖有缺口、汇总时事实互相矛盾。 |
| **可验证的批量任务**（SWE-bench 类软件修复、算法题、数据清洗） | 多版本竞标 + 确定性验证器 | 有标准答案可自动检查；简单流水线 Agentless 在 SWE-bench Lite（软件修复测试集）达 27.33%，$0.34/题。[5] | × 验证器太弱 → 选中「看起来对」的错答案；测试过拟合、为了通过测试而作弊。 |
| **有长度墙的产出**（视频、长文、长音频、超长代码） | 流水线分阶段（分段 → 生成 → 拼接 → 一致性检查） | 单次输出有硬上限；固定工序 + 阶段关卡最稳，也最容易定位问题。[7] | × 段与段之间风格 / 事实不一致，接缝崩，前段错误被后段放大。 |
| **创意写作 / 方案 / 设计**（无唯一答案、靠人判断） | 单线程 + 独立评审 | 没有自动判卷，人审是最终裁判；多写几版只扩大选择面，不负责选对。[6] | × 自动验证器选「最像」而不是「最好」；评审和作者有同一个盲区。 |
| **顺序推理 / 长链路**（解谜、排障、按步骤操作） | 单线程（+ 压缩记忆） | 下一步依赖上一步；Google / MIT 的 260 组实验里，顺序规划类任务是 −70.0%。[3] | × 拆开并行后，各自基于不同的世界状态，最后对不上。 |
| **工具多、有副作用**（部署、下单、发邮件、跨系统操作） | 单线程 + 规划 / 执行 + 人工审核关卡；必须多 agent 时，用集中式总调度 | 工具密集有协调税；各自独立会放大错误，集中协调 / 验证更稳。[3] | × 两个 agent 各发一次邮件 / 各下一次单，副作用重复。 |
| **高风险不可逆**（上线、转账、删除、对外发布） | 单线程 + 人工审核关卡（关键动作前设卡） | 错了不可逆，agent 不该有最终决定权；人审是最便宜的安全阀。 | × 人变成橡皮图章；关卡设得太晚，审批时已经无法回滚。 |

---

## 03 成本：每种编排大概要花多少

数量级估算，用来判断「值不值」，不是报价。

| 编排方式 | token（计费单位，约为字词碎片）相对单 agent | 墙钟时间（真实耗时） | 人的介入 | 什么时候值 |
| --- | --- | --- | --- | --- |
| 单线程单 agent（一个上下文，从头做到尾） | 1× | 1× | 0–1 次验收 | 小任务、高耦合、要连续记忆 |
| 规划 / 执行分离（先写计划或契约，再照着执行） | 1.2–1.5× | 1.1–1.3× | 1 次（批计划） | 顺序依赖、需要审计轨迹 |
| 总调度 + 执行者并行（主 agent 动态拆活，多个执行者并行） | ≈3–5× | 0.3–0.6× | 1 次 | 独立子任务、上下文超过窗口 |
| 并行调研再汇总（固定几个子问题分头查，最后合并） | 3–8× | 0.3–0.5× | 1 次 | 广度调研、多来源交叉验证 |
| 多版本竞标 + 验证器（生成 N 版，用测试 / 检查器选一版） | N× + 验证 | ≈1× 生成 + 验证 | 0（自动） | 有确定性标准答案 |
| 流水线分阶段（固定阶段串行，每段有验收关卡） | 1.1–2× | 1.2–2×（串行） | 每阶段 0–1 次 | 长度墙、固定工序 |
| 独立评审复核（另一个 agent 按标准挑错） | +20–50% | +0.2–0.5× | 0–1 次 | 质量敏感、评审标准明确 |
| 人工审核关卡（关键动作前必须人工点头） | ≈0 | +分钟 ~ 天 | 1 次 / 关卡 | 不可逆、高代价 |

**口径说明：** Anthropic 报告多 agent 约为聊天的 15 倍 token、单 agent 约 4 倍，换算成「相对单 agent」约 3–4 倍，这里放宽到 3–5 倍。墙钟时间按并行 / 串行估算，不含排队、重试和人等审批的时间。多版本竞标（best-of-N）的 N 每加一版，生成成本线性增加；验证器便宜时，总成本仍可能远低于多 agent。

---

## 04 黑名单：这些情况，明确不该并行

不是「效果差一点」，而是「越并行越糟」。

1. **会改同一份文件 / 数据库 / 账号。** 并发写必然冲突；最后合并、对账、回滚的成本，比省下的时间高得多。
2. **后一步依赖前一步的隐式决定。** 子 agent 看不到彼此做过的决定，最后拼不起来。顺序规划类任务实测 −70.0%。
3. **子任务边界说不清、要共享大量上下文。** 任务描述一模糊，就重复劳动或留缺口；这是多 agent 最常见的失败来源。
4. **单 agent 已经能过 45%。** 在同类任务上，单 agent 超过这个点后，加 agent 是负收益：协调成本超过还能提升的空间。
5. **工具密集、有副作用。** 协调开销叠加重复调用，可能重复下单、重复发信、重复部署。
6. **小任务、验收 5 分钟能看完。** 编排开销远大于收益；单线程做完直接给人看，最快。
7. **没有可靠验证器却想自动多版本竞标。** 覆盖率上去了，但选不对；多数投票和奖励模型常常找不到那个正确解。
8. **需要连续记忆的长对话。** 上下文一分叉，后面全对不上；压缩记忆比拆给多个 agent 更稳。

---

## 05 证据：关键数字与出处

只列能支撑上面判断的硬数字；完整链接在文末。

**两派不矛盾：** Anthropic 的 +90.2% 来自可并行的广度调研；Cognition 的警告针对编码这类高耦合、隐式决定多的任务。判据不是「谁更强」，而是「任务能不能拆、拆了会不会互相踩」。

| 结论 | 数字与出处 |
| --- | --- |
| 广度调研：多 agent 明显更强 | Anthropic 内部研究评测 **+90.2%**（Opus 4 带队 + Sonnet 4 执行，对比单个 Opus 4）。[1] |
| 但多 agent 很贵 | 多 agent 约 **15× 聊天 token**；单 agent 约 4× 聊天 token；token 用量单独解释了 BrowseComp 上 **80%** 的性能差异。[1] |
| 任务可拆才有收益 | 260 组受控配置：可分解的财务推理 **+80.8%**，顺序规划 **−70.0%**。[3] |
| 单 agent 太强时别加人 | 在同一批 260 组受控实验中，单 agent 准确率超过 **45%** 后，增加 agent 出现负收益（能力天花板）。[3] |
| 独立多 agent 会放大错误 | 轨迹级错误放大 **17.2×**；集中式协调 / 验证比各自独立更稳。[3] |
| 稳定性比「能过」更难 | τ-bench（工具调用测试集）：gpt-4o **pass^1 < 50%**，零售场景 **pass^8 < 25%**。[4] |
| 可验证任务：简单流水线很划算 | Agentless 在 SWE-bench Lite 达 **27.33%**，平均 **$0.34/题**。[5] |
| 多版本竞标的上限在验证器 | 重复采样能提升覆盖率，但多数投票和奖励模型常常找不到正确解。[6] |
| 默认架构 | 单线程线性 agent；「一个动作里藏着隐式决定」，别让子 agent 各自决定。[2] |

**两个容易混的指标：**

- **pass@k** = k 次里至少 1 次成功（覆盖率）。
- **pass^k** = k 次全部成功（稳定性）。

多版本竞标优化的是前者；生产要的是后者，所以验证器必须靠谱。

---

## 06 脚手架 vs 模型，各占多少

同一个模型，换个「壳」（脚手架，harness：包在模型外面的工具链和控制流程），成绩能差一个档；同一个壳，换个模型，也能差一个档。两者量级相当。对普通团队来说，模型只能买，脚手架可以自己改。

| 指标 | 数字 | 说明 |
| --- | --- | --- |
| 固定模型，换脚手架 | **19.4pp** | 公开 SWE-bench Verified 榜单上，最好与最差脚手架的差距。[8] |
| 固定脚手架，换 Claude 版本 | **22.8pp** | 同一套壳，只换模型版本，差距略大。[8] |
| SWE-agent（GPT-4 Turbo） | **12.5%** | SWE-bench 完整集；此前检索增强（RAG）方案只有 3.8%。差距来自「agent 与电脑的接口」，不是模型。[9] |
| NanoHarness vs mini-SWE-agent | **+7.37pp / +6.21pp** | ProgramBench 上，Qwen3.7-Max 提升 7.37pp，DeepSeek-V4-Pro 提升 6.21pp。[8] |
| Agentless | **32.0%，$0.70/题** | SWE-bench Lite；没有复杂的 agent 循环，只做定位 → 修复 → 验证。早期版本 27.33%，$0.34/题。[10] |
| 好脚手架的普遍增益 | **≈20%** | Epoch AI 的估计；与换一代模型的量级相当。[8] |

| 杠杆 | 典型收益 | 成本 | 普通团队可控吗 |
| --- | --- | --- | --- |
| 换更强模型 | 22.8pp（Claude 版本差） | API 单价 / 延迟 | 只能买，议价空间小 |
| 换更好脚手架 | 19.4pp（最好 vs 最差） | 工程时间 | 高：工具、上下文、验证流程都能自己改 |
| 加一个组件（NanoHarness） | +7.37 / +6.21pp | 轻量改造 | 高：先加最稳的结构化工具调用和针对任务的子 agent |

**结论：** 脚手架与模型等重。模型是买来的，脚手架是你能改的；投入产出比（ROI）最高的第一刀，往往不是换模型，是换壳。

---

## 07 上下文与交接

模型不是「读得越多越准」。信息在上下文里的位置、子 agent 交接的方式，都会直接改变结果。

相关信息放在不同位置时，模型答对的概率：

| 位置 | 准确率 | 说明 |
| --- | --- | --- |
| 开头 | **75.8%** | 相关信息放在最前 |
| 中间 | **53.8%** | 比「不给文档」的 56.1% 还低 |
| 结尾 | **63.2%** | 相关信息放在最后 |

这是「迷失在中间」（Lost in the Middle）的 U 型曲线；数字为 20 篇文档设置下的一组常见读数，会随模型与文档数变化。[13]

**上下文腐化（context rot）不是个别现象：** Chroma 测了 18 个模型（含 GPT-4.1、Claude 4、Gemini 2.5、Qwen3），输入越长，表现越不稳；不是「没超窗就没事」。[14]

### 子代理：干净上下文，只回传蒸馏

子代理的正确用法是「独立上下文 + 只回传结论」，不是把主线程历史整段复制过去。

| 指标 | 数字 | 说明 |
| --- | --- | --- |
| 子代理回传的量 | **1,000–2,000 token** | 官方教材给的量级：只回传蒸馏后的结论，不回传过程。[15][16] |
| 回传通道 | **1 条** | 子代理在独立上下文里跑，只有最终报告回到主线程；中间工具调用不污染主上下文。[15] |

### 交接包：八字段清单

交接包不是「摘要」，是合同。少一项，子代理就会自由发挥。

| 字段 | 写什么 |
| --- | --- |
| 目标 | 一句话：要达成什么。不要写背景故事，不要埋隐含目标。 |
| 验收标准 | 怎么判完成：测试命令、输出格式、阈值、必须通过哪些检查。 |
| 约束与非目标 | 不能改什么、不要做什么、边界在哪；明确「不做什么」比「做什么」更能防跑偏。 |
| 已做决策 | 已经定了什么、为什么。避免子代理重新发明，或做出冲突决定。 |
| 未决问题 | 还需要谁拍板、哪些可以暂时假设；不要让子代理替你猜。 |
| 产物路径 | 文件、目录、链接、分支；让接手的人能直接找到，不用再搜。 |
| 已知错误 | 试过什么、怎么失败的；避免重复踩同一个坑。 |
| 预算与停止条件 | token / 时间 / 尝试次数上限；什么情况下停下来问人，而不是继续烧。 |

**最容易被省掉的两项：**「验收标准」和「停止条件」。它们也恰恰是最容易让子代理跑飞的两项。

---

## 08 规范文件（AGENTS.md）的反直觉结论

`AGENTS.md` 是放在仓库里、专门写给 AI 看的项目约定文件。听起来「让模型自己生成」很顺手，但实测是负收益。人类手写、短、准，才有用。

| 指标 | 数字 | 说明 |
| --- | --- | --- |
| 模型生成的 AGENTS.md | **−3%** | 平均任务成功率，相对「不放任何上下文文件」。[11][12] |
| 推理成本 | **+20–23%** | 模型会做更多探索、测试和推理，钱花得更多。[11][12] |
| 人类手写 | **+4%** | 在 AGENTbench 上平均 +4%；关键是指令，不是大而全的仓库介绍。[12] |

| 做法 | 结果 | 建议 |
| --- | --- | --- |
| 让模型自动生成 | −3%，成本 +20–23% | 别直接提交；生成后逐条删，只留模型猜不到的约定。 |
| 人类手写、短、准 | +4% | 只写：非标准约定、非目标、验收命令、踩过的坑。 |
| 大而全的仓库介绍 | 无帮助，甚至干扰 | 删掉；README 已经写过的不要重复。 |

**一句话：** 人类手写、短、准。别让模型自动生成；自动生成的版本只能当草稿，不能当规范。

---

## 09 采样与验证器

多写几版确实能把「存在正确答案」的概率拉高，但能不能挑出来，取决于验证器。

| 指标 | 数字 | 说明 |
| --- | --- | --- |
| SWE-bench Lite · 单次 | **15.9%** | DeepSeek-Coder-V2-Instruct，只采样一次。[6] |
| SWE-bench Lite · 250 次 | **56.0%** | 这是覆盖率（pass@250）：250 版里至少有一版对，不是交付率。[6] |

| 条件 | 结果 | 含义 |
| --- | --- | --- |
| 单次采样 | 15.9% | 普通 agent 的单发水平。 |
| 250 次采样 | 56.0% | 覆盖率达到，但只是「至少有一版对」。 |
| 有确定性验证器 | 把覆盖率变成交付率 | 测试、编译、复算、格式校验，能把对的那版挑出来。 |
| 无验证器，多数投票 | 几百次后饱和 | 选不出那个正确解，再多也白搭。 |

**结论：** 采样放大的是「存在正确解」的概率，不是「能挑出正确解」的概率。验证器才是瓶颈；没有它，多版本竞标只是更贵的抽奖。

---

## 10 多 Agent 的真实边界

三组硬数字放在一起看，边界很清楚：收益集中在「可并行、可验证、值得烧 token」的窄带。

| 证据 | 数字 | 说明 |
| --- | --- | --- |
| Anthropic 多 agent 研究系统 | **+90.2%**，但 **~15× 聊天 token** | 广度调研的收益；同一篇明确说编码类任务可并行的部分更少。[1] |
| MAST：7 个主流多 agent 系统 | 失败率 **41%–86.7%** | 14 种失败模式；常见的是步骤重复、推理和行动对不上、不知道何时停、忽略任务说明。[17] |
| METR 任务时间跨度 | 50% 成功率约 **1–2 小时** | 早期约 1 小时，o3 约 110 分钟；人类 4 小时以上的任务，模型成功率 <10%。[18] |

**结论：** 多 agent 不是「更强」，是「用更多 token 换并行覆盖」。超出这个窄带，失败率和成本会一起上升。

---

## 11 多 Agent 并发跑，怎么不把本机拖死

并行度一上去，先崩的往往不是模型，是本机：浏览器实例互相踢、两个构建同时写同一个目录、几棵进程树一起把内存吃光。这一节只讲真跑起来时，怎么不把自己拖死。

### 调研结论：没有整机方案，只有零件

把能想到的现成方案都过了一遍：没有一个能同时管住并发和内存，能用的都只是可拼装的零件。

| 现成方案 | 能管住的部分 | 不够的地方 |
| --- | --- | --- |
| 官方 hooks（工具调用前后的拦截回调） | PreToolUse 的拒绝回调，能在工具调用前拦一刀 | 只提供「允许 / 拒绝」，没有并发控制，也没有内存控制；不能排队，也限不了资源。 |
| 现成的加锁项目 | 文件锁、进程互斥 | 绝大多数是 bash / POSIX 实现，Windows 上直接不可用。 |
| Playwright 的 `connectOverCDP` | 浏览器单实例共享，多个 agent 连同一个浏览器 | 解决「谁来开浏览器」，不控内存；页面或标签页失控时照样拖垮整机。CDP 是浏览器的调试接口。 |
| E2B / microsandbox | 把执行搬进沙箱或微虚拟机 | 换的是隔离层，本机进程争抢还在；Daytona 已归档，这条路线本身也不稳。 |

**结论：** 没有「装上就完事」的整机方案，只有三样零件：一个浏览器入口、一把文件锁、一顶内存帽。

### 为什么纯规范或纯 skill 不够

写在 AGENTS.md / CLAUDE.md 里的约定，拦不住进程：agent 可以照做，也可以不照做，异常路径更不会回去读文档。skill（教给 agent 的操作步骤）只是把步骤教给它，真正起多少进程、占多少内存，仍由执行侧决定。

拦截回调（hook）看起来是硬拦截，但有两个硬伤：只在 Claude Code 的生命周期内生效，换成脚本、CI 或别的 agent 就绕开了；而且它只能判断「要调用哪个工具」，判断不了这一次调用真实会占多少内存、开多少进程。

**结论：** 强制层必须是 agent 必然要调用的入口脚本——不管它用 bash、PowerShell 还是别的壳，起命令前都得先过这一层，才能在这里做排队、限流和兜底。

### 三个关键机制

1. **单实例浏览器 + CDP 共用。** 第一次调用时启动 Chromium 并记下调试端口，之后所有 agent 用 `connectOverCDP` 连同一个实例，各自开独立的浏览器上下文（browser context）。
2. **重活文件锁串行。** 构建、装依赖、全量测试共用一把文件锁；抢不到就排队，而不是同时改同一份 dist。
3. **内存硬帽。** 每条命令启动前设上限，后台看门狗按整棵进程树求和，超了连根杀掉，避免机器被拖进交换区（swap）。

实测结果：

| 实测场景 | 结果 |
| --- | --- |
| 两个 agent 共用浏览器 | 同一个 Chromium 实例，各自浏览器上下文隔离，登录态与缓存互不串；内存只付一份。 |
| 300MB 上限 | 超限后约 3 秒杀掉整棵进程树（含子进程），没有残留。 |
| 250MB 上限 | Node 在分配阶段直接失败退出，机器保持响应，不会滑进交换区。 |
| 两个构建同时触发 | 第二个自动等文件锁，串行执行，没有同时写同一个输出目录。 |

### 两个真实坑

**坑 01：Job Object 是唯一的内核级硬帽，但罩不住 Chromium。**

Windows 的 Job Object（进程资源限制机制）是唯一能由内核直接执行内存上限的机制；但 Chromium 的渲染进程会「脱离」（breakaway）到自己的 Job，外层的帽子覆盖不到它们——你以为限了 300MB，渲染进程还在外面吃。做法：别只靠 Job Object，用看门狗遍历进程树求和，超限整树杀。

**坑 02：工具调用一结束，常驻进程就被连根杀掉。**

很多工具在调用返回时会杀掉整棵进程树，浏览器、本地服务、持续监听（watch）进程活不过一次调用。做法：用 Windows 管理接口（WMI）的 `Win32_Process.Create` 派生启动，让进程挂到别处、跨调用存活，同时记下进程号（PID），退出时显式清理。

### 可转交的规矩

下面四条可以直接复制给别的 agent，作为它起任何命令前的约束。

```text
1. 浏览器只开一个：统一走 CDP 端口复用，禁止各自 launch；每个 agent 用独立 browser context。
2. 重活先拿锁：构建、装依赖、全量测试共用一把文件锁，拿不到就排队，不并发。
3. 所有命令戴内存帽：按整棵进程树求和计费，超过上限（如 300MB）整树杀掉，不留孤儿。
4. 常驻进程用 WMI 派生：不随工具调用结束而死；用不到的立刻按 PID 关掉。
```

**实现与踩坑记录：** 代码和实测脚本在 [xcsweb/agent-resource-guard](https://github.com/xcsweb/agent-resource-guard)（GitHub 私有仓库，需要开放访问才能查看）。[23]

---

## 12 三个被夸大的说法

这三个案例最容易被拿来说「AI 已经能独立做完整产品」，但拆开看，都是「AI 做了很大一块 + 人类收尾」。

**说法 01：「8 小时做出 3A 游戏」**

**事实：** Saltline 是单关卡浏览器第一人称射击（FPS）演示，不是商业 3A 大作。约 8 小时、4.45 亿输入 token、约 $550，之后还有约 2 小时人工打磨。国内《几猫》是它的汉化换皮：原版约 6,200 行，只改了约 100 行。[19][20]

**说法 02：「一句话生成整部电影」**

**事实：** Sora 早期演示最长约 60 秒，Sora 2 单次约 10–20 秒；Veo 3 单段 4/6/8 秒。成片仍要人类做分镜、剪辑、角色与风格一致性。[21]

**说法 03：「AI 已经能独立写论文」**

**事实：** Sakana AI Scientist-v2 的论文盲审均分 6.33（6/7/6），但作者主动撤稿；这是 workshop 论文，不是主会，AI 作者规范也还没建立。[22]

---

## 13 按 ROI 排序的落地顺序

别从「上多 agent」开始。前三层没做好，第四层只会放大噪音。

1. **先做验证器。** 测试、编译、公式复算、格式校验。它把「生成」变成「可判断」，是所有采样的前提。[6][10]
2. **再做工具接口。** 让 agent 能稳定地读文件、跑命令、看输出。SWE-agent 的 12.5% 对 RAG 的 3.8% 说明：接口本身就是能力。[9]
3. **然后做交接包与上下文卫生。** 八字段交接包、子代理只回传蒸馏摘要、按需压缩。上下文越脏，后面越贵。[13][14]
4. **最后才轮到多模型 / 多 agent。** 只有任务可并行、可验证、且价值足够高时才加。否则单线程 + 验证器更便宜也更稳。[1][17]

**顺序错了的典型症状：** 先上多 agent，再补测试，最后发现 15× token 买回来的是一堆无法验收的稿子。

---

## 来源

1. **Anthropic, How we built our multi-agent research system (2025-06-13).** 90.2% internal research eval gain; multi-agent ~15× chat tokens vs single agent ~4×; token usage explains 80% of BrowseComp variance; parallel tool calls cut research time up to 90%; notes that most coding tasks have fewer truly parallelizable parts. — https://www.anthropic.com/research/multi-agent-research-system
2. **Cognition (Walden Yan), Don't Build Multi-Agents (2025-06-12).** Two context-engineering principles: share full context; actions carry implicit decisions. Recommends a single-threaded linear agent by default; Flappy Bird decomposition failure example. — https://cognition.com/blog/dont-build-multi-agents
3. **Kim et al., Towards a Science of Scaling Agent Systems (Google Research / MIT, arXiv:2512.08296).** 260 controlled configurations, 6 benchmarks, 5 architectures: +80.8% on decomposable financial reasoning, −70.0% on sequential planning; capability ceiling above 45% single-agent accuracy; independent agents amplify trace-level errors 17.2×; centralized verification helps. — https://arxiv.org/html/2512.08296
4. **Yao et al., τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (arXiv:2406.12045, 2024).** Defines pass^k as the probability that all k independent trials succeed; gpt-4o succeeds on <50% of tasks and pass^8 <25% in retail. — https://arxiv.org/pdf/2406.12045
5. **Xia et al., Agentless: Demystifying LLM-based Software Engineering Agents (arXiv:2407.01489, 2024).** A simple localize-then-repair pipeline reaches 27.33% on SWE-bench Lite at $0.34 per issue, beating more complex agent scaffolds at the time. — https://arxiv.org/html/2407.01489v1
6. **Brown et al., Large Language Monkeys: Scaling Inference Compute with Repeated Sampling (arXiv:2407.21787, 2024).** Coverage scales log-linearly with the number of samples, but common verifiers (majority voting, reward models) often fail to identify the correct sample among mostly-wrong candidates. — https://arxiv.org/abs/2407.21787
7. **Anthropic, Building effective agents (2024-12-19).** Workflows vs agents; prompt chaining, parallelization (sectioning / voting), orchestrator-workers, evaluator-optimizer; recommends starting with the simplest solution and adding complexity only when needed. — https://www.anthropic.com/engineering/building-effective-agents
8. **Beyond the Model: Demystifying Harness Effects in Software Engineering Agents (arXiv:2609.32459).** Public SWE-bench Verified gaps: 19.4pp best-vs-worst harness under a fixed model, 22.8pp across Claude versions under a fixed harness; NanoHarness improves over mini-SWE-agent by 7.37pp (Qwen3.7-Max) and 6.21pp (DeepSeek-V4-Pro); cites Epoch AI's ~20% estimate for good harness design. — https://arxiv.org/abs/2609.32459
9. **Yang et al., SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering (arXiv:2405.15793, 2024).** SWE-agent with GPT-4 Turbo solves 12.5% of SWE-bench issues, vs 3.8% for the previous RAG approach; the gain comes from interface design, not a stronger model. — https://arxiv.org/abs/2405.15793
10. **Xia et al., Agentless: Demystifying LLM-based Software Engineering Agents (arXiv:2407.01489).** Latest version: 32.00% on SWE-bench Lite at $0.70 per issue with a simple localize-then-repair pipeline; earlier version reported 27.33% at $0.34. — https://arxiv.org/abs/2407.01489
11. **Gloaguen et al., Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? (ETH Zurich, arXiv:2602.11988).** Context files do not generally improve success while raising inference cost by over 20% on average; developer-written files outperform LLM-generated ones by 7% on average. — https://arxiv.org/abs/2602.11988
12. **InfoQ, New Research Reassesses the Value of AGENTS.md Files for AI Coding (2026-03).** LLM-generated context files reduce task success by an average of 3% and raise cost by over 20%; human-written files add about 4% on AGENTbench. — https://www.infoq.com/news/2026/03/agents-context-file-value-review/
13. **Liu et al., Lost in the Middle: How Language Models Use Long Contexts (arXiv:2307.03172, TACL 2023).** U-shaped position effect: performance is highest when relevant information is at the beginning or end, and degrades in the middle; GPT-3.5-Turbo's middle-position score falls below its 56.1% closed-book score. — https://arxiv.org/abs/2307.03172
14. **Chroma Research, Context Rot: How Increasing Input Tokens Impacts LLM Performance (2025).** Evaluated 18 models including GPT-4.1, Claude 4, Gemini 2.5 and Qwen3; all models become less reliable as input length grows, even on simple tasks. — https://research.trychroma.com/context-rot
15. **Anthropic, Using Claude Code: session management and 1M context.** Subagents get their own fresh context window and synthesize results so only the final report returns to the parent; intermediate tool calls stay inside the subagent. — https://claude.com/resources/articles/using-claude-code-session-management-and-1m-context
16. **Anthropic Claude Certified Architect – Foundations study note, Subagent Delegation, Phase Summaries and Crash Recovery.** A subagent typically returns a condensed, distilled summary of often 1,000–2,000 tokens. — https://certsafari.com/anthropic/claude-certified-architect-foundations/learn/subagent-delegation-phase-summaries-and-crash-recovery-for-codebase-exploration
17. **Cemri et al., Why Do Multi-Agent LLM Systems Fail? (MAST, NeurIPS 2025 Datasets and Benchmarks).** 1,600+ annotated traces across 7 state-of-the-art multi-agent systems; failure rates range from 41% to 86.7%; 14 failure modes in 3 categories. — https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf
18. **METR, Measuring AI Ability to Complete Long Software Tasks (2025-03-19).** Defines the 50%-task-completion time horizon; current models have near-100% success on tasks under 4 minutes but succeed <10% of the time on tasks taking humans more than ~4 hours. — https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/
19. **Saltline Game / Felix Rieseberg (Anthropic).** A single-level browser FPS demo built in about 8 hours from one prompt; roughly 445M input tokens and 2.7M output tokens, about $550 at API prices; not a commercial AAA title. — https://saltlinegame.pro/
20. **虎嗅 / CG世界, AI生成国产3A大作《几猫》，这么快就翻车了？ (2026-11-13).** 《几猫》是 Saltline 的汉化换皮；原版约 6,200 行代码，仅改动约 100 行，主要集中在中文化界面和新增项目介绍页。 — https://www.huxiu.com/article/4905282.html
21. **Veo 3 vs Sora 2 — AI Video Model Comparison (2026).** Veo 3 generates 4/6/8-second clips (extendable); Sora 2 generates about 10 seconds per generation, extendable with additional segments. — https://veoai.io/guides/veo-3-vs-sora-2
22. **Sakana AI, The AI Scientist Generates its First Peer-Reviewed Scientific Publication (2025).** One AI-generated workshop paper received an average score of 6.33 (ratings 6/7/6); the authors voluntarily withdrew it after acceptance. — https://sakana.ai/ai-scientist-first-publication/
23. **xcsweb/agent-resource-guard（GitHub）。** 本机并发的三个机制——浏览器 CDP 单实例共用、重活文件锁串行、内存硬帽——以及两个坑（Chromium breakaway 绕过 Job Object；工具调用结束连带杀进程树）的实现与实测记录。当前为私有仓库，需要向维护者申请开放访问。 — https://github.com/xcsweb/agent-resource-guard
