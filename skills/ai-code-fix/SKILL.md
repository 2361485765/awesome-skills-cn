---
name: ai-code-fix
description: 根据 AI 扫描报告修复 Java 代码中的空指针(NPE)、数组越界等风险，支持批量处理和报告校验。
---

# AI 代码扫描问题修复技能

根据 AI 静态分析报告，批量修复 Java 代码中的空指针(NPE)、数组越界等潜在风险。

## When to Use

- 用户提供 AI 扫描报告目录/文件，要求修复代码问题
- 用户提到 NPE 修复、空指针修复、数组越界修复
- 用户提到静态分析报告、代码扫描报告

## Instructions

### 一、执行流程

```
1. 读取报告 → 2. 校验报告结论 → 3. 读取源码 → 4. 分析风险 → 5. 执行修复 → 6. 生成汇总
```

#### Step 1: 批量读取报告

- 读取用户提供的目录下所有扫描报告文件
- 解析每个报告中的：文件路径、行号、代码片段、问题描述、AI 结论

#### Step 2: 校验报告结论（关键步骤）

**必须校验 AI 报告中的结论是否正确**，发现以下情况时必须停止并告知用户：

| 错误类型 | 示例 | 处理方式 |
|---------|------|---------|
| 误报 Protobuf 类 NPE | 报告称 `pbRobot.getPosition()` 可能为 null | 告知用户这是误报，Pb 类 getter 不返回 null |
| 逻辑判断错误 | 报告称某变量可能为 null，但上文已有非空校验 | 告知用户该风险点已有防护 |
| 代码片段不匹配 | 报告中的代码与实际源码不一致 | 告知用户报告可能过时 |
| 修复建议不合理 | 建议的修复方式会破坏业务逻辑 | 告知用户并提供更合理的方案 |

**输出格式**（发现问题时）：
```
⚠️ 报告校验发现问题

文件: xxx.java
行号: 123
报告结论: [AI 报告的原始结论]
实际情况: [经过分析的实际情况]
建议: [跳过/修改方案/其他建议]

请确认是否继续处理该问题？(y/n/skip)
```

#### Step 3: 读取源文件并分析

- 打开报告中指出的源文件
- 定位到具体代码行，阅读上下文（前后各 20 行）
- 判断风险真实性

#### Step 4: 执行修复

根据风险类型选择修复策略（详见下方修复策略章节）

#### Step 5: 生成汇总报告

输出 Markdown 格式修复汇总（详见下方报告格式章节）

---

### 二、Protobuf 类特殊处理规则（重要！）

本项目中 **PbEss 开头的类**（如 `PbEssLocation`、`PbEssRobot`、`PbEssXYZ`）是由 Protobuf 自动生成的，具有以下特性：

| 特性 | 说明 |
|-----|------|
| 基本类型字段 | 有默认值（int=0, boolean=false），**不会为 null** |
| 对象类型字段 | 返回默认实例，**不会返回 null** |
| 集合字段 | 返回空集合，**不会返回 null** |
| getter 方法 | **不返回 null**（如 `getPointCode()`、`getPosition()`） |

#### 正确处理方式

```java
// ❌ 错误：Pb 类的 getter 不需要判 null
if (pbRobot.getPosition() != null) {  // 多余的判断
    doSomething(pbRobot.getPosition());
}

// ✅ 正确：直接使用 Pb 类的 getter
PbEssXYZ position = pbRobot.getPosition();  // 不会为 null

// ⚠️ 注意：仍需对非 Pb 类的中间节点判 null
Optional.ofNullable(EssModelContext.get().robotMap.get(code))  // Map.get() 可能返回 null
    .map(RobotWrap::getRobot)  // RobotWrap 可能为 null
    .map(PbEssRobot::getPosition)  // Pb 类 getter 不会返回 null
    .orElse(null);

// ⚠️ 注意：仍需检查数组/集合边界
if (pbLocation.getLinkCount() > 0) {  // 检查数组长度
    PbEssLocation.Link link = pbLocation.getLink(0);  // 安全访问
}
```

#### 如何识别 Protobuf 类

1. 类名以 `PbEss` 开头
2. 导入路径包含 `com.hairoutech.proto.ess`
3. 类是由 `.proto` 文件生成的

---

### 三、修复策略优先级

#### 优先级 1：参数校验（适用于 public 方法入口）

```java
public void someMethod(Object param) {
    // 参数校验
    if (param == null) {
        log.warn("someMethod: param is null");
        return;  // 或抛出 IllegalArgumentException
    }
    // 原有逻辑
}
```

#### 优先级 2：对象非空检查（适用于可选依赖）

```java
// 检查可选对象是否已初始化
if (optionalObject != null) {
    optionalObject.doSomething();
} else {
    log.warn("optionalObject is null, skipping operation");
}
```

#### 优先级 3：使用工具类判空（项目规范）

```java
// 集合判空 - 使用 CollectionUtils
if (CollectionUtils.isEmpty(list)) {
    log.warn("list is empty");
    return;
}

// Map 判空 - 使用 MapUtils
if (MapUtils.isEmpty(map)) {
    log.warn("map is empty");
    return;
}

// 对象判空 - 使用 Objects
if (Objects.isNull(obj)) {
    log.warn("obj is null");
    return;
}
```

#### 优先级 4：Map 访问后检查 null

```java
// EssModelContext 的 Map 访问模式
EssModelContext.LocationWrap locationWrap = EssModelContext.get().locationMap.get(locationCode);
if (locationWrap == null) {
    log.warn("locationWrap not found for locationCode: {}", locationCode);
    return;
}
```

#### 优先级 5：数组边界检查

```java
// 数组访问前检查长度
if (array != null && array.length > 0) {
    element = array[0];
} else {
    log.warn("array is null or empty");
}

// locationWrap.getLinkedPointWraps() 返回数组
if (locationWrap.getLinkedPointWraps() != null 
        && locationWrap.getLinkedPointWraps().length > 0) {
    PointWrap pointWrap = locationWrap.getLinkedPointWraps()[0];
}
```

#### 优先级 6：配置驱动对象检查

```java
// 根据配置动态初始化的对象（如 v2Actor、各种 Adapter），使用前必须检查
if (v2Actor != null) {
    v2Actor.tell(message);
} else {
    log.warn("v2Actor is null, skipping message processing");
}
```

---

### 四、异常处理策略

| 场景 | 处理方式 | 示例 |
|-----|---------|------|
| 必需参数为 null | 抛出 IllegalArgumentException | `throw new IllegalArgumentException("param cannot be null")` |
| 可选参数为 null | 记录 warn 日志并返回默认值 | `log.warn("..."); return defaultValue;` |
| 内部对象为 null | 记录 warn 日志并跳过操作 | `log.warn("..."); return;` |
| 配置驱动对象为 null | 记录 warn 日志，不执行操作 | `if (obj != null) { ... } else { log.warn(...); }` |

---

### 五、代码风格规范

#### 5.1 日志规范

- **优先使用 traceV2**（如果项目中有该框架）
- 日志内容使用**英文**
- 日志格式：`类名.方法名: 问题描述, 关键参数: {}`

```java
log.warn("SomeClass.someMethod: param is null, skipping operation");
log.warn("SomeClass.someMethod: locationWrap not found for code: {}", locationCode);
```

#### 5.2 注释规范

- 代码注释使用**中文**
- 说明修复意图

```java
// 参数校验：避免空指针异常
if (param == null) {
    log.warn("someMethod: param is null");
    return;
}
```

#### 5.3 格式规范

- 保持原有代码风格：缩进、空格、换行与原代码一致
- 不修改无关代码
- 不重构无关逻辑

#### 5.4 导入规范

```java
import org.apache.commons.collections4.CollectionUtils;
import org.apache.commons.collections4.MapUtils;
import java.util.Objects;
```

---

### 六、常见模式识别

#### 模式 1：EssModelContext 的 Map 访问

```java
// EssModelContext.get().xxxMap.get(key) 可能返回 null
EssModelContext.LocationWrap locationWrap = EssModelContext.get().locationMap.get(locationCode);
if (locationWrap == null) {
    log.warn("locationWrap not found for locationCode: {}", locationCode);
    return;
}
// 继续使用 locationWrap
```

#### 模式 2：配置驱动的组件

```java
// 根据配置动态初始化的对象
if (someAdapter != null) {
    someAdapter.process(data);
} else {
    log.warn("Received message but adapter is null, message type: {}", 
            message.getClass().getSimpleName());
}
```

#### 模式 3：数组访问（LinkedPointWraps 等）

```java
// locationWrap.getLinkedPointWraps() 返回数组
PointWrap[] pointWraps = locationWrap.getLinkedPointWraps();
if (pointWraps != null && pointWraps.length > 0) {
    PointWrap pointWrap = pointWraps[0];
    // 使用 pointWrap
}
```

#### 模式 4：链式调用中的 null 风险

```java
// 避免链式调用，拆分为多步
SomeWrap wrap = someMap.get(key);
if (wrap == null) {
    log.warn("wrap not found for key: {}", key);
    return null;
}
SomeObject obj = wrap.getObject();
// 对于 Pb 类的 getter，不需要判 null
return obj.getValue();
```

---

### 七、修复汇总报告格式

```markdown
# NPE 风险修复汇总报告

## 修复概览
- **修复时间**: YYYY-MM-DD HH:mm
- **处理文件数**: X
- **发现问题总数**: Y
- **实际修复数**: Z
- **跳过数（误报）**: W
- **修复率**: Z/Y

## 报告校验结果

### 误报问题（已跳过）
| 文件 | 行号 | 原因 |
|-----|------|------|
| xxx.java | 123 | Pb 类 getter 不返回 null |

## 文件修复详情

### 文件: com/xxx/SomeClass.java

#### 问题 1: NPE - someMethod 第 XX 行
**问题描述**: Map.get() 返回值未判空
**修复方案**: 添加 null 检查
**修复前**:
​```java
SomeWrap wrap = map.get(key);
wrap.doSomething();
​```
**修复后**:
​```java
SomeWrap wrap = map.get(key);
if (wrap == null) {
    log.warn("SomeClass.someMethod: wrap not found for key: {}", key);
    return;
}
wrap.doSomething();
​```
**修复状态**: ✅ 已修复

## 修复策略统计
| 策略 | 数量 |
|-----|------|
| 参数校验 | X |
| 对象非空检查 | Y |
| 数组边界检查 | Z |
| Map 访问检查 | W |
```

---

### 八、注意事项

1. **不要修改无关代码**：只修复报告中指出的风险点
2. **保持代码风格一致**：缩进、命名、格式与原代码保持一致
3. **不要过度防御**：对 Pb 类的 getter 不需要判 null
4. **不要遗漏日志**：所有异常分支都要记录日志
5. **不要假设配置**：对配置驱动的组件，使用前必须判 null
6. **校验 AI 结论**：发现报告结论有误时，必须告知用户并等待确认
7. **避免链式调用**：拆分为多步，便于添加 null 检查

---

### 九、常用修复代码模板

#### 模板 1：public 方法参数校验

```java
public ReturnType methodName(ParamType param) {
    // 参数校验
    if (param == null) {
        log.warn("methodName: param is null");
        throw new IllegalArgumentException("param cannot be null");
        // 或者: return defaultValue;
    }
    // 原有逻辑
}
```

#### 模板 2：构造函数参数校验

```java
public ClassName(ParamType param) {
    // 构造函数参数校验
    if (param == null) {
        throw new IllegalArgumentException("param cannot be null");
    }
    this.param = param;
}
```

#### 模板 3：Map 访问安全化

```java
// 获取 Map 值后检查 null
WrapType wrap = map.get(key);
if (wrap == null) {
    log.warn("wrap not found for key: {}", key);
    return;
}
wrap.doSomething();
```

#### 模板 4：数组访问安全化

```java
// 检查数组非 null 且长度大于索引
if (array != null && array.length > index) {
    element = array[index];
} else {
    log.warn("array is null or index out of bounds: {}", index);
}
```

#### 模板 5：配置驱动对象检查

```java
// 检查配置驱动的可选对象
if (optionalAdapter != null) {
    optionalAdapter.process(data);
} else {
    log.warn("Received message but adapter is null, message type: {}", 
            message.getClass().getSimpleName());
}
```
