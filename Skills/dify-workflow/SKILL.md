---
name: dify-workflow
description: 设计、生成、校验并部署 Dify 应用 DSL（workflow/advanced-chat 聊天流）。当用户要求做 Dify 工作流/聊天流、高级编排、知识库问答机器人、把流程导入 Dify、生成或修改 .dify.yml DSL、搭建 RAG/Agent/翻译流程时使用；即使用户只说“帮我做一个 Dify 自动化流程”“把这个需求做成 chatflow”“生成 workflow yml”，没有点名本技能，也应使用。触发词：Dify 工作流、Dify 聊天流、chatflow、advanced-chat、workflow DSL、Dify 编排、知识库检索、RAG、节点连线、导入 Dify、Dify workflow、Dify DSL。
---

# Dify Workflow DSL 生成器

产出可被 Dify 直接导入的 DSL（`workflow` / `advanced-chat`）。涉及导入、导出或覆盖部署时，交给 [dify-deploy](../dify-deploy/SKILL.md) 执行；本技能只负责 DSL 设计与校验。

## 交互与边界

- **需求澄清**：无法确定输入输出变量、模式或核心节点时，先确认再生成；不要靠猜测补齐业务逻辑。
- **凭证隔离**：最终回复与产物只包含 App ID、DSL 路径、节点统计和部署状态；禁止输出 `ADMIN_API_KEY`。
- **部署交接**：所有 Console API 操作遵循 dify-deploy 的 Node.js 流程；不要用超长命令行或 curl 传 YAML，也不要在未获授权时直连数据库。

## 版本锚定

每次生成前按顺序执行：

1. 读取 `references/config.yml` 的 `dsl_version` 与 `reference_dsl`。
2. `reference_dsl` 非空时，读取 `references/user-reference/<文件名>` 作为 schema 基准；文件缺失则提示用户，并在本次生成中忽略该项。
3. 读取 `references/version-deltas.md`，确认目标版本可用的节点和字段。
4. 输出 YAML 的 `version` 必须等于 `dsl_version`；只能使用目标版本及更早版本支持的节点与字段。

需要放置参考 DSL 时，按 `references/user-reference/README.md` 操作。

## 按需加载参考

| 何时 | 加载 |
|------|------|
| 首次生成，或不确定完整字段 | `references/dsl-format.md`（字段级规范与两个最小示例） |
| 组装某个节点 | `references/nodes/<节点类型>.md`（路由表见下） |
| 连边、分支、坐标 | `references/edge-and-layout.md` |
| 命中常见模式 | `references/templates/*.yml`（完整可改模板） |
| 需要对照完整成品 | `examples/simple-chatbot.yml`、`examples/rag-with-rerank.yml` |
| 不确定版本可用性 | `references/version-deltas.md` |

## 节点路由表

| 节点 | 类型标识 | 用途 | 关键参数 | Schema |
|------|----------|------|----------|--------|
| Start | `start` | 入口节点；定义输入变量 | `variables` | `references/nodes/start.md` |
| End | `end` | Workflow 模式终端；声明输出 | `outputs` | `references/nodes/end.md` |
| Answer | `answer` | Chatflow 模式流式输出 | `answer`, `variables` | `references/nodes/answer.md` |
| LLM | `llm` | 调用大语言模型 | `model`, `prompt_template`, `context`, `vision` | `references/nodes/llm.md` |
| Knowledge Retrieval | `knowledge-retrieval` | 知识库文档检索 | `query_variable_selector`, `dataset_ids`, `retrieval_mode` | `references/nodes/knowledge-retrieval.md` |
| Code | `code` | 执行 Python3/JS/JSON | `code_language`, `code`, `variables`, `outputs` | `references/nodes/code.md` |
| HTTP Request | `http-request` | HTTP API 调用 | `method`, `url`, `headers`, `body`, `authorization` | `references/nodes/http-request.md` |
| If/Else | `if-else` | 条件分支 (IF/ELIF/ELSE) | `cases` | `references/nodes/if-else.md` |
| Variable Aggregator | `variable-aggregator` | 合并多分支变量 | `output_type`, `variables` | `references/nodes/variable-aggregator.md` |
| Iteration | `iteration` | 数组循环遍历 | `iterator_selector`, `iterator_input_type`, `output_selector` | `references/nodes/iteration.md` |
| Document Extractor | `document-extractor` | 文件文本提取 (PDF/DOCX) | `variable_selector`, `is_array_file` | `references/nodes/document-extractor.md` |
| Template Transform | `template-transform` | Jinja2 模板渲染 | `template`, `variables` | `references/nodes/template-transform.md` |
| Question Classifier | `question-classifier` | LLM 意图分类 | `query_variable_selector`, `model`, `classes` | `references/nodes/question-classifier.md` |
| Parameter Extractor | `parameter-extractor` | LLM 结构化参数提取 | `query`, `model`, `parameters`, `reasoning_mode` | `references/nodes/parameter-extractor.md` |
| Tool | `tool` | 调用外部工具 | `provider_id`, `provider_type`, `tool_name`, `tool_parameters` | `references/nodes/tool.md` |

节点文档覆盖上表 15 类。`loop`、`agent`、`assigner`、`list-operator`、`human-input`、`trigger-*` 等节点按版本可用；生成前用 `references/version-deltas.md` 确认版本，字段以目标实例导出的参考 DSL 为准。

## 执行路径

1. **确定模式**：批处理用 `workflow`（Start -> End）；对话交互用 `advanced-chat`（Start -> Answer）。
2. **匹配模板**：命中下方模板表时，先复制模板再改字段；否则按路由表逐个组装节点。
3. **构图与连边**：
   - 节点 ID 用唯一字符串（13 位时间戳或 UUID 均可），全文件显式加引号。
   - 坐标从 `{x: 80, y: 282}` 起，X 轴 `+300`，分支 Y 轴 `+200`。
   - 边 ID 建议为 `{sourceId}-{sourceHandle}-{targetId}-{targetHandle}`（唯一即可）；`targetHandle` 统一为 `"target"`，分支 handle 用 `"true"` / `case_id` / `"false"` 或类别 ID。
4. **校验**：逐项通过下方校验关卡。
5. **部署（如用户要求）**：
   - 新建：把生成的 `<kebab-case-name>.dify.yml` 交给 dify-deploy 的 `importDSL(path)`。
   - 覆盖：先用 dify-deploy 的 `exportDSL(appId, backupPath)` 备份，再 `importDSL(path, appId)`。
   - 按 dify-deploy 的 202/pending Confirm 流程收敛；`completed-with-warnings` 可接受，但需在回复中说明。

## 校验关卡（交付前必须全部通过）

- [ ] **文件与语法**：默认输出当前目录的 `<kebab-case-name>.dify.yml`（按需输出 `.dify.json`）；YAML 可解析，节点 ID 与 Edge 引用都带引号。
- [ ] **拓扑完整**：每条 Edge 的 `source` / `target` 都存在于 `graph.nodes`，`type` 为 `"custom"`，`targetHandle` 为 `"target"`。
- [ ] **变量合法**：模板引用为 `{{#nodeId.variableName#}}`，选择器为 `[nodeId, key]`；`workflow` 模式不引用 `sys.query`；`memory` 只出现在 `advanced-chat` 的 LLM 节点。
- [ ] **Provider 正确**：`model.provider` 为 `langgenius/<provider>/<provider>`，模型标识真实（如 `gpt-4o-mini`、`deepseek-chat`）；模板里的空 `provider` / `name` 必须替换。

## DSL 结构快速参考

```yaml
version: "<dsl_version from config.yml>"
kind: app
app:
  name: "工作流名称"
  mode: "advanced-chat"           # 或 "workflow"
  description: "..."
  icon: "\U0001F916"
  icon_background: "#FFEAD5"
  icon_type: emoji
  use_icon_as_answer_icon: false
dependencies: []
workflow:
  environment_variables: []
  conversation_variables: []
  features:
    file_upload:
      enabled: false
    opening_statement: ""         # 仅 chatflow
    retriever_resource:
      enabled: false
    sensitive_word_avoidance:
      enabled: false
    speech_to_text:
      enabled: false
    suggested_questions: []       # 仅 chatflow
    suggested_questions_after_answer:
      enabled: false
    text_to_speech:
      enabled: false
  graph:
    nodes: []                     # 节点对象数组
    edges: []                     # 边对象数组
    viewport:
      x: 0
      y: 0
      zoom: 0.7
```

完整字段级规范参照 `references/dsl-format.md`。

## 常见 Schema 陷阱

1. **变量形状差异**：
   - `code` / `llm` / `template-transform` / `parameter-extractor`：`[{ variable: "arg", value_selector: ["node_id", "field"], value_type: "string" }]`
   - `variable-aggregator`：裸嵌套列表 `[["node1_id", "output"], ["node2_id", "output"]]`
   - `document-extractor`：扁平列表 `variable_selector: ["upstream_id", "field"]`
2. **Memory 作用域**：`memory` 块仅存在于 `advanced-chat` 模式的 LLM 节点；`workflow` 模式及迭代内部节点必须省略。
3. **迭代节点约束**：内层节点须包含 `parentId: <iteration_id>`、`data.isInIteration: true`、`zIndex: 1002`，坐标为相对坐标（初始约 `{x: 24, y: 68}`）。`iterator_input_type` 必须与真实元素匹配（如 `"array[file]"`）。
4. **特定节点输出形状**：End 节点 `outputs` 为列表；Code 节点 `outputs` 为字典。
5. **Edge Data 字段**：包含 `sourceType`、`targetType`、`isInIteration`、`isInLoop`。迭代内边补充 `iteration_id` 与 `zIndex: 1002`。

## 模板与完整示例

与已知模式高度匹配时优先使用预设模板，按需调整字段：

| 模板 | 路径 | 匹配条件 |
|------|------|----------|
| Chatbot | `references/templates/chatbot.yml` | 简单对话：Start -> LLM -> Answer |
| RAG | `references/templates/rag.yml` | 知识库问答：Start -> Knowledge Retrieval -> LLM -> Answer |
| Agent | `references/templates/agent.yml` | 带分类/参数提取的工具 Agent |
| Translation | `references/templates/translation.yml` | 文本转换/翻译 |

完整示例：

- [simple-chatbot.yml](examples/simple-chatbot.yml)：最小可用 chatflow。
- [rag-with-rerank.yml](examples/rag-with-rerank.yml)：知识库检索 + 条件分支 + 兜底回答。
