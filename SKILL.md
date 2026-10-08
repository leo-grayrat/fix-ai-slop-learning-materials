---
name: fixing-ai-slop-learning-materials
description: Use when reviewing or rewriting AI-generated programming learning materials that are technically plausible but hard to learn from: hidden prerequisites, missing or opaque relations, answer-copy or low-learning-gain exercises, over-scaffolded starters, fragmented micro-sections, hollow engineering advice, defensive filler, coverage anxiety, dangling expansions, critique leakage, or over-compression after feedback.
---

# Fixing AI-Slop Programming Learning Materials

## Overview

AI 生成的编程教材常常“每句话都对”，但整体仍然难学：节点讲了，关系没建立；答案先出现，任务后出现；工程实践被压成职责名词；练习没有反馈闭环；收到审稿意见后，又把作者的纠错过程、免责声明和“实际工程还……”写给学生看。

这个 skill 用五个不变量约束改稿：

1. **Dependency invariant**：当前任务需要的节点和边都建立，关键边的关系本身可解释、可操作，不依赖作者脑补。
2. **Problem-boundary invariant**：主节按完整学习问题组织，不按 API 或微操作切碎。
3. **Exercise invariant**：正式练习必须训练新的判断、组合或迁移，而不只是复写刚展示的步骤；保留下来的练习再提供独立可判定反馈。
4. **Audience invariant**：学生正文只保留服务 fresh learner 当前任务的信息；审稿历史、作者自证和覆盖焦虑不泄漏。
5. **Closure invariant**：当前问题已经可完成、可验证后停止；邻近知识等到成为真实依赖再引入。

核心问题始终是：

> 学生在看不到参考答案的情况下，能否只凭此前知识、明确任务和必要外部信息，独立完成当前任务并判断结果？

---

# 先建立 K / R / E

改稿前先写清：

- **K — Known**：学习者已经会什么；
- **R — Requirement**：当前任务最终要求什么行为、结构或输出；
- **E — External information**：学生无法自行推导、必须由材料提供的信息，例如 API 名称、字段、固定格式、放置关系、映射规则、边界条件。

目标：

```text
K + R + E
   ↓
学生能够独立完成 A
```

不要让材料依赖：

```text
先展示 A
   ↓
学生从答案反推 R 和 E
```

`K + R + E` 也不能把当前真正训练的设计、组合、迁移和调试决策全部替学生做掉。

---

# 用知识图检查节点和边

把局部教材视为有类型的图 `G = (V, E)`：

- 节点：概念、API、语法、任务事实、程序结构、可观察行为；
- 边：前置依赖、包含/同级、调用/作用、状态映射、任务要求到测试 assertion 的来源关系。

AI 很容易做到“节点覆盖”，却漏掉“边覆盖”。分别介绍过 A、B、C，不代表学生已经会组合 `A(B(C))`。

还要警惕 **opaque edge**：边的两端和关系词都出现了，但关系没有落到具体表示上。例如“`model.nu` 是 `ctrl` 的长度”“某字段给出 qpos 地址”形式上都有关系，fresh learner 却仍不知道“长度”数什么、所谓“地址”能否直接作为数组下标使用。关键边不仅要存在，还要让学生能据此执行紧接着的访问、映射、计算或判断。

## 高风险场景必须产出 Graph Audit

以下情况在改写前显式产出局部审计：

- 新写或大幅重构章节；
- 第一次引入第三方 API、DSL、XML/JSON/YAML/CMake 等外部系统；
- 从玩具例子跨到复杂系统；
- 设计或重构 starter / TODO / 自动测试；
- 多个旧概念第一次组合；
- 用户已经指出隐含前置或“分别讲过但不会组合”。

最小格式：

```text
## Graph Audit
Scope:
Target:

Known:
- ...

New nodes:
- ...

Required edges:
| from | relation | to | status | evidence |
|---|---|---|---|---|
| ... | ... | ... | established / missing / opaque / uncertain / deferred | ... |

Dangling nodes:
- ...

Bridge risk:
- ...

Actions:
- 补 / 后移 / 删除 / 保持
```

Graph Audit 是作者/审稿中间工件，默认不要写进学生正文。改完后必须 reconciliation：原先 missing/opaque/uncertain 的边是否处理；是否新增未审计节点；dangling nodes 是否删除、后移或真正教学。

详见 [knowledge-graph-model.md](references/knowledge-graph-model.md)。

---

# 工作流程

## 1. 先读任务、starter、测试，再读教材

先列所有可观察要求：

- 行为输出；
- 结构要求；
- 边界条件；
- 指定技术；
- 测试会区分的性质。

不要先沿现有标题润色；标题结构本身可能就是问题。

如果有人工任务说明、原始要求或用户明确约束，它们高于 AI 原稿和编辑者自己的“补全冲动”。

## 2. 建立 Critique-to-Content Firewall

**审稿意见默认改变作者的判断，不默认生成学生正文。**

### 先做 Pattern Propagation Audit

当用户指出一个具体失败实例时，先判断它是：

- 只属于这一句/这一题的局部错误；
- 还是暴露了当前材料中可能重复出现的结构模式。

如果是后者，在**用户当前要求的材料范围内**扫描同类对象，而不是只修被点名的位置。例如：

```text
发现一道“刚讲完 API 就让学生照写一遍”的低增益练习
→ 扫描同一课程中的其它正式练习和附加小实验
→ 分别判断 learning gain
→ 只修真正同类的项
```

Pattern sweep 不是全局风格命令。不要因为一个实例就机械修改所有含“练习”“观察”“比较”的句子；同样句式可能承担真实组合、调试或验收功能。

每条 critique 先分类：

```text
静默改正事实
删除错误句
后移到真正产生需求的位置
修改任务 / starter / test
确实需要新增学生正文
```

只有最后一种才直接增加正文。

判断标准：

> 学生为了完成当前任务，是否必须知道这条信息，或者它是否会改变紧接着的操作、判断或验收？

典型反例：

```text
发现某 API 在正式工程里语义太弱
→ 不自动追加“这里只是示例，生产中应该……”

发现原稿分类不严谨
→ 不自动把整个领域剩余类型补齐

发现一句技术判断错误
→ 不自动扩成一门新的旁支课程
```

审稿意见可以使作者删、改、后移；“我知道这里还有更多复杂性”本身不是学生学习目标。

## 3. 画依赖链与关键边

对每个章节问：

> 学生当前真正想完成什么？第一次要求他理解或使用什么？它依赖什么此前知识？

不仅列节点，还要建立谁依赖谁、谁包含谁、谁作用于谁、谁映射到谁。还要检查**中间节点有没有保留和最终目标的 purpose edge**：某个 API、id、索引或对象如果只是完成当前目标的中间产物，不要把“得到它”写成一个仿佛已经闭合的学习目标，否则下一步会像凭空冒出来。

如果下一任务一次增加多个新维度，寻找桥梁步骤。例如：

```text
OOP:
单类 → 封装/构造 → 抽象接口 → 多态 → Robot 依赖 Motor → 多文件 → CMake

MuJoCo:
falling box → single joint → single joint + motor → 完整四足
```

“原理一样”不能替学生跨过中间规模。

## 4. 做首次出现审计 + 首次组合审计

对每个第一次出现的代码块、配置、命令、API 检查：

- 有多少尚未建立意义的新概念？
- 为什么现在需要？
- 它是什么、怎么写、怎样用？
- 放在哪里、怎样接到已有结构？
- 是否混入只为示例“看起来完整”的内容？
- 如果用了“长度 / 大小 / 维度 / 地址 / 索引 / 偏移 / 映射 / 对应 / shape / stride”等关系词，它具体作用于哪个对象？学生能否说清一个元素/槽位/下标代表什么，并据此完成下一步操作？

再检查第一次组合多个旧概念的位置。十几行代码可以很平滑，三行也可能藏着关键未说明关系；不要用长度替代依赖审计。

### Identifier Vocabulary Audit：代码标识符里的词也属于前置知识

外部 API、字段名、枚举、命令和路径第一次进入当前任务时，还要检查它的**词汇可派生性**。不要把“代码里已经写出来”当成学生已经认识其中的词。

对当前必须读懂的标识符，按下面几类判断：

```text
A. 已知词素可组合
   jnt + qpos + adr
   create + publisher
   → 通常不用额外开术语解释，只需把组合后的实际作用对上

B. 出现新的不可派生词素/缩写
   dof / FOC / ament / rclpy / merror
   → 第一次需要时建立最小含义，并接回当前对象或操作

C. 熟悉词形，但 referent 改变
   课程里的 q = 关节角
   外部 SDK 的 cmd.q = 转子侧位置
   → 必须显式 reconciliation，不能因为名字熟悉就标 established

D. 专有工具名、设备名、路径名
   colcon / /dev/ttyUSB0
   → 解释它在当前流程中的角色，不要求硬拆词源

E. 当前路径不需要的库内部词
   packet 内部缩写、CRC、私有结构名
   → 不因为扫描到了陌生词就展开；defer
```

关键判据：

1. **出现过 ≠ 建立过。** 前文只点名“FOC”但没有给含义和当前作用，后面第一次依赖它时仍是新词。
2. **整串第一次出现 ≠ 整串都要解释。** 如果只有一个词素是新的，只补那一个以及它和当前概念的关系。
3. **熟词比生词更可能误导。** 外部 API 若复用已有符号但改变语义层级、单位、坐标系或对象，必须显式对齐。
4. **能删就不要为了解释而扩课。** 某字段/标识符如果当前任务根本不需要，优先删除或后移，而不是为了让它“可读”新增一段术语课。
5. 教材变量名可以服务学习概念，但不能借改名掩盖真实 API 中必须读懂的新词；学生最终仍要能看懂当前必用的外部名字。
6. **词义解释不能替代概念前置。** 如果陌生词素背后其实暴露了一个尚未建立的新概念或语法（例如 `SharedPtr` 后马上使用 `msg->field`，而前文没有建立 pointer 访问），升级回 dependency / first-appearance audit：决定是补最小桥梁、换成更合适的已知接口形式，还是后移；不要只翻译缩写就宣布解决。

优先采用：

```text
当前问题
→ 明确最终要得到/操作什么
→ 缺少的一个概念/关系
→ 最小语法/API
→ 把这个中间结果立即接回最终目标
→ 再增加下一项
→ 最后组合
```

## 5. 必要 API 要给，但不要做 API 字典

外部库定义的名字不能让学生猜。当前任务需要的名称、签名、字段、枚举、固定格式、放置/组合关系必须给出；其中首次出现的不可派生词素或语义重定义也必须建立，但不要把这一条执行成逐字符 API 字典。

引入时机跟着需求走：

```text
需要加载模型
→ from_xml_path(path)
→ 立即加载

需要运行状态
→ MjData(model)
→ 立即观察 qpos/qvel
```

不要先列一页 API，再让学生自己猜哪些和当前任务有关。

## 6. 做隐藏答案测试 + 零脑补测试

遮住此前第一个完整答案，问：

> 学生是否仍知道要做什么？所有不可自行推导的信息是否已经给出？

对关键结构决定继续追问：

```text
为什么写这个？
为什么放这里？
为什么同级/嵌套？
为什么这个参数传给这里？
为什么这个 target 能被引用？
这个必用标识符里的关键词素都能从前文派生吗？有没有熟悉名字在外部 API 中换了 referent？
这句话里的“长度/地址/索引/映射”具体数或定位的是什么？
```

答案必须能指回 K、R、E 或此前正文。对于数量、索引和映射关系，还要能指回一个具体表示：哪个数组/表/对象、元素是什么、返回值怎样用于后续操作。只知道“API 文档就是这么叫”仍可能是 opaque edge。

- 信息不足：补题面、知识或组合规则；
- 信息足够但刚刚完整展示过同一实现：练习退化成抄写；
- 即使存在 Artifact / Oracle，也继续问“成功结果到底区分了什么能力”，避免把平凡现象包装成正式练习。

## 7. starter 只消除非目标负担

先明确当前练习真正训练的决策集合 `D`。

starter 可以预先处理：

- 与 `D` 无关的 include/import；
- 测试驱动和重复 I/O；
- 环境样板；
- 已学且本题不再考的机械部分。

starter 不应预先完成 `D` 中的核心决策，也不能把本题要建立的关键边焊死。

## 8. 测试扩大覆盖面，不扩大需求集合

逐条审计 assertion：

> 一个没看测试源码的学生，能否从正文 + 任务知道这是要求？

每个 assertion 都要能追溯到任务要求或已建立语义。

可以扩大输入范围、边界、多对象、重复调用；不要偷偷新增异常策略、输出精度、字段名或具体算法。

## 9. 工程内容必须真的做一次

警惕只写：

- 合理拆分模块；
- 考虑线程设计；
- 关注代码结构；
- 阅读 README 找调用链；
- 与开源项目对比。

工程化应从已经能工作的代码真实演化：

```text
可工作版本
→ 出现具体摩擦
→ 做具体结构变化
→ 产生新的构建/运行问题
→ 引出解决工具
```

多线程要教当前任务实际需要的写法；仓库阅读要沿真实入口、函数、线程或数据流走一遍。

## 10. Section Boundary Audit：主节按完整问题划分

一个主节应连续解决一个可以暂时闭合的学习问题。

逐个二级标题问：

- 这一节解决了什么完整问题？
- 如果只能回答“介绍一个 API”或“做下一步操作”，是否只是路标？
- 相邻两节是否属于同一因果链？
- 去掉标题后逻辑是否更连续？
- 一节结束时是否得到可暂时停下的认识或成果？

优先合并机械碎节；长节仍可用三级标题导航，不要回调成无结构长墙。

详见 [section-exercise-design.md](references/section-exercise-design.md)。

## 11. Exercise Necessity + Contract Audit：先判断值不值得出题

正式练习先做：

```text
Decision: 学生要做出什么前文尚未替他完成的判断？
Combination: 第一次组合了哪些已建立的节点/边？
Discrimination: 成功能区分“理解”与“照着刚才重写”吗？
Dependency: 删除这道题会不会让后续失去必要准备？
```

如果没有新的判断/组合，成功只能证明“照着写了”，而删除又不影响后续，优先把操作留在正文教学过程里并删除练习包装。不要因为“每讲一个知识点都应该有题”而维持低增益题目，也不要自动升级成与当前学习问题无关的复杂任务。

通过 Necessity / Learning Gain Audit 后，再写清：

```text
Artifact: 学生最终做出什么？
Boundary: 哪些要求给定，哪些实现决策留给学生？
Oracle: 不看参考答案，怎样独立知道结果是否正确？
```

可机械判定的核心性质优先机械判定：

```text
纯函数 / 映射 / 状态机 → 单元测试
编译性质 / 固定输出 → 编译检查或输出比较
仿真动态行为 → 无界面固定步数性质检查
视觉 / 实物 / 开放设计 / 解释质量 → 明确 rubric 的人工验收
```

评测告诉学生“是否满足契约”，不要逐步泄漏“应该怎么写”。自动测试仍受第 8 步约束。

## 12. Audience / Rhetorical Function Audit：这句话到底服务谁？

对可疑段落先判断功能，而不是看句式。

### 应保留的常见功能

- 建立当前需要的新节点或新边；
- 给出任务契约或不可推导外部信息；
- 说明当前代码/系统的真实运行语义；
- 解释马上执行或刚执行的操作与结果；
- 阻断高概率且会立刻影响当前操作的误解；
- 给出下一步真正依赖的必要桥梁。

### 应删除或后移的常见功能

- 向 reviewer 证明“我知道这里更复杂”；
- 解释作者为什么没有继续讲更多；
- 展示“我已经记住上一轮批评”；
- 为示例预先写生产/工程免责声明；
- 为了分类或领域“完整”而补当前不用的邻近概念；
- 替学生宣布“已经理解/已经跑通”。

### Phantom-objection / Reassurance Audit：这句澄清在回答谁？

AI 很容易先替读者制造一个心理状态，再主动安抚：

```text
这不是新的特殊技巧……
不用担心……
这里并不复杂……
不需要猜……
其实很简单……
完整模型只是多了……
```

这些句子的问题不在否定词，而在**被否定/被安抚的命题有没有来源**。逐句问：

1. 这句话具体在反驳什么命题，或安抚什么担忧？
2. 这个命题来自哪里：前文刚建立的易混关系、当前任务要求、第一次使用时的高概率错误，还是作者自己想象的读者心理？
3. 删掉安抚/难度评价后，当前操作、判断、系统语义会损失什么？
4. 如果后半句有真实信息，能否直接陈述那个事实，而不先制造一个错误候选？

可保留的来源包括：

- 两个当前 API 很容易被混淆，且混淆会立刻写错；
- 当前代码表面上自然诱导一个错误推论；
- 题目边界确实需要明确“不要求做什么”；
- 当前运行现象需要排除一个直接竞争解释。

没有这些来源时，默认删掉 reassurance，或只保留直接技术事实。

尤其警惕**无依据的难度判断**：

```text
不是新技巧 / 并不复杂 / 很简单 / 只是多了几个……
```

作者不能替 fresh learner 判定“这应该不难”。如果真正要表达的是结构复用，就直接写复用的哪条关系；如果没有新信息，整句删除。

### Fresh-reader test

强制假设读者**从未见过**：

- 原 AI 稿；
- 审稿意见；
- 作者修改过程；
- 这一轮为什么要修。

只允许读者拥有 K、R、E 和当前成品。然后问：

> 如果没有编辑历史，这句话还自然存在吗？它的 referent 仍然成立吗？

“放回正确的位置”“这里只增加一层”“本题不要求额外……”这类句子常在这里暴露：它们依赖作者脑中的 review context，而不是学生任务。

### Qualification scan 只负责定位

大改后可以搜索这些高风险信号：

```text
不 / 只 / 当前 / 本次 / 以后 / 实际 / 工程 / 生产
严格来说 / 并不 / 并非 / 避免 / 需要注意 / 过渡
不是 X 而是 Y / 关键不是 X 而是 Y / 不是新技巧 / 不需要猜 / 不用担心 / 并不复杂 / 很简单
```

**这些不是禁词。** 搜索只负责提高 recall，最终按功能分类：

| 功能 | 处理 |
|---|---|
| 当前任务条件 | 保留 |
| 当前代码/系统真实行为 | 保留 |
| 必要前置或学习顺序 | 保留 |
| 回答不存在的质疑 | 删除 |
| 虚构读者困惑/焦虑后再安抚 | 删除，或改成直接事实 |
| 无依据评价“简单/不难/不是新技巧” | 删除；若有结构复用事实则直接陈述 |
| 解释作者为什么没讲更多 | 删除 |
| 未来工程免责声明 | 删除或后移 |
| 审稿历史/修改痕迹 | 删除 |

完整说明见 [prose-discipline.md](references/prose-discipline.md)。

## 13. Closure / Stop Rule：问题闭合以后停止扩张

一个学习问题满足以下三项后，视为当前闭合：

```text
学生知道要做什么
+
拥有完成它需要的信息
+
拥有可靠的验收信号
```

此后任何新增知识都必须回答：

> 它是不是下一步任务的直接前置，或者会立刻改变当前操作/判断？

如果不是：删除或后移。

这条规则专门抵抗 coverage anxiety：完整不是“相关的都提到”，而是当前任务的知识闭包足够。

## 14. Terminal Fresh-reader Audit：改完后重新打开成品

重大改写完成后，**不要只看 diff 或依赖刚才的修改意图判断质量**。

重新读取实际输出文件，以 fresh reader 身份做最后一遍：

1. 忘掉原稿、review、修改理由，只保留 K/R/E；
2. 逐个主节确认学习问题边界和闭合点；
3. 对本轮新增/重写段落做 Audience Audit；
4. 做 Qualification scan，逐句分类，不做关键词全删；
5. 检查闭合点之后是否又长出旁支；
6. 重新做 Graph reconciliation；
7. 核对正文、starter、reference、test 是否仍是同一契约。

如果环境允许，优先让没有参与生成的 reviewer / fresh-context agent 做这一步；价值来自**不知道作者为什么这么写**，而不是来自它“更聪明”。

终审发现问题后修正，再重新打开最终文本确认，不要用“我刚刚已经改了”代替复读。

---

# 语义编辑规则

自然语言教材的删除、移动、合并、改写属于语义判断。

脚本和正则可以用于定位、搜索、统计、链接检查和已确认的机械格式修复；模式匹配不能决定删留。

不要因为用户说“太长”就直接删掉动机、前置、桥梁、完整实操、关键调试、关键组合关系。局部去冗余后要重新检查依赖和练习契约。

---

# 测试这个 skill

仓库中的 `tests/*.md` 是公开 regression。通过它们只说明已知失败没有复发。

真正评估迁移能力时使用 fresh holdout，并区分：

- 正例：确实缺信息/缺关系，需要补；
- 反例：技术上还能扩展，但当前已经闭合，应忍住不加；
- 近邻对照：同一句式在任务契约里必须保留，在作者自辩里必须删除；
- 本来已经写得不错的负对照：防止过度修复；
- 练习近邻对照：同样“API 都学过”，机械复写应删，第一次真实组合应保留。

尤其要测 **restraint under correction pressure**：给 Agent 一个真实技术 critique，看它能否选择静默修正、删除或后移，而不是自动把 critique 翻译成学生正文。

公开的克制性回归见 [restraint-scenarios.md](tests/restraint-scenarios.md)。完整评测协议见 [evaluation-protocol.md](tests/evaluation-protocol.md)。

---

# 终审清单

- [ ] K / R / E 已明确；
- [ ] 人工任务和用户要求高于 AI 原稿的自设目标；
- [ ] 用户点名一个实例后，已判断是否需要在当前材料范围内做同类 pattern sweep，而不是只修单点或无限泛化；
- [ ] 高风险场景真实产出 Graph Audit，关键边有 relation / status / evidence；
- [ ] Graph Audit 修改后完成 reconciliation；
- [ ] 首次出现与首次组合的关键边已经建立；
- [ ] 关键边没有停在“长度 / 地址 / 映射 / 对应”等 opaque relation；数量、下标、槽位等都能落到具体对象和后续操作；
- [ ] 当前必用 API/字段/命令已做 Identifier Vocabulary Audit：不可派生新词素已建立，同名异义已对齐，无关内部 token 未被扩写；
- [ ] 隐藏答案后任务仍可独立完成；
- [ ] starter 没有替学生完成当前决策；
- [ ] 测试没有新增隐藏需求；
- [ ] 主节按完整学习问题划分，没有微操作标题化；
- [ ] 每个正式练习先通过 Necessity / Learning Gain Audit，不是“讲一点就出一道题”；
- [ ] 正式练习有 Artifact / Boundary / Oracle；
- [ ] 练习的成功结果能区分新的判断/组合能力，而不只证明学生照着示例操作；
- [ ] 可机械判定的核心性质优先有机械反馈；
- [ ] 工程内容实际操作过，不停在职责口号；
- [ ] 每条 critique 先过 Critique-to-Content Firewall，没有默认变成新增正文；
- [ ] 正文中的限定/否定句已按功能分类，没有机械关键词删改；
- [ ] 没有把 review context、修改历史或作者自证泄漏给 fresh reader；
- [ ] 当前学习问题闭合后，没有继续因“完整性”扩展无直接依赖的邻近主题；
- [ ] 已重新打开实际成品完成 Terminal Fresh-reader Audit；
- [ ] terminal audit 后的修正再次复读确认；
- [ ] 正文、starter、reference、test 使用同一任务契约。

# References

- 常见结构性失败：[failure-modes.md](references/failure-modes.md)
- 章节边界、练习产物与反馈闭环：[section-exercise-design.md](references/section-exercise-design.md)
- 自说自话、找补、悬空拓展与 fresh-reader 审计：[prose-discipline.md](references/prose-discipline.md)
- 知识图节点/边模型与强制审计工件：[knowledge-graph-model.md](references/knowledge-graph-model.md)
- 常用改写模式及灰区：[rewrite-patterns.md](references/rewrite-patterns.md)
- OOP 与 MuJoCo 完整案例：[worked-examples.md](references/worked-examples.md)
- 公开回归场景：[scenarios.md](tests/scenarios.md)
- 章节边界与练习反馈回归：[section-exercise-scenarios.md](tests/section-exercise-scenarios.md)
- 图模型回归：[knowledge-graph-scenarios.md](tests/knowledge-graph-scenarios.md)
- 正文纪律回归：[prose-discipline-scenarios.md](tests/prose-discipline-scenarios.md)
- 克制性/审稿压力回归：[restraint-scenarios.md](tests/restraint-scenarios.md)
- fresh holdout / A-B / 评分协议：[evaluation-protocol.md](tests/evaluation-protocol.md)
