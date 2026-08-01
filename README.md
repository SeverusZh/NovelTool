# NovelTool

AI 小说创作辅助工具 —— **分析驱动、建议优先**。

读取你已写好的章节，产出**人物关系图、剧情结构图、设定集、伏笔台账**等叙事资产，并以**代码补全式（Tab 补全）交互**对正文给出**评论与修改建议**。AI 是编辑和评论家，不是代笔。

## 功能

### 首期（M1）

**内容解析与项目管理**
- A1 章节导入与解析（Markdown/TXT，标题层级章节树，增量检测）
- A2 项目文件结构（正文保持 Markdown，叙事资产存 `.novel/` 元数据目录，Git 友好）
- A3 章节大纲视图（章节树 + 摘要 + 字数/状态标记）

**叙事分析**
- B1 章节摘要（增量缓存，一切分析的基础）
- B2 人物库与角色卡（LLM 辅助抽取 + 人工确认）
- B3 人物关系图（手动连线 + 正文共现 + LLM 判定，含基础演化）
- B4 设定集（lorebook 条目化，正文命中高亮）
- B5 伏笔台账（埋设→推进→回收状态机 + 时间线 + 未回收提醒 + LLM 智能关联/回收建议）
- B6 剧情/章节结构图（章节-剧情线归属 + 章节间关系）
- B9 全文反馈报告（角色弧光/节奏/设定/伏笔/语言 Top 改进点）

**写作辅助（补全式交互）**
- C1 Tab 续写（灰字建议，Tab/Esc/逐词接受，多候选，流式）
- C2 选区改写方案（3 个方案 + diff 预览 + 接受/拒绝）
- C3 内联评论与问题面板（代码 review 式逐处评论）

**记忆与上下文**
- D1 上下文组装（前文窗口 + 摘要 + 相关角色卡/设定条目注入）
- D2 摘要分级缓存（章节→卷→全书分层滚动）

**基础设施**
- E1 模型接入层（OpenAI 兼容，云端优先：DeepSeek/Qwen/OpenAI…）
- E2 元数据存储（`.novel/` JSON + SQLite 索引）
- E3 可视化渲染（关系图/结构图/伏笔时间线）
- E4 配置与日志（模型端点/采样参数、token 统计）
- E5 测试与 CI

### 二期（M2）

B7 一致性检查 · B8 节奏与密度分析 · B3+ 关系演化增强 · D3 向量检索记忆 · C4 续写方向选择 · C5 风格约束

## 技术栈

| 层 | 选型 |
|---|---|
| 桌面框架 | Tauri 2.x（Rust） |
| 前端 | React + TypeScript |
| 编辑器内核 | Monaco Editor（VS Code 同源，原生 InlineCompletionsProvider） |
| 存储 | Markdown 正文 + `.novel/` JSON + SQLite |
| AI 接入 | OpenAI 兼容 `/v1/chat/completions`（SSE 流式，云端优先） |

## 快速开始

> 项目尚在搭建中，以下为规划流程。

```bash
# 克隆
git clone https://github.com/<your-name>/NovelTool.git
cd NovelTool

# 安装前端依赖
npm install

# 开发运行（Tauri）
npm run tauri dev
```

首次使用：在设置中配置 OpenAI 兼容端点（`baseURL` + `apiKey`）→ 打开/新建小说项目 → 导入章节目录。

## 目录结构

```
NovelTool/
├── src-tauri/       # Rust 后端（文件扫描、章节解析、SQLite 索引、AI 代理）
├── src/             # 前端（React + Monaco Editor + 面板视图）
│   ├── editor/      #   Tab 续写 / 改写 diff
│   └── views/       #   人物关系图 / 章节结构图 / 伏笔时间线 / 设定集 / 评论面板
├── docs/
└── tests/
```

## License

[MIT](LICENSE)
