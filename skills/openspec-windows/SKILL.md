---
name: openspec-windows
description: 在 Windows PowerShell 环境下正确使用 OpenSpec 命令，处理常见错误和项目初始化问题。
---

# OpenSpec Windows PowerShell 使用技能

在 Windows PowerShell 环境下正确使用 OpenSpec 命令，避免常见错误。

## When to Use

- 用户使用 `/openspec-proposal` 命令
- 用户要求执行 openspec 相关操作
- 需要在 Windows 环境下创建或管理 OpenSpec 变更提案

## Instructions

### 一、已知问题和解决方案

#### 问题 1：PowerShell 自动补全脚本语法错误

**现象**：每次执行 openspec 命令时，先输出一堆红色错误信息（中文乱码），然后命令才正常执行。

**错误示例**：
```
位于 C:\Users\xxx\Documents\PowerShell\OpenSpecCompletion.ps1:43 字符: 91
+ ... onfig"; Description="View and modify global OpenSpec configuration"},
+                                                                          ~
所需的表达式缺少逗号后面的表达式。
```

**原因**：`OpenSpecCompletion.ps1` 文件中数组定义的最后一个元素有尾随逗号，PowerShell 不支持尾随逗号语法。

**解决方案**（三选一）：

1. **方案 A：修复自动补全脚本（推荐）**
   
   修改 `C:\Users\xxx\Documents\PowerShell\OpenSpecCompletion.ps1` 文件，删除所有数组最后一个元素的尾随逗号。
   
   修复前：
   ```powershell
   $commands = @(
       @{Name="init"; Description="..."},
       @{Name="config"; Description="..."},  # ← 尾随逗号，错误！
   )
   ```
   
   修复后：
   ```powershell
   $commands = @(
       @{Name="init"; Description="..."},
       @{Name="config"; Description="..."}   # ← 删除尾随逗号
   )
   ```

2. **方案 B：删除自动补全脚本**
   
   ```powershell
   Remove-Item "C:\Users\xxx\Documents\PowerShell\OpenSpecCompletion.ps1"
   ```
   
   然后重启 PowerShell。

3. **方案 C：忽略错误继续使用**
   
   错误不影响命令执行，只是输出信息有干扰。可以继续使用，命令会正常执行。

---

#### 问题 2：项目未初始化 OpenSpec

**现象**：执行 `openspec list` 等命令时报错：
```
× Error: No OpenSpec changes directory found. Run 'openspec init' first.
```

**解决方案**：

1. **检查项目是否需要 OpenSpec**
   
   如果用户的目标不是创建 OpenSpec 变更提案，而是其他任务（如创建 Cursor skill），则不需要初始化 OpenSpec，直接跳过相关命令。

2. **如果确实需要 OpenSpec，执行初始化**
   
   ```powershell
   openspec init
   ```
   
   这将在项目根目录创建 `openspec/` 目录结构。

---

### 二、正确的执行流程

在执行 `/openspec-proposal` 命令时，按以下流程操作：

#### Step 1：检查项目状态

```powershell
# 检查 openspec 目录是否存在
Test-Path "openspec"
```

如果不存在，有两个选择：
- 需要 OpenSpec：执行 `openspec init`
- 不需要 OpenSpec：跳过 openspec 命令，直接完成用户的实际目标

#### Step 2：执行 openspec 命令

如果需要使用 openspec，忽略 PowerShell 自动补全的错误信息，继续执行：

```powershell
# 列出现有变更
openspec list

# 列出规格
openspec list --specs

# 验证变更
openspec validate <change-id> --strict
```

#### Step 3：处理命令输出

- 忽略开头的 PowerShell 补全脚本错误（红色文字）
- 关注命令实际输出（在错误信息之后）

---

### 三、常用 OpenSpec 命令参考

| 命令 | 说明 |
|-----|------|
| `openspec init` | 初始化项目 OpenSpec |
| `openspec list` | 列出所有变更提案 |
| `openspec list --specs` | 列出所有规格 |
| `openspec show <id>` | 显示变更/规格详情 |
| `openspec validate <id>` | 验证变更提案 |
| `openspec validate <id> --strict` | 严格模式验证 |

---

### 四、创建变更提案的目录结构

```
openspec/
├── AGENTS.md                    # OpenSpec 约定说明
├── project.md                   # 项目概述
├── changes/
│   └── <change-id>/
│       ├── proposal.md          # 提案说明
│       ├── tasks.md             # 任务列表
│       ├── design.md            # 设计文档（可选）
│       └── specs/
│           └── <capability>/
│               └── spec.md      # 规格增量
└── specs/
    └── <capability>/
        └── spec.md              # 主规格文件
```

---

### 五、变更提案命名规范

使用 **动词开头** 的 kebab-case 格式：

✅ 正确：
- `add-user-authentication`
- `fix-npe-in-robot-service`
- `create-cursor-skill-for-code-fix`

❌ 错误：
- `user-authentication`（缺少动词）
- `addUserAuthentication`（不是 kebab-case）

---

### 六、特殊场景处理

#### 场景 1：用户目标不需要 OpenSpec

当用户使用 `/openspec-proposal` 命令，但实际目标是：
- 创建 Cursor skill
- 修复代码
- 其他不涉及 OpenSpec 的任务

**处理方式**：
1. 识别用户的真实目标
2. 跳过 openspec 命令
3. 直接完成用户的实际任务
4. 不要强行初始化 OpenSpec

#### 场景 2：openspec 命令执行但有错误输出

**处理方式**：
1. 检查错误是否为 PowerShell 补全脚本错误（固定格式的语法错误）
2. 如果是，忽略这些错误
3. 检查命令实际输出是否成功
4. 只报告真正的业务错误

---

### 七、PowerShell 环境注意事项

1. **路径分隔符**：Windows 使用 `\`，但 PowerShell 也支持 `/`
2. **编码问题**：错误信息可能显示为乱码（GBK/UTF-8 编码冲突）
3. **执行策略**：如果脚本无法执行，可能需要 `Set-ExecutionPolicy RemoteSigned`
4. **命令成功判断**：以 `Exit code: 0` 为准，不以是否有错误输出为准
