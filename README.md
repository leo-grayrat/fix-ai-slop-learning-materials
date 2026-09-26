# fix-ai-slop-learning-materials

一个用于修正 **AI 生成的编程类垃圾学习资料** 的 skill。

这里所说的“垃圾”通常不是技术事实全错，而是材料表面完整、实际很难学习：

- 先给完整答案，再让学生反推题目；
- 练习依赖正文没声明的要求；
- 必要 API 没给，或一次给成 API 字典；
- starter/TODO 把真正需要思考的部分先做完；
- 测试偷偷定义隐藏需求；
- 从玩具例子直接跳真实系统；
- 用户说“太长”以后，把必要教学台阶一起压掉；
- 工程化、多线程、开源项目阅读退化成正确废话和 checklist；
- 用正则批量做语义改稿，误删实际内容。

## 文件

- [`SKILL.md`](./SKILL.md)：每次实际改稿时应加载的核心方法；
- [`references/failure-modes.md`](./references/failure-modes.md)：AI 常见偏移、偷懒方式和错误回调；
- [`references/rewrite-patterns.md`](./references/rewrite-patterns.md)：requirements-first、starter 遮罩、增量构造、桥梁模型、真实重构等方法；
- [`references/worked-examples.md`](./references/worked-examples.md)：OOP 与 MuJoCo 两个并列的完整转写案例；
- [`tests/scenarios.md`](./tests/scenarios.md)：从真实失败中整理出的基线与压力测试场景。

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
→ 多态/组合
→ 多文件
→ CMake
```

核心问题是：哪些信息必须明确告诉学生，哪些决策正应该由学生完成。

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

核心问题是：怎样控制首次信息量、依赖顺序和系统规模跳跃。

## 修改这个 skill

这类 skill 很容易退化成“循序渐进、面向初学者、不要太啰嗦”的口号。

修改时应优先从 [`tests/scenarios.md`](./tests/scenarios.md) 增加一个能复现实际失败的场景，再补规则或案例。不要只因为某条原则“听上去正确”就继续堆指导语。
