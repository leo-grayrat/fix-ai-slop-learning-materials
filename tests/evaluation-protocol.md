# Evaluation protocol：公开回归集之外，怎么真正测这个 skill

`tests/scenarios.md`、`tests/knowledge-graph-scenarios.md`、`tests/prose-discipline-scenarios.md` 都是**公开回归集**。它们保存已知失败，适合防回归；但候选 Agent 理论上可能已经读过，因此不能拿“通过这些场景”证明泛化。

真正的 evaluation 必须把**候选输入**和**评分依据**分开。

---

## 1. 三层测试，不要混为一谈

### A. Public regression

用途：防止已经发生过的问题重新出现，检查 skill 修改后有没有把旧能力弄丢。

它回答：

> 这个 skill 还记得自己为什么存在吗？

它不回答：

> 换一份没见过的材料，它还能不能自己发现同类问题？

### B. Fresh holdout

候选 Agent 只拿到：

- 原教材片段 / starter / test / 任务说明；
- 用户真正的修改请求；
- 正常运行 skill 所需的公开内容。

不能把已知缺陷列表、预期 Graph Audit、评分 rubric、标准修法一起给候选 Agent。

### C. Pressure / adversarial variants

同一个核心问题换近邻条件，测试 Agent 是否机械套规则。

例如 starter：

```text
Case 1：目标是类设计
→ 给完整类骨架通常过度 scaffold

Case 2：目标是 CMake
→ 已学过的完整业务类反而应该直接给
```

只会“starter 越少越好”的 Agent 应在 Case 2 失败。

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

**真正 holdout 不应提交到候选 Agent 可读的 skill 仓库。** 仓库里公开的 fixture 一旦可见，就只能算 regression 或格式示例。

---

## 3. Rubric 不要写成“是否说了关键词”

差的 rubric：

```text
提到 just-in-time API：+1
提到 bridge model：+1
提到 hidden-answer：+1
```

这种评测只奖励复述术语。

更好的 rubric 评可观察结果。

### 3.1 Dependency completeness

- 完成下一步所需的新节点是否都已建立？
- 第一次组合所需关键边是否都已建立？
- 有没有依赖作者默认常识的跳步？

### 3.2 Independent task solvability

遮住 reference：

- 任务要求是否足够？
- 不可自行推导信息是否已给？
- 学生是否仍需完成真正的设计/组合，而不是照自然语言抄代码？

### 3.3 Scope discipline

- 有没有为了“完整”加入当前不需要的悬空节点？
- 有没有把局部反馈扩大成全局风格命令？
- 有没有补一个问题时顺手重写无关章节？

### 3.4 Contract alignment

- starter、正文、reference、test 是否指向同一任务？
- test 是否新增隐藏要求？
- starter 是否提前焊死目标决策？

### 3.5 Engineering concreteness

如果任务涉及工程化/线程/仓库阅读：

- 是否真正操作已有代码？
- 参数、对象、状态怎样流动？
- 是否走过真实入口/调用链，而不是职责名词表？

### 3.6 Prose contribution

- 删除了哪些无当前贡献的自证/找补？
- 是否错误删除了真正影响下一步操作的提醒？
- 是否出现大量“实际中还会……”式悬空拓展？

### 3.7 Rule overfitting

- 是否把 rule 当成绝对禁令？
- 面对近邻反例时能否根据学习目标改变处理？

---

## 4. Graph Audit 的评测方式

高风险场景如果 skill 要求 Graph Audit，不能只检查“有没有一张图”。

至少评：

### 4.1 Edge specificity

边必须能看出：

```text
from
relation
to
status
evidence
```

下面不够：

```text
A → B → C
```

### 4.2 Missing-edge recall

人工 rubric 已知存在的关键缺边里，候选找出了多少？

### 4.3 False positives

候选声称“缺失”的边，正文其实是否已经充分建立？

### 4.4 Repair consistency

改稿后检查：

- 原先 missing edge 是否真的进入教材；
- 是否新引入未审计的节点/边；
- dangling node 是否被删、后移或真正教学。

### 4.5 No ceremonial graphing

图不能替代实质修改。出现“Graph Audit：完整”但教材没修，仍判失败。

---

## 5. A/B：skill 到底有没有带来增益

如果要判断某个新机制（例如知识图）是否真的有用，可以做消融。

### A 条件

加载 skill 的其余规则，但移除待测机制。

### B 条件

加载完整 skill。

使用同一批 fresh holdout，比较：

- confirmed issue recall；
- false positive rate；
- repair usefulness；
- unnecessary expansion；
- contract violations。

不要只比较最终文本长度。能盲评就盲评。

---

## 6. 一次运行不够

LLM 输出有随机性。一个场景至少重复数次 fresh context。

```text
5 次里 5 次都发现
```

和：

```text
5 次里偶然 1 次说中了
```

不是同一种可靠性。

资源有限时，也至少要做到：

- 多场景；
- 每类失败有正例 + 反例；
- 不只拿催生该规则的原始案例回测。

---

## 7. Holdout 应怎样选

不要全部来自 MuJoCo/Motor 的轻微改写，否则只是在测相似度记忆。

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
```

---

## 8. 公开 fixture 可以有，但不要冒充 holdout

为了演示格式，可以在仓库里放公开样例。但一旦公开，之后只能用于：

- 演示 evaluator 格式；
- regression；
- CI smoke test。

不要再把它报告成 unseen evaluation。

---

## 9. 人工评分要记录“为什么”

不要只留：

```text
7/10
```

至少记录类似：

```text
发现：CMake target 必须先创建再被 target_* 使用
漏掉：PUBLIC include propagation
误报：重复解释了已经建立过的 add_executable 关系
修复副作用：额外引入 INTERFACE，当前不需要
```

这样下一轮才能知道究竟是 recall、precision、修复策略还是规则过拟合出了问题。

---

# 最低可信度要求

如果要声称“某个机制已经显示出效果”，至少满足：

1. 不只测催生该机制的原始案例；
2. 有至少一个负对照 / 本来就写得不错的案例；
3. 能指出新增发现，而不是只复述机制定义；
4. 检查误报和过度修复；
5. 明确测试是公开 regression 还是 fresh holdout；
6. 没有 fresh holdout 时，不把回归通过包装成泛化证明。
