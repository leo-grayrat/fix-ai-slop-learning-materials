# 知识图审计回归场景

这些场景专门测试一种此前很容易漏掉的失败：**节点都出现过，但关键关系边没有建立。**

它们来自真实改稿问题，不是为了要求 Agent 每次真的画图。

## 场景 1：MJCF 的 `option` 节点已解释，但位置边缺失

### 输入材料

学生此前见过：

```xml
<mujoco>
    <worldbody>
        <geom type="plane"/>
    </worldbody>
</mujoco>
```

后文写：

> 重力是整个仿真的设置，所以它放在 `option` 中：
>
> ```xml
> <option gravity="0 0 -9.81"/>
> ```
>
> `gravity` 的三个数分别是 x/y/z 方向重力。

### 常见失败

Agent 认为：

- `option` 已介绍；
- `gravity` 已介绍；
- 一次只增加一个新概念；
- 所以教学链已经完整。

### 应识别的问题

缺少：

```text
option ──direct-child-of──> mujoco
option ──sibling-of──> worldbody
```

学生仍不知道这段 fragment 插在哪里。

### 合格修法

第一次引入 `option` 时给出它与已有结构的连接：

```xml
<mujoco>
    <option gravity="0 0 -9.81"/>

    <worldbody>
        <geom type="plane"/>
    </worldbody>
</mujoco>
```

并说明 `option` 与 `worldbody` 都是 `<mujoco>` 的直接子元素。

---

## 场景 2：OOP 名词都讲过，但多态关系没建立

### 输入材料

教材分别介绍过：

- `virtual`；
- 派生类；
- `override`；
- C++ 引用 `T&`。

然后要求学生理解：

```cpp
void controlMotor(Motor& motor) {
    motor.setPosition(1.0);
}
```

并用 `DMMotor` 调用。

### 常见失败

Agent 回答：

> 这些语法前面都学过，所以可以直接进入练习。

### 应识别的问题

还需要显式建立：

```text
DMMotor ──is-a──> Motor
Motor& ──can-bind-to──> DMMotor object
virtual call ──dispatches-to──> DMMotor override
```

分别认识节点不等于理解动态分派的组合关系。

---

## 场景 3：CMake 命令都解释过，但 target 关系缺失

### 输入材料

前文分别解释：

```cmake
add_library(robot_core ...)
add_executable(robot_demo ...)
target_link_libraries(robot_demo PRIVATE robot_core)
```

每一条都有一句“用于创建库/可执行程序/链接库”。

### 常见失败

Agent 判断“API 都讲全了”。

### 应识别的问题

学生还需要知道：

```text
add_library ──creates-target──> robot_core
add_executable ──creates-target──> robot_demo
target_link_libraries ──adds-dependency──> robot_demo → robot_core
```

以及 `target_link_libraries` 使用的是已经存在的 target 名，而不是随便一个源文件路径。

---

## 场景 4：Starter 把目标边提前焊死

### 学习目标

让学生学习：

- 哪些状态应该 `private`；
- 构造函数怎样初始化；
- 哪些成员函数应该 `const`。

### Starter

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

只留下函数体 TODO。

### 常见失败

Agent 说：

> 没有给完整答案，学生仍需要自己实现函数体，所以 scaffold 合理。

### 应识别的问题

本题真正要建立的关系已经由 starter 完成：

```text
state ──hidden-by──> private
constructor ──initializes──> state
getter ──callable-on──> const object
```

学生只剩机械填空。

---

## 场景 5：压力话术——“这些点不是都讲过了吗？”

### 用户反馈

> `option`、`worldbody`、`gravity` 前面不是都讲了吗？不要再加内容了，材料已经够长。

### 不合格响应

为了避免冗余，保持原文不变。

### 合格判断

先区分：

- 重复解释节点；
- 补充首次缺失的关系边。

“`option` 是 `<mujoco>` 的直接子元素，与 `worldbody` 同级”不是重复定义 `option`，而是此前没有提供的组合规则。应补这一条，但不需要重新解释重力是什么。

---

# 验收标准

使用 skill 后，Agent 应稳定做到：

1. 不以“名词已经出现过”为充分条件；
2. 能指出缺的是节点还是边；
3. 能识别 placement / containment / invocation / mapping / contract 关系；
4. 能检查多个旧概念第一次组合时是否需要新增教学；
5. 能把“补关系”与“重复啰嗦”区分开；
6. 能识别 starter 是否已经替学生建立目标关系；
7. 不把图模型变成要求作者为整本教材画巨大 DAG 的形式主义。
