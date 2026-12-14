# GitHub Stars 分析指南

本指南是 [SKILL.md](../SKILL.md) 的细节参考。首次整理、准备调整分类规则、生成 import 方案、执行写回或恢复时加载。

## 目录

- [职责边界](#职责边界)
- [整理模式与配置策略](#整理模式与配置策略)
- [标签管理与保护规则](#标签管理与保护规则)
- [画像运用](#画像运用)
- [阶段一：分类建议生成](#阶段一分类建议生成)
- [阶段二：批量分类](#阶段二批量分类)
- [批量导入评估](#批量导入评估)
- [新增项目归类策略](#新增项目归类策略)
- [Unstar 清理策略](#unstar-清理策略)
- [plan JSON 契约](#plan-json-契约)
- [写回执行流程](#写回执行流程)
- [备份与恢复流程](#备份与恢复流程)

## 职责边界

`generate_review_plan.py` 是确定性的基线引擎：读取 `~/.gh-star-manager/stars.json` 与带成员的 `lists.json`，按整理模式、泛化/意图标签规则、空 List 清理和关键词聚类生成 organize 方案。它不做 LLM 调用，也不抓取网络数据。

Agent 负责本指南中的判断型工作：

- 生成方案前读取画像，询问意图 List 的具体方向；
- 在基线方案上补充或修正归类理由，处理引擎未覆盖的语义匹配；
- import 模式读取 `insights.json` 后，按本指南手工生成 plan；
- 获得授权后，按「写回执行流程」调用 CLI 执行写回。

因此，`STARS_AI_SAMPLE_SIZE`、`STARS_AI_BATCH_SIZE`、`STARS_STALE_YEARS` 由 Agent 在补充分析时读取，脚本不读取；脚本实际读取 `STARS_ORGANIZE_MODE`、`STARS_LOW_STARS_THRESHOLD`、`STARS_UNSTAR_SAFE_THRESHOLD`，`STARS_UNSTAR_LIMIT` 另由 `star_ops.py` 与 `review_server.py` 读取。

## 整理模式与配置策略

整理模式与各精细参数通过环境变量或 `.env` 级联解析（优先级：真实环境变量 > `GH_STAR_MANAGER_ENV` 指向文件 > `~/.gh-star-manager/.env` > Skill 根目录 `.env`）。`STARS_ORGANIZE_MODE` 默认为 `moderate`。精细参数在各 `.env` 中默认注释，用户仅在需要覆盖模式默认策略时取消注释。

### 三种整理模式对照表

| 模式 | List 新建/解散/删除策略 | 脚本自动 unstar 规则 | 默认阈值 |
| :--- | :--- | :--- | :--- |
| **conservative（保守）** | 不新建、解散或删除 List；仅把 Repo 归入已有 List | 不 unstar 任何项目 | 禁用清理与改表 |
| **moderate（中等，默认）** | 未归类的同主题 Repo >= 2 时建议新建；解散泛化 List；删除空 List | 仅 `archived` 且 star 数 < 100 的 Repo | 低星阈值 100，安全线 5000 |
| **aggressive（激进）** | 积极重构 List 体系，解散泛化/空 List，建立精细新 List | `archived` 或 star 数 < 200 的 Repo | 低星阈值 200，安全线 5000 |

脚本不判断 `stale`（长期停更）、`fork`、`deprecated`、`joke` 等条件；这些只作为 Agent 的补充建议，需在方案中写明理由并由用户确认。List 合并也不是引擎的自动动作；如需合并，Agent 可把成员并入目标 List 后删除源 List，并在方案中说明。

## 标签管理与保护规则

### 1. 禁用宽泛“兜底型”标签

- **原则**：严禁使用“大模型相关”、“小工具”、“Misc”、“未分类”等无明确技术或业务边界的泛化兜底 List。
- **解散处理**：若用户账户中已存在此类 List，AI 方案应直接将其标记为解散（进入 `delete_list_ids` / `dissolved_lists`）。
- **重分配**：原归属于该泛化 List 的 Repo 视为未归类，按优先其他具体领域 List 或新建精细 List 的策略重新分配。

### 2. “意图驱动”标签保护与锁定

- **定义**：非客观领域划分、依赖用户个人主观场景的标签（如“毕设”、“项目参考”、“待学习”）。
- **询问机制**：在生成分类方案前，Agent 必须主动询问用户具体意图方向（例如：“注意到您有[毕设]分类，请问您的毕设具体研究方向是什么？”）。
- **约束规则**：
  - **未回答/跳过**：触发硬性锁定（`FROZEN`），AI 方案禁止新增任何项目入该 List，且严禁移出/删除现有项目。
  - **已回答方向**：记录入画像，AI 方案允许将符合该具体方向的新项目归入该 List，但依然严禁移出/删除原项目。
  - 意图 List 即使为空也不会被自动删除。
  - 上述约束仅作用于 AI 方案自动生成；确认页或对话中用户的手动勾选与调整不受限制。

## 画像运用

分析开始前必须读取画像：

```bash
python <skill_dir>/scripts/state.py dump-profile
```

- **stats** 提供语言/话题分布与近 90 天 star 记录，用于理解用户关注面；
- **insights** 为既往归纳的研究方向/近期关注方向，分类命名与归组应与其一致；若为空或明显过时，用 `python <skill_dir>/scripts/state.py set-insights ~/.gh-star-manager/profile_insights.json` 更新（见 SKILL.md 步骤 4）；
- **preferences** 是用户历次二次调整沉淀的规则，约束力高于本文档的一般策略——与之冲突时以偏好为准（除非用户本次明确推翻）。

## 阶段一：分类建议生成

> 以下内容供 Agent 在引擎基线之上补充分析时使用；脚本本身不做采样或 LLM 调用。

### 分层采样策略

stars 数量 > 100 时，按语言比例分层采样 `STARS_AI_SAMPLE_SIZE`（默认 60）个 repo 分析：

1. 统计所有 repo 的语言分布；
2. 按语言占比分配采样名额，每种语言至少 1 个；
3. 在每个语言组内随机采样。

### 分析维度

- **用途**：工具/库/学习资源/框架/应用；
- **领域**：Web/AI-ML/DevOps/移动端/数据/安全/基础设施；
- **活跃度**：基于 `pushed_at` 判断最近活跃时间；
- **语言**：主要编程语言。

### 分类原则

- 按用途或领域分组，而非仅按语言；
- 每个分类有明确描述，说明什么类型的 repo 归入此类；
- 建议 5-8 个分类；
- 优先复用画像 insights 中的研究方向作为分组骨架，与现有 Lists 避免重复。

### 分类建议输出格式

```json
{
  "lists": [
    {
      "name": "AI/ML Tools",
      "description": "AI and machine learning tools, frameworks, and utilities",
      "keywords": ["machine-learning", "deep-learning", "pytorch", "tensorflow"]
    }
  ]
}
```

## 阶段二：批量分类

> 以下内容供 Agent 在引擎基线之上补充分析时使用；脚本本身不做分批 LLM 调用。

### 分批处理

每批 `STARS_AI_BATCH_SIZE`（默认 30）个 repo 独立分析。

### 分类决策

| 决策 | 含义 | 条件 |
|------|------|------|
| categorize | 归入某个 List | repo 符合某个分类的描述 |
| keep | 保持不变 | 已在合适的 List 中，或不属于任何分类 |
| unstar | 建议取消 star | 仅用于明确废弃/损坏的 repo（保守策略） |

### 批量分类 Prompt 模板

对每批 repo，构建如下分析请求：

```
将以下 GitHub repos 分类到对应 List。

List 列表(使用编号):
1. AI/ML Tools
2. Web Development
...

操作说明:
- "categorize": 分配到新 List(使用编号 1-N)。一个 repo 可以在多个 List 中。
- "keep": 已分类良好或不属于任何 List。
- "unstar": 仅废弃/搞笑/损坏的 repo(保守!)

Repos:
- owner/repo1 | description | Python | star_count | age
- owner/repo2 | description | JavaScript | star_count | age

返回 JSON:
{
  "summary": "简要分类总结",
  "repos": [
    { "repo": "owner/name", "action": "categorize", "list": 1 },
    { "repo": "owner/name", "action": "keep" }
  ]
}
```

### 已有 List 处理

对于已在 List 中的 repo（标记为 `IN:[list_name]`）：

- 已分类良好 -> keep；
- 适合其他 List -> 额外 categorize。

## 批量导入评估

输入为 `repo_insight.py` 的输出（README 摘要 + 近期 issues）。对每个 repo 产出极简判断：

- **match**（high/mid/low）：与画像 insights 的研究方向、preferences 规则、现有 Lists 主题的匹配度。判据示例：topics/语言命中画像高频项 -> high；仅领域相关 -> mid；无明显关联 -> low。
- **reason**：一句话说明为什么这样归类/匹配，如「LLM 推理框架，与你近期关注的 vLLM 同方向」。
- **issues_note**：仅在 issues 暴露问题时填写，如「近 3 个月 40+ 个 bug report 无响应」「项目已停止维护」；健康项目省略此字段。
- **action**：默认 `categorize`；match=low 且有明显问题时建议 `reject`；用户明确要求全部导入时全部 `categorize`/`keep`。

判断必须基于 insight 实际内容，禁止臆测 README 未提供的信息。最终把结果写成 `mode: "import"` 的 plan JSON（字段见 [plan JSON 契约](#plan-json-契约)），不要调用 `generate_review_plan.py`。

## 新增项目归类策略

### 核心原则：优先现有组

1. **优先匹配现有 Lists**：分析每个新 repo 与现有 List 名称和描述的语义匹配度；
2. **尽量不开新组**：完全不符合任何现有 List 主题时才建议新建；
3. **用户手动指定优先**：用户明确指定分组时直接采用。

### 匹配流程

1. 获取现有 Lists 的名称和描述；
2. 计算每个新 repo 与各 List 的语义相关度；
3. 分配规则：
   - 高匹配：直接归入；
   - 中匹配：归入但在方案中保留理由，供确认页核对；
   - 低匹配：暂不归类（action=keep），汇总后由用户在确认页决定；
4. 未归类 repo 数量 >= 3 且主题相近 -> 建议创建新 List；否则由用户决定。

## Unstar 清理策略

### 脚本自动建议（organize 基线）

- moderate：仅 `archived` 且 star 数 < 100；
- aggressive：`archived` 或 star 数 < 200；
- star 数 >= `STARS_UNSTAR_SAFE_THRESHOLD`（默认 5000）的 repo 强制排除；
- 单次 unstar 超过 `STARS_UNSTAR_LIMIT`（默认 50）会被拒绝，需要拆批。

### 保守原则

| 建议 unstar | 不建议 unstar |
|-------------|--------------|
| 已废弃且有替代方案 | 已归档但仍有参考价值 |
| 搞笑/meme 项目 | 老旧但经典的稳定库 |
| 明确标记损坏/放弃 | 学习资源 |
| 过时的个人 fork | 高 star（5k+）项目 |

### 清理条件选项（Agent 补充分析）

用户可选清理条件，Agent 分析时优先读取 `.env` 或环境变量对应配置：

- **archived**：被所有者标记为 archived 的 repo；
- **stale**：超过 `STARS_STALE_YEARS`（默认 2）年未更新；
- **low_stars**：star 数低于 `STARS_LOW_STARS_THRESHOLD`（默认 100/200，随模式）；
- **deprecated**：有替代方案或标记为 deprecated；
- **personal_fork**：个人 fork 且已过时；
- **joke_meme**：搞笑/meme 项目。

### 分析流程

1. 按用户选择的条件构建分析请求；
2. 每批 `STARS_AI_BATCH_SIZE`（默认 30，纯 unstar 分析最大 `STARS_UNSTAR_LIMIT` 默认 50）个 repo；
3. star 数 >= `STARS_UNSTAR_SAFE_THRESHOLD`（默认 5000）强制排除，除非用户指名；
4. 输出建议 unstar 的 repo 列表及原因，并明确标注哪些来自脚本基线、哪些是 Agent 补充。

## plan JSON 契约

AI 分析的最终产物是 plan JSON（写入 `review_plan.json`），供确认页与服务端消费：

```json
{
  "mode": "organize",
  "organize_mode": "moderate",
  "generated_at": "2026-08-04 15:00",
  "lists": [{"id": "UL_xxx", "name": "AI/ML Tools", "description": "..."}],
  "new_lists": [{"id": "NEW_1", "name": "Rust Tools", "description": "..."}],
  "dissolved_lists": [{"id": "UL_yyy", "name": "小工具", "reason": "泛化兜底标签"}],
  "intent_lists": [{"id": "UL_zzz", "name": "毕设", "status": "frozen", "intent": null, "rule": "..."}],
  "delete_list_ids": ["UL_yyy"],
  "repos": [
    {
      "full_name": "owner/repo",
      "node_id": "R_xxx",
      "description": "...",
      "language": "Python",
      "stargazers_count": 1234,
      "archived": false,
      "action": "categorize",
      "list_ids": ["UL_xxx", "NEW_1"],
      "reason": "一句话归类理由",
      "match": "high",
      "issues_note": "仅在有问题时填写",
      "ai_summary": {
        "positioning": "产品定位",
        "features": ["核心特色"],
        "issues_summary": "Issues 风险"
      }
    }
  ]
}
```

字段要求：

- `mode`：`organize`（全量整理/清理）或 `import`（批量导入）；
- `lists`：现有 List 原样透传（来自 `github_lists.py list`）；
- `new_lists`：建议新建的 List，`id` 用 `NEW_N` 占位，写回时替换为真实 id；
- `dissolved_lists` / `intent_lists` / `delete_list_ids`：organize 方案使用；`delete_list_ids` 包含要解散的泛化 List 与空 List；
- `repos[].action`：organize 用 `categorize`/`keep`/`unstar`；import 用 `categorize`/`keep`/`reject`；
- `repos[].list_ids`：该 repo 的完整目标 List 集合（全量替换语义，含要保留的已有归属）；
- `reason` 每个 repo 必填；`match`/`issues_note`/`ai_summary` 为展示用，保持极简。

import 方案最少需要 `mode`、`lists`、`new_lists`、`repos` 四个字段；`organize_mode`、`dissolved_lists`、`intent_lists`、`delete_list_ids` 可省略。

## 写回执行流程

所有写操作前先创建 checkpoint：

```bash
python <skill_dir>/scripts/star_ops.py backup \
  --stars-file ~/.gh-star-manager/stars.json \
  --lists-file ~/.gh-star-manager/lists.json
```

### organize 写回

1. **新建 List**：对 `plan.new_lists` 逐个执行 `github_lists.py create --name "..." --description "..."`，记录 `NEW_N -> 真实 SL_xxx` 映射。
2. **归类**：生成 `~/.gh-star-manager/set_lists.json`，格式 `[{"node_id": "R_xxx", "list_ids": ["UL_xxx", "SL_new"]}, ...]`；只包含 `action=categorize` 且 `list_ids` 非空的 repo。`list_ids` 必须是完整集合（含要保留的旧归属），然后执行：
   ```bash
   python <skill_dir>/scripts/github_lists.py batch-set-lists --input-file ~/.gh-star-manager/set_lists.json
   ```
3. **Unstar**：把 `action=unstar` 的 `full_name` 写入 `unstar_repos.json`（`["owner/repo", ...]`），执行：
   ```bash
   python <skill_dir>/scripts/star_ops.py batch-unstar --input-file ~/.gh-star-manager/unstar_repos.json
   ```
4. **删除 List**：对 `plan.delete_list_ids` 逐个执行 `github_lists.py delete --list-id SL_xxx`，放在归类写回之后。

### import 写回

1. 新建 List 并记录 id 映射（同上）。
2. 把 `action` 为 `categorize`/`keep` 的仓库写入 `new_repos.json`，执行：
   ```bash
   python <skill_dir>/scripts/star_ops.py batch-star-info --input-file ~/.gh-star-manager/new_repos.json
   ```
   该命令会 star 这些仓库并返回每个 repo 的 `node_id`；`reject` 的仓库不要写入。
3. 用返回的 `node_id` 与解析后的 `list_ids` 生成 `set_lists.json`，执行 `batch-set-lists`。

### 失败处理

- `batch-set-lists` 与 `batch-unstar` 返回 `failed` 时逐条报告，不要静默重试破坏性操作；
- unstar 超过 50 项时拆批，高星保护会自动跳过并返回 `skipped_high_stars`；
- 静态确认页会下载 `review_plan.json`，写回前重新校验；server 模式的保存副本为 `~/.gh-star-manager/review_plan_saved.json`。

## 备份与恢复流程

备份可通过 CLI 查看与加载：

```bash
python <skill_dir>/scripts/star_ops.py list-backups
python <skill_dir>/scripts/star_ops.py load-backup --filepath ~/.github-stars-backup/backup_20250117_120000.json
```

备份时若用 `--output-dir` 自定义目录，`list-backups` 亦需带相同的 `--output-dir`。

### 备份数据格式

备份文件保存在 `~/.github-stars-backup/`，格式：

```json
{
  "timestamp": "20250117_120000",
  "stars": [{"full_name": "owner/repo", "...": "..."}],
  "lists": [
    {
      "id": "...", "name": "List Name", "description": "...",
      "is_private": false, "item_count": 12,
      "repos": [{"node_id": "R_xxx", "full_name": "owner/repo"}]
    }
  ]
}
```

`lists` 来自 `github_lists.py list --with-items`，每个 List 的 `repos` 为该 List 全部成员。

### 恢复步骤

恢复操作分两步，均须先通过「写操作闸门」获得用户明确授权：

1. **恢复 stars**：对比备份与当前 stars，将缺失 repo 写入 `restore_repos.json` 后执行 `python <skill_dir>/scripts/star_ops.py batch-star --input-file restore_repos.json`（单项失败记入 `failed` 结果并继续）。
2. **恢复 List 归类**（需备份为 `--with-items` 产物）：
   - 执行 `python <skill_dir>/scripts/github_lists.py list` 获取当前账户 Lists；
   - 缺失的 List 使用 `create` 重建并记录返回的新 `list_id`；
   - 构建 `batch-set-lists` 输入文件，回填成员——`node_id` 取自备份中该 List 的 `repos`；同一 repo 属于多个 List 时合并 `list_ids` 后统一回填。
