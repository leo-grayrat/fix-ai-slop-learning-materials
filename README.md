# fix-ai-slop-learning-materials

一个用来修整 AI 生成的编程学习资料的 skill。

这类材料经常技术上说得通，真正拿来学时却很难受：题目要求藏在参考答案里，starter 把该自己设计的部分提前搭完，测试偷偷增加规则，第三方 API 一次塞一页，简单示例突然跳到完整工程；还有一些章节看起来面面俱到，实际只剩“注意线程安全”“合理拆分模块”“沿调用链阅读”之类建议。

这个仓库来自两轮实际改稿。一轮是 C++ OOP / CMake 培训，暴露出题面、练习、starter、测试契约和工程递进的问题；另一轮是 MuJoCo 培训，暴露出 XML/MJCF、外部 API、复杂度跳跃、多线程和开源项目阅读里的大量隐含前置。后续发现的问题也继续收进这里，例如“概念都讲过了，但它们怎么组合从来没讲”，以及教材里常见的自证、预防性找补和悬空拓展。

## 从哪里开始

实际改稿时先看 [`SKILL.md`](./SKILL.md)。它给出完整工作流程，包括任务契约、首次出现与首次组合、starter/test 审计、Graph Audit、工程内容和正文去噪。

其他文件按用途分开：

- [`references/worked-examples.md`](./references/worked-examples.md)：OOP 与 MuJoCo 的完整案例，保留了具体失败和重写过程。
- [`references/failure-modes.md`](./references/failure-modes.md)：记录已经发生过的偏移、偷懒和错误修复。
- [`references/rewrite-patterns.md`](./references/rewrite-patterns.md)：常用重构方法，以及这些方法容易被机械执行到什么地方。
- [`references/knowledge-graph-model.md`](./references/knowledge-graph-model.md)：节点、关系边、首次组合和 Graph Audit。
- [`references/prose-discipline.md`](./references/prose-discipline.md)：处理自说自话、过度防御、悬空概念和替学生宣布“已经理解”等问题。
- [`tests/`](./tests)：公开回归案例和评测协议。

## 我们主要检查什么

最常用的一个问题很简单：**把参考答案遮住以后，学生还能不能只靠此前学过的内容、明确题面和已经给出的外部信息完成当前任务？**

如果不能，就继续找缺口。缺的可能是任务事实，也可能是 API、标签、边界条件，还可能是一条作者自动脑补掉的组合关系。比如 `option`、`worldbody`、`gravity` 都分别介绍过，学生仍然可能不知道 `option` 应该放在 `<mujoco>` 的哪一层。知识图模型专门用来抓这种“节点齐了，边没齐”的情况。

较大的改稿、首次引入新 API/DSL、starter/test 设计、多个旧概念首次组合等场景，会要求显式写一个局部 Graph Audit。这样能把“我已经检查过了”变成可核对的中间产物。具体格式和适用范围都在 [`references/knowledge-graph-model.md`](./references/knowledge-graph-model.md) 里。

另一个检查方向是正文里那些技术上没错、却没有当前用途的内容。例如：

> 这个文件只是把刚才已经认识的结构组合起来，没有新的核心标签。

或者在只需要 falling box 的地方顺手提一串 mesh、capsule、惯量、碰撞调试。前者主要是在向审稿人自证，后者会给初学者制造一堆悬空概念。相关案例放在 [`references/prose-discipline.md`](./references/prose-discipline.md) 和对应回归测试里。

## 关于测试

`tests/` 里的案例是公开回归，用来保存已经踩过的坑。它们会写出真实材料、失败过程、第一次修复为什么仍然不够，以及容易误伤的近邻情况。

这些公开案例不能拿来证明泛化。真正测试 skill 时，应另外准备仓库外的 fresh holdout，只把 source、starter、test 和用户请求交给候选 Agent，评分规则和已知问题留在评测侧。具体流程见 [`tests/evaluation-protocol.md`](./tests/evaluation-protocol.md)。

## 继续修改这个 skill

先从实际失败出发。最好能指出：原材料长什么样，Agent 当时怎么改，为什么第一次修复仍然有问题，附近有没有一个看起来相似、处理方式却不同的例子。

单独增加一句“循序渐进”“面向初学者”“不要太啰嗦”没有多少价值。仓库里已经有不少这种原则的具体化过程，新增规则也应该经得住同样的检查。