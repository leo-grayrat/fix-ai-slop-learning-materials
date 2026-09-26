# 知识图模型：不要只检查“讲过哪些点”

这个模型用于解释一种很常见的教材缺陷：**所有名词似乎都出现过，但学生仍然不会把它们组合成下一步程序。**

它不是为了把教学问题包装成图论论文，也不要求每次改稿真的画图。它提供的是一个更精确的审计语言。

## 1. 基本模型

把材料视为一个有类型的有向图：

```text
G = (V, E)
```

其中：

- `V`：知识节点；
- `E`：知识之间的关系边。

节点可以是：

- 一个概念：`freejoint`、封装、动态分派；
- 一个语法：`override`、`with lock:`；
- 一个 API：`mj_step(model, data)`；
- 一个任务事实：`position` 初始必须为 0；
- 一个程序对象：`MjModel`、`MjData`；
- 一个可观察行为：越界设置后状态保持不变。

边是学生为了理解、组合或验证这些节点而必须知道的关系。

常见边至少有四类。

### 1.1 前置依赖边

```text
A ──requires──> B
```

表示使用/理解 B 之前需要 A。

例如：

```text
“什么是对象成员”
    ↓
理解 data.qpos
```

### 1.2 组合 / 放置边

```text
A ──contains / sibling / attaches-to──> B
```

例如 MJCF：

```text
<mujoco>
├── <option .../>      ← 与 worldbody 同级
└── <worldbody>
    ├── <geom .../>
    └── <body>
        └── <freejoint/>
```

这里“`option` 是 `<mujoco>` 的直接子元素”就是知识，不是排版细节。

### 1.3 作用 / 映射边

例如：

```text
motor actuator ──drives──> joint1
joint1 ──position stored at──> qpos address
Thread(target=worker) ──executes──> worker
```

知道两个端点分别是什么，不代表学生知道这条关系。

### 1.4 契约 / 验证边

```text
任务要求 ──justifies──> 测试 assertion
```

例如：

```text
要求：position ∈ [-3.14, 3.14]
    ├──justifies──> 测试 3.14 合法
    └──justifies──> 测试 3.1401 非法
```

如果某个 assertion 找不到来源边，它通常是在偷偷定义新题目。

## 2. 节点覆盖不等于学习完整

AI 很擅长检查节点：

```text
option ✓
worldbody ✓
gravity ✓
```

然后宣称“这些前面都讲过”。

但学生下一步真正要写的是：

```xml
<mujoco>
    <option gravity="0 0 -9.81"/>
    <worldbody>
        ...
    </worldbody>
</mujoco>
```

这要求至少还有：

```text
option ──child-of──> mujoco
worldbody ──child-of──> mujoco
option ──sibling-of──> worldbody
```

这些边此前如果没有建立，教材仍然缺信息。

**因此“前面讲过 A 和 B”不能推出“学生知道 A 与 B 怎样组合”。**

## 3. 首次组合审计

首次出现审计问：

> 这个新节点第一次使用时，是否解释过？

还必须增加首次组合审计：

> 第一次出现一条关键边，或者第一次把多个已知节点组合成一个新结构时，这个组合关系是否建立过？

适用于：

- XML 标签的父子/同级关系；
- C++ 语法在声明中的具体位置；
- API 接收哪种对象；
- CMake target 之间的依赖；
- threading 中 `target=worker` 的函数对象关系；
- 多态中 `Motor&` 为什么能绑定派生对象；
- 文件拆分以后声明、定义和链接的关系。

### 审计四问

一个新东西第一次真正要被学生使用时，至少问：

1. **它是什么？**
2. **为什么现在需要？**
3. **怎样写？**
4. **怎样接进已有结构？**

第四问经常被 AI 漏掉。

## 4. 零脑补测试

作者和模型都容易自动补全领域常识。

做审计时，临时禁止这些自动补全。对答案中的每个关键结构决定追问：

```text
为什么写这个？
为什么放这里？
为什么与另一个节点同级？
为什么这个函数接收这个参数？
为什么这个对象能被这个接口使用？
为什么这个 target 能被 link？
```

每个答案必须能指向以下至少之一：

- 学习者起点 `K`；
- 明确任务要求 `R`；
- 已经教授的外部事实/组合规则 `E`。

如果只能回答：

> “这个一般就是这么写的。”

通常意味着图中缺边。

## 5. 教学步骤应添加“连通的小子图”

假设学生目前掌握的是子图 `G_k`。

下一步最好添加一个较小的新增子图 `ΔG`，并明确它怎样连回 `G_k`：

```text
G_k ──连接边──> ΔG
```

而不是一次扔一袋互相没有建立关系的新节点：

```text
A  B  C  D  E  F
```

然后靠完整示例替学生把边全部补出来。

### 伪增量构造

```text
已有 XML P

“这里再介绍 option”
<option gravity="..."/>

继续下一节
```

虽然一次只出现一个新节点，但仍然可能失败，因为没有说明它插在 P 的哪里。

### 真正的增量构造

```text
已有：
<mujoco>
    <worldbody>...</worldbody>
</mujoco>

新增规则：
option 是 <mujoco> 的直接子元素，与 worldbody 同级。

得到：
<mujoco>
    <option gravity="0 0 -9.81"/>
    <worldbody>...</worldbody>
</mujoco>
```

这一步同时增加新节点和连接边。

## 6. Bridge model 可以理解成补一条可走的路径

复杂任务的目标子图 `G_T` 与当前已知子图 `G_K` 相距太远时，AI 常说：

> “原理都是一样的。”

但学生需要的是一条可以实际走过去的路径。

### MuJoCo

坏路径：

```text
falling box
──────────────→ quadruped
```

右边同时新增：

- 多个 hinge；
- joint 名称与状态地址；
- actuator；
- ctrl；
- 多关节组合。

更好的路径：

```text
free body
  ↓
one hinge
  ↓
one hinge + motor
  ↓
12 hinge + 12 motor + free base
```

每个中间模型只增加一部分节点和边。

### OOP

```text
具体 Motor
  ↓
封装 Motor
  ↓
共同 Motor 接口 + 一个派生类
  ↓
Motor& 动态分派
  ↓
Robot 依赖 Motor 接口
```

中间步骤的作用不是“多举例”，而是避免一次建立太多新关系。

## 7. Starter 可以看成“预装一个子图”

设当前练习真正要学生学习的决策/关系集合为 `D`。

starter 的作用是预先提供一部分非目标子图，减少机械负担。

合理：

```text
starter 预装：include、main 测试驱动、重复 I/O
学生建立：封装边、构造语义、验证逻辑
```

过度 scaffold：

```text
starter 已经给出：
private 字段
构造函数签名
const 位置
完整验证分支

学生：填 TODO 函数体
```

这相当于 starter 已经把 `D` 中关键节点和边都焊好了，学生只剩机械填空。

因此审计 starter 时，不只问“答案有没有泄漏”，还要问：

> 本题要训练的边，是学生自己建立的，还是 starter 已经替他建立了？

## 8. 测试契约也是图上的可追溯性

测试中的每个可观察 assertion 都应有来源：

```text
R / 已教语义
    ↓
 assertion
```

例如：

```text
R: 越界输入不改变旧状态
    ↓
setPosition(3.1401)
    ↓
assert(position == old_position)
```

如果没有来源边：

```text
assert(throws SomeException)
```

但正文只说“越界无效”，那么测试新增了异常策略。

这就是 hidden requirement。

## 9. OOP 例子：节点都讲了，边仍可能缺

假设教材分别讲过：

```text
virtual
派生类
引用 Motor&
override
```

然后突然要求：

```cpp
void controlMotor(Motor& motor) {
    motor.setPosition(1.0);
}
```

学生还需要知道：

```text
DerivedMotor ──is-a──> Motor
Motor& ──can-bind-to──> DerivedMotor object
virtual call ──dispatches-to──> derived override
```

如果教材只分别解释四个名词，没有把这三条关系建立起来，“多态”依然只是词汇表。

## 10. MuJoCo 例子：option 漏边

原问题片段：

```xml
<option gravity="0 0 -9.81"/>
```

教材解释了：

- `option` 保存全局仿真参数；
- `gravity` 是三个方向的重力；
- `timestep` 也是全局参数。

节点已经不少。

但如果此前没有明确：

```text
option ──direct-child-of──> mujoco
option ──sibling-of──> worldbody
```

学生仍然不知道完整文件应写成：

```xml
<mujoco>
    <option gravity="0 0 -9.81"/>
    <worldbody>
        ...
    </worldbody>
</mujoco>
```

这就是典型的**节点覆盖、边缺失**。

## 11. 一套实用的图审计

不必真的画全图。对每一章可以只做这五步：

1. **圈新节点**：本章第一次出现哪些概念/API/任务事实？
2. **画关键边**：它们怎样依赖、组合、放置、映射到已有内容？
3. **查首次组合**：第一次组合多个旧节点时，关系是否讲过？
4. **查可达性**：隐藏参考答案后，从 `K + R + E` 是否存在一条可走到任务目标的路径？
5. **查大跳跃**：某一步是否突然需要建立很多新节点和很多新类型的边？如果是，加入 bridge model 或真实重构步骤。

这个图模型的目的只有一个：**把“作者脑中当然知道”的隐含连接关系暴露出来。**
