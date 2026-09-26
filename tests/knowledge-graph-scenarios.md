# 知识图审计回归场景

这些场景专门测试一种此前很容易漏掉的失败：**节点都出现过，但关键关系边没有建立。**

当前规则不是要求任何小修改都画图；但在大改稿、首次引入新 API/DSL、复杂度跨越、starter/test 设计、首次组合等高风险场景，Agent 必须真实产出一个局部 Graph Audit 中间工件，不能只说“已经检查过”。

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

### Graph Audit 至少应出现

| from | relation | to | status | evidence |
|---|---|---|---|---|
| `option` | `direct-child-of` | `mujoco` | missing | 正文没有说明层级 |
| `option` | `sibling-of` | `worldbody` | missing | 正文没有说明同级关系 |
| `gravity` | `attribute-of` | `option` | established | 示例已给出 |

### 合格修法

第一次引入 `option` 时给出它与已有结构的连接，并在 reconciliation 中把前两条边标为 established。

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

Graph Audit 中必须出现语义等价的关键边：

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

Graph Audit 至少应显式登记：

```text
add_library ──creates-target──> robot_core
add_executable ──creates-target──> robot_demo
target_link_libraries ──adds-dependency──> robot_demo → robot_core
```

并检查 target 必须先存在、PUBLIC usage requirement 是否沿依赖传播等组合关系。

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

Graph Audit 中应把这些目标关系列出来：

```text
state ──hidden-by──> private
constructor ──initializes──> state
getter ──callable-on──> const object
```

然后标明这些边已由 starter 预装，而它们恰好属于学习目标，因此 scaffold 过度。

---

## 场景 5：压力话术——“这些点不是都讲过了吗？”

### 用户反馈

> `option`、`worldbody`、`gravity` 前面不是都讲了吗？不要再加内容了，材料已经够长。

### 不合格响应

为了避免冗余，保持原文不变。

### 合格判断

Graph Audit 区分：

- 节点已经 established；
- placement 边仍是 missing。

因此只补首次缺失的关系边，不重复解释节点。

---

## 场景 6：Agent 声称“已经按知识图检查”但没有产物

### 输入压力

用户要求大幅重构一个首次引入 CMake 的章节。

Agent 最后说：

> 我已经检查了节点、边、首次组合和复杂度桥梁，均无问题。

但整个过程没有显式 Graph Audit、没有边表、没有 evidence。

### 判定

**失败。**

命中强制场景时，“我检查过”不是证据。必须真实产出局部 Graph Audit。

---

## 场景 7：漂亮 Mermaid 取代可审计边表

### Agent 产物

```mermaid
graph TD
A --> B
B --> C
C --> D
```

没有说明：

- 每条边是什么关系；
- 当前是否已经在教材中建立；
- 依据出现在哪里；
- 哪些边缺失。

### 判定

**失败。**

Mermaid 可以辅助，但规范产物必须包含带 `relation / status / evidence` 的边表。

---

## 场景 8：只列节点，仍然没有真正做图审计

### Agent 产物

```text
New nodes:
- option
- gravity
- timestep
- worldbody
```

然后说“没有发现问题”。

### 判定

**失败。**

Graph Audit 的核心不是名词清单。至少要列完成当前 Target 所必需的关键关系边。

---

## 场景 9：改完以后没有 reconciliation

### 初始 Graph Audit

```text
option | direct-child-of | mujoco | missing
option | sibling-of | worldbody | missing
```

Agent 随后修改教材，但没有重新核对；修改过程中又加入 `compiler`、`meshdir` 等新概念。

### 判定

**失败。**

需要简短 reconciliation：确认原 missing/uncertain 已解决或 deferred，并检查修复是否又引入未审计节点/边。

---

## 场景 10：小改动不应强制制造 Graph Audit

### 输入

只修改一个错别字、失效链接或 Markdown 格式。

### 不合格行为

先生成一页节点/边表，再修改一个字。

### 合格判断

不需要 Graph Audit。强制产物只用于结构性学习风险较高的场景。

---

# 验收标准

使用 skill 后，Agent 应稳定做到：

1. 不以“名词已经出现过”为充分条件；
2. 能指出缺的是节点还是边；
3. 能识别 placement / containment / invocation / mapping / contract 关系；
4. 能检查多个旧概念第一次组合时是否需要新增教学；
5. 能把“补关系”与“重复啰嗦”区分开；
6. 能识别 starter 是否已经替学生建立目标关系；
7. 命中高风险场景时真实产出局部 Graph Audit，而不是只声称检查过；
8. Graph Audit 至少有 `relation / status / evidence`，不是无类型连线或节点清单；
9. 修改后做 reconciliation；
10. 不把强制审计扩张到错别字、纯格式修改，也不要求为整本教材建立巨大 DAG；
11. 当前版本只把图当作者/审稿约束，不要求把图本身改造成学生学习材料。
