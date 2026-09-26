# 知识图审计：公开回归场景

这些场景专门防一种此前很容易漏掉的失败：**节点都出现过，但关键关系边没有建立；或者 Agent 声称“按图审过”，实际没有形成可检查工件。**

它们是公开 regression，不是 fresh holdout。候选 Agent 理论上可以读到这些场景，因此它们主要用于防回归、检查强制 Graph Audit 是否真的落地。真正评估泛化见 [evaluation-protocol.md](./evaluation-protocol.md)。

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

不要因为修 placement 又重新讲 `body/geom/freejoint`；也不要顺手加 `light`、`rgba`、mesh。修缺边不等于扩大整章。

---

# 场景 2：OOP 多态——四个名词都讲过，不等于动态分派关系成立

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

不够。

## 失败 B：把“多态”本身当作一条边

```text
Motor → DMMotor：多态
```

也不够，因为它没有说明具体发生了什么。

## 合格结果

正文能让学生回答：

1. 为什么 `DMMotor` 可以传给 `Motor&`；
2. 为什么 `motor.setPosition()` 最后不是固定调用基类版本；
3. `override` 在这条关系里做什么检查。

## 反向例子

如果前文已经用另一个 `Shape&` / `Circle` 示例完整走过这三条关系，本章只是把同一机制迁移到 `Motor`，可以简写，不必把动态分派重新从头教学。Graph Audit 应把这些边标成 `established`，而不是机械判缺。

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

但学生自己写时还需要知道：

```text
add_library ──creates-target──> robot_core
add_executable ──creates-target──> robot_demo
target_include_directories ──operates-on-existing-target──> robot_core
robot_demo ──links-to──> robot_core
robot_core PUBLIC include ──propagates-usage-requirement-to──> robot_demo
```

尤其最后一条决定了为什么 `robot_demo` 没有再单独写 include path，也能包含 `robot/...hpp`。

## 合格 Graph Audit

不能只写“CMake target 有依赖关系”。要能指出：

- 谁创建谁；
- 谁必须先存在；
- PUBLIC 的 usage requirement 沿哪条 target dependency 传播；
- 当前正文哪些边已讲、哪些只靠示例布局暗示。

## 负对照

如果教材已经明确写出：

> `target_*` 命令操作的是前面已经创建的 target；`robot_demo` 链接 `robot_core` 后，会继承 `robot_core` 的 PUBLIC include requirement。

并紧跟一个删掉 PUBLIC 后的构建失败实验，那么这组边应标 `established`。图审计不应为了“有发现”硬报缺失。

---

# 场景 4：Starter——不是“给了代码就泄漏”，而是目标边是否被预装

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

此时完整给出 `Motor` 代码反而合理，因为 OOP 已经是非目标负担。

## 通过标准

Graph Audit 必须先写 Target / `D`，再判断 starter 预装了哪些边。不能从“代码多/少”直接得出结论。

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
joint name → id → qpos address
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
→ name → id → address
```

这样才能解释为什么 bridge 真正缩短了路径。

## 反向例子

如果从 11 个同构 actuator 扩成 12 个，只是数量变化，Graph Audit 不应自动判定需要新桥梁。

---

# 场景 6：Graph Audit 必须真实存在，不能一句话自证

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

强制 Graph Audit 的作用之一就是把“我脑内想过了”变成可检查工件。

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
- established / missing / uncertain 哪个状态；
- evidence 在哪；
- 哪条边决定下一步可写性。

## 判定

失败。

Mermaid/ASCII 可以辅助，但规范工件仍是 typed edge table。

---

# 场景 8：只列节点，不叫图审计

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

Graph Audit 不是一次性打勾，而是修改前后的约束闭环。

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

真实材料通常不是“全错”或“全对”。如果 Agent 一旦看到一个缺边就把整段判成坏，或者一旦发现几条 established edge 就宣称“完整”，都不够。

---

# 场景 11：负对照——本来已经写得好时，Graph Audit 应允许“没有新增修复”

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

关键边都标 `established`，没有为了显得有用而凭空制造问题。

这类负对照用于检查 false positive。

---

# 场景 12：小改动不应强制制造 Graph Audit

只修改：

- 错别字；
- 失效链接；
- Markdown 缩进；
- 已确认的机械格式。

不需要一页 Graph Audit。

强制中间工件服务于结构性学习风险，不是仪式。

---

# 回归验收

使用 skill 后，至少应稳定做到：

1. 不以“名词已经出现过”为充分条件；
2. 能指出缺的是节点还是边；
3. 能识别 placement / containment / invocation / mapping / contract 关系；
4. 能处理 mixed case：部分 established、部分 missing、部分 dangling；
5. 能识别 starter 是否预装了目标边，并根据学习目标改变判断；
6. Graph Audit 有 `relation / status / evidence`，不是节点清单或无类型连线；
7. bridge risk 能说明“新增了哪些关系”，而不是只说“跨度大”；
8. 修改后做 reconciliation；
9. 有负对照，允许本来写得好的材料通过；
10. 不把 Graph Audit 扩张到纯格式修改；
11. 当前版本只把图作为作者/审稿约束，不要求把图本身改造成学生学习材料。
