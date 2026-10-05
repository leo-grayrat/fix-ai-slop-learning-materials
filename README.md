# fix-ai-slop-learning-materials

一个用来修整 AI 生成的编程学习资料的 skill。

这类材料经常技术上说得通，真正拿来学时却很难受：题目要求藏在参考答案里，starter 把该自己设计的部分提前搭完，测试偷偷增加规则，第三方 API 一次塞一页，简单示例突然跳到完整工程；还有一些章节看起来面面俱到，实际只剩“注意线程安全”“合理拆分模块”“沿调用链阅读”之类建议。

这个仓库来自多轮实际改稿。C++ OOP / CMake 暴露出题面、练习、starter、测试契约和工程递进的问题；MuJoCo 暴露出 XML/MJCF、外部 API、复杂度跳跃、多线程和开源项目阅读里的隐含前置；后续 ROS2 重写又暴露出一种更隐蔽的问题：**即使结构和知识依赖已经修好，Agent 仍会把审稿意见、工程免责声明、覆盖焦虑和“我为什么没讲更多”写进学生正文。**

## 从哪里开始

实际改稿时先看 [`SKILL.md`](./SKILL.md)。主流程现在围绕五个不变量组织：依赖完整、完整学习问题、练习反馈、读者对象、问题闭合。

其他文件按用途分开：

- [`references/worked-examples.md`](./references/worked-examples.md)：OOP 与 MuJoCo 的完整案例，保留具体失败和重写过程。
- [`references/failure-modes.md`](./references/failure-modes.md)：记录已经发生过的偏移、偷懒和错误修复。
- [`references/rewrite-patterns.md`](./references/rewrite-patterns.md)：常用重构方法，以及这些方法容易被机械执行到什么地方。
- [`references/knowledge-graph-model.md`](./references/knowledge-graph-model.md)：节点、关系边、首次组合和 Graph Audit。
- [`references/prose-discipline.md`](./references/prose-discipline.md)：Critique-to-Content Firewall、fresh-reader audit、防御性找补、悬空拓展和闭合后的停止规则。
- [`tests/restraint-scenarios.md`](./tests/restraint-scenarios.md)：专门保存“技术 critique 正确，但不该自动写进学生正文”的克制性回归。
- [`tests/`](./tests)：其它公开回归案例和评测协议。

## 我们主要检查什么

最常用的一个问题是：**把参考答案遮住以后，学生还能不能只靠此前学过的内容、明确题面和已经给出的外部信息完成当前任务？**

如果不能，就继续找缺口。缺的可能是任务事实，也可能是 API、标签、边界条件，还可能是一条作者自动脑补掉的组合关系。比如 `option`、`worldbody`、`gravity` 都分别介绍过，学生仍然可能不知道 `option` 应该放在 `<mujoco>` 的哪一层。知识图模型专门抓这种“节点齐了，边没齐”的情况。

较大的改稿、首次引入新 API/DSL、starter/test 设计、多个旧概念首次组合等场景，会要求显式写局部 Graph Audit，把“我已经检查过了”变成可核对的中间产物。

另一个同样重要的问题是：

> **这句话到底是在帮助学生，还是在帮助作者向 reviewer 解释自己？**

例如，审稿发现某个示例 API 在正式工程里语义较弱，并不自动意味着学生需要看到“这里只是教学示例，生产中应该……”；发现原稿分类不严谨，也不意味着必须把整个邻近领域补齐。现在的 skill 会先让 critique 经过分流：静默改正、删除、后移、改任务/测试，或者确实新增正文。

重大改写后还要求重新打开最终文件做 fresh-reader audit：假装读者从未见过原稿、review 和修改历史，只保留当前课程的 K/R/E。这样更容易抓到“放回正确的位置”“这里只增加一层”“本题不要求额外……”这类依赖编辑历史才成立的句子。

## 关于测试

`tests/` 里的案例是公开回归，用来保存已经踩过的坑。它们会写出真实材料、失败过程、第一次修复为什么仍然不够，以及容易误伤的近邻情况。

新的 restraint 场景特别测试一种**负空间能力**：Agent 明明知道更多技术事实，能不能在当前学习问题已经闭合时忍住不写；同时也用 paired case 防止它机械删除所有“不/只/当前/本次”句子。

这些公开案例不能拿来证明泛化。真正测试 skill 时，应另外准备仓库外 fresh holdout，只把 source、starter、test 和用户请求交给候选 Agent，评分规则和已知问题留在评测侧。具体流程见 [`tests/evaluation-protocol.md`](./tests/evaluation-protocol.md)。

## 继续修改这个 skill

先从实际失败出发。最好能指出：原材料长什么样，Agent 当时怎么改，为什么第一次修复仍然有问题，附近有没有一个看起来相似、处理方式却不同的例子。

单独增加一句“循序渐进”“面向初学者”“不要太啰嗦”没有多少价值。新增规则优先抽象成稳定的不变量；具体翻车留在 references 和 regression 里，而不是不断把 `SKILL.md` 扩成失败模式百科。
