# 🎬 AI视频分镜自动化平台（无限画布工作流）PRD
**版本**：MVP+ for ViduQ2 / Sora2  
**目标**：构建一个端到端的 **AI分镜与视频生成工作流平台**，基于**无限画布节点系统**实现从剧本 → 分镜 → 图像 → 视频 → 拼接的自动化生产。

---

## 一、系统概述

### 1. 平台愿景
一个支持 AI 辅助视频创作的节点式工作流系统：  
- 无限画布 + 可复制粘贴节点  
- 模型驱动的分镜生成（GPT / Gemini / DeepSeek / 硅基流动）  
- 与 ViduQ2 / Sora2 兼容的视频提示词标准  
- 支持图像参考、主体映射、自动执行与版本化视频生成  
- 未来可拓展接入 Astra Hub / AI硬件终端

---

## 二、系统架构

```mermaid
graph TD
A[前端：React Flow + Tailwind + Zustand] --> B[后端：FastAPI + Celery + Redis + PostgreSQL]
B --> C[AI层：GPT / DeepSeek / Gemini / Qwen]
B --> D[视频API：ViduQ2 / Sora2]
B --> E[文件存储：OSS / AWS S3]
B --> F[外部工具：剪映API]
```

---

## 三、节点总表（可拖拽 + 复制 + 粘贴）

### 🧩 A. 系统与项目类
| 节点名 | 功能 |
|--------|------|
| **ProjectNode** | 项目信息、版本管理、标签分类（全局根节点） |
| **PromptTemplateNode（后台）** | 系统提示词模板库（按模型Sora/Vidu区分，后台管理） |

---

### ✍️ B. 文本与分镜类
| 节点名 | 功能 |
|--------|------|
| **ScriptNode（剧本）** | 导入/编辑剧本文本；支持多分支分镜生成 |
| **StoryboardSoraNode** | 调用语言模型 → 生成Sora格式分镜文字（视频提示词） |
| **StoryboardViduNode** | 调用语言模型 → 生成Vidu格式分镜文字（视频提示词） |
| **ExtractorNode** | 从分镜中抽取角色、场景、道具信息；生成资源节点 |
| **ShotSplitNode** | 按序号自动切分分镜 → 生成多条ShotNode |

---

### 🖼️ C. 资源与图片类
| 节点名 | 功能 |
|--------|------|
| **CharacterNode** | 生成/上传人物图（四视角） |
| **SceneNode** | 生成/上传场景全景图（四方向） |
| **PropNode** | 生成/上传道具图 |
| **ConceptNode** | 风格/氛围参考图（仅展示） |
| **UploadImageNode** | 上传任意参考图片 |
| **EntityLibraryNode** | 从Vidu API获取主体库（ID+封面） |

---

### 🎞️ D. 镜头与生成类
| 节点名 | 功能 |
|--------|------|
| **ShotNode** | 单镜头描述；含提示词、镜头语言、时长、动作；可绑定人物/场景/主体/图片 |
| **PromptPreviewNode** | 渲染Sora/Vidu格式提示词，供复制导出 |
| **ViduExecNode** | 组装参数 → 调ViduQ2 API → 返回视频任务 → 创建VideoNode |

---

### ▶️ E. 视频与拼接类
| 节点名 | 功能 |
|--------|------|
| **VideoNode** | 展示生成视频（含耗时/时间/版本/提示词/主体/图片/再生成按钮） |
| **ClipMergeNode** | 按镜头顺序拼接视频，导出剪映草稿 |

---

### ⚙️ F. 批量类
| 节点名 | 功能 |
|--------|------|
| **BatchExecNode** | Shift多选节点→生成批量执行节点；支持顺序/并行、重试、暂停、全局参数配置 |

---

### 🔁 G. 通用操作
| 操作 | 描述 |
|------|------|
| **复制(Cmd/Ctrl+C)** | 复制单个/多选节点（含连线） |
| **粘贴(Cmd/Ctrl+V)** | 自动偏移位置，重新分配ID |
| **快速复制(Cmd/Ctrl+D)** | 快速克隆节点 |
| **删除(Delete)** | 删除选中节点 |
| **画布拖拽/缩放** | Space+拖动，Ctrl+滚轮 |

---

## 四、执行逻辑流程（端到端）

### 1️⃣ 剧本 → 分镜
1. 创建项目（ProjectNode）  
2. 导入剧本文本（ScriptNode）  
3. 分支生成分镜：  
   - StoryboardSoraNode → 生成Sora格式分镜（导出提示词）  
   - StoryboardViduNode → 生成Vidu格式分镜  
4. 执行ExtractorNode → 自动抽取角色、场景、道具 → 生成文字资源节点  
5. 手动/AI生成图片（Character / Scene / Prop / UploadImage）  

---

### 2️⃣ 分镜 → 镜头
6. 执行ShotSplitNode → 自动生成多条ShotNode  
7. 每个ShotNode按文字中的名称自动映射人物/场景/主体/图片（可手动调整）  
8. 对Sora路径执行PromptPreviewNode → 导出提示词  
9. 对Vidu路径执行ViduExecNode → 调API生成视频

---

### 3️⃣ 视频生成与版本化
10. ViduExecNode 调用API → 成功后创建 VideoNode  
11. VideoNode 显示：  
    - 顶部信息栏（耗时/时间/版本）  
    - 播放器（video_url）  
    - 编辑区（提示词、主体/图片按钮）  
    - 右侧生成按钮：点击生成新版本 VideoNode(v+1)

---

### 4️⃣ 批量执行与拼合
12. Shift 多选若干 ShotNode → 右上角点击“批量” → 生成 BatchExecNode  
13. 配置执行模式（顺序/并行N）、全局参数；点击“批量执行” → 批量生成 VideoNode  
14. 选择要拼接的 VideoNode → ClipMergeNode → 输出剪映草稿或工程文件

---

## 五、UI规范（无限画布风格）

### 🎨 画布
- 背景：深灰 + 点阵网格  
- 无限缩放/拖拽  
- 连线：贝塞尔曲线、hover高亮、可拖拉创建  

### 🧱 节点卡片通用
- 圆角大卡 + 微阴影  
- 标题左上角（如 “Image” / “Video”）  
- 右上角：版本号/菜单/上传按钮  
- 右侧半透明 `+`：创建分支或新版本  
- 选中状态：外框蓝色发光描边  

### 🖼️ Image节点
- 中间大缩略图  
- 右上角“上传”按钮  
- 点击图片 → 放大预览  

### 🎬 Video节点
```
┌─────────────────────────────────────────────┐
│ 生成耗时 01:24 · 生成时间 2025/11/02 17:00 │ 版本 v2 ▾ │ 下载 │ 日志 │
├─────────────────────────────────────────────┤
│ [视频播放器区 16:9]                        │
├─────────────────────────────────────────────┤
│ 提示词编辑框（多行）                       │
│ 主体/图片按钮清单：胶囊按钮+缩略图阵列     │
│                                             │
│                 [生成 ▶]                   │
└─────────────────────────────────────────────┘
```

### ⚙️ 批量执行节点
- 标题：`Batch 执行`  
- 队列表：节点名 / 状态 / 耗时 / 重试  
- 设置：执行模式（顺序/并行N）+ 全局参数  
- 按钮：批量执行 / 暂停 / 重试失败项  

---

## 六、数据结构定义（TypeScript）

```ts
type NodeID = string;

interface BaseNode {
  id: NodeID;
  type: string;
  name: string;
  active: boolean;
  createdAt: number;
  updatedAt: number;
}

interface ScriptNode extends BaseNode {
  type: "script";
  content: string;
}

interface StoryboardNode extends BaseNode {
  type: "storyboard-sora" | "storyboard-vidu";
  sourceScriptId: NodeID;
  fullText: string;
}

interface ExtractorNode extends BaseNode {
  type: "extractor";
  sourceStoryboardId: NodeID;
  result: { characters: string[]; scenes: string[]; props: string[] };
}

interface ShotNode extends BaseNode {
  type: "shot";
  index: number;
  model: "sora" | "vidu";
  description: string;
  durationSec: number;
  bind: {
    characters: NodeID[];
    scenes: NodeID[];
    props: NodeID[];
    entities: string[];
    images: NodeID[];
  };
}

interface VideoNode extends BaseNode {
  type: "video";
  shotId: NodeID;
  version: number;
  videoUrl: string;
  promptSnapshot: string;
  usedEntities: string[];
  usedImages: string[];
  meta: {
    durationRenderedSec?: number;
    execTimeSec?: number;
    createdAt: string;
    taskId?: string;
  };
  status: "queued" | "running" | "succeeded" | "failed";
}
```

---

## 七、后端接口草案（FastAPI）

| 接口 | 说明 |
|------|------|
| `POST /api/vidu/execute` | 执行Vidu生成；输入Shot或Video再生成参数 |
| `GET /api/vidu/status` | 查询任务状态 |
| `POST /api/batch/execute` | 批量执行任务 |
| `GET /api/batch/status` | 查询批量任务状态 |
| `GET /api/resources/collect` | 拉取项目内资源（人物/场景/道具/图片/主体） |
| `POST /api/clip/capcut-draft` | 导出剪映工程文件 |
| `POST /api/video-node` | 保存VideoNode快照 |
| `GET /api/video-node/{id}` | 查询VideoNode详情 |

---

## 八、执行规则与默认行为

- 只有 **active=true** 的节点参与执行/传参  
- 自动映射优先级：显式绑定 > 同名节点 > 模糊匹配  
- 缺项（无主体/图片）允许执行，黄条提示一致性风险  
- 视频再生成 → 新VideoNode（v+1），不覆盖旧版  
- 批量执行 → 任务表展示状态，可暂停/重试  
- 支持无限画布节点复制/粘贴/连线复用  

---

## 九、MVP+ 开发里程碑

| 阶段 | 功能 | 目标 |
|------|------|------|
| **MVP** | 基础节点系统 + Vidu执行 + 视频节点UI | 可端到端生成视频 |
| **MVP+** | 批量执行 + 复制粘贴 + 剪映拼合 | 支持多镜头生成与导出 |
| **V1.0** | 用户登录 + 项目多版本协作 + Sora API接入 | 发布在线平台 |

---

## 十、系统口号
> **「让想象自动化 · From Script to Screen in One Flow」**
