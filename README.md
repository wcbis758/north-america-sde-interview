# 北美SDE面试准备指南：面试考什么？刷多少题才够？New Grad 和在职跳槽怎么规划？（附通关标准与30天冲刺表）

北美SDE面试准备绕不开五件事：算法、项目与简历、OOD、System Design、Behavioral。在2026年的招聘环境下，算法能力依然是入场券，但真正决定offer的是工程思维加沟通。面试官不只看你能不能把题做出来，还看你怎么澄清问题、怎么讨论取舍。下面按“考什么→每段怎么过→各环节怎么练→时间怎么排→工具怎么配”展开，New Grad 和在职跳槽的准备差异会分开讲。

> 多数准备校招或转码的读者，瓶颈是“看到新题认不出该用哪种解法”。这类人适合先用按模式（pattern）组织的系统化刷题平台打底，再配合 mock 练表达，AlgoMonster 就是按这个思路设计的工具。套餐和价格这类信息写在文章里容易过期，直接看官网最准：👉 [查看 AlgoMonster 官网的套餐与当前价格](https://algo.monster?fpr=li69)

## 面试到底考什么：五大件和三段流程

通用流程分三段：先是 recruiter 或 hiring manager 的初步沟通，判断求职意向、身份情况和简历可信度；然后是 coding 初筛（OA 或电话面，用中等难度题快速筛人）；最后是 onsite。每一段都有明确的通关标准，逐段拆开看。

### OA：稳定 AC 比侥幸 AC 重要

通过标准有三条：中等题稳定 AC、复杂度解释得清楚、corner cases 不漏。常见挂点正好对应反面：会写但太慢、样例全过但隐藏 case 挂掉、代码可读性差到面试官不想看第二眼。

### Phone Screen：面试官在看两件事

一看你如何澄清需求，二看你如何边写边解释自己的选择。高分动作很具体：动手前先确认输入边界（输入是否有序、输入输出能不能有重复元素这类隐含假设）、先讲思路再写代码、写完主动做 dry run。

### Onsite：三轮组合

常见配置是 2-3 轮 coding、1 轮 system design（轻量或中等）、1 轮 behavioral/collaboration。2026 年有几个明显的评分变化：OA 通过后的 phone screen 更看重表达与问题澄清；onsite 里的 system design 即使 NG 也明显增多；面试官会观察你写代码时的工程意识，比如边界处理、可读性和测试习惯。每轮都追求稳定输出，别把希望押在临场状态上。

### 用 Amazon 官方口径校准标准

Amazon 官方招聘页把整个流程和标准写得很直白，适合当参照物：

- 流程四步：Job Application → Online Assessment → Interview Loop → Interview Outcome，结果在 **5 个工作日内**给出
- Loop 是四轮、每轮 55 分钟的面试
- Coding 要求写出语法正确的代码，明确写了 no pseudo code，edge cases 要自己检查、防止 bad input 混进去；官方对 SDE 工作的定义是“写出可扩展、健壮、经过充分测试的代码”，还建议提前在 Livecode 这类环境找回脱离 IDE 写代码的手感
- System design 至少一题，评估落在 Practicality、Accuracy、Efficiency、Reliability、Optimization、Scalability 六个维度上，候选人要主动提问把设计做完并验证
- Behavioral：官方原话是对话中 "a significant portion" 围绕 Leadership Principles 展开，每位面试官通常问 2-3 个行为问题，不考 brain teaser，回答用 STAR 并尽量带数据

## 算法准备：刷多少题，三种口径对三个人群

刷题量没有统一答案，不同人群的目标不一样，分开定口径：

| 人群 | 目标 | 刷题口径 |
| --- | --- | --- |
| 校招 NG / 转码 | 每类模式能稳定识别并讲清楚 | 训练重点从题目数量转向模式与表达；早期流传的 300-400 道可以当量级参考，不必追总量 |
| 在职 Senior / Staff | coding 不挂即可 | **100-150 道核心题**，覆盖 tree、graph、heap、interval、string、hashmap、DP 基础，配 45 分钟限时和英文解释 |
| 传统通用路径 | 完整体系 | 先把 easy 完整刷一遍再刷 medium，hard 考察频率低、少投入；每天 2-3 小时 |

### 模式四层框架与 90 分钟配比

2026 年 NG 的主流练法是四层递进：

1. **Pattern 层**：滑窗、双指针、图、DP、堆、并查集，先做到见题识型
2. **Template 层**：每类模式沉淀一份可复用的代码骨架
3. **Variation 层**：同一题型的变体和约束变化
4. **Communication 层**：把思路清楚讲出来

对应的 90 分钟日常配比：40 分钟新题（练模式识别）、30 分钟错题重写（脱稿）、20 分钟口述解法（像在面试一样说）。

这套框架和 AlgoMonster 的产品逻辑是同一件事：把题目按 pattern 归类，把每类模式的解题思路固化成流程图和代码模板，先解决“认出这是哪类题”，再练变体和表达。每天刷题时间紧张、又总是“看题解会、自己写废”的读者，用它替换漫无目的的题单，单位时间的收益更高：👉 [看看 AlgoMonster 怎么把题目按模式组织成训练体系](https://algo.monster?fpr=li69)

### 分类学习的四阶段 SOP

- **分类学习**：按清单过一遍知识体系——数据结构（数组、链表、栈、队列、哈希、树、图），搜索与排序（二分、DFS、BFS、快排、归并、堆排），动态规划（一维、二维、状态压缩），贪心（区间问题），高级结构（并查集、线段树、字典树）。每类的节奏是：理解原理 1 天 → 经典题 1-2 天 → 独立做 5-10 道（2-3 天）→ 复盘模板 1 天
- **强化训练**：每天 2-3 题，45 分钟限时，建错题本，同一题尝试多解并比较复杂度
- **模拟面试**：1:1 mock、录屏回看、练 Think Aloud
- **冲刺优化**：收窄到高频题，按目标公司的面试风格调整重点

## System Design：NG 也要认真准备了

老口径是 intern 一般不考、NG 全职可能考简单的、社招考察较多；2026 年的实际情况是 onsite 里即使 NG 也明显增多，按“会考轻量 SD”来准备，比赌它不考划算。

NG 版的深度目标：把一个中等系统讲清数据流、解释 2-3 个关键 trade-off、追问下能做局部扩展。高分六步：Clarify 需求与规模 → 画高层组件 → 讲关键数据模型 → 分析瓶颈与扩展点 → 解释一致性/可用性取舍 → 总结风险与下一步。

Senior/Staff 版是十步：Clarify scope → core use cases → NFRs → estimate scale → data model → 高层架构 → deep dive 关键路径 → consistency/reliability/latency/cost → failure modes → evolution plan。深度差别在于：面试官想看的是你如何做技术决策，背组件清单拿不到 signal。比如设计 notification system，先问是 transactional 还是 marketing、要不要 exactly-once、渠道有哪些、rate limit 和 compliance 怎么处理、要不要 multi-region，再动手画图。你的问题质量就是面试信号。

入门资料用免费的就够：GitHub 上的 donnemartin/system-design-primer，十几万 star，理论和案例都全。案例按短 URL、Feed 流、分布式文件存储、搜索引擎、推荐系统、在线协作编辑器这一组练。

## Behavioral：决定你是 Lean Hire 还是 Strong Hire

很多候选人把 Behavioral 当“送分题”，但它经常决定档位。NG 至少准备 6 个 STAR 故事：ownership、ambiguity、conflict、failure、collaboration、delivery under pressure。

权重问题，Amazon 官方的说法是对话中 "a significant portion" 围绕 Leadership Principles 展开、每位面试官通常问 2-3 个行为问题，没有给过百分比；有第三方面经把 Amazon 行为面的权重估到一半。稳妥的准备方式是把它当独立评分项对待：答案带 metrics 或数据，故事覆盖风险、成功、失败、成长四类经历。

Senior/Staff 的 BQ 考判断质量而不是 STAR 模板。一个 Staff-level 的 conflict 故事要包含根因、各方目标、对方的约束、你提出的对齐机制、最终 trade-off、结果和反思，只讲到“我们沟通后解决了”signal 不够。四类必备故事：Ambiguous Problem、Cross-team Influence、Technical Trade-off、Mentorship/Leadership。讲项目用 "I drove / I proposed"，别满口 "we did"。

## 简历、项目与投递漏斗

简历改写模板：`业务/工程问题 -> 你的动作 -> 技术方案 -> 量化结果`，四要素是 Context、Decision、Impact、Ownership。弱写法是 "Built a web app using React and Node.js"；强写法带具体机制和数字，比如加上 CI checks 与缓存优化、"reducing API response p95 by 34% and cutting deployment rollback incidents by 40%"。这类示例出自团队模拟环境的口径，写进简历前先想清楚每个数字面试时怎么解释。多数简历不过关不是因为项目少，而是工程结果不可见。

项目直接决定简历筛选通过率。含金量排序：真实工业项目 > 有影响力开源 > 独立开发者项目（有用户数更好，用户数就是背书）> 学校课程/教程项目。教程项目查重率极高，需要包装出自己的取舍，并且要能讲清教程通常不讲的东西：完整开发流程、技术选型怎么定的、design trade-off 与踩坑、效果和性能怎么测、团队分工和个人角色。方向上推荐 MERN 全栈、Spring Boot 微服务、Infra、Mobile 四类里挑着做，针对不同 JD 准备多份简历。专业课取舍：数据库必学（做项目要用），OS、体系结构、网络时间仓促可以先放，拿到 offer 再补。

投递要当漏斗运营：

- 每周配比：55% 精准投递（JD 高匹配）、30% 内推与 networking、15% 冲刺岗位；NG 尤其要记住岗位开放后尽早投，越早越有优势
- 盯四段转化率：投递→OA、OA→Phone、Phone→Onsite、Onsite→Offer。转化率长期偏低时，先定位瓶颈环节，别盲目加投递量
- 每周节奏：周一筛岗位定优先级，周二到周四投递加跟进加 mock，周五复盘漏斗，周末修简历补短板

## 30 天冲刺计划（NG 版，可直接照做）

| 周次 | 阶段目标 | 每日/每周动作 |
| --- | --- | --- |
| W1 打底 | 算法与简历 | 2 题（1 新题 + 1 错题重写）、优化 1 条简历 bullet、10 分钟口述 |
| W2 提速 | 表达与设计 | 1 场 45 分钟 mock coding、1 个 SD mini-topic、1 个 behavioral 故事 |
| W3 实战 | 高压模拟 | 累计至少 4 场 full loop mock，建错因库（思路错/实现错/表达错/节奏错） |
| W4 转化 | 投递与谈判 | referral 与定制投递、复盘面试反馈、offer 对比与谈判材料 |

时间充裕（2-3 个月）就用 8 周 SOP：第 1-2 周算法基础（每天 2 小时加 3 题）；第 3-4 周 SD 基础加算法强化（各 1.5 小时加 3 题）；第 5-6 周项目加模拟面试；第 7-8 周全面冲刺。总时间配比参考：算法 40%、系统设计 30%、项目 20%、行为 10%。

在职跳槽（Senior/Staff）的 30 天版本：W1 coding 恢复手感加整理项目清单；W2 练 6-8 个 SD 核心题的深度追问；W3 project deep dive、behavioral、leveling stories；W4 mock。Senior 流程本身更长（recruiter screen → coding → SD 1-2 轮 → project deep dive → HM → behavioral → skip manager → team match），第一通电话就问清是否按 Staff 评估：如果坚持 Staff 但 signal 不够，可能不是给 Senior，而是直接 fail 或 offer 不推进。时间不够按这个优先级砍：coding 不挂 → SD 至少 4 个高频题 → 2 个 project deep dive → 6 个 Staff-level 行为故事 → 和 recruiter 确认 level。

拿到 offer 后的对比也不只看 base：团队业务的重要性和成长空间、manager 风格与反馈机制、代码评审与工程文化成熟度、oncall 压力、技术栈长期价值、前 6 个月能否拿到可见成果，都在天平上。

## 工具怎么配：AlgoMonster 管算法这一段

没有单一工具能覆盖五大件，按环节配资源效率最高：

- **算法**：AlgoMonster 的定位是把题目按 pattern 组织、每类模式配解题流程图和代码模板，适合“题量不小但不成体系”的人；LeetCode 本身仍是必须的练习场，两者是配合关系。同一赛道里，Educative 的 Grokking 系列走文本课程路线，NeetCode 以免费视频讲解和题单出名，按 pattern 训练这条路线 AlgoMonster 做得最聚焦
- **System Design**：免费的 system-design-primer 够入门，进阶靠限时模拟
- **OOD**：范围小，看几道真题、总结规律就差不多
- **Mock**：pramp 免费，interviewing.io、techmockinterview（付费）、meetapro 也可以；电话面练习用 Codepad、GoogleDoc、Dollabedit 这类在线编码环境，onsite 白板则要刻意脱离 IDE 的语法检查
- **语言与基础**：Java 在北美用得最多，Python 写题更快，关键是熟练一门并记住模板和库函数；数据结构课可选 UC Berkeley CS61B 或浙大《数据结构》

关于 AlgoMonster 的价格：官网会随活动调整套餐结构和定价，这里不替你引用随时可能过期的数字。下单前在官网确认三件事：套餐是订阅还是一次性买断、有效期怎么算、退款条款怎么写。判断标准很简单：每天能挤出的刷题时间少于 2 小时、又想在 1-3 个月内出结果，花钱买一个已经按模式整理好的体系，比自己在题库里试错划算；时间充裕、享受自己整理笔记的读者，免费题库加自建模板一样能到终点。👉 [去官网确认 AlgoMonster 当前的套餐与价格](https://algo.monster?fpr=li69)

## 常见问题

### NG 面试考 System Design 吗？

考的概率在变大。旧口径是 intern 一般不考、NG 全职可能考简单的；2026 年的观察是 onsite 里即使 NG 也明显增多。按轻量 SD 的六步框架准备，比赌它不考划算。

### Hard 题要不要刷？

考察频率低，适当少投入。把 medium 做到稳定 AC、复杂度讲清、corner cases 不漏，优先级高于啃 hard。Senior 更不必追量，100-150 道核心题覆盖高频类型就够了。

### BQ 占多大比重？

Amazon 官方说对话中相当大比重围绕 Leadership Principles、每位面试官通常问 2-3 个行为问题；有第三方面经把行为面的权重估到一半。不同公司差异大，按独立评分项准备至少 6 个 STAR 故事最稳。

### 多久准备够？

1 个月能冲刺（按 30 天表走），2-3 个月更稳（8 周 SOP）。时间不够时优先保 coding 不挂，其次是 SD 高频题，再是 2 个能讲深的 project deep dive 和 6 个行为故事。

### 用 Java 还是 Python 刷题？

Java 在北美后端岗位用得最多、生态成熟，Python 写题更快。重点是熟练一门、熟悉它的模板和库函数，因为面试要写语法正确的完整代码，不收伪代码。

## 最后：按你的情况选路径

- 校招 NG / 转码、时间 1-3 个月：算法用 pattern 工具打底，SD 按六步框架练轻量题，BQ 备 6 个故事，投递按 55/30/15 运营
- 在职 Senior / Staff：刷题维持手感即可（100-150 道核心题），重心放在 SD 的 trade-off 和 project deep dive，第一通 recruiter 电话就确认 target level
- 还在选课的学生：数据库必学，其余专业课可以放到拿 offer 之后

下单前最后确认两件事：一是你现在卡住的环节是不是“识别不出模式”，是的话 AlgoMonster 对口的正是这一段；二是看清套餐是订阅还是买断、有效期和退款条款再付款。👉 [开通 AlgoMonster，把模式训练排进你的 30 天计划](https://algo.monster?fpr=li69)
