---
name: ideological-self-report
description: 生成或修改思想汇报、入党思想汇报、入党积极分子/预备党员季度思想汇报、转正思想汇报。只要用户说“帮我写思想汇报”“写一篇季度思想汇报”“思想汇报怎么改”“入党汇报材料”，或提供历史思想汇报要求仿写、去重、润色，就使用本技能；即使用户没有明确说“思想汇报生成器”也应触发。技能按党章规范与用户个人写作风格生成 Markdown 文档，并完成格式、字数与禁用表述质检。
---

# 思想汇报生成

依据个人风格配置与政治规范，生成或改写思想汇报。

## 资源与调用时机

| 资源 | 作用 | 加载时机 |
|------|------|----------|
| [scripts/config_manager.py](scripts/config_manager.py) | 读写 `config.json`，管理风格与历史文件索引 | 每次开始生成前执行 `status`；初始化、换配置、保存分析结果时调用 |
| [references/requirements.md](references/requirements.md) | 格式、字数、内容与禁用表述的唯一标准 | 生成前必读，质检时逐项对照 |
| [references/cpc-constitution.md](references/cpc-constitution.md) | 中国共产党章程原文 | 仅在需要引用党章时读取；文件较长，按章节或关键词用文本检索（如 grep）定位，不要整篇加载 |
| `config.json` | 本地个人配置（姓名、身份、职务、字数分配、历史句式与缺点） | 由脚本读写，不要手工编辑；填写后不要提交到公共仓库 |

## 执行步骤

### 步骤 1：状态检查与风格初始化

```bash
python <skill-path>/scripts/config_manager.py status
```

用返回的 `initialized` 判定分支：

- **分支 A：`initialized` 为 false（从未初始化）**
  1. 询问用户二选一：`1. 提供历史思想汇报目录（分析风格）` 或 `2. 交互式填写基本信息`。
  2. **选项 1：分析历史文件**
     - 执行 `python <skill-path>/scripts/config_manager.py check --template-path "<历史汇报所在目录>"`。脚本只扫描目录下的 `.md` / `.txt`；用户给的是单个文件时，取其所在目录并先与用户确认扫描范围。
     - 读取返回的 `new_files` / `all_files` 中的文件（相对路径需拼上模板目录），提取：用户基本信息（姓名、身份、职务及时间线）、各章节字数、开篇句式、历史缺点主题。
     - 将分析结果写入临时 JSON 文件（UTF-8），结构如下：
       ```json
       {
         "user_info": {"name": "张三", "identity": "入党积极分子", "positions": [{"title": "学习委员", "start_date": "2025-09-01", "end_date": null}]},
         "word_count": {"total": "1700-1900字", "ideological": "600-700字", "study": "250-350字", "work": "250-350字", "life": "100-150字", "self_criticism": "150-200字"},
         "opening_patterns": ["历史开篇句"],
         "historical_weaknesses": [{"theme": "理论联系实际不足", "description": "具体表现", "date": "2025-12-01"}]
       }
       ```
     - 保存分析结果：
       ```bash
       python <skill-path>/scripts/config_manager.py save-analysis --analysis-data-file "<临时JSON文件路径>"
       ```
       也可用 `--analysis-data '<JSON字符串>'` 内联传入；PowerShell 下内联引号容易被吞，优先使用文件。
     - 执行 `python <skill-path>/scripts/config_manager.py mark-analyzed --files "文件1.md,文件2.md"`，将已分析文件登记进索引。
  3. **选项 2：交互式填写**
     - 收集姓名、身份及职务时间线，执行：
       ```bash
       python <skill-path>/scripts/config_manager.py setup --name "姓名" --identity "身份" --positions "2025-03-27:科爱社部长,2024-01:班级宣传委员"
       ```
     - `--positions` 的每一项为 `开始日期:职务名称`，多项用逗号分隔；中英文冒号、逗号均可。
  4. **完成后**执行 `status`，确认 `initialized` 为 true、`file_count` 与 `unanalyzed_count` 符合预期。

- **分支 B：`initialized` 为 true（已有配置）**
  1. 告知 `last_updated`，询问是否更换配置。
  2. **更换**：执行 `python <skill-path>/scripts/config_manager.py reset`，然后按分支 A 重新初始化。
  3. **不更换**：执行 `check` 检查新增或变更文件；返回“未配置模板路径”时跳过增量检查。若有新增或变更文件，按选项 1 的方式分析、`save-analysis` 并 `mark-analyzed`。

**完成标准**：`initialized` 为 true，`user_info` 中姓名、身份、职务时间线完整。

### 步骤 2：素材收集（本季度时政与实效）

1. **时政热点（步骤 2a，先完成）**
   - 以系统当前日期确定“本季度”，不得写成未来时间或过期季度。
   - 优先读取用户提供的学习资料（如 Markdown 原文）。
   - 用户要求推荐时，联网检索“本季度时政热点”，给出至少 5 个选题供选择。
   - 选题确认后，提炼 3 项政治理论学习要点，并记录来源。
2. **个人事项（步骤 2b）**
   - 询问本季度学习、工作、生活具体事项及最新职务变更。
   - 用户选择跳过时，可结合身份与时间线合理推演，但不得编造奖项、数字、日期或未发生的事件；推演内容需向用户说明。

**完成标准**：政治学习选题与要点已确认，个人事项已收集或明确标注为推演。

### 步骤 3：文本生成（政治对齐与差异去重）

读取 `config.json` 与 [requirements.md](references/requirements.md)，按配置生成正文：

- **开篇句式**：与 `opening_patterns` 全部历史句式比对，创作新句式，禁止复用或仅替换少量词语。
- **缺点与不足**：从 `historical_weaknesses` 排除已用主题，选入全新维度；写具体表现与改进方向，150-200 字，禁止“做事不够大胆”等模糊表述。
- **政治对齐**：引用党章时，先用文本检索定位 [cpc-constitution.md](references/cpc-constitution.md) 中的原文，逐字抄录到句号；提及理论指导时完整包含“习近平新时代中国特色社会主义思想”且顺序正确。
- **字数限额**：各章节严格匹配 `config.json` 的 `word_count` 分配。

**完成标准**：草稿覆盖思想政治、学习、工作、生活、缺点不足各模块，且无历史句式/缺点重复。

### 步骤 4：质量检查（Quality Gate）

对照 [requirements.md](references/requirements.md) 逐项检查，任何一项不通过都必须回改后再交付：

- 格式：标题居中、称谓顶格、正文首行空两格、结尾与“此致敬礼”、落款居右。
- 字数：各章节与总字数均在要求区间。
- 政治表述：党章引用与原文一致；理论名称完整且顺序正确。
- 禁用表述：不使用“自从被评为…”（改为“自从被确定为…”）、“以党员的标准要求自己”“党性修养”等。
- 真实性：无编造信息，无当前时间点之后的事件。
- 去重：开篇句式、缺点主题未与历史重复。

### 步骤 5：保存与交付

- 保存为 Markdown，命名为 `[用户姓名]思想汇报[YYYY-MM-DD].md`（例：`张三思想汇报2026-03-20.md`）。
- 正文落款日期必须与文件名日期完全一致。
- 目标文件已存在时先询问是否覆盖，不直接改写用户原稿。
