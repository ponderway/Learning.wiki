# Archify 使用指南：使用 AI Agent 自动生成技术架构图

> Archify 是一个面向 AI Coding Agent 的技术图生成 Skill，可以将代码仓库或自然语言描述转换为架构图、流程图、时序图、数据流图和生命周期图。

---

# 1. Archify 简介

## 1.1 Archify 是什么

Archify 不是传统的 Draw.io、Visio 或 Mermaid 编辑器。

它的核心工作方式：

```text
代码仓 / 系统描述
        │
        ▼
   AI Coding Agent
(OpenCode / Cursor / Codex)
        │
        ▼
      Archify
        │
        ▼
  Diagram Generation
        │
        ▼
  HTML / SVG / PNG
```

用户只需要描述：

> 我想画什么？

AI Agent 会负责：

1. 分析代码仓库
2. 理解系统模块
3. 提取组件关系
4. 生成架构图
5. 输出可交互技术图

Archify 特别适合：

- 代码仓架构分析
- 系统架构设计
- 调用链分析
- 数据流分析
- Bug Root Cause 分析
- 技术方案设计
- PPT 技术架构图

---

# 2. Archify 能画什么图

Archify 主要适合以下 5 类技术图。

| 图类型 | 用途 | 典型场景 |
|---|---|---|
| Architecture | 系统架构图 | 视频框架总体架构 |
| Workflow | 流程图 | 视频播放流程、转码流程 |
| Sequence | 时序图 | App → Service → Codec |
| Data Flow | 数据流图 | 视频数据流、Buffer 流 |
| Lifecycle | 生命周期图 | AVPlayer 状态机 |

---

# 3. Architecture：系统架构图

适合展示：

```text
┌──────────────────────────────┐
│         Application          │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│       Media Framework        │
├──────────────────────────────┤
│ AVPlayer │ Codec │ Recorder  │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│        Media Service         │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│        Hardware Codec        │
└──────────────────────────────┘
```

适合：

- 系统总体架构
- 软件分层
- 模块关系
- 服务依赖
- 系统边界

---

# 4. Workflow：流程图

适合：

```text
用户操作
   │
   ▼
创建 AVPlayer
   │
   ▼
设置视频源
   │
   ▼
Prepare
   │
   ▼
Play
   │
   ├──── Buffering
   │
   ▼
Completed
```

适合：

- 视频播放流程
- 转码流程
- 错误处理流程
- CI/CD
- 业务流程

---

# 5. Sequence：时序图

适合：

```text
Application
    │
    │ Create Player
    ▼
AVPlayer API
    │
    │ IPC
    ▼
Media Service
    │
    │ Create Engine
    ▼
Player Engine
    │
    │ Configure
    ▼
Codec
```

特别适合：

- IPC 调用
- 跨进程调用
- API 调用链
- 播放启动流程
- 编解码调用流程

---

# 6. Data Flow：数据流图

适合展示视频数据：

```text
Video File
    │
    ▼
Demuxer
    │
Compressed Packet
    │
    ▼
Input Buffer
    │
    ▼
Video Decoder
    │
Decoded Frame
    │
    ▼
Surface
    │
    ▼
Display
```

特别适合：

- 视频数据流
- Audio Pipeline
- Buffer 生命周期
- Zero Copy
- CPU/GPU/NPU 数据流

---

# 7. Lifecycle：生命周期图

适合状态机：

```text
Idle
 │
 ▼
Initialized
 │
 ▼
Preparing
 │
 ▼
Prepared
 │
 ▼
Playing ──────► Buffering
 │                  │
 ▼                  ▼
Paused ◄────────────┘
 │
 ▼
Completed
 │
 ▼
Released
```

适合：

- AVPlayer 状态机
- Codec 生命周期
- Session 生命周期
- Resource 生命周期

---

# 8. 安装 Archify

## 8.1 前置条件

需要：

```text
Node.js
npm / npx
AI Coding Agent
```

检查环境：

```bash
node -v
npm -v
npx -v
```

---

# 9. 在 OpenCode 中安装 Archify

## 9.1 推荐安装方式

全局安装：

```bash
npx -y skills add tt-a1i/archify --skill archify --agent opencode --global --copy --yes
```

参数说明：

| 参数 | 说明 |
|---|---|
| `tt-a1i/archify` | Archify 项目 |
| `--skill archify` | 指定 Archify Skill |
| `--agent opencode` | 指定安装到 OpenCode |
| `--global` | 全局安装 |
| `--copy` | 复制 Skill 文件 |
| `--yes` | 跳过交互确认 |

---

## 9.2 项目级安装

进入项目：

```bash
cd F:\Code\MultiMedia\multimedia_player_framework
```

执行：

```bash
npx -y skills add tt-a1i/archify --skill archify --agent opencode --copy --yes
```

---

# 10. OpenCode 中的 Archify 安装目录

## 全局目录

```text
~/.config/opencode/skills/
```

Windows 通常对应：

```text
C:\Users\<用户名>\.config\opencode\skills\
```

例如：

```text
C:\Users\Ponder\.config\opencode\skills\archify\
```

---

## 项目级目录

```text
.opencode/skills/
```

或者：

```text
.agents/skills/
```

例如：

```text
F:\Code\MultiMedia\multimedia_player_framework
│
├── .opencode
│   └── skills
│       └── archify
│           └── SKILL.md
│
└── source
```

---

# 11. 检查 Archify 是否安装成功

Windows PowerShell：

```powershell
Test-Path "$env:USERPROFILE\.config\opencode\skills\archify\SKILL.md"
```

如果返回：

```text
True
```

说明安装成功。

查看目录：

```powershell
Get-ChildItem "$env:USERPROFILE\.config\opencode\skills" -Recurse
```

正常情况下应该看到：

```text
archify
│
├── SKILL.md
├── bin
├── schemas
├── examples
└── references
```

---

# 12. 重要：Archify 不是 Slash Command

安装 Archify 后，不一定会出现：

```text
/archify
```

也不一定会在 OpenCode 命令菜单中看到：

```text
Archify
```

因为 Archify 是：

```text
Agent Skill
```

不是：

```text
Slash Command
```

正确使用方式是在 OpenCode 中直接输入：

```text
Use archify to map this repository's runtime architecture.
```

或者：

```text
Use the archify skill to create an architecture diagram.
```

---

# 13. 第一个 Archify 示例

打开 OpenCode：

```bash
cd F:\Code\MultiMedia\multimedia_player_framework

opencode
```

输入：

```text
Use archify to draw a simple architecture diagram:

Application
    ->
Media Framework
    ->
Video Decoder
    ->
Display
```

---

# 14. 推荐的 Prompt 结构

不要简单说：

```text
帮我画一个架构图
```

推荐使用结构化 Prompt：

```text
Use Archify to create a [diagram type].

Context:
Describe the background.

Scope:
Define what should be included.

Core components:
1. Component A
2. Component B
3. Component C

Relationships:
A -> B -> C

Requirements:
1. ...
2. ...
3. ...

Visual requirements:
1. ...
2. ...
```

---

# 15. Architecture 架构图使用指南

## 示例：视频框架总体架构

```text
Use Archify to create a high-level runtime architecture diagram.

Context:
This is a multimedia playback framework.

Core components:

1. Application
2. AVPlayer API
3. Media Service
4. Player Engine
5. Demuxer
6. Audio Pipeline
7. Video Pipeline
8. Codec Framework
9. Hardware Codec
10. Renderer
11. Hardware Output

Requirements:

1. Show clear system boundaries.
2. Separate Application Layer, Framework Layer, Service Layer and Hardware Layer.
3. Highlight the main video playback path.
4. Show external dependencies.
5. Keep the number of components below 12.
6. Put supporting details into cards instead of adding too many nodes.

Generate the Archify architecture diagram.
```

---

# 16. Workflow 流程图使用指南

## 示例：视频播放流程

```text
Use Archify to create a workflow diagram.

Context:
Video playback workflow.

Main flow:

Create AVPlayer
    ->
Set Source
    ->
Prepare
    ->
Demux
    ->
Decode
    ->
Render
    ->
Display

Alternative flows:

Preparing
    ->
Error

Playing
    ->
Buffering
    ->
Playing

Requirements:

1. Clearly distinguish normal flow and abnormal flow.
2. Highlight the buffering path.
3. Highlight the error path.
4. Keep the primary path visually obvious.

Generate the Archify workflow diagram.
```

---

# 17. Sequence 时序图使用指南

## 示例：AVPlayer 启动流程

```text
Use Archify to create a sequence diagram.

Actors:

Application
AVPlayer API
Media Service
Player Engine
Demuxer
Video Decoder
Hardware Codec

Sequence:

1. Application creates AVPlayer.
2. AVPlayer API creates player service.
3. Player Service creates Player Engine.
4. Player Engine opens media source.
5. Player Engine initializes Demuxer.
6. Demuxer reads video packets.
7. Video Decoder initializes Hardware Codec.
8. Decoded frames are sent to Surface.

Requirements:

1. Show process boundaries.
2. Mark IPC calls.
3. Clearly distinguish synchronous and asynchronous operations.
4. Highlight initialization latency points.

Generate the Archify sequence diagram.
```

---

# 18. Data Flow 数据流图使用指南

## 示例：视频解码数据流

```text
Use Archify to create a data flow diagram.

Input flow:

Video File
    ->
Demuxer
    ->
Compressed Packet
    ->
Input Buffer
    ->
Video Decoder
    ->
Hardware Decoder

Output flow:

Hardware Decoder
    ->
Output Buffer
    ->
Graphic Buffer
    ->
Surface
    ->
GPU Composition
    ->
Display

Control flow:

Application
    ->
Configure Codec
    ->
Start Codec
    ->
Queue Input Buffer
    ->
Release Output Buffer

Requirements:

1. Clearly distinguish data flow and control flow.
2. Mark memory allocation points.
3. Highlight zero-copy paths.
4. Mark CPU, GPU and Hardware boundaries.
5. Focus on performance analysis.

Generate the Archify data flow diagram.
```

---

# 19. Lifecycle 生命周期图使用指南

## 示例：AVPlayer 状态机

```text
Use Archify to create a lifecycle diagram.

States:

Idle
Initialized
Preparing
Prepared
Playing
Paused
Buffering
Seeking
Completed
Stopped
Released
Error

Transitions:

Idle -> Initialized
Initialized -> Preparing
Preparing -> Prepared
Prepared -> Playing

Playing -> Paused
Paused -> Playing

Playing -> Buffering
Buffering -> Playing

Playing -> Seeking
Seeking -> Playing

Playing -> Completed

Any State -> Error
Any State -> Released

Requirements:

1. Show normal lifecycle.
2. Show abnormal error path.
3. Highlight temporary states.
4. Clearly identify terminal states.

Generate the Archify lifecycle diagram.
```

---

# 20. 代码仓自动分析

这是 Archify 最有价值的使用场景。

不需要手工列出所有组件，可以让 AI Agent 先分析代码。

## 自动生成仓库架构图

```text
Analyze this repository first.

Then use Archify to create a high-level runtime architecture diagram.

Requirements:

1. Only include components that actually exist in the repository.
2. Identify major runtime modules.
3. Identify process boundaries.
4. Identify IPC boundaries.
5. Show the primary runtime path.
6. Show external dependencies.
7. Limit the diagram to 8-12 major components.
8. Put implementation details into supporting cards.

Do not invent components that are not present in the source code.

Generate the Archify architecture diagram.
```

---

# 21. 分析指定模块

```text
Analyze the AVPlayer implementation in this repository.

Trace the complete runtime path from:

Application API
    ->
Player Service
    ->
Player Engine
    ->
Demuxer
    ->
Video Decoder
    ->
Renderer

Then use Archify to generate a sequence diagram.

Requirements:

1. Only use components confirmed by source code.
2. Mark IPC boundaries.
3. Mark asynchronous task queues.
4. Mark thread boundaries if they exist.
5. Highlight the critical startup path.
```

---

# 22. 代码分析 + Archify 最佳工作流

```text
┌─────────────────────────┐
│      Source Code        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│    AI Agent Analysis    │
│                         │
│ • Module Analysis       │
│ • Call Path             │
│ • Data Flow             │
│ • Dependencies          │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│        Archify          │
│                         │
│ Diagram Generation      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│     Interactive HTML    │
│                         │
│ SVG / PNG               │
└─────────────────────────┘
```

---

# 23. 图生成后如何修改

Archify 支持持续迭代。

第一次生成：

```text
Use Archify to create a high-level architecture diagram.
```

之后可以继续修改。

## 增加节点

```text
Add a Resource Manager between Media Service and Hardware Codec.
```

## 调整布局

```text
Move the Hardware Layer to the bottom.

Move the Application Layer to the top.

Keep the primary data flow from top to bottom.
```

## 突出路径

```text
Highlight the video decoding path.
```

## 删除复杂细节

```text
Remove low-level implementation details.

Keep only the major runtime components.
```

## 增加技术重点

```text
Highlight the zero-copy data path.

Mark all memory allocation points.

Mark CPU to GPU boundaries.
```

## PPT 风格优化

```text
Make the diagram suitable for an executive technical presentation.

Requirements:

1. Reduce implementation details.
2. Keep only the key architectural layers.
3. Emphasize the three core capabilities.
4. Make the main value flow obvious.
5. Avoid too many crossing edges.
```

---

# 24. Archify 图设计原则

## 原则 1：控制节点数量

推荐：

```text
8 ~ 12 个核心节点
```

不推荐：

```text
30 ~ 50 个节点
```

原因：

```text
节点过多
    ↓
关系线复杂
    ↓
阅读成本增加
    ↓
架构重点消失
```

---

## 原则 2：一张图只回答一个问题

不要：

```text
一张图同时表达：

系统架构
+
数据流
+
线程模型
+
状态机
+
性能瓶颈
```

推荐：

```text
图 1：系统总体架构

图 2：视频数据流

图 3：线程模型

图 4：性能瓶颈
```

---

## 原则 3：明确主路径

推荐：

```text
Application
    ↓
Media Framework
    ↓
Player Engine
    ↓
Codec
    ↓
Display
```

其他：

```text
Logging
Metrics
Error Handling
Resource Management
```

应该作为辅助路径，而不是和主路径一样突出。

---

# 25. Archify 适合的场景

| 场景 | 推荐程度 |
|---|---|
| 代码仓架构分析 | ⭐⭐⭐⭐⭐ |
| 系统架构设计 | ⭐⭐⭐⭐⭐ |
| 调用链分析 | ⭐⭐⭐⭐⭐ |
| 数据流分析 | ⭐⭐⭐⭐⭐ |
| Bug Root Cause | ⭐⭐⭐⭐⭐ |
| 性能分析 | ⭐⭐⭐⭐ |
| 技术方案评审 | ⭐⭐⭐⭐⭐ |
| PPT 技术架构页 | ⭐⭐⭐⭐⭐ |
| 业务流程图 | ⭐⭐⭐⭐ |
| 简单流程图 | ⭐⭐⭐ |

---

# 26. Archify 不适合的场景

Archify 不太适合：

- 复杂 UML 全量建模
- 手工拖拽式编辑
- 完全自由布局设计
- 超大型系统全量依赖图

---

# 27. HarmonyOS 视频框架使用案例

下面是针对 `multimedia_player_framework` 的推荐实践。

## Case 1：整体架构图

```text
Analyze this repository and use Archify to create a high-level runtime architecture diagram of the HarmonyOS multimedia player framework.

Focus on:

1. Application API
2. AVPlayer Framework
3. Media Service
4. Player Engine
5. Demuxer
6. Audio Pipeline
7. Video Pipeline
8. Codec Framework
9. Hardware Codec
10. Audio Renderer
11. Video Renderer
12. Hardware Output

Requirements:

1. Only include components verified from source code.
2. Clearly show Application, Framework, Service and Hardware boundaries.
3. Highlight the primary playback path.
4. Show IPC boundaries.
5. Keep no more than 12 major components.
6. Put detailed implementation information into supporting cards.

Generate an Archify architecture diagram.
```

---

## Case 2：视频播放调用链

```text
Analyze the complete video playback startup path in this repository.

Trace:

Application
    ->
AVPlayer API
    ->
Media Service
    ->
Player Engine
    ->
Demuxer
    ->
Video Decoder
    ->
Hardware Codec
    ->
Surface
    ->
Display

Use Archify to generate a sequence diagram.

Requirements:

1. Use actual source code call relationships.
2. Mark IPC boundaries.
3. Mark thread boundaries.
4. Mark asynchronous operations.
5. Highlight critical latency paths.
```

---

## Case 3：视频数据流

```text
Analyze the video data pipeline in this repository.

Trace:

Compressed Video File
    ->
Demuxer
    ->
AVBuffer
    ->
Codec Adapter
    ->
Hardware Decoder
    ->
Graphic Buffer
    ->
Surface
    ->
Display

Use Archify to create a data flow diagram.

Requirements:

1. Show buffer ownership.
2. Show memory allocation.
3. Identify buffer copy operations.
4. Identify zero-copy paths.
5. Mark CPU, GPU and hardware boundaries.
```

---

## Case 4：PTS Bug Root Cause

```text
Use Archify to create a workflow diagram for the following issue.

Problem:

Some video frames do not contain PTS.

Current flow:

Demuxer
    ->
Frame without PTS
    ->
AVBuffer does not write PTS
    ->
AVBuffer is reused
    ->
Previous PTS remains
    ->
Incorrect timestamp is passed downstream
    ->
Audio/video synchronization error

Proposed solution:

When AVBuffer is reused:

Reset timestamp
    ->
Write current frame PTS if available
    ->
Otherwise explicitly mark timestamp invalid

Requirements:

1. Show normal path.
2. Show abnormal path.
3. Highlight the root cause.
4. Highlight the fix point.
5. Make the causal relationship visually obvious.
```

---

# 28. 通用 Prompt 模板库

## 系统架构图

```text
Analyze this repository first.

Use Archify to create a high-level runtime architecture diagram.

Show:

- 8-12 core components
- Main runtime path
- External dependencies
- Process boundaries
- IPC boundaries

Requirements:

- Use actual source code as evidence.
- Do not invent components.
- Put supporting details in cards.
- Keep the diagram presentation-friendly.
```

## 流程图

```text
Use Archify to create a workflow diagram.

Context:
[Describe the workflow]

Primary flow:
A -> B -> C -> D

Alternative flow:
B -> Error -> Recovery

Requirements:

- Highlight the primary path.
- Keep alternative paths secondary.
- Clearly show error handling.
```

## 时序图

```text
Use Archify to create a sequence diagram.

Actors:

- Application
- Framework
- Service
- Engine
- Hardware

Sequence:

1. ...
2. ...
3. ...

Requirements:

- Show IPC.
- Show asynchronous calls.
- Show thread boundaries.
- Highlight critical path.
```

## 数据流图

```text
Use Archify to create a data flow diagram.

Data source:
...

Processing:
...

Output:
...

Requirements:

- Show data format changes.
- Show memory allocation.
- Show copy operations.
- Highlight zero-copy paths.
```

---

# 29. 最佳实践总结

推荐使用流程：

```text
第一步
明确问题
    │
    ▼
第二步
选择图类型
    │
    ├── Architecture
    ├── Workflow
    ├── Sequence
    ├── Data Flow
    └── Lifecycle
    │
    ▼
第三步
限制分析范围
    │
    ▼
第四步
让 AI 分析代码
    │
    ▼
第五步
Archify 生成初版
    │
    ▼
第六步
持续自然语言修改
    │
    ▼
第七步
导出 SVG / PNG
    │
    ▼
PPT / Wiki / 技术文档
```

---

# 30. 推荐的核心使用原则

## 原则 1：先分析，再画图

```text
Analyze repository
        ↓
Identify components
        ↓
Verify relationships
        ↓
Generate diagram
```

不要：

```text
直接让 AI 猜一个架构
```

---

## 原则 2：一次只回答一个架构问题

不要：

```text
一张图画完整系统
```

应该：

```text
总体架构

↓

核心调用链

↓

数据流

↓

性能分析

↓

问题定位
```

逐层深入。

---

## 原则 3：控制复杂度

推荐：

```text
8～12 个核心节点
```

详细内容放到 Supporting Cards。

---

## 原则 4：持续迭代

第一次：

```text
Generate architecture.
```

第二次：

```text
Highlight video pipeline.
```

第三次：

```text
Add IPC boundary.
```

第四次：

```text
Reduce implementation details.
```

第五次：

```text
Make it suitable for presentation.
```

---

# 31. 常见问题 FAQ

## Q1：OpenCode 找不到 Archify？

检查：

```powershell
Test-Path "$env:USERPROFILE\.config\opencode\skills\archify\SKILL.md"
```

如果不存在，重新安装：

```powershell
npx -y skills add tt-a1i/archify --skill archify --agent opencode --global --copy --yes
```

---

## Q2：为什么没有 `/archify` 命令？

正常。

Archify 是：

```text
Agent Skill
```

不是：

```text
Slash Command
```

直接告诉 OpenCode：

```text
Use archify to create an architecture diagram.
```

---

## Q3：如何确认 Archify 被加载？

在 OpenCode 中输入：

```text
Check whether the archify skill is available in the current environment.
```

---

## Q4：图太复杂怎么办？

告诉 AI：

```text
Reduce the diagram to 8-12 core components.

Move implementation details into supporting cards.

Keep only the primary runtime path.
```

---

## Q5：可以分析真实代码仓吗？

可以。

使用：

```text
Analyze this repository first.

Only include components verified from source code.

Do not invent architecture.

Then generate the Archify diagram.
```

---

# 32. 官方资源

Archify GitHub：

https://github.com/tt-a1i/archify

Archify Start Guide：

https://tt-a1i.github.io/archify/start.html

Skills：

https://www.skills.sh/tt-a1i/archify/archify

---

# 33. 一句话总结

> Archify = AI Agent + 代码分析 + 技术图自动生成。

推荐工作模式：

```text
代码仓
   ↓
AI Agent 分析
   ↓
提取真实架构
   ↓
Archify 生成图
   ↓
自然语言持续修改
   ↓
SVG / PNG / HTML
   ↓
PPT / Wiki / 技术文档
```

对于底层系统和媒体框架，推荐重点用于：

```text
代码仓架构分析
        +
AVPlayer 调用链
        +
Codec 数据流
        +
Buffer 生命周期
        +
Bug Root Cause
        +
技术方案 PPT
```

相比传统手工 Draw.io 画图，Archify 更适合代码驱动的架构分析和技术设计。