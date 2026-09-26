# fix-ai-slop-learning-materials

一个用于修正 **AI 生成的编程类垃圾学习资料** 的 skill。

这里所说的“垃圾”通常不是技术事实全错，而是材料表面完整、实际很难学习：

- 先给完整答案，再让学生反推题目；
- 练习依赖正文没声明的要求；
- 必要 API 没给，或一次给成 API 字典；
- starter/TODO 把真正需要思考的部分先做完；
- 测试偷偷定义隐藏需求；
- 从玩具例子直接跳真实系统；
- 所有名词都“讲过了”，但关键组合关系从未建立；
- 用户说“太长”以后，把必要教学台阶一起压掉；
- 工程化、多线程、开源项目阅读退化成正确废话和 checklist；
- 为了显得严谨而加入没人问的免责声明和预防性找补；
- 为了显得完整而点名大量当前不准备讲的悬空概念；
- 用“这里没有新概念”“现在应该明白了”之类作者旁白替代真正的教学或审计；
- 用正则批量做语义改稿，误删实际内容。

## 文件

- [`SKILL.md`](./SKILL.md)：每次实际改稿时应加载的核心方法；
- [`references/knowledge-graph-model.md`](./references/knowledge-graph-model.md)：把学习材料看成节点与关系边，检查首次组合、隐藏前置和复杂度跳跃；
- [`references/prose-discipline.md`](./references/prose-discipline.md)：处理 compliance narration、anticipatory defense、dangling expansion、learner-state assertion；
- [`references/failure-modes.md`](./references/failure-modes.md)：AI 常见偏移、偷懒方式和错误回调；
- [`references/rewrite-patterns.md`](./references/rewrite-patterns.md)：requirements-first、starter 遮罩、增量构造、桥梁模型、真实重构等方法；
- [`references/worked-examples.md`](./references/worked-examples.md)：OOP 与 MuJoCo 两个并列的完整转写案例；
- [`tests/scenarios.md`](./tests/scenarios.md)：从真实失败中整理出的基线与压力测试场景；
- [`tests/knowledge-graph-scenarios.md`](./tests/knowledge-graph-scenarios.md)：回归“节点讲过但关系边没讲”的隐蔽失败；
- [`tests/prose-discipline-scenarios.md`](./tests/prose-discipline-scenarios.md)：回归“正确但无当前贡献”的正文垃圾，并包含防止过删的反向测试。

## 核心判据

对于一个要求学生独立完成的程序，设：

```text
K = 学生此前已经掌握的知识
R = 当前任务明确要求
E = 无法靠推理发明的外部信息
A = 最终正确实现
```

好的材料应满足：

```text
K + R + E
   ↓
学生能够独立写出 A
```

这里的 `E` 不只包括 API 名、标签、字段和固定格式，也包括**不可自行推导的组合规则**：某个标签放在哪里、两个对象怎样连接、某个 target 为什么能被引用、某个测试为何成立。

因此还可以把材料看成一个知识图：

```text
节点：概念 / API / 语法 / 任务事实 / 行为
边：依赖 / 包含 / 放置 / 调用 / 映射 / 契约来源
```

AI 常见的问题是节点覆盖很好，边覆盖很差：`option`、`worldbody`、`gravity` 都分别解释过，却没有告诉学生 `option` 是 `<mujoco>` 的直接子元素、与 `<worldbody>` 同级。

图模型还要检查反方向的问题：**悬空节点**。一个概念如果当前不在完成下一任务的关键路径上，也不准备讲到足以使用，就不要为了“显得完整”提前点名。

因此新增一个正文贡献判据。一个段落至少应承担一种当前功能：

```text
建立需要的新节点
建立需要的新边
给出任务契约 / 外部信息
解释马上执行或刚执行的操作
阻断一个高概率且会立刻影响操作的误解
```

都不满足时，应优先删除或后移。

不能依赖：

```text
先展示 A
   ↓
学生从答案反推 R 和 E
```

同时还要保证：`K + R + E` 不是把答案逐行翻译成自然语言。学生仍应保留当前课程真正需要训练的设计、组合、迁移和调试工作。

## 两个主案例

### OOP

重点处理：

```text
任务要求
→ starter/TODO
→ 学生设计
→ 测试契约
→ 参考实现
→ 多态/对象关系
→ 多文件
→ CMake
```

核心问题是：哪些信息必须明确告诉学生，哪些决策正应该由学生完成；以及 `virtual`、派生类、`Motor&`、`override` 等节点之间的关系是否真正建立。

### MuJoCo

重点处理：

```text
XML/MJCF 增量构造
→ API just-in-time
→ falling box
→ single joint
→ actuator
→ quadruped
→ Python 多文件
→ threading
→ 真实 unitree_mujoco 调用链
```

核心问题是：怎样控制首次信息量、依赖顺序和系统规模跳跃，新标签/API 是否真正接入已有结构，以及如何避免把未来的 mesh、碰撞、调试等主题用一句话提前点名成悬空节点。

## 修改这个 skill

这类 skill 很容易退化成“循序渐进、面向初学者、不要太啰嗦”的口号，也很容易从“删废话”滑到“删掉必要澄清”。

修改时应优先增加一个能复现实际失败的测试场景，再补规则或案例：

- 学习依赖问题：[`tests/scenarios.md`](./tests/scenarios.md)
- 节点/边问题：[`tests/knowledge-graph-scenarios.md`](./tests/knowledge-graph-scenarios.md)
- 正文自说自话/悬空扩展：[`tests/prose-discipline-scenarios.md`](./tests/prose-discipline-scenarios.md)

不要只因为某条原则“听上去正确”就继续堆指导语。
