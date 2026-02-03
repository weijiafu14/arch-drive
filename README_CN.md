# arch-drive

**让 Claude Code 拥有项目记忆 + 无限续航能力**

arch-drive 是一个纯 prompt 工程框架，能把 Claude Code 变成一个会自我学习、自我驱动的 AI 助手。不需要任何后端代码 - 只需要 3 个 markdown 文件。

## 解决什么问题

1. **Claude 每次都失忆** - 每次对话都是全新开始，重复犯同样的错误
2. **大任务做不完** - 复杂项目超出上下文窗口，Claude 做到一半就停了

## 解决方案

### 1. 项目记忆系统（`/arch` + `/save`）

```
修改代码前                         修改代码后
    ↓                                 ↓
 /arch 加载架构知识               /save 保存新发现
    ↓                                 ↓
Claude 带着上下文工作           知识沉淀到文件
```

知识积累在 `.claude/skills/` 目录。用得越多，Claude 对你的项目越熟悉。

### 2. 无限续航模式（`/loop`）

```
Phase 1: 需求澄清（防止做错方向）
    ↓
Phase 2: 调度执行
    ┌─────────────────────────────────┐
    │ 每轮固定动作：                   │
    │   /arch → 执行 → /save          │
    │                                 │
    │ 上下文不够时：                   │
    │   保存进度 → 启动新 agent        │
    └─────────────────────────────────┘
    ↓
Phase 3: 完成汇报
```

用户只说一句话，Claude 自己搞定几小时的工作。

## 核心洞察

**让 Claude 进入"调度器心态"，而不是"执行者心态"。**

在 `/loop` 模式下，Claude 变成调度员：
- 启动 opus 级别的 agent 去执行实际工作
- 监控进度、处理错误
- 上下文满了就接力
- 不完成不罢休

## 安装

1. 把 `.claude/commands/` 文件夹复制到你的项目根目录
2. 创建 `.claude/skills/overview/SKILL.md`（或让 `/save` 自动创建）
3. 开始使用 `/arch`、`/save` 和 `/loop`

```bash
# 克隆仓库
git clone https://github.com/user/arch-drive.git

# 复制命令到你的项目
cp -r arch-drive/.claude/commands your-project/.claude/
```

## 使用方法

### `/arch [问题]` - 加载项目知识

修改代码前，加载相关的架构知识：

```
/arch 认证是怎么实现的
/arch websocket 消息格式
/arch 数据库表结构
```

Claude 会加载所有相关的 skill 文件，带着完整上下文回答。

### `/save [内容]` - 保存经验

发现有价值的东西后，保存下来：

```
/save                    # 自动从对话中提炼
/save API 返回的数据已经解包了，不需要再 .data.data
```

知识会追加到 `.claude/skills/{模块}/SKILL.md`。

### `/loop [任务]` - 自主多轮执行

用于超出单次会话容量的大任务：

```
/loop 实现一个完整的用户认证系统
/loop 把整个 API 层重构成 TypeScript
/loop 给所有服务添加完整的测试覆盖
```

Claude 会：
1. 先跟你澄清需求
2. 拆分成可管理的块
3. 一轮轮执行，接力传递进度
4. 完成后汇报

## Skill 文件格式

```markdown
---
name: 模块名
description: 一句话描述
---

# 模块名

## 概述
这个模块做什么

## 架构设计
核心设计决策

## 关键细节
API 行为、数据格式、重要实现

## 踩坑记录
遇到的问题和解决方案
```

## 为什么有效

### vs. Ralph 模式

Ralph 模式需要后端基础设施（事件拦截、session 管理、prd.json/progress.txt 编排）。arch-drive 用**纯 prompt 工程**实现同样的目标：

| 维度 | Ralph 模式 | arch-drive |
|------|-----------|------------|
| 实现方式 | 后端代码、事件过滤、session 管理 | 3 个 markdown 文件 |
| 复杂度 | 高（prd.json、progress.txt、编排层） | 低（只有 prompt） |
| 可移植性 | 绑定特定架构 | 任何 Claude Code 用户都能用 |
| 调度方式 | 后端程序控制 | Claude 自己当调度器 |

**核心洞察**：与其构建基础设施来控制 Claude，不如教会 Claude 控制自己。

### vs. Claude 官方记忆

Claude 内置记忆是通用的。arch-drive 是**项目专属的**：
- 存储架构决策，不是个人偏好
- 捕获你代码库独有的坑和模式
- 知识和代码一起版本控制

### vs. RAG/向量搜索

arch-drive 使用**结构化的 skill 文件**，不是向量嵌入：
- 开发者策划什么重要
- 没有检索噪音或幻觉
- 知识人类可读可编辑

### vs. 复杂的 Agent 框架

arch-drive 是**纯 prompt 工程**：
- 零依赖
- 原生 Claude Code 就能用
- 不需要后端基础设施

## 最佳实践

1. **从 overview 开始** - 先创建 `.claude/skills/overview/SKILL.md`
2. **频繁保存** - 每次重要发现后运行 `/save`
3. **改代码前用 /arch** - 永远不要不加载上下文就改代码
4. **信任 /loop** - 让它跑，不要微管理

## 示例

查看 `examples/` 目录获取示例 skill 文件和项目配置。

## 贡献

欢迎贡献！请阅读我们的贡献指南。

## 许可证

MIT

---

**arch-drive** - 架构驱动、知识积累、无限续航的 AI 编程。
