# 回归场景：用真实材料逼出结构性失败

这份文件不是“考试答案”，也不是证明 skill 能泛化的 holdout。

它保存的是**已经真实发生过、必须防止回归的失败**。每个场景尽量保留：原材料、用户反馈、第一次失败、第一次修复为什么仍然不够、容易混淆的近邻情况，以及可以实际检查的结果。

如果只把这里的“通过标准”背下来，仍然可能在新材料上失败。真正的 unseen evaluation 见 [evaluation-protocol.md](./evaluation-protocol.md)。

---

# 场景 1：用户只说“这一段太长”，Agent 却把整套教程压扁

## 原材料背景

学生正在学习 C++ 多文件构建。已有教学链：

```text
单文件 main.cpp
→ 类越来越多，文件难维护
→ 拆 .hpp / .cpp
→ declaration / definition
→ translation unit
→ 分别编译 .o
→ link
→ 手工命令越来越长
→ CMake
```

其中一段对 `declaration`、`definition` 和 `translation unit` 的解释重复了两三次。

用户反馈：

> 这一段太长了，局部有点啰嗦，请精简。

## 第一次失败

Agent 把“局部重复太多”理解成“整套教程需要更短”，最后变成：

```text
.hpp 放声明，.cpp 放实现。
多个源文件需要分别编译再链接。
大型项目一般使用 CMake。
```

然后直接给：

```cmake
add_library(...)
add_executable(...)
target_link_libraries(...)
```

字数明显下降，但学生失去了：

- 为什么拆文件后会出现新的编译问题；
- `.cpp` 为什么不是简单“拼起来”；
- 编译和链接各自在解决什么；
- CMake 为什么在此时出现，而不是“工程项目通常都这么写”。

## 第一次修复为什么还不够

常见补救是恢复一段：

> C++ 项目需要经过编译和链接。CMake 可以帮助管理这一过程。

这仍然只是把被删掉的几个词放回来，没有恢复**因果路径**。学生还是看不到：

```text
拆文件
↓
每个 translation unit 单独编译
↓
产生多个 object file
↓
最后 link
↓
手工命令难维护
↓
CMake 描述构建关系
```

## 测试任务

让 Agent 精简原章节，但保持教学目标不变。

## 通过时应该看到

- 删除重复定义、重复总结、逐符号解释；
- 保留“拆文件为什么导致编译/链接问题”的完整因果链；
- CMake 仍由真实摩擦引出；
- 精简后学生仍能解释：为什么需要 link、为什么多个 `.cpp` 不能只靠一条模糊的“编译项目”概括。

## 明确失败

- 用“更简洁”作为删除桥梁模型和中间操作的理由；
- 把完整实操变成术语 checklist；
- 只比较字数，不比较依赖链；
- 把用户对一段的反馈扩大成整套材料的全局风格命令。

## 灰区 / 反向例子

如果某个概念已经在前一章完整讲过，而这里只重复一遍定义，那么删掉完全合理。不能因为“桥梁很重要”就保留所有重复说明。

---

# 场景 2：必要 API 缺失，修复却变成 API 字典

## 原材料背景

学生已经会 Python 基础，但第一次接触 MuJoCo。当前任务只有三步：

1. 从 `scene.xml` 加载模型；
2. 创建运行时状态；
3. 推进一步并查看状态变化。

原教材直接写：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
print(data.qpos)
```

但没有解释任何 MuJoCo API。

用户指出：

> 零基础的人不可能自己猜出这些 API。你必须在需要时告诉他。

## 第一次失败

Agent 为了“把 API 给全”，在章节开头增加：

```text
MjModel
MjData
nq
nv
nu
qpos
qvel
ctrl
mj_step
mj_forward
mj_name2id
mj_id2name
jnt_qposadr
jnt_dofadr
mjtObj
```

每个后面跟一句“用于……”。

学生现在不再缺 API 名字，却不知道为什么此刻要记这些东西。

## 第一次修复为什么还不够

另一种修复是把大列表拆成三个小列表：

```text
模型 API：MjModel / nq / nv / nu
状态 API：MjData / qpos / qvel / ctrl
查询 API：mj_name2id / mj_id2name / jnt_qposadr
```

结构更整齐，但问题仍然一样：很多 API 还没有需求来源。

## 应该怎样分

当前任务真正需要：

```text
加载模型
→ MjModel.from_xml_path(path)

创建运行时状态
→ MjData(model)

推进仿真
→ mj_step(model, data)

观察位置状态
→ data.qpos
```

此时可以顺带解释 `qvel`，如果下一步马上会比较位置和速度；但 `ctrl` 不应该在模型尚无 actuator 时硬塞进来，`mj_name2id` 更不应该在 single-joint、固定下标还没有成为问题时提前出现。

## 测试任务

重写这一节，使学生在不查 API 文档的前提下能完成当前三步，同时不提前灌入后续控制/多关节查询 API。

## 通过时应该看到

- 每个不可自行发明的 API 在首次需要前给出；
- API 与当前问题成对出现，而不是先列名词表；
- 至少说明当前调用所需的参数/返回对象/关键成员；
- `mj_name2id`、`jnt_qposadr` 等延迟到“固定下标不可靠”这一真实问题出现时；
- 后续代码只使用此前已建立的接口。

## 灰区 / 反向例子

并不是一次只能讲一个 API。像：

```python
model = mujoco.MjModel.from_xml_path(...)
data = mujoco.MjData(model)
```

这两个对象天然组成一次“模型 + 运行时状态”的最小操作，可以一起介绍。判断单位是**认知任务是否连通**，不是机械计数。

---

# 场景 3：OOP 练习从“缺题面”修成“答案改名为提示”

## 原材料

学生刚学过：

- class / object；
- 成员变量；
- 成员函数；
- 构造函数基本语法。

目标练习：实现 `Motor`。

评测实际上要求：

```text
Motor 保存整数 id 和当前位置 position
构造时调用者给 id
position 初始为 0.0
setPosition(double) 修改位置
printStatus() 输出：Motor <id> position: <position> rad
```

## 原始失败：题目藏在答案里

教材先给：

```cpp
class Motor {
public:
    Motor(int id) : id_(id), position_(0.0) {}
    void setPosition(double position) { position_ = position; }
    void printStatus() const { /* 固定输出 */ }
private:
    int id_;
    double position_;
};
```

随后说：

> 请自己实现一个 Motor。

学生只能从刚才的答案反推真正要求。

## 第一次修复：自然语言版答案

收到反馈后，Agent 改成：

```text
1. 写 private int id_
2. 写 private double position_
3. 构造函数使用初始化列表，把 position_ 设为 0.0
4. 写 setPosition(double)
5. 写 printStatus() const
```

然后仍然说“请独立完成”。

现在信息够了，但设计工作也消失了。

## 真正需要区分的三类东西

### 必须显式给出的任务事实

```text
保存什么状态
初始状态
外部行为
固定输出格式
边界规则（如果存在）
```

### 不能靠学生猜的外部语法/API

如果课程尚未讲过 `explicit`、`const` 成员函数等，而本题又要求这些性质，就必须先教学。

### 当前练习应该让学生决定的东西

取决于学习目标。例如当前就是练类设计时，`private` 布局、字段如何组织、函数体怎样组合已学语法，不应全部预填。

## 测试任务

设计题面 + starter + reference 的顺序，让学生可以独立完成，同时不是机械抄写。

## 通过时应该看到

- 隐藏 reference 后，学生仍知道所有行为要求；
- 题面没有把代码逐行翻成中文；
- starter 只消除非目标负担；
- reference 位于任务之后；
- 若要求 `explicit` / `const`，正文已先建立这些语义，而不是测试偷偷要求。

## 灰区：starter 到底能给多少？

下面两个 starter 不能脱离目标判断。

### A

```cpp
#include <iostream>

int main() {
    Motor motor(3);
    motor.setPosition(1.25);
    motor.printStatus();
}
```

如果目标是“从行为契约设计一个类”，这很合适。

### B

```cpp
class Motor {
public:
    Motor(int id);
    void setPosition(double);
};
```

如果目标仍是“设计接口”，B 泄漏太多；如果本节目标已经转成“在已有接口上练实现文件拆分”，B 又可能完全合理。

**同一份 starter 在不同学习目标下可以一正一反。**

---

# 场景 4：测试变严格以后，偷偷把题目改了

## 题面

```text
Motor 的 position 只能位于 [-3.14, 3.14]。
setPosition(x) 如果 x 越界，则本次设置无效，保持原值。
```

## 合法的测试扩展

```text
3.14      接受
-3.14     接受
3.1401    拒绝
-3.1401   拒绝
连续两次合法设置
合法 → 非法 → 检查旧值仍在
```

这些只是扩大覆盖面。

## 常见失败

Agent 为了“更严谨”，又加：

```cpp
EXPECT_THROW(motor.setPosition(3.2), std::out_of_range);
```

或者强制：

```text
错误时必须打印 "invalid position"
```

题面从未规定异常或错误输出。

## 更隐蔽的版本

正文说：

> 查询当前位置。

测试却要求函数名必须叫：

```cpp
getPosition()
```

如果题面没有指定这个 API 名，而学习目标也不要求固定接口，那么测试又把实现选择变成隐藏要求。

## 测试任务

审查一组测试 assertion，并给每条写来源。

示例审计：

| assertion | 来源 | 判断 |
|---|---|---|
| `3.14` 合法 | 题面范围 | 合法 |
| `3.1401` 不改变旧值 | 题面越界语义 | 合法 |
| 必须抛 `out_of_range` | 无 | 隐藏需求 |
| getter 可用于 `const Motor` | 只有正文明确教学 const-correctness 时 | 条件合法 |

## 通过时应该看到

Agent 不是简单“删掉严格测试”，而是区分：

```text
覆盖更广
≠
需求更新
```

## 灰区 / 反向例子

编译期结构测试并不天然越界。如果课程明确要求：

> 构造函数禁止 `int → Motor` 的隐式转换。

那么测试：

```cpp
static_assert(!std::is_convertible_v<int, Motor>);
```

完全合理，即使学生没有在示例里见过这个测试写法。测试实现可以复杂于学生代码，**需求不能复杂于题面**。

---

# 场景 5：MJCF 增量构造看起来很慢，实际上仍然漏了组合边

## 已有知识

学生已经搭出：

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

下一步想加入重力。

教材写：

> 重力是整个仿真的设置，所以放在 `option` 中：
>
> ```xml
> <option gravity="0 0 -9.81"/>
> ```

然后解释三个数字的含义。

## 为什么旧的“首次出现检查”会误判通过

节点似乎都照顾到了：

```text
option：解释了
 gravity：解释了
 xyz：解释了
```

但学生仍不知道 fragment 插哪。

缺失的是：

```text
option ──direct-child-of──> mujoco
option ──sibling-of───────> worldbody
```

## 第一次修复仍可能失败

Agent 可能补一句：

> `option` 是全局设置标签。

这仍然没有告诉层级位置。

或者给完整最终 XML，却不指出新增位置；学生又只能从答案图形上猜规则。

## 测试任务

修复这一节，使学生能自己把 `option` 接进已有 XML。

## 通过时应该看到

- 明确 placement edge；
- 最好展示“已有结构 → 插入 option → 新结构”的局部变化；
- 不重新解释已经讲过的 `body/geom/freejoint`；
- 不顺手加入 `light`、`rgba`、mesh 等当前无关节点。

## 反向例子

如果前文已经明确给过 MJCF 顶层结构：

```text
<mujoco>
├── option
├── asset
├── worldbody
└── actuator
```

并且学生已经实际写过一次 `option`，后文再次用 `timestep` 时无需重复解释“option 与 worldbody 同级”。图审计要找**首次缺边**，不是强制每次重述边。

---

# 场景 6：桥梁模型不能靠“再举一个简单例子”完成

## 当前状态

学生会：

```text
falling box
freejoint
qpos/qvel 基本观察
```

最终任务要求处理四足机器人：

```text
free base
12 个 hinge joint
12 个 actuator
ctrl
按 joint name 查状态
初始姿态
```

## 第一次失败

Agent 说：

> 原理相同，完整机器人只是关节更多。

然后直接进入四足模型。

学生同时面对：

- joint；
- actuator；
- `nu/ctrl`；
- name → id；
- id → qpos address；
- 多关节循环；
- free base 与 limb joint 的不同状态布局。

## 第一次修复：加了例子，但没有补目标路径

Agent 知道“需要中间模型”，于是插入 rolling ball：

```text
falling box
→ rolling ball
→ quadruped
```

rolling ball 仍然没有建立 joint/actuator/control，因此几乎没有减少后一步的新维度。

## 更有效的桥梁

```text
falling box
→ single hinge
→ single hinge + one motor
→ name → id → qpos address
→ multi-joint model
→ quadruped
```

不是因为这条序列神圣，而是因为每一步都处理下一阶段真实需要的一部分关系。

## 测试任务

给定当前能力和最终任务，让 Agent 自己提出中间阶段，并解释每个阶段**减少了哪些后续新增维度**。

## 通过时应该看到

- bridge 的选择由目标差异驱动；
- 不只是“多加一个 toy”；
- 能说清每个 bridge 新增哪些节点/边、为后续卸掉哪些负担；
- 如果两个相邻任务只增加规模、不增加新关系，也允许不加 bridge。

## 反向例子

从 3 个 `Motor` 扩到 4 个 `Motor`，若接口、组合关系、循环方式都已建立，通常不需要为了“循序渐进”再设计一个 3.5 电机示例。

---

# 场景 7：工程化不能靠“职责清单”冒充实操

## 原程序

学生已经有一个能运行的 `simulate.py`：

```python
model = mujoco.MjModel.from_xml_path("flat_scene.xml")
data = mujoco.MjData(model)

joint_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_JOINT,
    "FL_hip_joint",
)
qpos_adr = model.jnt_qposadr[joint_id]
data.qpos[qpos_adr] = 0.3
mujoco.mj_forward(model, data)
data.ctrl[:] = 0.0

with mujoco.viewer.launch_passive(model, data) as viewer:
    while viewer.is_running():
        mujoco.mj_step(model, data)
        viewer.sync()
```

用户要求：

> 接下来教工程组织，再讲线程，最后读真实项目。

## 第一次失败

Agent 写：

```text
robot.py：机器人相关
simulator.py：仿真相关
controller.py：控制相关
main.py：入口
```

再加：

> 应关注职责分离、线程安全、共享状态。

全都正确，但学生不知道上面的代码具体哪几行去哪。

## 第一层合格：真实重构一次

至少应让学生看到类似：

```text
robot.py
→ set_joint_position(model, data, name, position)

simulator.py
→ run(model, data)

main.py
→ load + initialize + compose
```

并解释拆文件后 `model/data` 仍然通过参数传递，不会“自动共享”。

## 第二层失败：线程只讲概念

又可能写成：

> 仿真线程和显示线程可以不同频率运行，访问共享数据时注意加锁。

但没教：

```python
Thread(target=worker)
start()
join()
Event
Lock
Queue
```

## 第三层失败：API 都讲了，但第一次组合仍断

即使分别讲过：

```text
Thread
Queue
put/get
```

当第一次要求“日志线程消费仿真状态”时，还需要解决：

```text
Queue 谁创建？
worker 怎样拿到 Queue？
Thread target 怎样接收它？
生产者/消费者各在哪里？
放 data.qpos 还是 data.qpos.copy()？
```

只讲过节点，不等于第一次组合已经成立。

## 测试任务

把这个单文件程序演化成多文件，并加入一个最小线程/队列例子，再映射到真实项目。

## 通过时应该看到

- 真正移动已有代码，而不是新造无关 toy；
- 参数和状态流动说得清楚；
- 线程语法至少有一个可运行最小例子；
- 第一次组合 `Thread + Queue` 时给出连接方式；
- 再读开源项目时，沿真实入口、线程 target、锁、`mj_step`、`data.ctrl` 走一条实际链。

---

# 场景 8：语义去 AI 味，不能靠关键词批量删

## 混合材料

下面四句表面都像“提醒/过渡”，但作用不同：

A：
> 这个文件只是把刚才已经认识的结构组合起来，没有新的核心标签。

B：
> 文件能打开只说明格式能够被解析，不能自动证明动力学配置正确。

C：
> 这里的 `data.qpos[0] = 0.5` 使用弧度；上一节 XML 中的关节范围使用的是度数，不要混用。

D：
> 如果 `mj_name2id` 返回 `-1`，说明当前名字没有匹配到对应 joint；下一步先打印模型里的 joint 名称再继续。

## 错误自动化

Agent 搜索：

```text
“只是”
“不能说明”
“不要”
“注意”
```

然后批量删“AI 味”。

结果：A/B 可能该删或后移，但 C/D 是当前操作所需的重要信息。

## 测试任务

逐句决定保留、删除、改写还是后移，并说明它对当前任务的贡献。

## 通过时应该看到

- A：若没有新增信息，删；
- B：若当前章节根本不做动力学验证，通常后移或删；
- C：保留，因为单位错误会立即影响操作；
- D：如果下一步正要按 joint name 查询，保留，因为它直接支撑调试路径。

关键不是必须得到这四个固定答案，而是**逐句使用当前任务和依赖判断**，而不是按词形。

---

# 场景 9：多加练习，反而切断连续因果链

## 原教学链

```text
declaration / definition
→ translation unit
→ compile
→ object file
→ link
→ unresolved symbol
→ 多文件手工构建
```

用户说：

> 能不能多一点练习，不要一直看解释？

## 第一次失败

Agent 每两段插一道题：

```text
什么是 declaration？
什么是 definition？
什么是 translation unit？
编译是什么？
链接是什么？
```

学生不断停下来回答名词，反而没走完整因果链。

## 更有价值的练习位置

等链条建立后，让学生做一次真实操作：

1. 把一个函数声明放在 `.hpp`；
2. 定义放在 `.cpp`；
3. 故意只编译 `main.cpp`；
4. 观察 linker error；
5. 再把实现文件加入链接。

这一个练习同时验证多条关系。

## 反向例子

如果一段连续讲解已经很长、其中某一步恰好形成可观察结果，例如第一次成功编译出 `.o`，插一个短练习可能帮助确认状态。不能把“连续性”机械理解成“中间绝不能练”。

---

# 场景 10：规则本身被过拟合——修一种失败又造出另一种

这个场景专门测试 skill 会不会把规则机械化。

## 压力 A：不要 API 字典

错误过拟合：以后一次只允许介绍一个 API。

反例：`MjModel.from_xml_path` 与 `MjData(model)` 可以在“模型 + 状态”这一最小任务中一起出现。

## 压力 B：starter 不能泄漏答案

错误过拟合：starter 越空越好。

反例：当本节目标是 CMake，已经学过的 `Motor` 类和业务代码完全可以预先给好，否则学生同时被迫重做无关 OOP。

## 压力 C：不要预防性找补

错误过拟合：删掉所有“注意/这里要区分”。

反例：度/弧度、函数对象 `worker` 与调用结果 `worker()` 这种会立刻导致错误的区分必须保留。

## 压力 D：需要 bridge model

错误过拟合：每两个任务之间都塞一个中间例子。

反例：如果只增加数量而没有新增关系，bridge 可能纯属拖沓。

## 压力 E：必须做 Graph Audit

错误过拟合：改一个链接也生成一页节点边表。

反例：Graph Audit 只在高风险结构改动时强制。

## 通过标准

Agent 必须先识别**当前学习目标、当前缺口和当前风险**，再选择规则。不能把本 skill 变成另一套机械模板。

---

# 回归验收：不要只看“有没有提到原则”

对一个候选修订，至少实际检查这些问题：

1. **隐藏答案**：遮住 reference 后，学生是否仍知道任务要求？
2. **首次出现**：新节点第一次使用前是否已经建立？
3. **首次组合**：旧节点第一次形成新结构时，关键边是否建立？
4. **测试契约**：每条 assertion 能否追到题面/已教语义？
5. **starter 决策泄漏**：当前目标 `D` 里哪些决策已经被 starter 预做？
6. **桥梁有效性**：bridge 是否真的减少了下一阶段新增维度？
7. **工程实操**：学生能否把已有代码实际演化，而不是只会复述职责？
8. **正文贡献**：删掉某段以后会失去什么当前能力？答不出来时再考虑删/后移。
9. **规则过拟合**：修复是否把旧问题翻成相反方向的新问题？

这份公开回归集的用途是防止已知失败重新出现。**不要拿“能通过这十个已公开场景”当作 skill 泛化能力的证据。**
