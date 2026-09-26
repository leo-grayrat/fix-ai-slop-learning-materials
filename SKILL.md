---
name: fixing-ai-slop-learning-materials
description: Use when reviewing or rewriting AI-generated programming learning materials that are technically plausible but hard to learn from: unexplained APIs, complete-solution dumps, hidden task requirements, answer-copy exercises, over-scaffolded starters, abrupt complexity jumps, hollow engineering advice, defensive filler, dangling topic expansions, or over-compression after feedback.
---

# Fixing AI-Slop Programming Learning Materials

## Overview

很多 AI 生成的编程学习资料并不“错”，但学生仍然学不会：它会先展示答案，再让学生反推题目；一次丢出大量新 API；把真实工程压成名词表；收到“太长”反馈后又把必要台阶一起删掉；还会夹杂大量自证、免责声明、预防性找补和“实际中还常见……”式悬空拓展。

这个 skill 修复两件事：

1. **学习依赖和任务可完成性**；
2. **正文中不服务当前学习任务的 AI 自说自话**。

核心判断：

> 学生在看不到参考答案的情况下，能否仅凭此前已经学过的知识、明确的任务要求，以及不可自行推导但已提供的外部信息，独立完成当前任务？

同时：

> 教材中的每一段，为什么现在存在？

## 先建立 K / R / E

任何改稿开始前，先写清：

1. **学习者起点 `K`**：已经会什么？不要把作者或专家默认知道的东西偷偷算进去。
2. **任务要求 `R`**：学生最终必须表现出什么行为、结构或输出？
3. **外部信息 `E`**：学生无法从语言原理自行发明的内容，例如 API 名称、函数签名、XML 标签、字段、枚举、固定输出格式、边界条件，以及这些元素之间不可自行推导的组合/放置/映射关系。

目标是：

```text
K + R + E
   ↓
学生能够独立写出正确实现 A
```

材料不能依赖：

```text
先展示 A
   ↓
学生从 A 反推 R 和 E
```

`K + R + E` 也要给学生留下当前课程真正训练的设计、组合、迁移和调试工作，避免把答案逐行翻译成自然语言。

## 用知识图检查节点和边

把局部学习材料视为有类型的有向图 `G = (V, E)`。

- **节点 `V`**：概念、语法、API、标签、任务事实、程序结构、可观察行为。
- **边 `E`**：前置依赖、包含/同级关系、调用/作用关系、状态映射、任务要求到测试 assertion 的来源关系。

AI 很容易做到节点覆盖，却漏掉边覆盖。

例如：

```text
option ✓
worldbody ✓
gravity ✓
```

这还不足以让学生知道：

```text
option ──direct-child-of──> mujoco
option ──sibling-of───────> worldbody
```

因此教学步骤最好把一个小的、连通的新子图接到已有子图上。

详细模型见 [knowledge-graph-model.md](references/knowledge-graph-model.md)。

### Graph Audit 在高风险场景中必须显式产出

下面任一情况出现时，**在改写前先产出一个可检查的局部 Graph Audit**：

- 新写或大幅重构一个章节；
- 第一次引入第三方 API、DSL、XML/JSON/YAML/CMake 等外部语法系统；
- 从玩具示例跨到更复杂系统；
- 设计或重构 starter/TODO、自动测试；
- 多个此前分开讲过的概念第一次组合；
- 用户已经指出“这里是不是默认学生知道 X”“A、B 都讲了但还是不会组合”之类隐含前置问题。

普通措辞修改、错别字、纯格式修复不强制做 Graph Audit。

Graph Audit 是**作者/审稿中间工件**，默认不要塞进学生正文。若工作环境有可保存的草稿/文件，写入那里；否则在改稿过程或回复中显式给出。关键要求是它必须真实存在、可被检查，一句“已检查知识图”不能代替工件。

固定最小格式：

```text
## Graph Audit
Scope: 审计范围
Target: 学生完成这段后必须能做什么

Known:
- 已建立的关键节点/边

New nodes:
- 本段新节点

Required edges:
| from | relation | to | status | evidence |
|---|---|---|---|---|
| ... | ... | ... | established / missing / uncertain / deferred | 章节/代码/starter/test 中的依据 |

Dangling nodes:
- 当前被提到、但不在任务路径上且未教到可用程度的节点

Bridge risk:
- 是否存在一次跨入过多新节点/新边的跳跃

Actions:
- 补 / 后移 / 删除 / 保持
```

**边表是规范产物。** Mermaid、ASCII 图等可以辅助阅读；边表负责提供关系类型、状态和证据。缺这些字段时，漂亮图仍然无法审计。

改完后再做一次简短的 reconciliation：

- 原先 `missing / uncertain` 的边是否已经处理；
- 是否有新加入的节点/边没有被审计；
- `dangling nodes` 是否删除、后移或明确保留理由；
- bridge risk 是否已经通过中间步骤消解。

---

# 工作流程

## 1. 先读任务、starter、测试，再读教材

把所有可观察要求列出来：

- 行为输出；
- 结构要求；
- 边界条件；
- 指定技术；
- 测试会区分的性质。

不要先按现有章节标题润色；章节结构本身可能就是问题。

## 2. 画依赖链和关键边

对每个章节问：

> 这里第一次要求学生理解或使用什么？它依赖哪些此前知识？

不仅列节点，还要写关键边：谁依赖谁、谁包含谁、谁作用于谁、谁映射到谁。

命中高风险条件时，把这些判断写进显式 Graph Audit。

如果下一任务一次增加多个新维度，寻找桥梁步骤。

典型桥梁：

```text
OOP:
单类
→ 封装/构造
→ 抽象接口 + 一个派生类
→ 多态
→ Robot 依赖 Motor 接口
→ 多文件
→ CMake

MuJoCo:
falling box
→ single joint
→ single joint + motor
→ 完整四足
```

“原理一样”无法替学生跨过中间规模。

## 3. 做首次出现审计 + 首次组合审计

对每个代码块、XML、配置、命令、API 第一次出现的位置检查：

- 里面有多少个尚未建立意义的新概念？
- 每个新概念为什么现在需要？
- 它是什么、怎么写、当前怎样使用？
- **它放在哪里、与已有结构怎样连接？**
- 是否混入了只为示例“看起来完整”的内容？

还要检查第一次组合多个旧概念的位置：

> A、B、C 虽然都讲过，但 `A(B(C))` 这种组合关系是否真的建立过？

“分别讲过”只能证明节点出现过，组合关系仍要单独检查。

不要用代码行数机械判断。十几行可以很平滑，三行也可能藏着关键未说明的边。

优先采用：

```text
当前问题
→ 缺少的一个概念/关系
→ 最小语法/API
→ 说明怎样接入当前结构
→ 立即使用
→ 再增加下一个概念
→ 最后组合
```

## 4. 必要 API 要给，但不要做成 API 字典

外部库定义的名字不能让学生猜。当前使用所需的这些内容必须给：

- 名称和必要签名；
- 参数；
- 返回值/关键成员；
- 必要枚举和固定格式；
- 当前调用、放置或组合关系。

引入时机跟着当前需求走。

差：

```text
20 个 API 列表
→ 每个一句“用于……”
→ 练习
```

好：

```text
需要加载模型
→ from_xml_path(path)
→ 立即加载

需要运行时状态
→ MjData(model)
→ 立即观察 qpos/qvel
```

## 5. 隐藏答案测试 + 零脑补测试

把此前第一个完整答案遮住。

然后问：

> 学生是否仍知道要做什么？所有不可自行推导的信息是否已经给出？

再禁止自己使用作者脑中的默认常识。对答案中的关键结构决定追问：

```text
为什么写这个？
为什么放这里？
为什么和它同级/嵌套？
为什么这个参数传给这个函数？
为什么这个 target 能被这里引用？
```

答案必须能指回 `K`、`R`、`E` 或此前正文。如果只能回答“通常就是这么写”，往往缺了一条边。

若信息不足：补题面、知识或组合规则。

若信息够，但刚刚完整展示过同一实现：练习只是抄写。

## 6. starter 只消除非目标负担

先明确本题真正训练的决策集合 `D`。

starter 可以完成：

- 与 `D` 无关的 include/import；
- 测试驱动代码；
- 重复 I/O；
- 环境样板；
- 已学且本题不再考的机械部分。

starter 不应预先完成 `D` 中的核心决策，也不能把本题要学生建立的关键边预先焊死。

例如当前目标是封装与构造函数，就不能把 `private` 成员、构造函数签名、验证逻辑全搭好，只留函数体 TODO。

## 7. 测试扩大覆盖面，不扩大需求集合

逐条审计 assertion：

> 一个没看测试源码的学生，能否从正文 + 任务说明知道这是要求？

测试中的每个 assertion 都应能追溯到任务要求或已建立语义；追不到，就是隐藏需求。

可以扩大：

- 输入范围；
- 边界；
- 多对象；
- 重复调用；
- 已声明的结构性质。

需要警惕：

- 未声明异常策略；
- 未声明输出精度；
- 未声明字段名；
- 未声明具体算法。

## 8. 工程内容必须真的做一次

看到这些句子要警惕：

- “合理拆分模块”；
- “考虑线程设计”；
- “关注代码结构”；
- “阅读 README，找到入口和调用链”；
- “与开源项目对比”。

如果读完以后学生仍不会实际操作，这些只是正确废话。

工程化应从学生已经跑通的代码真实演化：

```text
可工作的单文件
→ 出现具体摩擦
→ 拆声明/定义或模块
→ 编译/链接变复杂
→ 引出构建系统
```

多线程章节至少要教当前任务实际需要的写法，再谈设计原则。

开源项目阅读至少沿一个真实项目的真实文件、函数、线程或数据流走一遍。

## 9. 做“贡献审计”：这段为什么存在？

AI 教材常出现另一种垃圾：技术上正确，但不服务当前学习任务。

对可疑段落问五个问题：

1. 它是否建立当前需要的新节点？
2. 是否建立当前需要的新边？
3. 是否给出任务契约或不可推导外部信息？
4. 是否解释马上要执行、或刚执行的操作与结果？
5. 是否阻断一个高概率、会立即影响当前操作的误解？

如果五项都否，优先删除或后移。

### 五类高频失败

#### Compliance narration

把编辑阶段的质量检查写进学生正文：

> 这个文件只是把刚才认识的结构组合起来，没有新的核心标签。

这种话通常应该删。是否真的没有新结构，应由编辑阶段检查。

#### Anticipatory defense

回答没人提出的质疑：

> 不要求当前推导惯量公式。

> 文件能打开只说明格式能解析，不代表动力学正确。

只有当该误解在当前上下文中高概率出现，并会立刻影响下一步时，才主动澄清。

#### Dangling expansion

为了显得完整，点名一串现在不准备教的概念：

> mesh、capsule、sphere、碰撞、接触、弹飞……

从知识图看，这是悬空节点。默认遵循 **teach or defer**：现在需要就讲到足以使用；现在不需要就推迟。

#### Learner-state assertion

替学生宣布已经理解：

> 现在应该已经明白……

> 这样就很清楚了……

> 这段代码里的每一行都已经学过……

直接写可验证事实，或进入下一操作。

#### Contrastive self-correction

收到反馈后，为了展示自己已经纠偏，连续写：

> 这份文件不是考试答案，也不是 holdout；它保存的是公开回归。

> 桥梁不是多举一个例子，而是减少新增维度。

> 关键不是 API 数量，而是 API 是否及时出现。

优先改成正面陈述事实、条件和动作。大改结束后额外扫一遍本轮新增段落，检查“不是 X，而是 Y”“关键不是 X，而是 Y”等高密度对比句。

完整说明见 [prose-discipline.md](references/prose-discipline.md)。

## 10. 最后才做局部去啰嗦

“局部啰嗦程度”和“学习完整性”是两个维度。

可删：

- 同一结论重复；
- 每个点号、括号都重新解释；
- AI 自我说明；
- compliance narration；
- 无当前贡献的免责声明；
- 悬空扩展；
- 空洞过渡；
- 为展示“我已经纠偏”而连续出现的对比句。

不能因为用户说“太长”就直接删：

- 动机；
- 前置知识；
- 桥梁模型；
- 完整实操；
- 关键调试步骤；
- 关键组合关系；
- 从一个可工作版本演化到下一个版本的过程。

删完后重新跑前九项审计，并对强制 Graph Audit 场景做 reconciliation。

---

# 测试这个 skill 时，区分 regression 和 holdout

仓库里的 `tests/*.md` 是**公开回归材料**。它们详细记录真实失败、第一次修复和灰区，用来防止已知问题复发。候选 Agent 理论上可以读到这些内容，因此通过公开场景只能算回归结果。

判断 skill 或某个机制能否迁移到新材料时：

- 使用候选 Agent 没见过的 fresh holdout；
- 只给真实 source / starter / tests / 用户请求，不给 known issues 和 rubric；
- 至少有正例、反例和本来已经写得不错的负对照；
- 检查 recall，也检查误报、过度修复和规则机械化；
- 催生该规则的原始例子只适合回归，另找新材料测迁移。

具体协议见 [tests/evaluation-protocol.md](tests/evaluation-protocol.md)。

---

# 语义编辑规则

自然语言教学内容的删除、移动、合并、改写属于语义判断。

脚本和正则可以用于：

- 定位；
- 搜索；
- 统计；
- 链接检查；
- 已确认的机械格式修复。

模式匹配可以找潜在问题位置，最终删留仍要看上下文。看到“当然”“实际中”“这并不意味着”“不是 X，而是 Y”等高风险句式时，先审计它在当前段落里承担什么功能。

---

# 终审清单

- [ ] 学习者起点 `K` 已明确；
- [ ] 最终行为与结构要求 `R` 已明确；
- [ ] 不可推导信息 `E` 在使用前出现，包含关键组合/放置/映射关系；
- [ ] 命中高风险场景时，已真实产出显式 Graph Audit，且有可检查的边表；
- [ ] Graph Audit 的关键边带 relation、status、evidence；
- [ ] 修改后已对 Graph Audit 做 reconciliation；
- [ ] 隐藏参考答案后，练习仍可独立完成；
- [ ] 零脑补测试能给关键结构决定找到来源；
- [ ] 练习没有退化成复制上一屏；
- [ ] starter 没有替学生完成当前学习目标；
- [ ] 测试没有新增隐藏需求；
- [ ] 首次出现没有同时塞入大量未知节点；
- [ ] 首次组合所需关键边已经建立；
- [ ] 相邻任务没有无法跨越的复杂度跳跃；
- [ ] 后半程工程/调试/开源阅读有实际操作；
- [ ] 非必要概念遵循 teach-or-defer，没有大量悬空节点；
- [ ] 正文没有用自证、预防性找补、学习者状态断言冒充教学；
- [ ] 本轮新增段落没有密集使用“不是 X，而是 Y”一类纠偏展示句；
- [ ] 完整答案位于任务之后；
- [ ] 局部去冗余没有破坏上述依赖；
- [ ] starter、正文、reference、测试使用同一任务契约。

# References

- 常见结构性失败：[failure-modes.md](references/failure-modes.md)
- 自说自话、找补、悬空拓展与对比纠偏：[prose-discipline.md](references/prose-discipline.md)
- 知识图节点/边模型与强制审计工件：[knowledge-graph-model.md](references/knowledge-graph-model.md)
- 常用改写模式及灰区：[rewrite-patterns.md](references/rewrite-patterns.md)
- OOP 与 MuJoCo 完整案例：[worked-examples.md](references/worked-examples.md)
- 公开回归场景（真实失败演化）：[scenarios.md](tests/scenarios.md)
- 图模型回归：[knowledge-graph-scenarios.md](tests/knowledge-graph-scenarios.md)
- 正文纪律回归：[prose-discipline-scenarios.md](tests/prose-discipline-scenarios.md)
- fresh holdout / A-B / 评分协议：[evaluation-protocol.md](tests/evaluation-protocol.md)
