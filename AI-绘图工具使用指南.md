# AI + 工程绘图工具使用指南

> 面向 OpenCode、Claude Code、Codex 等 AI Coding Agent 的工程架构、流程、时序和数据流绘图工具。

| 工具 | 访问地址 |
|---|---|
| Draw.io 在线版 | https://app.diagrams.net/ |
| Draw.io 官网 | https://www.drawio.com/ |
| Draw.io GitHub | https://github.com/jgraph/drawio |

---

## 1. 工具总览

| 工具 | 主要用途 | 推荐场景 | 访问地址 |
|---|---|---|---|
| Mermaid | Diagram-as-Code | Wiki、README、流程图、架构图 | https://mermaid.js.org/ |
| Archify | AI 自动生成架构图 | AI 架构分析、数据流、时序图 | https://github.com/tt-a1i/archify |
| Draw.io Skill | AI 生成可编辑 Draw.io | PPT、正式架构图 | https://github.com/Agents365-ai/drawio-skill |
| Cartographer | AI 分析代码并生成架构图 | 大型代码仓库架构分析 | https://github.com/stevederico/cartographer |
| PlantUML | UML 图 | 时序图、类图、状态图 | https://plantuml.com/ |
| D2 | Diagram-as-Code | 高质量工程架构图 | https://d2lang.com/ |
| Structurizr | C4 架构图 | 大型软件系统架构 | https://structurizr.com/ |
| Excalidraw | 自由白板绘图 | 头脑风暴、技术讨论 | https://excalidraw.com/ |
| Agent Canvas | AI + Excalidraw | AI 协同画图 | https://github.com/WHQ25/agent-canvas |

---

# 2. Mermaid

## 2.1 工具定位

Mermaid 是典型的 Diagram-as-Code 工具。

核心思想：

> 使用文本描述图形，由 Mermaid 自动渲染。

例如：

```mermaid
flowchart LR
    App[Application]
    Player[AVPlayer]
    Decoder[Decoder]
    Render[Renderer]

    App --> Player
    Player --> Decoder
    Decoder --> Render
```

---

## 2.2 适合场景

推荐用于：

- Wiki
- README
- Markdown
- Git 仓库
- 软件架构
- 数据流
- 流程图
- 时序图
- 状态机
- 类图

最大的优势：

> 图就是代码，可以和源码一起通过 Git 管理。

---

## 2.3 官方地址

官网：

https://mermaid.js.org/

在线编辑：

https://mermaid.live/

---

## 2.4 安装

Node.js 环境：

```bash
npm install mermaid
```

如果需要命令行导出：

```bash
npm install -g @mermaid-js/mermaid-cli
```

---

## 2.5 Mermaid CLI

创建：

```text
architecture.mmd
```

例如：

```mermaid
flowchart LR
    App --> Player
    Player --> Decoder
    Decoder --> Renderer
```

导出 SVG：

```bash
mmdc -i architecture.mmd -o architecture.svg
```

导出 PNG：

```bash
mmdc -i architecture.mmd -o architecture.png
```

---

## 2.6 常用图类型

### Flowchart

```mermaid
flowchart LR
    A[Application]
    B[Media Framework]
    C[Codec]
    D[Hardware]

    A --> B
    B --> C
    C --> D
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant App
    participant Player
    participant Decoder
    participant Renderer

    App->>Player: play()
    Player->>Decoder: decode()
    Decoder-->>Player: Video Frame
    Player->>Renderer: render()
```

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Preparing
    Preparing --> Playing
    Playing --> Paused
    Paused --> Playing
    Playing --> Stopped
    Stopped --> [*]
```

---

## 2.7 OpenCode 使用

可以直接让 OpenCode 分析代码：

```text
分析当前代码仓库的视频播放架构。

使用 Mermaid 输出架构图。

要求：
1. 识别主要模块
2. 识别模块之间的依赖关系
3. 区分 Application / Framework / Engine / HAL / Hardware
4. 标注关键数据流
5. 输出 Mermaid flowchart
6. 说明每个模块对应的源码目录
```

---

# 3. Archify

## 3.1 工具定位

Archify 是面向 AI Agent 的架构图工具。

主要用于：

- Architecture
- Workflow
- Sequence
- Data Flow
- Lifecycle

相比 Mermaid，Archify 更强调：

> 让 AI Agent 自动理解需求并生成架构图。

---

## 3.2 官方地址

GitHub：

https://github.com/tt-a1i/archify

项目主页：

https://tt-a1i.github.io/archify/

---

## 3.3 OpenCode 安装

```bash
npx -y skills add tt-a1i/archify \
  --skill archify \
  --agent opencode \
  --global \
  --copy \
  --yes
```

全局 Skill 通常位于：

```text
~/.config/opencode/skills/
```

项目级 Skill 可以放：

```text
.opencode/skills/
```

或者：

```text
.agents/skills/
```

---

## 3.4 使用方式

Archify 不一定表现为 `/archify` Slash Command。

可以直接在 OpenCode 中描述：

```text
Use archify to create an architecture diagram.

Analyze the current repository and generate
a video playback architecture diagram.
```

---

## 3.5 HarmonyOS 视频框架示例

```text
Use archify to create an architecture diagram.

Analyze the HarmonyOS multimedia player framework.

Show:

Application
    ↓
AVPlayer
    ↓
Demuxer
    ↓
Decoder
    ↓
Surface
    ↓
Display

Also show:

1. Audio pipeline
2. Video pipeline
3. Buffer flow
4. Thread model
5. Hardware codec
6. Resource Manager
```

---

## 3.6 适合场景

推荐：

- AI 自动生成架构图
- 技术方案
- Architecture Review
- 数据流
- 生命周期
- 快速生成 PPT 原型

---

# 4. Draw.io Skill

## 4.1 工具定位

Draw.io Skill 的主要价值：

> AI 生成 Draw.io 图，生成后还可以继续人工编辑。

输出：

```text
.drawio
```

---

## 4.2 适合场景

推荐：

- PPT
- 正式架构图
- 技术方案
- UML
- 网络拓扑
- 数据库 ERD
- 流程图
- C4 架构

---

## 4.3 官方地址

GitHub：

https://github.com/Agents365-ai/drawio-skill

Draw.io：

https://app.diagrams.net/

---

## 4.4 OpenCode 使用

让 OpenCode：

```text
Analyze the current repository.

Create a Draw.io architecture diagram
for the video playback framework.

Requirements:

1. Application layer
2. Framework layer
3. Media Engine layer
4. Codec layer
5. Hardware layer
6. Show video data flow
7. Show audio data flow
8. Show important interfaces
9. Keep the diagram editable
```

最终重点是生成：

```text
architecture.drawio
```

然后使用 Draw.io 打开继续编辑。

---

## 4.5 推荐场景

如果最终要：

```text
AI生成
   ↓
人工调整
   ↓
PPT
   ↓
正式汇报
```

优先使用 Draw.io。

---

# 5. Cartographer

## 5.1 工具定位

Cartographer 更偏向：

> AI 扫描代码仓库 → 理解代码架构 → 自动生成架构图和文档。

---

## 5.2 官方地址

GitHub：

https://github.com/stevederico/cartographer

---

## 5.3 适合场景

特别适合：

- 大型代码仓
- 陌生代码仓
- 软件架构分析
- 模块依赖分析
- 数据流分析
- 调用链分析
- 架构文档生成

---

## 5.4 推荐工作流

```text
代码仓
   ↓
Cartographer
   ↓
分析目录
   ↓
识别模块
   ↓
识别依赖关系
   ↓
识别调用关系
   ↓
生成架构图
   ↓
Mermaid / Draw.io
```

---

## 5.5 HarmonyOS 场景

例如：

```text
multimedia_player_framework
```

可以让 AI 重点分析：

```text
Application
    ↓
AVPlayer
    ↓
Player Service
    ↓
Demuxer
    ↓
Decoder
    ↓
Renderer
    ↓
Surface
```

同时识别：

- 线程
- Buffer
- IPC
- Codec
- Resource Manager
- HAL
- Hardware

---

# 6. PlantUML

## 6.1 工具定位

PlantUML 是非常成熟的 UML Diagram-as-Code 工具。

---

## 6.2 官方地址

https://plantuml.com/

---

## 6.3 适合场景

主要用于：

- Sequence Diagram
- Class Diagram
- State Diagram
- Component Diagram
- Deployment Diagram
- Activity Diagram
- Use Case

---

## 6.4 Sequence 示例

```plantuml
@startuml

participant App
participant AVPlayer
participant Decoder
participant Renderer

App -> AVPlayer: play()
AVPlayer -> Decoder: decode()
Decoder --> AVPlayer: VideoFrame
AVPlayer -> Renderer: render()
Renderer --> App: Display

@enduml
```

---

## 6.5 推荐场景

如果主要关注：

```text
API
类关系
调用关系
时序
状态机
```

优先选择 PlantUML。

---

# 7. D2

## 7.1 工具定位

D2 也是 Diagram-as-Code 工具。

和 Mermaid 类似，但更加重视：

- 自动布局
- 图形表现
- 复杂工程架构
- 可读性

---

## 7.2 官方地址

https://d2lang.com/

---

## 7.3 示例

```d2
App -> Player: play()
Player -> Decoder: decode
Decoder -> Renderer: frame
Renderer -> Display: render
```

---

## 7.4 推荐场景

如果：

> Mermaid 可以满足功能，但希望架构图更漂亮、更适合工程展示。

可以选择 D2。

---

# 8. Structurizr

## 8.1 工具定位

Structurizr 专注：

> C4 Model + Architecture as Code

---

## 8.2 官方地址

https://structurizr.com/

---

## 8.3 C4 模型

典型层级：

```text
System Context
       ↓
Container
       ↓
Component
       ↓
Code
```

---

## 8.4 适合场景

推荐用于：

- 大型软件系统
- 平台架构
- 长期架构设计
- 架构评审
- C4 Architecture
- Architecture as Code

---

# 9. Excalidraw

## 9.1 工具定位

Excalidraw 更像一个在线白板。

---

## 9.2 官方地址

https://excalidraw.com/

---

## 9.3 适合场景

推荐：

- 头脑风暴
- 技术讨论
- 方案探索
- 产品设计
- 架构草图
- 会议讨论

---

## 9.4 不适合

不推荐作为大型软件架构的长期维护工具。

如果需要：

- Git 管理
- 自动布局
- 大型架构
- 严格规范

建议使用 Mermaid、D2、Draw.io 或 Structurizr。

---

# 10. Agent Canvas

## 10.1 工具定位

Agent Canvas 可以理解为：

```text
AI Agent
    +
Excalidraw
```

即：

> AI + 人一起在画布上讨论和修改架构。

---

## 10.2 官方地址

GitHub：

https://github.com/WHQ25/agent-canvas

---

## 10.3 适合场景

- AI 协同画图
- 架构讨论
- 头脑风暴
- 技术方案探索
- 产品设计

---

## 10.4 示例 Prompt

```text
Create a video framework architecture
on the canvas.

Start with:

Application
Framework
Media Engine
Codec
HAL
Hardware

Then identify possible optimization points
for memory, power and performance.
```

---

# 11. 工具对比

| 工具 | AI | 架构图 | UML | 代码分析 | 人工编辑 | Wiki | PPT |
|---|---:|---:|---:|---:|---:|---:|---:|
| Mermaid | ★★★ | ★★★★ | ★★★★ | ★★★ | ★★ | ★★★★★ | ★★★ |
| Archify | ★★★★★ | ★★★★★ | ★★★ | ★★★★ | ★★ | ★★★★ | ★★★★ |
| Draw.io Skill | ★★★★ | ★★★★★ | ★★★★★ | ★★★★ | ★★★★★ | ★★★ | ★★★★★ |
| Cartographer | ★★★★★ | ★★★★★ | ★★★ | ★★★★★ | ★★ | ★★★★ | ★★★ |
| PlantUML | ★★★ | ★★★ | ★★★★★ | ★★★ | ★★ | ★★★★ | ★★★ |
| D2 | ★★★ | ★★★★ | ★★★ | ★★★ | ★★ | ★★★★ | ★★★★ |
| Structurizr | ★★★ | ★★★★★ | ★★★ | ★★★ | ★★★ | ★★★★ | ★★★ |
| Excalidraw | ★★ | ★★★ | ★★ | ★ | ★★★★★ | ★★ | ★★★ |
| Agent Canvas | ★★★★★ | ★★★★ | ★★ | ★★★ | ★★★★★ | ★★ | ★★★ |

---

# 12. 如何选择

## Wiki / README

推荐：

```text
Mermaid
```

---

## PPT / 正式汇报

推荐：

```text
Draw.io Skill
```

---

## AI 自动分析代码架构

推荐：

```text
Cartographer
```

---

## AI 快速生成架构图

推荐：

```text
Archify
```

---

## UML / 时序图

推荐：

```text
PlantUML
```

---

## 高质量 Diagram-as-Code

推荐：

```text
D2
```

---

## 大型软件架构

推荐：

```text
Structurizr
```

---

## 头脑风暴

推荐：

```text
Excalidraw / Agent Canvas
```

---

# 13. HarmonyOS 视频框架推荐方案

针对 HarmonyOS Multimedia / Video Framework，推荐组合：

```text
                     OpenCode
                         │
                         ▼
                  代码仓库分析
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
        Cartographer             AI分析
              │                     │
              └──────────┬──────────┘
                         ▼
                    架构信息
                         │
           ┌─────────────┼─────────────┐
           ▼             ▼             ▼
       Mermaid        Archify       Draw.io
           │             │             │
           ▼             ▼             ▼
         Wiki         快速原型       PPT/正式图
```

推荐职责：

| 工具 | 职责 |
|---|---|
| OpenCode | AI 编码与代码分析 |
| Cartographer | 从代码发现架构 |
| Mermaid | Wiki 长期维护 |
| Archify | AI 快速生成架构图 |
| Draw.io Skill | 正式架构图、PPT |
| PlantUML | UML、时序、类关系 |

---

# 14. 最终推荐

如果不想安装太多工具，建议只使用：

### 第一优先级：Mermaid

用于：

```text
Wiki
README
Git
长期架构文档
```

### 第二优先级：Draw.io Skill

用于：

```text
PPT
技术方案
正式架构图
人工精修
```

### 第三优先级：Archify

用于：

```text
AI快速生成
架构探索
数据流
流程
```

### 第四优先级：Cartographer

用于：

```text
大型代码仓
代码架构分析
调用关系
```

---

## 一句话总结

```text
Mermaid      → 管 Wiki
Draw.io      → 管 PPT
Archify      → 管 AI 生成
Cartographer → 管代码分析
PlantUML     → 管 UML
D2           → 管高质量工程图
Structurizr  → 管 C4 架构
Excalidraw   → 管头脑风暴
```