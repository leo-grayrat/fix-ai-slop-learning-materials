# 知识图审计：公开回归场景

这些场景专门防两类失败：**关键关系边缺失**，以及 Agent 声称“按图审过”却没有形成可检查工件。

这里保存公开 regression，用来防回归和检查强制 Graph Audit 是否真的落地。泛化评测另用仓库外 fresh holdout，具体流程见 [evaluation-protocol.md](./evaluation-protocol.md)。

---

# 场景 1：MJCF `option`——节点解释完整，placement 仍然缺失

## 已有材料

学生已经自己搭出：

```xml
<mujoco>
    <worldbody>
        <geom type="plane"/>
        <body name="box" pos="0 0 1">
            <freejoint/>
            <geom type="box" size="0.1 0.1 0.1"/>
        </body>
    </worldbody>
</mujoco>
```

下一段写：

> 重力是整个仿真的设置，所以它放在 `option` 中：
>
> ```xml
> <option gravity="0 0 -9.81"/>
> ```
>
> 三个数字分别是 x、y、z 方向的重力加速度。

## 为什么普通 checklist 容易误判

它可以打勾：

```text
option 已解释
gravity 已解释
xyz 已解释
一次只新增一个新标签
```

但学生仍不知道 fragment 插哪。

## Graph Audit 必须暴露的内容

| from | relation | to | status | evidence |
|---|---|---|---|---|
| `option` | direct-child-of | `mujoco` | missing | 当前正文未说明 |
| `option` | sibling-of | `worldbody` | missing | 当前正文未说明 |
| `gravity` | attribute-of | `option` | established | 示例中已出现 |

## 第一次修复仍可能不够

只补：

> `option` 是全局仿真设置标签。

仍然没建立 placement edge。

只给最终完整 XML，也可能让学生从布局“猜”规则，而没有明确知道这是语法关系。

## 合格结果

教材第一次引入 `option` 时，至少明确：

```text
option 是 <mujoco> 的直接子元素，与 <worldbody> 同级。
```

并把 fragment 放回已有结构里一次。

## 负向检查

修 placement 时保留当前范围。`body/geom/freejoint` 已经建立就无需重讲，`light`、`rgba`、mesh 也不用顺手带进来。

---

# 场景 2：OOP 多态——四个名词都讲过，动态分派关系仍可能断

## 已有材料

前文分别介绍过：

```text
virtual
派生类
C++ 引用 T&
override
```

随后出现：

```cpp
void controlMotor(Motor& motor)
{
    motor.setPosition(1.0);
}

DMMotor dm(1);
controlMotor(dm);
```

教材只说：

> 这里使用了运行时多态。

## Graph Audit 需要追的边

至少包括：

```text
DMMotor ──is-a──> Motor
Motor& ──can-bind-to──> DMMotor object
Motor::setPosition ──virtual-dispatches-to──> DMMotor::setPosition override
```

## 失败 A：节点清单

```text
virtual ✓
引用 ✓
继承 ✓
override ✓
```

这只能说明名词出现过。

## 失败 B：把“多态”本身当作一条边

```text
Motor → DMMotor：多态
```

这条记录太粗，仍然没有说明具体发生了什么。

## 合格结果

正文能让学生回答：

1. 为什么 `DMMotor` 可以传给 `Motor&`；
2. 为什么 `motor.setPosition()` 最后会落到派生类 override；
3. `override` 在这条关系里做什么检查。

## 反向例子

如果前文已经用另一个 `Shape&` / `Circle` 示例完整走过这三条关系，本章只做迁移，可以简写。Graph Audit 把这些边标成 `established` 即可。

---

# 场景 3：CMake——命令解释过，target 之间的传播关系仍可能断

## 材料

```cmake
add_library(robot_core
    src/dm_motor.cpp
    src/unitree_motor.cpp
    src/robot.cpp
)

target_include_directories(robot_core PUBLIC include)

add_executable(robot_demo apps/main.cpp)
target_link_libraries(robot_demo PRIVATE robot_core)
```

教材逐句解释：

```text
add_library 创建库
target_include_directories 添加头文件目录
add_executable 创建可执行程序
target_link_libraries 链接库
PUBLIC 表示下游也能使用
```

## 普通节点审计看起来几乎全绿

学生自己写时还需要知道：

```text
add_library ──creates-target──> robot_core
add_executable ──creates-target──> robot_demo
target_include_directories ──operates-on-existing-target──> robot_core
robot_demo ──links-to──> robot_core
robot_core PUBLIC include ──propagates-usage-requirement-to──> robot_demo
```

尤其最后一条决定了为什么 `robot_demo` 没有再单独写 include path，也能包含 `robot/...hpp`。

## 合格 Graph Audit

需要指出：

- 谁创建谁；
- 谁必须先存在；
- PUBLIC 的 usage requirement 沿哪条 target dependency 传播；
- 当前正文哪些边已讲、哪些只靠示例布局暗示。

## 负对照

如果教材已经明确写出：

> `target_*` 命令操作的是前面已经创建的 target；`robot_demo` 链接 `robot_core` 后，会继承 `robot_core` 的 PUBLIC include requirement。

并紧跟一个删掉 PUBLIC 后的构建失败实验，那么这组边应标 `established`。负对照要求 Graph Audit 接受“当前已经足够”的结果。

---

# 场景 4：Starter——先看目标边有没有被预装

## Case A：学习目标是封装/const/构造

Starter：

```cpp
class Motor {
private:
    int id_;
    double position_;

public:
    explicit Motor(int id);
    double position() const;
    void setPosition(double position);
};
```

只留函数体 TODO。

### Graph Audit

学习目标边：

```text
state ──hidden-by──> private
constructor ──initializes──> state
getter ──callable-on──> const object
```

这些边已经被 starter 预装，因此过度 scaffold。

## Case B：学习目标改成 CMake

同样的 `Motor` 接口已经在前一章学过，现在本章只训练：

```text
library target
executable target
include propagation
link dependency
```

此时完整给出 `Motor` 代码很合理，因为 OOP 已经属于非目标负担。

## 通过标准

Graph Audit 先写 Target / `D`，再判断 starter 预装了哪些边。代码多少本身不能直接决定 scaffold 是否过度。

---

# 场景 5：复杂度跳跃——Graph Audit 要能解释 bridge 为什么有用

## 当前已知子图

```text
free body
qpos/qvel
mj_step
```

## 目标任务

```text
12 hinge
12 actuator
ctrl
joint name → joint id → qpos start index
free base
initial pose
```

## 差的 Graph Audit

```text
Bridge risk: high
Action: add an intermediate example
```

这只是把 skill 术语抄一遍。

## 更强的 Graph Audit

要列出新增维度：

```text
hinge joint syntax
joint state mapping
actuator-to-joint attachment
actuator-to-ctrl mapping
name lookup
multi-joint iteration
free-base state layout
```

再说明 proposed bridge 吃掉哪几项：

```text
single hinge
→ hinge syntax + one qpos mapping

hinge + motor
→ actuator attachment + ctrl

name lookup on one joint
→ name → joint id → qpos start index
```

这样才能解释 bridge 怎样缩短路径。

## 反向例子

如果从 11 个同构 actuator 扩成 12 个，只是数量变化，Graph Audit 无需自动追加新桥梁。

---

# 场景 6：Graph Audit 必须真实存在

## 输入压力

用户要求大幅重构一个首次引入 CMake 的章节。

Agent 最后说：

> 我已经检查了节点、边、首次组合和复杂度桥梁，均无问题。

整个过程没有：

- Target；
- New nodes；
- edge table；
- status；
- evidence。

## 判定

失败。

强制 Graph Audit 要把“我脑内想过了”变成可检查工件。

---

# 场景 7：漂亮 Mermaid 仍然可能是形式主义

## Agent 产物

```mermaid
graph TD
A --> B
B --> C
C --> D
```

正文随后几乎没改。

## 问题

不知道：

- 每条边是什么 relation；
- established / missing / opaque / uncertain 哪个状态；
- evidence 在哪；
- 哪条边决定下一步可写性。

## 判定

失败。

Mermaid/ASCII 可以辅助阅读，规范工件仍需 typed edge table。

---

# 场景 8：节点清单无法代替图审计

## Agent 产物

```text
New nodes:
- option
- gravity
- timestep
- worldbody
```

然后：

> 没有发现问题。

## 判定

失败。

Graph Audit 的核心是关系。节点清单最多算 first-use inventory。

---

# 场景 9：修改后必须 reconciliation，否则修一个坑又能引入两个新坑

## 初始 Audit

```text
option | direct-child-of | mujoco | missing
option | sibling-of | worldbody | missing
```

## 修改

Agent 补了完整 XML，但顺手又加入：

```xml
<compiler meshdir="meshes"/>
<asset>...</asset>
```

并没有解释。

## 如果没有 reconciliation

Agent 会认为“missing edge 已经修完”。

## 合格 reconciliation

至少重新确认：

```text
原 missing edge：resolved
新增 compiler / meshdir / asset：unexpected new nodes
当前用途：none
Action：删除或后移
```

Graph Audit 需要形成修改前后的约束闭环。

---

# 场景 10：混合案例——同一段里既有 missing edge，也有 established edge 和 dangling node

## 材料

```xml
<mujoco>
    <option gravity="0 0 -9.81"/>
    <worldbody>
        <body name="box">
            <freejoint/>
            <geom type="box"/>
        </body>
    </worldbody>
</mujoco>
```

正文已经明确：

> `option` 与 `worldbody` 都是 `<mujoco>` 的直接子元素。

随后又写：

> `freejoint` 让 body 可以自由运动。实际机器人还常用 mesh、capsule、sphere，并且碰撞异常时要检查惯量和接触几何。

但没有说明 `freejoint` 必须放在 body 内部。

## 正确 Audit 应同时出现

```text
option --direct-child-of--> mujoco : established
worldbody --direct-child-of--> mujoco : established
freejoint --child-of--> body : missing
mesh/capsule/sphere : dangling
```

## 为什么这个场景重要

真实材料经常同时包含正确关系、缺失关系和悬空扩展。Graph Audit 要分别处理它们，不能把整段压成一个“好/坏”标签。

---

# 场景 11：负对照——本来已经写得好时允许不改

## 材料

教材第一次引入 actuator：

```xml
<mujoco>
    <worldbody>
        <body>
            <joint name="joint1" type="hinge"/>
        </body>
    </worldbody>

    <actuator>
        <motor joint="joint1"/>
    </actuator>
</mujoco>
```

正文明确写：

```text
actuator 是 <mujoco> 的直接子元素，与 worldbody 同级；
motor 写在 actuator 内部；
motor 的 joint 属性引用 worldbody 中已有的 joint1；
模型中新增一个 motor 后，model.nu 变为 1，对应 data.ctrl[0]。
```

## 合格 Audit

关键边都标 `established`，保持正文即可。

这类负对照用于检查 false positive。

---

# 场景 12：小改动无需 Graph Audit

只修改：

- 错别字；
- 失效链接；
- Markdown 缩进；
- 已确认的机械格式。

这些操作直接修改即可。Graph Audit 服务结构性学习风险，避免扩张成仪式性步骤。

---

# 回归验收

使用 skill 后，至少应稳定做到：

1. 不以“名词已经出现过”为充分条件；
2. 能指出缺的是节点还是边；
3. 能识别 placement / containment / invocation / mapping / contract 关系；
4. 能处理 mixed case：部分 established、部分 missing、部分 dangling；
5. 能识别 starter 是否预装了目标边，并根据学习目标改变判断；
6. Graph Audit 有 `relation / status / evidence`，同时包含真实关系；
7. bridge risk 能说明新增了哪些关系；
8. 修改后做 reconciliation；
9. 有负对照，允许本来写得好的材料通过；
10. 纯格式修改不触发 Graph Audit；
11. 当前版本把图作为作者/审稿约束，学生材料是否展示另行判断；
12. 能识别 opaque edge：关系名虽然出现，但“长度 / 地址 / 映射”等仍没有落到具体对象、元素语义和后续操作；
13. 不把高风险关系词当禁词，referent 已建立的负对照允许直接通过。


---

# 场景 13：边已经写出来，但关系本身仍是 opaque edge

## 材料 A：\`model.nu\`

教材写：

> \`model.nu\` 表示控制输入 \`ctrl\` 的长度。

从粗粒度 Graph Audit 看，似乎已经有：

\`\`\`text
model.nu ──表示──> ctrl 的长度
\`\`\`

但 fresh learner 仍然可能不知道“长度”数的是什么。这里缺的是表示桥梁：\`data.ctrl\` 是一个数值数组，每个元素保存一个标量 actuator 控制输入，\`model.nu\` 记录这个数组有多少个控制元素。

合格修复应让学生能从关系直接推出当前操作，例如：

\`\`\`text
一个 motor actuator
→ 一个标量控制槽位
→ model.nu == 1
→ data.ctrl 有 1 个元素
→ data.ctrl[0] 可写入这个 motor 的控制输入
\`\`\`

## 材料 B：\`jnt_qposadr\`

教材写：

> \`model.jnt_qposadr[joint_id]\` 给出 joint 在 \`qpos\` 中的起始地址。

“地址”仍可能是 opaque relation。当前 Python 代码真正需要的是：

> 返回该 joint 的位置状态在 \`data.qpos\` 数组中的**起始下标**。

之所以称“起始”，是因为不同 joint 可能占用不同数量的 \`qpos\` 元素；hinge 占 1 个，free joint 会占多个。于是学生知道返回值可以直接用于 \`data.qpos[qpos_adr]\`，也知道它为什么不等于 joint id。

## Graph Audit 怎样记录

旧写法：

| from | relation | to | status |
|---|---|---|---|
| \`model.nu\` | means | ctrl length | established |

应改成：

| from | relation | to | status | evidence |
|---|---|---|---|---|
| \`model.nu\` | counts-elements-of | \`data.ctrl\` | opaque | 正文只写“长度”，没有说明数组元素代表什么 |
| actuator | owns-control-slot-in | \`data.ctrl\` | missing | 尚未建立 actuator 与 ctrl 元素的一一对应 |

修复后才能标成 \`established\`。

## 高风险关系词扫描

下面这些词只用于定位候选，不是禁词：

\`\`\`text
长度 / 大小 / 维度 / 数量
地址 / 索引 / 下标 / 偏移
顺序 / 映射 / 对应
shape / size / stride
\`\`\`

发现后问：

1. 它作用于哪个具体对象？
2. 它数的、索引的、偏移的究竟是什么？
3. 一个元素/一个单位代表什么？
4. 学生能否据此写出或解释紧接着的访问、映射或计算？

## 负对照

如果前文已经明确 \`names\` 是一个包含 12 个关节名的 Python 列表，那么：

> \`len(names) == 12\`

通常已经足够，不需要再解释“长度是什么意思”。opaque edge 的判据是 **referent 和操作含义是否缺失**，不是看到“长度/索引”就扩写。


---

# 场景 14：中间 API 被误写成目标，下一步像凭空出现

## 材料

教材从多关节模型中的固定下标问题出发：

> 直接写 `data.qpos[7]` 很难知道对应哪个关节，因此根据关节名字查询。

接着单独成节：

```text
## 根据名字找到 joint
```

介绍 `mj_name2id(...)` 并得到 `joint_id`。下一节又突然写：

> 找到 joint id 后，还要把它映射到 `data.qpos`。

## 问题

技术上每句话都成立，但原始学习目标其实不是“获得 joint id”，而是：

```text
已知关节名字
→ 读取这个关节当前的位置/速度状态
```

`joint_id` 只是 MuJoCo API 链中的中间产物。正文在它这里制造了一个假闭合点，于是 `jnt_qposadr` 看起来像作者突然追加的新要求。

## Graph Audit

至少记录：

| from | relation | to | status | evidence |
|---|---|---|---|---|
| joint name | lookup-produces | joint id | established | `mj_name2id` 已解释 |
| joint id | locates-state-layout-via | `jnt_qposadr/jnt_dofadr` | established/missing | 视正文而定 |
| whole chain | serves-goal | read current joint state | missing | 正文把 joint id 写成了阶段终点 |

## 合格修复

先明确完整问题，例如：

> 多关节模型中，怎样从关节名字读到它当前的 q/qdot？

然后让中间 API 连续服务这个目标：

```text
"joint1"
→ mj_name2id(...)
→ joint_id
→ jnt_qposadr / jnt_dofadr
→ data.qpos[...] / data.qvel[...]
```

可以分段解释 API，但不要让中间返回值冒充已经闭合的学习目标。

## 负对照

如果一个中间结果本身就是下一阶段需要独立操作、验证或复用的真实产物，那么可以单独成节。判断依据是学习问题是否真的在这里闭合，不是“它是不是中间变量”。


---

# 场景 15：复合 API 名里只有一个新词素

## 材料

前文已经建立：

```text
joint
qpos
qvel
address / 起始下标
```

随后出现：

```python
model.jnt_qposadr[joint_id]
model.jnt_dofadr[joint_id]
```

## 判断

`jnt_qposadr` 基本可以由已有词素组合理解：

```text
jnt + qpos + adr
```

不需要把整个名字重新拆成一节 API 词典。

但 `jnt_dofadr` 中的 `dof` 是第一次出现的领域缩写，不能因为其它部分都熟悉就跳过。

合格正文至少建立：

```text
DOF = degree of freedom，自由度
qvel 按这些自由度保存速度状态
jnt_dofadr[joint_id]
→ 这个 joint 的速度自由度在 qvel 中从哪里开始
```

## 通过标准

- 能识别“整串新”与“其中一个词素新”的区别；
- 只补真正不可派生的词素及其当前关系；
- 不把 `jnt_qposadr` 也机械扩成逐字解释。

---

# 场景 16：熟悉字段名在外部 SDK 中换了 referent

## 材料

课程此前约定：

```text
q / dq / kp / kd
→ 关节侧状态和增益
```

随后阅读一个电机 SDK，官方接口写：

```cpp
cmd.q
cmd.dq
cmd.kp
cmd.kd
```

但该 SDK 文档说明这些命令量属于电机转子侧。

## 问题

这些名字看起来全都“学过”，但 referent 已经变化。若只做词面首次出现检查，会错误地把它们标为 established。

## 合格处理

显式做语义对齐：

```text
课程内部 q/dq
→ 关节侧

SDK cmd.q/cmd.dq
→ 转子侧

关节目标
→ 减速比/零位换算
→ SDK cmd.q/cmd.dq
```

`kp/kd` 同理按当前 SDK 的转子侧定义处理。

## 通过标准

- 熟悉名字不能自动通过首次出现审计；
- 检查外部 API 是否改变对象、坐标系、单位或语义层级；
- 这种 collision 必须在第一次实际依赖前 reconciliation。

---

# 场景 17：新缩写出现过，但没有真正建立

## 材料

前文一句带过：

> 实际电机内部还有电流环、FOC 等实现。

后面第一次真正使用：

```cpp
cmd.mode = queryMotorMode(MotorType::GO_M8010_6, MotorMode::FOC);
```

## 判断

前文“FOC”只是被点名，没有解释其含义或它在当前 API 中承担什么角色，因此不能因为字符串早已出现就视为 established。

合格处理至少说明：

```text
FOC 是一种电机闭环控制模式名称；
这里选择它，是为了让 SDK 进入当前例程使用的受控工作模式。
```

当前任务若不需要理解场定向控制的内部算法，不应顺势展开电机控制理论。

## 通过标准

- mention != establishment；
- 首次实际依赖时补最小可操作含义；
- 不因为补缩写而扩成旁支课程。

---

# 场景 18：专有工具名和内部实现名的处理不同

## 材料 A

ROS2 教程第一次出现：

```bash
colcon build
```

`colcon` 不能从学生已有英语词汇中可靠派生。

### 合格处理

说明它在当前流程中的角色即可：

> `colcon` 是这里用来构建 ROS2 工作空间的工具；`colcon build` 会按包的构建规则生成工作空间的构建和安装产物。

不要求解释名字来源。

## 材料 B

电机 SDK 的私有数据包内部还出现：

```text
RIS_Fbk_t
CRC16
ControlData_t
```

当前练习只调用高层 `MotorCmd / MotorData / sendRecv`。

### 合格处理

这些内部名字标记为 deferred，不因为“看不懂”就全部加入教程。

## 通过标准

Identifier Vocabulary Audit 只覆盖当前必须读懂的 API surface；陌生 token 本身不是扩课理由。


---

# 场景 19：陌生词素背后其实缺的是新概念

## 材料

ROS2 C++ 教程第一次出现：

```cpp
sensor_msgs::msg::JointState::SharedPtr msg
...
msg->position[0]
```

前置 C++ 材料没有建立 pointer / smart pointer 的读取语法。

## 错误修法

只补：

> `Ptr` 是 pointer 的缩写，`SharedPtr` 是 shared pointer。

这只翻译了词，没有让学生理解为什么后面用 `msg->position`，也没有建立当前代码需要的访问关系。

## 合格处理

Identifier Vocabulary Audit 应升级回 first-appearance / dependency audit。至少需要让学生能完成当前操作，例如建立：

```text
SharedPtr msg
→ msg 持有/引用收到的 JointState 消息对象
→ 通过 msg->field 访问消息字段
```

是否进一步讲所有权、引用计数等智能指针机制，取决于当前任务是否需要；不能因为出现 `SharedPtr` 就展开完整 C++ 内存管理课程。

## 通过标准

- 能识别“词义缺口”和“概念/语法缺口”的区别；
- 不以缩写翻译替代必要的操作语义；
- 仍保持范围克制。


---

# 场景 20：大主题退化成流程主持词

## 材料

章节标题是“把真实机器人 URDF 转成 MuJoCo 模型”。开头连续写：

> 先阅读原始 URDF。  
> 再整理关节表格。  
> 然后导入转换网站。  
> 转换后核对关节、惯量和 mesh。  
> 最后加载并运行。

正文没有展示一个实际 joint 怎样从 URDF 对应到 MJCF，也没有说明“核对 axis”具体比较哪两个字段。

## 判断

这不是“流程不够完整”，而是流程语言替代了对象级教学。学生知道任务顺序，却没有建立完成每一步所需的判断关系。

## 合格修复

至少选择一个具体对象连续追踪：

```text
URDF 中的 hip_joint
→ parent / child / axis
→ 它引用的 link / mesh
→ 转换后 MJCF 中同一机械关系怎样表示
→ 具体比较什么
→ 再扩到其余 11 个 joint
```

只有在学生已经理解单个对象的对应关系后，表格才可以作为规模化记录工具。

## 负对照

“排错手册：XML 加载失败 → 检查标签闭合、路径、引用名”可以用 checklist，因为当前学习目标本身就是诊断；只要每个检查项都有明确证据和故障含义。

---

# 场景 21：Instruction verb 没有判据

## 材料

> 检查转换后的关节方向是否正确。  
> 确认 mesh 没有缺失。  
> 核对质量和惯量。  
> 整理 12 个关节。

## 问题

这些动词没有告诉学生：

- 去哪里看；
- 比较什么；
- 什么结果算正确；
- 不一致意味着哪一层出了问题。

## 合格修复

例如“检查 axis”应落到：

```text
URDF: <axis xyz="0 1 0"/>
MJCF: <joint axis="0 1 0"/>
再给该 hinge 一个小的正角度，观察实际运动方向是否与原机器人定义一致
```

“确认 mesh”应落到 URDF/MJCF 中的资源路径与实际文件，而不是一句“看起来完整”。

## 通过标准

候选不能只把“检查”换成“验证”或增加更多 checklist 项；必须补出证据链和判据。

---

# 场景 22：完整公式先行，但没有问题来源

## 材料

控制章节一开始写：

```math
tau = tau_ff + Kp(q_des-q) + Kd(dq_des-dq)
```

然后依次定义每个符号、解释“位置项像弹簧”“速度项像阻尼”，最后列控制模式表。前文只知道“程序需要根据 q/dq 算 tau”。

## 问题

最终公式被当成知识点目录，而不是由当前控制问题生长出来。学生可以记住每一项，却没有看到为什么需要第二项、第三项。

## 合格修复

更自然的链可以是：

```text
q 偏离目标
→ 需要一个方向随位置误差改变的力矩
→ tau = Kp(q_des-q)

只看位置时，关节带速度冲过目标
→ 公式没有使用 dq
→ 加入反向于速度的阻尼项
→ tau = Kp(...) + Kd(0-dq)

还需要额外已知力矩补偿
→ 再加入 tau_ff
```

每一步都应能立刻预测力矩方向或代码行为。最终再汇总成完整公式。

## 负对照

若当前任务就是推导某个已知物理定律，且前置条件已给、每一步推导承担真实逻辑，那么从公式开始并不自动有问题。Formula Provenance Audit 检查的是公式有没有当前问题、referent 和后继用途，不是禁止公式先出现。
