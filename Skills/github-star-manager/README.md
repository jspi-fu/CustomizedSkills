# github-star-manager

> GitHub Stars 过百后找东西像翻垃圾堆。这个 Skill 让 Agent 帮你整理、分类、清理、备份和恢复收藏——写回前先备份，只清理垃圾不碰宝贝。

## 能做什么

- **全量整理**：同步 Stars 与 List，按主题归类、解散泛化 List、删除空 List。
- **清理**：按 archived / 低星 / 长期停更 / fork / meme 等条件给出 unstar 建议，高星默认保护。
- **批量导入**：抓取 README 与近期 issues，评估匹配度后收藏并归入 List。
- **备份恢复**：自动备份 stars 与 List 归属，可按时间点恢复。
- **零配置凭证**：优先复用本地 `gh auth login`，无需手动生成 PAT。
- **模式可选**：`conservative`（保守）/ `moderate`（默认）/ `aggressive`（激进），策略详见 [analysis-guide.md](references/analysis-guide.md)。

## 触发示例

- “帮我整理一下我的 GitHub stars，现在太乱了”
- “按激进模式整理 stars，并清理空 List”
- “一键导入这几个仓库，评估要不要收藏：openai/whisper, ggml-org/llama.cpp”
- “帮我把这几个仓库加入收藏并自动归类”
- “清理一下 stars 里长期未更新或废弃的项目”
- “把 stars 恢复到上周整理前的备份”
- “organize my GitHub stars / clean up my starred repos”

## 快速开始

1. 准备 Token（按优先级，`<skill_dir>` 指本 Skill 的绝对路径）：
   - 本地登录过 GitHub CLI：直接可用（自动执行 `gh auth token`）。
   - 设置环境变量 `GITHUB_TOKEN`。
   - 或创建 `~/.gh-star-manager/.env`：

     ```bash
     GITHUB_TOKEN=ghp_xxxxxxxxxxxx
     ```

     PAT 需 `public_repo` + `read:user` + `user` scope。

2. 验证：

   ```bash
   python <skill_dir>/scripts/star_ops.py user
   python <skill_dir>/scripts/star_ops.py check-scopes
   ```

   返回 `can_create_lists: true` 即就绪。缺 Token 时 Skill 会提示 `gh auth login`，或写入 `~/.gh-star-manager/.env` 后自动重试。

3. 直接对 Agent 说上面的触发示例。完整工作流、脚本索引与命令见 [SKILL.md](SKILL.md)。

## 安全边界

- 写回前强制备份；恢复前展示差异并二次确认。
- star >= 5000 默认不 unstar；单次 unstar 上限 50。
- Token 只从环境变量或 `.env` 读取，不写入 JSON、日志或 CLI 参数。
- 中间产物落在 `~/.gh-star-manager/`，不污染当前项目。

## 更多

- [SKILL.md](SKILL.md)：完整工作流与脚本索引
- [references/analysis-guide.md](references/analysis-guide.md)：整理模式、标签规则、plan 契约、写回与恢复
