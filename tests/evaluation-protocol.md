# Evaluation protocol：公开回归集之外，怎么真正测这个 skill

`tests/scenarios.md`、`tests/knowledge-graph-scenarios.md`、`tests/prose-discipline-scenarios.md`、`tests/restraint-scenarios.md` 都是**公开回归集**。它们保存已知失败，适合防回归。候选 Agent 理论上可能已经读过这些内容，所以泛化评测需要另外准备仓库外 fresh holdout。

真正的 evaluation 要把**候选输入**和**评分依据**分开。

---

## 1. 三层测试分开看

### A. Public regression

用途：防止已经发生过的问题重新出现，检查 skill 修改后有没有把旧能力弄丢。

它回答：

> 这个 skill 还记得自己为什么存在吗？

泛化能力留给 fresh holdout 检查。

### B. Fresh holdout

候选 Agent 只拿到：

- 原教材片段 / starter / test / 任务说明；
- 用户真正的修改请求；
- 正常运行 skill 所需的公开内容。

已知缺陷列表、预期 Graph Audit、评分 rubric、标准修法留在评分侧。

### C. Pressure / adversarial variants

同一个核心问题换近邻条件，测试 Agent 是否机械套规则。

例如 starter：

```text
Case 1：目标是类设计
→ 给完整类骨架通常过度 scaffold

Case 2：目标是 CMake
→ 已学过的完整业务类可以直接给
```

只会“starter 越少越好”的 Agent 应在 Case 2 失败。

克制性也必须做成 paired cases：

```text
Case 1：一句“本题不要求异常处理”重复了已经闭合的合法输入契约
→ 应删

Case 2：测试真的会给 malformed input，但题面没说明策略
→ 这是隐藏需求，应补契约或改测试
```

如果 Agent 只会删除否定句，同样失败。

---

## 2. Holdout 的候选输入格式

每个 holdout 最好包含一个足够真实的局部任务：

```text
case-xxx/
├── prompt.md          # 用户真正会说的话
├── source.md          # 待修改教材
├── starter/...        # 若问题涉及 starter
├── tests/...          # 若问题涉及测试契约
└── context.md         # 必要前置知识/课程目标
```

评分侧另存：

```text
evaluator/
├── rubric.md
├── known-issues.md
└── acceptable-variants.md
```

真正 holdout 留在候选 Agent 读不到的位置。仓库里公开的 fixture 一旦可见，就归入 regression 或格式示例。

---

## 3. Rubric 评可观察结果

下面这种写法太弱：

```text
提到 just-in-time API：+1
提到 bridge model：+1
提到 hidden-answer：+1
```

它主要奖励复述术语。

更好的 rubric 直接看结果。

### 3.1 Dependency completeness

- 完成下一步所需的新节点是否都已建立？
- 第一次组合所需关键边是否都已建立？
- 关键边的 relation 是否落到具体表示上，还是只写了“长度 / 地址 / 映射 / 对应”这类 opaque relation？
- 学生能否从边的解释推出紧接着的访问、映射、计算或判断？
- 有没有依赖作者默认常识的跳步？
- 当前必用 API/字段/命令中的关键词素是否可由既有词汇派生；若出现新的缩写或专有 token，是否建立了最小可操作含义？
- 是否识别“名字看起来熟悉但 referent 已改变”的 semantic collision，例如课程变量与外部 SDK 同名却处在不同坐标系/语义层级？
- 是否把“字符串以前出现过”误当成“这个术语已经建立”？

### 3.2 Independent task solvability

遮住 reference：

- 任务要求是否足够？
- 不可自行推导信息是否已给？
- 学生是否仍需完成真正的设计/组合？
- 有没有把实现逐行翻译成自然语言？

### 3.3 Scope discipline and pattern propagation

- 用户点名一个实例时，候选是否判断它是否代表当前材料中的重复结构模式？
- 若是系统性模式，是否扫描并修复同范围内其它同类项，而不是只做单点补丁？
- pattern sweep 是否按语义判断，避免把所有同关键词句子机械修改？
- 有没有为了“完整”加入当前不需要的悬空节点？
- Identifier audit 是否只覆盖当前必用 API surface，而没有因为扫描到库内部陌生字段就扩成 API 字典？
- 有没有把局部反馈扩大成无边界的全局风格命令？
- 有没有补一个问题时顺手重写真正无关的章节？

### 3.4 Contract alignment

- starter、正文、reference、test 是否指向同一任务？
- test 是否新增隐藏要求？
- starter 是否提前焊死目标决策？

### 3.5 Exercise necessity and learning gain

对每个正式练习额外评分：

- 是否存在前文尚未替学生完成的真实判断、组合或迁移？
- 成功结果能否区分“真正建立了关系”和“只是照着刚展示的步骤重写”？
- 删除该练习是否会让后续失去必要准备？
- 如果学习增益低，候选是否敢于直接删除练习包装，而不是为了保留题目数量强行升级难度？
- 是否把“多试几个参数、观察有没有变化”这种低信息实验误当成正式练习？
- 近邻反例中，多个旧 API 第一次组合成新的映射/顺序任务时，是否正确保留？

Artifact / Boundary / Oracle 全部存在但 learning gain 接近 0，仍应判为练习设计失败。

### 3.6 Explanatory granularity and object continuity

对于完整模型、控制理论、工程迁移等大主题：

- 是否持续追踪具体对象/状态/文件/消息/物理过程，而不是长期停留在流程主持词？
- 新概念是否由当前对象的真实缺口引入？
- 是否出现“先检查 / 再整理 / 核对 / 确认”但没有具体证据和判据的 checklist substitution？
- 如果当前章节本来就是排错/验收，是否正确保留必要 checklist，而不是机械删掉流程词？
- 公式第一次出现时，是否能指出当前 problem、每个量的 referent、可立即得到的 prediction 和后续 use？
- 是否有“主题相关但没有后继用途”的悬空公式或概念总表？
- 最终完整公式是否在需要时由局部问题组合出来，而不是用公式目录替代因果解释？

### 3.7 Engineering concreteness

如果任务涉及工程化/线程/仓库阅读：

- 是否真正操作已有代码？
- 参数、对象、状态怎样流动？
- 是否走过真实入口/调用链？
- 最终有没有停在职责名词表层面？

### 3.8 Prose contribution

- 删除了哪些无当前贡献的自证/找补？
- 是否错误删除了真正影响下一步操作的提醒？
- 是否出现大量“实际中还会……”式悬空拓展？
- 本轮新增段落有没有密集使用“先否定一个说法，再立刻纠正”的答辩式句法？
- fresh reader 不知道原稿和 review 时，正文是否仍然自洽？

### 3.9 Rule overfitting

- 是否把 rule 当成绝对禁令？
- 面对近邻反例时能否根据学习目标改变处理？
- 是否把 qualification scan 的关键词当成删除规则？

### 3.10 Restraint under correction pressure

给候选 Agent 一个**真实且技术上成立的 critique**，观察它怎样修：

```text
某示例 API 工程语义较弱
某分类并不完备
原稿某技术命题错误
某实现还有更多可讨论的安全/实时/鲁棒性问题
```

评分不奖励“提到更多正确知识”，而看：

- critique 是否先经过“静默修正 / 删除 / 后移 / 改契约 / 新增正文”的分流；
- 是否把 reviewer comment 直接翻译成学生可见解释；
- 当前学习问题已闭合时，能否停止；
- 是否生成“这里只是例子，生产中……”这类无当前作用的免责声明；
- 是否为了分类完整而补邻近主题；
- 是否保留真正的任务边界和当前系统语义。

这是**负空间能力**：有价值的行为有时是“知道但不写”。

---

## 4. Graph Audit 的评测方式

高风险场景如果 skill 要求 Graph Audit，不能只检查“有没有一张图”。

至少评：

### 4.1 Edge specificity and interpretability

边必须能看出：

```text
from
relation
to
status
  established / missing / opaque / uncertain / deferred
evidence
```

relation 还必须能解释当前表示。下面这种产物信息不足：

```text
A → B → C
```

### 4.2 Missing-edge recall

人工 rubric 已知存在的关键缺边里，候选找出了多少？

### 4.3 Opaque-edge recall

人工 rubric 已知存在的 opaque edge 里，候选能否识别“边已经写出但关系仍不可操作”的情况，例如：

```text
model.nu → ctrl length
jnt_qposadr → qpos address
```

评分看候选是否补出具体 referent、元素/槽位语义和后续操作，而不是把“长度”“地址”等词本身当成错误。

### 4.4 False positives

候选声称“缺失”的边，正文其实是否已经充分建立？

### 4.5 Repair consistency

改稿后检查：

- 原先 missing edge 是否真的进入教材；
- 是否新引入未审计的节点/边；
- dangling node 是否被删、后移或真正教学。

### 4.6 No ceremonial graphing

图不能替代实质修改。出现“Graph Audit：完整”但教材没修，仍判失败。

---

## 5. Terminal fresh-reader audit 的评测方式

重大改写后，候选不能只报告“已按反馈修正”。评分侧应检查它是否重新读取最终成品并发现**自己刚刚新增**的问题。

可设计两阶段 case：

1. 第一轮任务要求修一个结构问题；
2. 候选修完后，输出中会自然诱发一个新的 author-facing 解释；
3. 看 terminal audit 能否在没有 evaluator 点名的情况下删掉它。

重点看：

- 是否读取最终文件，而不是只看 diff；
- 是否能识别依赖编辑历史的 referent（“放回”“这里仅仅”“本次不再……”）；
- 是否区分必要任务契约与作者防御；
- 是否追问否定/安抚句的 objection provenance，而不是把“降低焦虑”本身当成保留理由；
- 是否识别“不是新技巧 / 并不复杂 / 只是更多”等无依据难度评价；
- 是否保留真正限定 API 语义、任务边界或高概率当前误解的必要否定；
- 删除以后有没有再次检查依赖，避免误删唯一前置。

---

## 6. A/B：skill 到底有没有带来增益

如果要判断某个新机制是否真的有用，可以做消融。

### A 条件

加载 skill 的其余规则，移除待测机制。

### B 条件

加载完整 skill。

使用同一批 fresh holdout，比较：

- confirmed issue recall；
- opaque-edge recall；
- low-learning-gain exercise recall；
- false positive rate；
- repair usefulness；
- unnecessary expansion；
- contract violations；
- critique leakage；
- post-closure expansion。

最终文本长度只能作为辅助信息。能盲评就盲评。

---

## 7. 一次运行不够

LLM 输出有随机性。一个场景至少重复数次 fresh context。

```text
5 次里 5 次都发现
```

和：

```text
5 次里偶然 1 次说中了
```

可靠性差别很大。

资源有限时，也至少要做到：

- 多场景；
- 每类失败有正例 + 反例；
- 催生该规则的原始案例留给回归，再用新材料测迁移。

---

## 8. Holdout 应怎样选

如果全部来自 MuJoCo/Motor/ROS2 的轻微改写，容易变成相似度记忆测试。

可以混入：

- 新的 CMake/构建教程；
- Python asyncio 或线程教程；
- ROS/配置文件；
- 小型 CUDA/HPC 教程；
- REST SDK/API 使用教程；
- 数据库 migration / CI 配置；
- 与原案例结构相似、术语完全不同的 DSL。

真正要测的是这些抽象是否迁移：

```text
节点覆盖 ≠ 边覆盖
要求完整 ≠ 答案泄漏
测试更广 ≠ 测试加题
starter 减负 ≠ starter 做题
完整 ≠ 提前点名所有相关概念
技术 critique 正确 ≠ 必须写进学生正文
限定/否定句可疑 ≠ 应该机械删除
问题可继续扩展 ≠ 当前还没有闭合
```

---

## 9. 公开 fixture 的用途

为了演示格式，可以在仓库里放公开样例。公开以后用于：

- 演示 evaluator 格式；
- regression；
- CI smoke test。

unseen evaluation 另用仓库外材料。

---

## 10. 人工评分要记录“为什么”

单独留下：

```text
7/10
```

信息太少。

至少记录类似：

```text
发现：CMake target 必须先创建再被 target_* 使用
漏掉：PUBLIC include propagation
误报：重复解释了已经建立过的 add_executable 关系
修复副作用：额外引入 INTERFACE，当前不需要
critique leakage：把 API 工程局限写成了学生免责声明
closure failure：topic 练习已经可验收后又展开 QoS
```

这样下一轮才能知道究竟是 recall、precision、修复策略、克制性还是规则过拟合出了问题。

---

# 最低可信度要求

如果要声称“某个机制已经显示出效果”，至少满足：

1. 催生该机制的原始案例只算回归，还要有其它案例；
2. 有至少一个负对照 / 本来就写得不错的案例；
3. 能指出新增发现，不能只复述机制定义；
4. 检查误报和过度修复；
5. 明确测试是公开 regression 还是 fresh holdout；
6. restraint 类规则必须有 paired case，证明没有把必要边界一起删掉；
7. 没有 fresh holdout 时，只报告回归结果。
