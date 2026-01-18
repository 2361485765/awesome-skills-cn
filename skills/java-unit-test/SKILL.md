---
name: java-unit-test
description: 为 Java 方法生成高质量的 JUnit 5 + Mockito 单元测试代码，遵循 G-W-T 结构，覆盖正常流程、边界条件和异常场景。
---

# Java 单元测试生成技能

为 Java 方法自动生成高质量的单元测试代码，使用 JUnit 5 和 Mockito 框架。

## When to Use

- 用户要求编写单元测试、生成单元测试、写测试用例
- 用户提到 unit test 或 测试方法
- 需要为指定的 Java 方法创建测试类或测试方法

## Instructions

### 执行流程

1. 分析目标代码：读取目标类源代码，定位目标方法，分析方法签名、访问修饰符、依赖组件和分支逻辑
2. 设计测试用例：设计至少 3 个测试场景（Happy Path、Edge Case、Exception）
3. 生成测试代码：按照下述规则生成符合规范的测试代码

### 核心规则

#### 规则 1: G-W-T 结构

代码逻辑必须严格遵循 Given -> When -> Then 结构：
- Given: 准备测试数据和 Mock 行为
- When: 调用目标方法
- Then: 验证结果和交互

通过空行分隔三个阶段，不添加 // given // when // then 注释。

#### 规则 2: Mock 规范

- 普通对象使用 @Mock 注解或 Mockito.mock()
- 静态方法 Mock 必须使用 try-with-resources 包裹 Mockito.mockStatic，防止内存泄漏
- 测试类添加 @ExtendWith(MockitoExtension.class) 注解

#### 规则 3: 私有方法测试

使用 Java 原生反射机制：
- Method.getDeclaredMethod() 获取方法
- Method.setAccessible(true) 设置可访问
- Method.invoke() 调用方法

#### 规则 4: @DisplayName 命名规范

每个测试方法必须添加 @DisplayName 注解，格式：测试[功能]_当[条件]时_预期[结果]

示例：
- 测试获取用户_当用户存在时_返回用户信息
- 测试创建订单_当库存不足时_返回失败结果

#### 规则 5: 覆盖率要求

必须提供至少 3 个独立测试用例：
- Happy Path: 正常业务流程
- Edge Case: 边界条件（空列表、Null值、边界值）
- Exception/Failure: 异常或失败逻辑分支

#### 规则 6: 验证逻辑

- 使用 Assertions 验证返回值（assertNotNull、assertEquals、assertTrue、assertThrows）
- 使用 verify(mock, times(n)) 验证关键依赖方法的调用次数

#### 规则 7: 简洁原则

- 直接 Mock 输入数据，简单直接
- 使用 any()、anyString()、anyLong() 等匹配器简化 Mock
- 避免继承目标类并重写方法
- 避免创建不必要的测试工具类
- 避免过度 Mock（只 Mock 必要的依赖）

### 项目特定规则

#### Protobuf 类处理

本项目中 Pb 开头的类（如 PbEssLocation、PbEssRobot）是 Protobuf 自动生成的：
- 基本类型字段有默认值（int=0, boolean=false），不会为 null
- 对象类型字段返回默认实例，不会返回 null
- getter 方法不返回 null
- 仍需检查数组长度：if (pbLocation.getLinkCount() > 0)

#### EssModelContext Map 访问

EssModelContext.get().xxxMap.get(key) 可能返回 null，测试时需要 Mock 或判空。