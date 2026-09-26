# 可复用改写模式

这份 reference 不是固定章节模板。它提供的是：当材料出现某种学习问题时，常见的有效重构方式是什么。

## 1. Requirements-first：先把题目事实说清楚

适用于：

- OOP 类设计；
- 函数实现题；
- 数据结构任务；
- 输出格式严格的训练；
- 有自动评测的练习。

### 问题

学生学过语法，但任务要求本身藏在参考答案里。

### 改写顺序

```text
当前已经会的语法
↓
明确行为要求 R
↓
给不可推导信息 E
↓
学生自己设计实现
↓
测试
↓
参考答案
```

### 关键区分

要求应描述“必须发生什么”，不要提前描述“代码必须按哪几行写”。

例如：

```text
Motor 保存 id 和 position；
构造时 position = 0；
setPosition 修改位置；
printStatus 输出固定格式。
```

这属于任务契约。

如果当前目标是类设计，不要进一步写：

```text
private int id_;
private double position_;
public:
explicit Motor(int id);
```

否则设计目标已经被拿走。

---

## 2. Starter as Mask：只遮住非目标负担

适用于：

- starter/TODO 作业；
- 大量样板代码；
- 测试驱动练习；
- 后续章节复用前面基础。

### 做法

先写本题决策集合 `D`。

例如封装题：

```text
D = {
  哪些状态应该隐藏，
  构造函数如何初始化，
  哪些成员函数 const，
  输入验证如何影响状态
}
```

starter 可以提供：

```text
#include
测试 main
打印辅助代码
已经学过且本题不再关注的工具函数
```

starter 不应提供：

```text
完整 private/public 布局
所有字段
所有函数签名
完整验证分支
```

如果另一个章节的目标是多态，那么已经学过的基础 `Motor` 接口可以给，当前应留白的是派生类、`override`、基类引用调用等。

**starter 的内容取决于当前目标，不存在一张固定允许清单。**

### 灰区：同一份 starter 可以在两章里一对一错

假设给：

```cpp
class Motor {
public:
    Motor(int id);
    void setPosition(double position);
};
```

如果本章训练“根据行为契约自己设计类接口”，这个 starter 已经替学生做了重要决策。

如果本章训练“把已经学会的类拆成 `.hpp/.cpp` 并写 CMake”，那么接口设计早已不是目标，完整给出反而合理。此时把类接口重新挖空只会把无关 OOP 负担重新塞回来。

所以 starter 审计不能问：

> 给了多少代码？

而要问：

> 它替学生做掉的是不是当前 `D` 中的决策？

---

## 3. Hidden-answer audit：练习是否真能独立完成

适用于所有代码练习。

### 审计方法

1. 找出练习前第一个完整实现；
2. 临时遮掉它；
3. 只看此前材料和题面；
4. 尝试列出学生完成任务所需的全部事实；
5. 标记哪些事实既不可推导，也没有被给出。

### 三种结果

#### A. 缺信息

学生不知道必须有哪个字段、输出格式、API、边界条件。

→ 补任务契约或必要外部信息。

#### B. 信息够，但刚看过同一答案

→ 改练习条件、迁移场景或把完整答案后移。

#### C. 信息够，仍需组合/设计

→ 练习有效。

### 灰区：完整代码在前面并不总是答案泄漏

如果后面的任务明确是：

- 调试这段代码；
- 对它做重构；
- 比较两种实现；
- 预测修改后的行为；

那么“先看到代码”本身就是任务输入，不应机械后移。

隐藏答案测试针对的是：**学生本应自己生成的实现，却先被完整展示**。

---

## 4. Test-contract audit：测试不应偷偷定义题目

适用于：

- 本地 test.sh；
- 单元测试；
- OJ；
- 编译期性质验证。

### 做法

为测试中的每一条 assertion 写来源：

| assertion | 来自哪里 |
|---|---|
| `position=3.14` 接受 | 题面明确范围 |
| `3.1401` 拒绝 | 题面明确范围 |
| 拒绝后旧值不变 | 正文明确状态语义 |
| 构造函数不可隐式转换 | 正文明确要求 `explicit` |

没有来源的 assertion 是隐藏需求。

### 测试可以更“广”，不能更“新”

可扩大：

- 多组输入；
- 边界；
- 多对象；
- 重复调用；
- 编译期结构检查。

不可新增：

- 未声明异常策略；
- 未声明输出精度；
- 未声明字段名；
- 未声明具体算法。

### 灰区：测试实现可以比学生代码“高级”

例如课程明确要求：

> `Motor(int)` 不允许隐式转换。

测试完全可以写：

```cpp
static_assert(!std::is_convertible_v<int, Motor>);
```

学生未必学过 `type_traits`，这并不自动构成隐藏需求。隐藏需求判断的是**被验证的性质是否在题面中**，不是测试工具是否只使用学生学过的语法。

---

## 5. Incremental construction：配置/描述语言逐步长出来

适用于：

- XML/MJCF；
- YAML；
- Dockerfile；
- CI 配置；
- CMake；
- shader/DSL；
- 较陌生的声明式格式。

### 错误形态

第一次给完整文件：

```text
根标签
全局选项
资源
环境
对象
颜色
灯光
执行器
传感器
```

然后逐项解释。

### 改写方式

从最小合法结构开始，每次只加入一个有需求来源的概念。

例如 XML 模型：

```text
空根节点
→ 世界容器
→ 一个平面
→ 一个 body
→ body 的 geom
→ joint
→ 全局 gravity
→ timestep
```

每一步回答：

1. 为什么现在要加它？
2. 新语法是什么？
3. 它怎样接进已有结构？
4. 加完后行为发生什么变化？

完整文件最后出现时，应主要由已见过的组成部分拼成。

### 灰区：不是机械“一次一个标签”

如果两个新元素天然构成不可分的最小结构，可以一起引入。例如一个执行器容器与其中第一个 motor：

```xml
<actuator>
    <motor joint="joint1"/>
</actuator>
```

如果把 `actuator` 和 `motor` 强拆成两个互相没有合法独立形态的步骤，反而增加噪声。增量构造控制的是**一次新增的认知关系**，不是代码行数。

---

## 6. Just-in-time API：API 随问题出现

适用于任何第三方库。

### 规则

API 是外部事实，名字和签名要给；但不要提前给一整页。

### 模式

```text
需求：需要加载模型
→ API: from_xml_path(path)
→ 立刻加载

需求：需要运行时状态
→ API: MjData(model)
→ 立刻读状态

需求：需要推进
→ API: mj_step(model, data)
→ 立刻观察变化
```

### API 讲到什么程度

至少包括当前使用所需的：

- 名称；
- 调用形式；
- 参数；
- 返回对象；
- 当前要用的关键成员；
- 与已有对象/结构的关键关系。

不必顺手扩展所有相关成员。

### 灰区：JIT 不是“一次只准出现一个 API”

如果一个当前任务天然需要一组 API 才能闭合，可以成组介绍。例如：

```python
model = mujoco.MjModel.from_xml_path(path)
data = mujoco.MjData(model)
```

“模型”和“运行时状态”在第一次运行 MuJoCo 时就是一组连通的小子图。

相反，`mj_name2id`、`mj_id2name`、`jnt_qposadr` 虽然都和 joint 有关，如果当前还只有一个 joint、固定下标还没造成问题，就没有必要为了“完整”提前讲。

---

## 7. Bridge model：用中间规模控制复杂度跳跃

适用于：

- 从玩具系统到真实系统；
- 单类到对象协作；
- 单线程到并发；
- 单文件到工程；
- 简单 kernel 到真实 workload。

### 判断是否需要桥梁

比较相邻任务新增维度。

如果下一任务同时新增：

```text
更多对象
新的 API
新的状态表示
新的控制机制
新的工程结构
```

通常需要拆。

### 好桥梁的性质

它应只增加后续复杂度中的一部分。

MuJoCo：

```text
free body
→ one hinge
→ hinge + actuator
→ quadruped
```

OOP：

```text
concrete Motor
→ encapsulated Motor
→ abstract Motor + one derived implementation
→ polymorphic call
→ Robot depends on Motor interface
```

桥梁不是“再举一个例子”，而是减少同时变化的变量。

### 灰区：规模增加不等于一定需要 bridge

如果学生已经掌握：

```text
一个 Motor 的统一接口
vector/循环
多态调用
```

从 3 个 Motor 扩到 4 个 Motor 可能只是规模变化，没有新增关系。此时硬插一个“3.5 个 Motor”式中间任务没有教学价值。

判断 bridge 时应列出：

```text
当前任务新增了哪些节点？
新增了哪些类型的边？
哪些是纯数量增长？
```

只有新增关系集中出现时，桥梁才真正降低复杂度。

---

## 8. Motivation by friction：工程概念由实际摩擦引出

适用于：

- 多文件；
- 编译/链接；
- CMake；
- 模块化；
- 配置文件；
- 日志系统。

### 模式

```text
一个可工作的旧版本
↓
它在规模变大后出现具体麻烦
↓
新的工程概念解决这个麻烦
↓
把旧版本实际改造成新版本
```

### OOP/CMake 示例

```text
单文件越来越长
→ 声明与实现拆开
→ 现在有多个 translation unit
→ 手工编译/链接命令变复杂
→ 用 CMake 描述 target 与依赖
```

不要先展示标准目录树，再告诉学生“工程项目通常这样”。

---

## 9. Real refactor：工程化章节真的拆现有代码

适用于“代码结构优化”“项目组织”等章节。

### 错误形态

为了讲模块化，新造一个：

```python
def print_robot_name():
    print("quadruped")
```

然后展示 import。

### 正确方式

直接拿学生已完成的代码：

```text
simulate.py
├── set initial pose
├── write ctrl
├── mj_step
└── viewer
```

提取为：

```text
robot.py      → set_joint_position
simulator.py  → run
main.py       → load + initialize + compose
```

这时学生看到的是“原来的哪部分去了哪里、参数怎么传、职责为什么这样分”。

### 必须跟踪的数据流

重构不是“文件职责命名”就结束。至少追一次：

```text
model/data 在哪里创建？
谁持有？
通过参数传给谁？
谁修改 data？
谁只读取？
拆文件后这些关系有没有改变？
```

否则 `robot.py 管机器人 / simulator.py 管仿真` 仍然只是职责清单。

---

## 10. Progressive concurrency：并发从语法到结构

适用于第一次讲线程/异步。

不要直接从“并发设计原则”开始。

### 推荐递进

```text
一个最小 Thread
→ start / join
→ 持续循环
→ Event 停止
→ 两线程共享数据
→ Lock
→ 状态传递
→ Queue
→ 不同频率
→ 映射回真实系统
```

每一层最好有可运行最小例子。

之后再讨论：

- 哪些工作值得拆线程；
- 哪些共享状态危险；
- 谁应该拥有核心状态；
- 是否可以用消息/副本减少共享写。

### 首次组合不能靠“节点都讲过”

分别讲过：

```text
Thread
Queue
put/get
```

不代表学生会写：

```python
def logger(queue):
    state = queue.get()

state_queue = Queue()
thread = Thread(target=logger, args=(state_queue,))
```

第一次把线程与 Queue 组合时，应明确：Queue 谁创建、worker 怎样得到它、生产者放的是引用还是快照、谁负责退出。

---

## 11. Guided repository tracing：开源项目阅读必须示范一次

适用于培训任务要求阅读真实仓库。

### 错误形态

```text
先看 README
→ 找入口
→ 看调用链
→ 对照自己项目
```

这些是目标，不是教学过程。

### 具体教学链

选择一条和课程目标强相关的真实路径：

```text
README 中的运行命令
↓
入口文件
↓
配置来源
↓
对象初始化
↓
线程/主循环创建
↓
核心函数调用
↓
数据从哪里来、写到哪里
```

明确展示“怎么追”：

- 搜函数名；
- 找定义；
- 找谁调用；
- 看 Thread target；
- 看 callback 注册；
- 追 shared state；
- 画出简短的数据流。

示范之后再给学生另一条链自己追。

### 灰区：不必把仓库所有模块都带读一遍

“真实”不等于“全面”。选择一条和当前课程目标直接相关的链完整走通，比扫十个目录、每个一句用途更有价值。

---

## 12. Debug case + checklist：排错正文与速查表分工

适用于调试章节。

### 只有 checklist 的问题

```text
模型打不开：检查路径
模型抖动：检查碰撞
控制无效：检查 actuator
```

对会调试的人有用，对新手不够。

### 更好的组织

先完整走 1～3 个典型错误：

```text
报错文本
→ 提取关键信息
→ 定位文件/行/资源
→ 验证假设
→ 修复
```

之后保留 checklist 做速查。

---

## 13. Explanation continuity：不是每一节都必须有练习

适用于概念具有连续因果链时。

例如：

```text
declaration / definition
→ translation unit
→ compile
→ link
→ 多文件构建
```

如果中间每两段插一道机械题，会把因果链切碎。

练习应该放在自然的“可做决策”节点：

- 已有足够前置；
- 学生能产生可观察结果；
- 练习能够验证本段核心理解。

### 灰区：连续性也不能变成“整章不许停”

如果中途已经形成一个可观察状态，例如第一次成功生成 `.o`，让学生亲手执行一次再继续到 link，可能比一直读到章末更好。判断依据仍是练习是否产生新的认知工作，而不是练习数量。

---

## 14. Reference-after-task：参考实现作为校对，不作为输入

完整参考答案一般放在：

```text
任务说明
→ starter
→ 验收方法
→ 学生实现
→ reference
```

参考答案的用途是：

- 对照；
- 纠错；
- 观察另一种实现；
- 学习自己遗漏的细节。

如果没有 reference 学生就无法知道任务要求，题面设计失败。

---

# 不要把 pattern 变成二元禁令

这些 pattern 是根据当前学习目标选择的约束，不是风格圣经。

看到下面推理时要停一下：

```text
“API 字典不好” → 一次永远只能讲一个 API
“starter 会泄漏” → starter 越空越好
“bridge 有用” → 每两个任务间都要插中间例子
“不要自说自话” → 所有提醒都删
“reference 放后面” → 任何完整代码都不得先出现
```

这些都是把一个真实失败过拟合成相反方向的新失败。

正确问题始终是：

```text
当前学习目标是什么？
学生已经会什么？
下一步真正需要哪些节点和边？
哪些决策属于本题训练目标？
删掉/预填这部分后，学生还在做什么认知工作？
```

公开回归中的灰区案例见 [../tests/scenarios.md](../tests/scenarios.md)。

---

# 如何选择模式

不要机械套全部模式。先判断失败类型：

| 失败 | 优先模式 |
|---|---|
| 学生不知道题目要什么 | Requirements-first |
| starter 太完整 | Starter as Mask |
| 测试有隐藏规则 | Test-contract audit |
| 首次代码块信息爆炸 | Incremental construction |
| API 太多太早 | Just-in-time API |
| 简单示例跳真实系统 | Bridge model |
| 工程章节像名词表 | Motivation by friction + Real refactor |
| 多线程只有概念 | Progressive concurrency |
| 开源阅读是空话 | Guided repository tracing |
| 调试只是 checklist | Debug case + checklist |
| 教材被练习切碎 | Explanation continuity |

选完 pattern 后，再做一次反向检查：**如果把这条 pattern 机械执行到极端，会不会制造新的问题？**
