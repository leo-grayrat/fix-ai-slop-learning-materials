# 知识图模型：检查“点”之外的关系

这个模型用于解释一种很常见的教材缺陷：**所有名词似乎都出现过，但学生仍然不会把它们组合成下一步程序。**

它主要服务作者和审稿过程。在高风险改稿场景中，关键节点和边要显式写成可检查的中间产物，避免 Agent 只声称“脑内检查过”。学生教材是否展示这些图，另由具体教学设计决定。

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

“`option` 是 `<mujoco>` 的直接子元素”这一层级关系本身就属于知识。

### 1.3 作用 / 映射边

例如：

```text
motor actuator ──drives──> joint1
joint_id ──indexes──> model.jnt_qposadr
model.jnt_qposadr[joint_id] ──is-start-index-in──> data.qpos
Thread(target=worker) ──executes──> worker
```

两个端点都认识，也可能仍然缺中间这条关系。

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

**“前面讲过 A 和 B”只能证明两个节点出现过，不能自动推出 A 与 B 的组合关系已经建立。**

### 2.1 边写出来了，也可能仍然是 opaque edge

有些教材已经写出一条关系，但关系词本身没有落到具体表示上：

```text
model.nu ──表示──> ctrl 的长度
jnt_qposadr ──给出──> qpos 地址
```

这类句子从形式上看“有边”，学生却仍可能无法回答：

- 长度数的是哪个对象里的什么元素？
- 一个元素代表什么？
- “地址”是内存地址，还是数组下标？
- 返回值接下来怎样用于访问状态？

把这种边记为 **opaque edge**：端点和关系名都出现了，但缺少让关系可解释、可操作的表示桥梁。

例如：

```text
actuator i ──has-scalar-control-at──> data.ctrl[i]
model.nu ──counts-elements-of──> data.ctrl
```

一旦这两条关系建立，`model.nu == 1`、`data.ctrl[0]` 的含义就能从当前对象直接推出。

再例如：

```text
joint_id
  ──indexes──> model.jnt_qposadr

model.jnt_qposadr[joint_id]
  ──returns-start-index-in──> data.qpos
```

“起始下标”比悬空的“地址”更接近学生实际执行的 Python 访问，也解释了为什么 joint id 不能直接拿来索引 `qpos`。

审计 opaque edge 时问四件事：

1. 关系作用于哪个具体对象或表示？
2. 数量/索引/偏移到底数或定位什么？
3. 一个元素、一个单位或一个槽位代表什么？
4. 学生能否据此完成紧接着的访问、映射、计算或判断？

高风险词可以帮助定位：

```text
长度 / 大小 / 维度 / 数量
地址 / 索引 / 下标 / 偏移
顺序 / 映射 / 对应
shape / size / stride
```

它们不是禁词。前文已经明确对象和表示时，例如“`names` 是 12 个关节名组成的列表，`len(names) == 12`”，无需重复展开。

## 3. 首次组合审计

首次出现审计问：

> 这个新节点第一次使用时，是否解释过？

还要增加首次组合审计：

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
5. **这里使用的关系词是否已经落到具体对象和操作？** 例如“长度”数什么，“地址”返回什么，“映射”两端各是什么。

第四问和第五问都经常被 AI 漏掉。

## 4. 零脑补测试

作者和模型都容易自动补全领域常识。

做审计时，对答案中的每个关键结构决定追问：

```text
为什么写这个？
为什么放这里？
为什么与另一个节点同级？
为什么这个函数接收这个参数？
为什么这个对象能被这个接口使用？
为什么这个 target 能被 link？
这句话说“长度/地址/索引/映射”时，具体数或定位的是什么？
```

每个答案必须能指向以下至少之一：

- 学习者起点 `K`；
- 明确任务要求 `R`；
- 已经教授的外部事实/组合规则 `E`。

如果只能回答“这个一般就是这么写的”，通常意味着图中缺边。

## 5. 教学步骤应添加“连通的小子图”

假设学生目前掌握的是子图 `G_k`。

下一步最好添加一个较小的新增子图 `ΔG`，并明确它怎样连回 `G_k`：

```text
G_k ──连接边──> ΔG
```

一次扔进大量互相没有建立关系的新节点，会让完整示例替学生完成连接工作。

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

复杂任务的目标子图 `G_T` 与当前已知子图 `G_K` 相距太远时，学生需要一条实际可走的路径。

### MuJoCo

```text
free body
  ↓
one hinge
  ↓
one hinge + motor
  ↓
12 hinge + 12 motor + free base
```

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

中间步骤负责拆开集中出现的新关系，让学生每次只建立一部分。

## 7. Starter 可以看成“预装一个子图”

设当前练习真正要学生学习的决策/关系集合为 `D`。

starter 的作用是预先提供一部分非目标子图，减少机械负担。

如果 starter 已经给出 private 字段、构造函数签名、const 位置、完整验证分支，而当前目标正是让学生决定这些关系，那么它已经把 `D` 中关键节点和边焊好了。

审计 starter 时直接问：

> 本题要训练的边由谁建立？学生，还是 starter？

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

如果正文只说“越界无效”，测试却要求抛某种异常，那么测试新增了异常策略。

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

如果这些关系没建立，“多态”依然只是词汇表。

## 10. MuJoCo 例子：option 漏边

原问题片段：

```xml
<option gravity="0 0 -9.81"/>
```

教材解释了 `option`、`gravity`、`timestep`，但如果没有明确：

```text
option ──direct-child-of──> mujoco
option ──sibling-of──> worldbody
```

学生仍不知道 fragment 应插在哪里。

## 11. 强制显式 Graph Audit：用外部产物约束“我已经检查过”

提示词里只有“检查节点和边”这一句时，Agent 很容易在没有真正建立关系图的情况下声称已经检查。

下列高风险场景必须先生成**显式、局部、可检查的 Graph Audit**：

- 新章节或大规模重写；
- 第一次引入第三方 API / DSL / 配置语言；
- 玩具系统跨向复杂系统；
- starter/TODO/测试设计；
- 多个旧概念第一次组合；
- 已被用户指出隐含前置、漏边、默认知识。

普通措辞、拼写、格式调整无需图审计。

### 规范最小格式

```text
## Graph Audit
Scope: 审计范围
Target: 学生完成这一段后必须能做什么

Known:
- 已建立的关键节点/边

New nodes:
- 本段第一次出现的节点

Required edges:
| from | relation | to | status | evidence |
|---|---|---|---|---|
| ... | ... | ... | established / missing / uncertain / deferred | 章节/代码/starter/test 中的依据 |

Dangling nodes:
- 当前出现但不在任务路径上、也没有教到可用程度的节点

Bridge risk:
- 是否存在一次跨入过多新节点/新边的跳跃

Actions:
- 补 / 后移 / 删除 / 保持
```

### 为什么边表是规范产物

仅有：

```mermaid
graph TD
A --> B
B --> C
```

还不够。缺少关系类型、状态和证据时，漂亮图仍然可以掩盖模糊判断。

规范边表要求显式写出：

```text
option | direct-child-of | mujoco | missing | 当前正文只解释 option 语义
```

这样会留下可检查的结果：

- 漏边直接显示为 `missing`；
- 已写出但不可解释/不可操作的边显示为 `opaque`；
- 错边变成可被指出的明确错误；
- “我已经检查过”无法替代表格本身。

Mermaid/ASCII 图可以额外生成，负责辅助阅读；边表负责审计。

### Graph Audit 默认留在作者/审稿侧

当前版本把它当作中间工件。学生材料要不要展示图，需要另做教学判断。

若工作环境支持草稿/文件，可把 Graph Audit 放在工作区；否则在改稿过程或回复中显式给出。无论放在哪里，都必须实际存在并可检查。

## 12. 修改后的 reconciliation

改稿完成后，重新对照 Graph Audit：

1. 原先 `missing / opaque / uncertain` 的边是否变成 `established`，或明确 `deferred`；
2. 新增代码/段落是否引入了未审计的新节点或边；
3. `dangling nodes` 是否删除、后移，或有明确当前用途；
4. bridge risk 是否通过桥梁步骤消解；
5. 修复有没有把本应由学生建立的目标边提前写死。

这个步骤可以是简短的 delta，无需重新画整张图。

## 13. 实用边界

局部 Graph Audit 只登记**当前教学决策相关**的节点和边。缺掉某个节点或关系会让学生无法理解、组合或完成当前/紧接着的任务时，就登记；已经稳定属于 `K` 的基础知识无需重复登记。

整门 C++、MuJoCo 或机器人学不需要建立一张巨大 ontology。

这个图模型最终要做的事很具体：**把“作者脑中当然知道”的隐含连接关系变成可检查的外部对象。**