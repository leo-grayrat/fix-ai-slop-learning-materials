# 完整转写案例

这里保留两个并列主案例：OOP 与 MuJoCo。它们解决的是不同类型的 AI 教材失败。

- OOP：任务要求、练习、starter、测试、参考答案怎样构成一份可独立完成的课程契约；
- MuJoCo：复杂外部 API、描述语言、中间模型、工程化和开源项目阅读怎样按依赖逐层建立。

---

# 案例一：OOP 培训材料

## 1. 原始坏版本：答案先于题目

假设学生刚学过 `class` 和对象，教材第一次出现 `Motor` 就给：

```cpp
class Motor {
public:
    Motor(int id) : id_(id), position_(0.0) {}

    void setPosition(double position)
    {
        position_ = position;
    }

    void printStatus() const
    {
        std::cout << "Motor " << id_
                  << " position: " << position_
                  << " rad" << std::endl;
    }

private:
    int id_;
    double position_;
};
```

然后教材说：

> 现在请自己写一个 `Motor` 类。

这道题表面上很正常，实际无法独立完成。

学生此前没有任何理由知道：

- 必须保存 `id`；
- 必须保存 `position`；
- `position` 初始值必须为 0；
- 方法要叫 `setPosition`；
- 还需要 `printStatus`；
- 输出中必须包含 `Motor`、编号、`position:`、`rad`。

这些都不是 C++ 语言知识，而是题目的外部事实 `R`。

学生只有看过答案以后才知道真正题目。

## 2. requirements-first：先定义行为契约

更合理的写法是先给任务事实：

> 编写一个 `Motor` 类表示一个电机。
>
> - 每个电机保存一个整数编号 `id` 和当前位置 `position`；
> - 创建电机时由调用者给出编号，位置从 `0.0` 开始；
> - 提供 `setPosition(double)` 修改当前位置；
> - 提供 `printStatus()` 输出电机编号和当前位置；
> - 输出格式为：`Motor <id> position: <position> rad`。

如果课程此前已经教过：

- 类定义；
- 成员变量；
- 成员函数；
- 构造函数基本语法；

那么这些要求已经足够学生开始设计。

此时不要再马上给：

```cpp
private:
    int id_;
    double position_;
```

因为“怎样把这些状态组织进类”正是当前练习的一部分。

## 3. 好 starter 与坏 starter

### 3.1 坏 starter：把设计都做完

```cpp
class Motor {
private:
    int id_;
    double position_;

public:
    explicit Motor(int id);
    void setPosition(double position);
    void printStatus() const;
};
```

然后：

```cpp
// TODO: implement methods
```

如果本节目标是学习：

- `private`；
- 构造函数；
- `const` 成员函数；

这个 starter 已经替学生完成了核心决策。

剩下的 TODO 只是把答案填进槽位。

### 3.2 更合理的 starter

可以给：

```cpp
#include <iomanip>
#include <iostream>

// 在这里定义 Motor

int main()
{
    Motor motor(3);
    motor.setPosition(1.25);
    motor.printStatus();
}
```

预期输出：

```text
Motor 3 position: 1.25 rad
```

这里 `main()` 反而是有价值的脚手架，因为它表达接口契约：

```text
Motor(int)
setPosition(double)
printStatus()
```

但类内部怎样实现仍然属于学生任务。

## 4. 为什么“要求给够”也会过头

收到“学生无法独立写”反馈后，AI 很容易改成：

```text
1. 定义 private int id_
2. 定义 private double position_
3. 写 explicit Motor(int id)
4. 初始化列表写 id_(id), position_(0.0)
5. setPosition 直接赋值
6. printStatus 用 cout 输出……
```

这已经是把 C++ 代码逐行翻译成中文。

正确区分是：

### 必须给的

```text
保存什么状态
初值是什么
有哪些外部可见行为
输入/输出格式
边界规则
必要语法/API
```

### 如果正是学习目标，就应留给学生的

```text
访问控制如何组织
字段具体排列
函数体如何写
是否提取辅助函数
怎样把已学语法组合起来
```

## 5. 封装题：测试必须和题面一致

下一节可以增加要求：

> `id` 和 `position` 不允许外部直接修改；
> `position` 只能位于 `[-3.14, 3.14]`；
> 越界调用 `setPosition` 时保持原位置不变；
> 构造函数不允许把整数隐式转换成 `Motor`；
> 查询状态的函数应可用于 `const Motor`。

现在测试可以合法覆盖：

```text
-3.14      接受
 3.14      接受
-3.1401    拒绝
 3.1401    拒绝
拒绝后旧值不变
const Motor 可调用查询接口
int 不能隐式变成 Motor
外部不能访问 id_ / position_
```

这些测试虽然比示例更广，但没有增加新需求。

反过来，如果正文只写“限制位置范围”，测试却要求“越界必须抛异常”，就是测试偷偷定义了新的错误处理语义。

## 6. 测试的四种层次

OOP 培训里，测试不应只比较 stdout。

### 行为测试

```text
setPosition 后状态改变
多个对象互不影响
不同输入都能工作
```

### 边界测试

```text
合法边界
刚越界
重复非法输入
```

### 语言/结构性质测试

```text
private 成员无法外部访问
构造函数 explicit
const 成员函数可用于 const 对象
Motor 是抽象类
Derived 确实继承 Motor
```

### 工程测试

```text
robot_core 能独立 build
robot_demo 正确链接 robot_core
完整 CMake configure/build 成功
```

但每一层都必须来自已经声明的学习目标。

## 7. 从 concrete Motor 到多态，不应按课本目录硬切

### 7.1 差的结构

```text
第 1 章 class
第 2 章 encapsulation
第 3 章 inheritance
第 4 章 polymorphism
第 5 章 composition
```

每章都定义术语、给代码、做练习，但缺乏需求关系。

### 7.2 更自然的生成链

先有一种可工作的电机：

```text
DMMotor
```

后来出现另一种实现：

```text
DMMotor
ServoMotor
```

如果上层代码分别写：

```cpp
controlDMMotor(...)
controlServoMotor(...)
```

重复开始出现。

这时才产生一个真实问题：

> 上层其实只需要“启用、设置位置、读取状态”，能不能依赖一个共同接口？

于是引出抽象基类：

```cpp
class Motor {
public:
    virtual ~Motor() = default;
    virtual void enable() = 0;
    virtual void setPosition(double position) = 0;
};
```

再让 `DMMotor`、`ServoMotor` 实现它。

此时：

```cpp
void commandMotor(Motor& motor)
```

才有实际动机：同一份上层代码通过 `Motor&` 使用不同实现。

学生看到的因果链是：

```text
多种具体实现
→ 重复上层代码
→ 共同接口
→ virtual / pure virtual
→ override
→ 通过 Motor& 动态分派
```

不是“今天到了多态章节，所以学习 virtual”。

## 8. Robot 组合也要有需求来源

当程序开始控制多个电机，才出现 `Robot`。

不要直接宣布：

> 组合优于继承，现在建立 Robot 类。

更自然：

```text
已有多个 Motor 对象
↓
需要把“机器人拥有/使用哪些电机”组织起来
↓
Robot 依赖 Motor 接口
```

这时才讨论：

- `Robot` 是否拥有 Motor 生命周期；
- 存引用、指针还是值；
- 非拥有引用要求被引用对象活得更久；
- 上层仍然只依赖 `Motor` 接口。

如果练习目标是组合与依赖关系，starter 不应提前把成员类型和生命周期策略全部决定好。

## 9. 多文件与 CMake：从摩擦长出来

### 9.1 可工作的起点

一开始：

```text
main.cpp
├── Motor class
├── method definitions
├── Robot class
└── main
```

它可以直接：

```bash
g++ main.cpp -o demo
```

### 9.2 规模变大后的摩擦

文件越来越长，不同职责混在一起。

于是先拆：

```text
include/robot/Motor.hpp
src/Motor.cpp
apps/main.cpp
```

这时自然需要解释：

```text
.hpp 中主要放 declaration
.cpp 中放 definition
每个 .cpp 是一个 translation unit
```

### 9.3 真实编译问题出现

现在不能只编：

```bash
g++ apps/main.cpp -o demo
```

因为 `Motor.cpp` 的定义没有参与链接。

先手工做一次：

```bash
g++ -Iinclude -c src/Motor.cpp -o Motor.o
g++ -Iinclude -c apps/main.cpp -o main.o
g++ Motor.o main.o -o demo
```

学生这时才有“compile”和“link”的实际经验。

### 9.4 CMake 的需求终于出现

源文件继续增加后，手工维护命令变麻烦。

这时引入：

```cmake
add_library(robot_core ...)
add_executable(robot_demo ...)
target_link_libraries(robot_demo PRIVATE robot_core)
```

这些不是凭空需要背的语法，而是在描述刚刚手工做过的关系：

```text
robot_core 由哪些源文件构成
robot_demo 由哪个 main 构成
robot_demo 依赖 robot_core
```

此时再讲 `PUBLIC/PRIVATE`，学生已经有 target 依赖可以挂载这个概念。

## 10. OOP 案例的最终审计

遮住所有参考实现，学生应仍然能够回答：

- `Motor` 必须提供什么行为；
- 哪些约束是题面要求；
- 当前章节真正由自己设计什么；
- starter 为什么只给这些；
- 测试中的每条规则来自哪里；
- 为什么后来需要抽象接口；
- 为什么 `Robot` 依赖 `Motor`；
- 为什么代码后来需要拆文件；
- 为什么拆文件以后需要 link；
- 为什么最后需要 CMake。

如果任何一步只能回答“因为教材就是这么写的”，仍然有学习链缺口。

---

# 案例二：MuJoCo 培训材料

## 1. 第一种坏版本：先给完整 XML，再解释名词

第一次见 MJCF 就给：

```xml
<mujoco model="falling_box">
    <option timestep="0.002" gravity="0 0 -9.81"/>
    <worldbody>
        <light pos="0 0 3"/>
        <geom name="floor" type="plane" size="5 5 0.1" rgba="0.8 0.8 0.8 1"/>
        <body name="box" pos="0 0 1">
            <freejoint/>
            <geom type="box" size="0.1 0.1 0.1" mass="1" rgba="0.2 0.5 0.8 1"/>
        </body>
    </worldbody>
</mujoco>
```

然后说：

```text
option 是全局设置
worldbody 是世界
geom 是几何体
body 是刚体
freejoint 是自由关节
```

对初学者仍然相当于一次丢一万行。

他同时需要理解：

- XML 开闭标签；
- 自闭合标签；
- 一个标签多个属性；
- 嵌套；
- MJCF 层级；
- `option`；
- `gravity` 为什么有三个数；
- `geom`；
- `body`；
- `freejoint`；
- `size` 的含义；
- `rgba`、`light` 等当前非核心信息。

代码块绝对行数不长，但首次未知量过多。

## 2. 增量构造 falling box

### 第一步：只认识 XML 根节点

```xml
<mujoco>
</mujoco>
```

此时只讲：

```text
<mujoco> 开始
</mujoco> 结束
中间属于这个模型
```

再讲属性：

```xml
<mujoco model="example">
</mujoco>
```

然后只用一个虚构短标签说明多个属性和 `/>`。

### 第二步：世界容器

```xml
<mujoco>
    <worldbody>
    </worldbody>
</mujoco>
```

现在有明确需求：要放“世界里的东西”。

### 第三步：地面

```xml
<geom type="plane" size="5 5 0.1"/>
```

只引入：

- `geom`；
- `type`；
- 当前 `plane` 的 `size`。

### 第四步：一个有位置的刚体

```xml
<body name="box" pos="0 0 1">
    <geom type="box" size="0.1 0.1 0.1" mass="1"/>
</body>
```

这时讲清：

```text
body = 有坐标、以后能拥有 joint 的刚体节点
geom = 挂在 body 上的几何形状
```

并解释：body 动，下面的 geom 跟着动。

### 第五步：为什么 body 还不会动

此时加入：

```xml
<freejoint/>
```

需求来源很清楚：body 有了几何形状和位置，但尚未有自由度。

### 第六步：为什么 gravity 在 option

直到现在物体已经“能动”，才需要让它自动下落：

```xml
<option gravity="0 0 -9.81"/>
```

解释：

```text
gravity 影响整个物理世界
所以属于全局 option
而不是某个 body
```

再加入：

```xml
<option timestep="0.002" gravity="0 0 -9.81"/>
```

学生这时已经懂同一标签可有多个属性，也知道这两个都是全局仿真设置。

完整 falling box 到这里才出现。

## 3. starter 也必须遵守首次出现原则

如果正文只讲了：

```text
plane
box
body
freejoint
option
```

starter 不应偷偷多出：

```text
light
rgba
capsule
fromto
texture/material
```

“starter 能运行”不是优先级最高的目标；首个 starter 应尽量只包含当前已建立的概念。

## 4. 第二种坏版本：API 没给 → 一次列全

第一次 Python 章节就列：

```text
MjModel
MjData
nq
nv
nu
qpos
qvel
ctrl
time
mj_step
mj_forward
mj_name2id
mj_id2name
jnt_qposadr
jnt_dofadr
```

形式上很完整，实际仍然像手册。

更好的链：

```text
需要加载 XML
→ MjModel.from_xml_path

需要保存当前状态
→ MjData
→ qpos / qvel

需要让时间向前
→ mj_step

需要可视化
→ Viewer

需要直接修改初始状态
→ mj_forward
```

到这里都不应该提前出现 `ctrl`，因为模型还没有 actuator。

## 5. 为什么必须增加 single joint

falling box 只有 free body；最终机器狗一次出现：

```text
12 个 hinge
12 个 actuator
qpos 地址
joint name
ctrl
```

这不是“原理一样所以直接上”可以解决的。

桥梁模型：

```text
固定 base
└── link
    └── one hinge
```

先得到：

```text
nq = 1
nv = 1
nu = 0
qpos[0] = joint angle
qvel[0] = joint velocity
```

学生肉眼可以把 XML 中一个 `joint1` 和一个数组位置对应起来。

## 6. actuator 再单独增加

原 single joint 没 actuator：

```text
nu = 0
ctrl = []
```

然后只加入最小：

```xml
<actuator>
    <motor joint="joint1"/>
</actuator>
```

重新加载：

```text
nu = 1
ctrl = [0]
```

再做：

```python
data.ctrl[0] = 1.0
mujoco.mj_step(model, data)
```

此时学生亲自走完：

```text
joint
→ actuator
→ ctrl
→ dynamics
→ qpos/qvel change
```

最后四足机器人只是把已见机制重复到更多关节。

## 7. 多关节以后才需要 name → id → address

single joint 写 `qpos[0]` 没问题。

完整机器狗不能依赖魔法下标，这时产生需求：

> 某个实际名字的 joint 在 qpos 的哪里？

于是按三步引入：

```text
joint name
→ mj_name2id
→ joint id
→ jnt_qposadr
→ qpos address
```

然后再反向使用 `mj_id2name` 枚举模型。

API 在这里有明确问题承载，不再是词汇表。

## 8. 完整机器狗的实施过程不能压成 checklist

差版本：

```text
转换 URDF
加 actuator
建平地
设 qpos
ctrl=0
运行
```

每一项都对，但不能指导一个初学者实际完成。

更完整的过程需要包括：

```text
先读最小 URDF link/joint 例子
→ 去真实 URDF 找 joint/parent/child/axis/limit
→ 转 MJCF
→ 单独 Viewer 检查模型
→ 检查 mesh asset/path
→ 打印实际 joint 名
→ 验证 nq/nv
→ 添加 actuator
→ 验证 nu/ctrl
→ 建 flat scene
→ 给 freejoint 命名并定位 base qpos
→ 一次只调一个腿部 joint
→ 确认正负方向
→ 再整理全套初始角
→ mj_forward 检查初始姿态
→ ctrl[:] = 0
→ mj_step
→ 根据 qvel/Viewer 判断稳定
```

这不是为了写得长，而是因为每一步消除一种真实未知量。

## 9. 工程化章节不能只讲“模块职责”

学生已经有可运行 `simulate.py`，应该拿它真实拆：

```text
robot.py
    set_joint_position(...)

simulator.py
    run(...)

main.py
    load + initialize + run
```

这样能看到：

- 原来哪几行被提取；
- `model/data` 怎样通过参数传；
- import 后各文件如何组合。

新造 `print_robot_name()` 虽然能教 `import`，却没有教“如何重构我现在这份程序”。

## 10. 多线程要先教会写

不能只说：

```text
仿真高频
显示低频
I/O 阻塞
注意线程安全
```

至少要走：

```python
thread = Thread(target=worker)
thread.start()
thread.join()
```

再走：

```text
Event → 停止持续线程
Lock  → 保护共享 MjData
Queue → 传状态副本
```

然后才讨论：

```text
SimulationThread
PhysicsViewerThread
通信线程
日志线程
```

## 11. 真实开源项目阅读必须走一遍真实链

以 Unitree 官方 `unitree_mujoco` Python 版本为例，可以实际追：

```text
README 运行命令
→ simulate_python/unitree_mujoco.py
→ import config
→ config.ROBOT_SCENE
→ MjModel / MjData / Viewer
→ Thread(target=SimulationThread)
→ Thread(target=PhysicsViewerThread)
→ SimulationThread 中 mj_step
→ PhysicsViewerThread 中 viewer.sync
→ 共享数据用 threading.Lock
→ UnitreeSdk2Bridge
→ LowCmdHandler
→ mj_data.ctrl
```

这一步真正示范：

- 怎么找入口；
- 怎么看 Thread target；
- 怎么追共享状态；
- 怎么从 callback 找到控制输入。

之后再让学生自己继续追其它状态发布路径。

## 12. MuJoCo 案例的最终审计

学生进入完整机器狗任务以前，应已经亲自理解过：

```text
XML 基本结构
body / geom / joint
freejoint
qpos / qvel
MjModel / MjData
mj_step
Viewer
single hinge
actuator
ctrl
name → id → address
```

如果完整机器狗是这些已建立概念的组合，它就可学。

如果完整机器狗仍然第一次引入其中一半概念，前面的“循序渐进”只是形式。

---

# 两个案例共同揭示的东西

OOP 和 MuJoCo 看起来很不同，但 AI 失败方式高度一致：

| OOP | MuJoCo | 共同问题 |
|---|---|---|
| 完整 Motor 先出现 | 完整 MJCF 先出现 | 答案/成品先于需求与组成部分 |
| starter 搭好 class 结构 | starter 偷塞未讲 XML | 脚手架替学生完成学习目标 |
| 测试隐藏边界语义 | API/模型藏必要结构 | 真正任务契约藏在别处 |
| concrete → polymorphism 跳太快 | box → quadruped 跳太快 | 缺桥梁层 |
| 直接给标准 CMake 工程 | 直接讲线程架构 | 工程知识没有由真实摩擦产生 |
| “读代码结构” | “README→入口→调用链” | 正确建议代替实际教学 |

因此 skill 的核心不应该写成“OOP 应该这样讲”或“MuJoCo 应该这样讲”。真正可复用的原则是：

> **让每一个新要求、新概念、新 API、新工程结构都有可追溯的来源；让学生做当前真正需要训练的决策；让完整答案只作为结果和校对，而不是题目的隐形说明书。**
