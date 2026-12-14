---
name: github-star-manager
description: 整理、分类、清理、备份与恢复 GitHub Stars（收藏），管理 Star Lists，批量评估/导入仓库，或按需 unstar。只要用户抱怨「star 太多/收藏夹太乱」，要求整理、清理、归类、备份、恢复 GitHub 收藏，管理 List，批量收藏，或评估某个仓库值不值得 star，就使用本技能；提到 "organize my GitHub stars"、"clean up starred repos"、"GitHub Lists"、"curate/backup/restore stars" 也触发。支持 organize/import/backup 三种模式，凭证可从环境变量、gh CLI 或 ~/.gh-star-manager/.env 自动解析。
---

# GitHub Stars Manager

把散乱的 GitHub Stars 整理成可用知识库：同步全量收藏与 List 归属 -> 生成分类/清理方案 -> 用户确认 -> 备份后写回 GitHub。

## 前置条件与配置

- **运行时**: Python >= 3.7，`pip install requests>=2.28`。
- **凭证**: GitHub Token（Classic PAT 需 `public_repo` + `read:user` + `user` scope）。按以下顺序解析，已存在的进程环境变量永不覆盖：
  1. 环境变量 `GITHUB_TOKEN`（宿主 Agent 连接器或 shell 注入）；
  2. `GH_STAR_MANAGER_ENV` 指向的 `.env`；
  3. `~/.gh-star-manager/.env`（跨项目通用，推荐）；
  4. Skill 根目录 `.env`（兼容旧版）；
  5. 本地 GitHub CLI：自动执行 `gh auth token`（零配置）。
- **工作目录**: 所有中间产物与状态统一写入 `~/.gh-star-manager/`，可用 `GH_STAR_MANAGER_WORKDIR` 覆盖；不要写进用户项目目录。
- **确认模式**: `GH_STAR_MANAGER_REVIEW_MODE` 可选 `chat`（推荐）、`static`、`server`。
- **写操作闸门**: 任何写回必须先备份，再向用户展示方案，获得明确授权后才执行。
- **安全边界**: star >= 5000 默认不 unstar；单次 unstar 上限 50；Token 不得出现在 JSON、日志或命令参数中。

## 配置自愈

脚本报 `Missing GITHUB_TOKEN` 或 `401 Unauthorized` 时：

1. 提示用户运行 `gh auth login`，或让用户提供 Token（https://github.com/settings/tokens）。
2. 将 Token 写入 `~/.gh-star-manager/.env`（`GITHUB_TOKEN=ghp_xxx`）。
3. 自动重跑失败命令，无需用户重复指示。

## 工作流

> 命令中的 `<skill_dir>` 指本 Skill 的绝对路径；产物路径均指向 `~/.gh-star-manager/`。

### 步骤 1：同步与校验

```bash
python <skill_dir>/scripts/star_ops.py user
python <skill_dir>/scripts/star_ops.py check-scopes
python <skill_dir>/scripts/fetch_stars.py --sync -o ~/.gh-star-manager/stars.json
python <skill_dir>/scripts/github_lists.py list --with-items -o ~/.gh-star-manager/lists.json
```

完成准则：`can_create_lists: true`；两个 JSON 均返回 `status: success`（退出码 0）；`lists.json` 中每个 List 都带 `repos` 成员数组（生成方案与备份都依赖它）。

### 步骤 2：生成方案

先读取用户画像：

```bash
python <skill_dir>/scripts/state.py dump-profile
```

#### organize（整理/清理已有 Stars）

1. 若画像或现有 List 中存在意图驱动标签（如「毕设」「待学习」），先询问用户具体方向；未回答则按 `FROZEN` 处理。
2. 运行方案引擎（按需三选一，均写入同一个 `review_plan.json`）：

```bash
# 基础方案
python <skill_dir>/scripts/generate_review_plan.py
# 用户已回答意图方向时：把 {"毕设":"多模态"} 写入 ~/.gh-star-manager/intent_answers.json，再传入文件路径
python <skill_dir>/scripts/generate_review_plan.py --intent-answers ~/.gh-star-manager/intent_answers.json
# 可选：已有 insights.json 时附带 README/issues 摘要
python <skill_dir>/scripts/generate_review_plan.py --insights-file ~/.gh-star-manager/insights.json
```

输出固定为 `~/.gh-star-manager/review_plan.json`。分类策略、泛化标签解散、意图锁定、模式阈值与 plan 契约见 [references/analysis-guide.md](references/analysis-guide.md)；首次整理或需要调整规则时加载该文档。

#### import（批量评估/导入新仓库）

1. 将待评估仓库写入 `~/.gh-star-manager/new_repos.json`，格式 `["owner/repo", ...]`。
2. 抓取 README 摘要与近期 issues：

```bash
python <skill_dir>/scripts/repo_insight.py --input-file ~/.gh-star-manager/new_repos.json -o ~/.gh-star-manager/insights.json
```

3. Agent 读取 `insights.json`、`stars.json`、`lists.json` 与用户画像，按 [references/analysis-guide.md#plan-json-契约](references/analysis-guide.md#plan-json-契约) 手工生成 `mode: "import"` 的 `~/.gh-star-manager/review_plan.json`（`action` 用 `categorize`/`keep`/`reject`）。`generate_review_plan.py` 只生成 organize 方案，不要用于 import。

完成准则：`review_plan.json` 符合契约，每个 repo 有 `reason`，`list_ids` 为完整目标集合。

### 步骤 3：确认与写回

按 `GH_STAR_MANAGER_REVIEW_MODE` 选择：

- **chat（推荐）**: 在对话中列出将新建/解散/删除的 List、unstar 清单和归类结果；用户明确授权后，先备份，再按 [references/analysis-guide.md#写回执行流程](references/analysis-guide.md#写回执行流程) 调用 CLI 写回。
- **static（可视化预览）**:
  ```bash
  python <skill_dir>/scripts/build_review.py --plan-file ~/.gh-star-manager/review_plan.json --output ~/.gh-star-manager/review.html
  ```
  让用户打开 `review.html` 预览或导出调整后的 JSON，再由 Agent 按授权执行 CLI 写回。
- **server（仅独立桌面）**:
  ```bash
  python <skill_dir>/scripts/review_server.py --plan-file ~/.gh-star-manager/review_plan.json
  ```
  本地 Web 服务会自动备份，并在写回完成后 3 秒退出；Agent 环境不要使用。

完成准则：备份文件已生成；用户明确授权；写回命令退出码 0 且无 `failed` 项（失败项需逐条报告）。

### 步骤 4：偏好蒸馏

对比用户最终方案与原始建议，把可复用差异写入画像：

```bash
python <skill_dir>/scripts/state.py add-preference "规则描述"
# 画像 insights 为空或明显过时时：把研究方向的 JSON 写入 ~/.gh-star-manager/profile_insights.json，再传入文件路径
python <skill_dir>/scripts/state.py set-insights ~/.gh-star-manager/profile_insights.json
```

### 步骤 5：备份与恢复（可选）

备份默认落在 `~/.github-stars-backup/`。查看、加载和恢复的具体命令见 [references/analysis-guide.md#备份与恢复流程](references/analysis-guide.md#备份与恢复流程)。

## 异常降级

- GraphQL 变更或 Token 缺少 List 权限：`github_lists.py` 返回 `fallback_recommended: true` 时，改为输出 Markdown/Awesome-list 结构化报告，不做 List 写回。
- 服务启动失败：降级到 static 模式生成 HTML，或直接在 chat 模式执行 CLI 写回。

## 资源索引

| 资源 | 用途 / 何时加载 |
| :--- | :--- |
| [scripts/star_ops.py](scripts/star_ops.py) | 用户校验、star/unstar、备份/恢复、批量 star |
| [scripts/fetch_stars.py](scripts/fetch_stars.py) | 拉取全量 Stars 并同步本地状态 |
| [scripts/github_lists.py](scripts/github_lists.py) | List 查询/创建/更新/删除/批量归类 |
| [scripts/repo_insight.py](scripts/repo_insight.py) | import 模式抓取 README 与 issues |
| [scripts/generate_review_plan.py](scripts/generate_review_plan.py) | organize 模式生成基线方案 |
| [scripts/build_review.py](scripts/build_review.py) | static 模式生成只读确认页 |
| [scripts/review_server.py](scripts/review_server.py) | server 模式一键确认写回（仅独立桌面） |
| [scripts/state.py](scripts/state.py) | 用户画像、偏好与 stars 状态 |
| [references/analysis-guide.md](references/analysis-guide.md) | 分类策略、标签规则、plan 契约、写回与恢复细节 |
