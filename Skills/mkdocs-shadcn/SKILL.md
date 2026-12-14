---
name: mkdocs-shadcn
description: 使用 mkdocs-shadcn 主题编写、排版、修复 MkDocs 文档站点。只要用户提到 mkdocs、mkdocs.yml、shadcn 主题、文档站、站点导航/插件/扩展、Markdown 排版，或要求写/改文档页、提示框（admonition）、折叠块（details）、标签页（tab）、图片居中、标题分割线、批量格式化，就使用本技能；即使用户没有明说“mkdocs-shadcn”，或只是抱怨“样式不生效”“语法不渲染”，也应触发。
---

# mkdocs-shadcn 文档排版

按 shadcn 主题规范完成配置检查、内容排版与格式化。

## 安全边界（先读）

- `check_config.py` 默认只检查、不写文件；只有加 `--apply` 才会重写 `mkdocs.yml`，且会丢失 YAML 注释与键顺序。应用前先展示问题与补充项，征得用户同意，并确认项目已提交或备份。
- `format.py` 会**原地改写**目标 `.md` 文件，不自动备份。只对用户指定的文件或文档目录运行，不要对项目根目录、源码目录或含无关文档的目录运行；运行前确认 `git status` 干净或已备份。
- 不要擅自覆盖用户已有的页面内容、导航或插件配置；改动后让用户用 `git diff` 复核。
- 依赖：Python 3.8+；`check_config.py` 需要 PyYAML（`pip install pyyaml`），`format.py` 只用标准库。
- 两个脚本都支持 `--help`，命令不确定时先运行 `python scripts/*.py --help`。

## 工作流程

### 1. 检查项目配置

```bash
python <mkdocs-shadcn-path>/scripts/check_config.py <项目目录>
```

- 检查 `theme.name` 是否为 `shadcn`、是否包含 `search` 插件、推荐的 Markdown 扩展、`nav` 与 `site_name`。
- 输出“建议补充的配置”，不修改文件。
- 确认建议合理且用户同意后，再加 `--apply` 写回：

```bash
python <mkdocs-shadcn-path>/scripts/check_config.py ./my-project --apply
```

脚本只检查核心必需项；`pymdownx.arithmatex` 等可选扩展按页面需要添加，完整配置见 [configuration.md](references/configuration.md)。

### 2. 排版内容

按内容特征选择语法：

| 内容特征 | 语法 | 示例 |
|----------|------|------|
| 较长、非必读内容 | `/// details` | `/// details \| 完整配置项说明` |
| FAQ 问答 | `/// details` | `/// details \| ❓ 什么是 XXX？` |
| 多平台/互斥选项 | `/// tab` | `/// tab \| Windows` / `/// tab \| macOS` |
| 技巧、建议 | `!!! tip` | `!!! tip "最佳实践"` |
| 警告、风险 | `!!! warning` / `!!! danger` | `!!! warning "安全提示"` |
| 补充说明 | `!!! note` / `!!! info` | `!!! note "说明"` |

排版规则：

- H2 下方紧跟 `---`，`---` 后直接写正文；同一 H2 下第二个及以后的 H3 上方加 `---`，第一个 H3 不加。
- 同一组列表的列表项之间不留空行。
- 图片使用 `/assets/...` 绝对路径，交给 `format.py` 统一居中。
- Details / Tab 的 `|` 两侧留空格，块尾必须有 `///`；Admonition 内容缩进 4 个空格。

**按需加载参考**：

| 场景 | 读取 |
|------|------|
| 不确定具体语法、参数或渲染异常 | [syntax-guide.md](references/syntax-guide.md) |
| 需要完整页面范式或多种元素的组合写法 | [examples.md](references/examples.md) |
| 修改 mkdocs.yml、主题、插件、导航、部署 | [configuration.md](references/configuration.md) |

### 3. 格式化文档

```bash
python <mkdocs-shadcn-path>/scripts/format.py <文件或目录>
```

脚本处理：删除旧的独立分隔线、按 H2/H3 规则补 `---`、把 Markdown 图片与 `<img>` 统一为居中 HTML、规范化 `assets/` 路径、修正列表间距。围栏代码块内的内容不会被改写；目录模式会跳过 `assets`，只处理 `.md`。

- 优先只格式化本次改动的文件；需要批量处理时先确认范围。
- 格式化后用 `git diff` 复核；若结果异常，用 `git checkout -- <文件>` 回滚，不要手工逐行修补脚本产物。
- 报错优先检查文件编码是否为 UTF-8。

## 页面与项目模板

- 新建页面：复制 [assets/page-template.md](assets/page-template.md)，替换标题、摘要与正文。Frontmatter 必须用 `---` 包裹，常用字段：`title`、`summary`、`order`、`show_datetime`。
- 新建项目：参考 [assets/mkdocs-template.yml](assets/mkdocs-template.yml) 创建 `mkdocs.yml`，再运行配置检查。该模板与 [configuration.md](references/configuration.md) 的完整配置保持一致。
- `summary` 概括页面核心内容，不要写成 `title` 的简单扩写；需要排序时显式设置 `order`，避免依赖默认顺序。

## 资源速查

| 路径 | 用途 |
|------|------|
| `scripts/check_config.py` | 检查/补充 mkdocs.yml（`--apply` 才写入） |
| `scripts/format.py` | 原地格式化 Markdown（建议先备份） |
| `assets/page-template.md` | 新页面起点 |
| `assets/mkdocs-template.yml` | 新项目 mkdocs.yml 模板 |
| `references/syntax-guide.md` | 语法手册与排障 |
| `references/examples.md` | 完整页面示例 |
| `references/configuration.md` | mkdocs.yml 全量配置参考 |

## 常见问题

| 现象 | 排查 |
|------|------|
| `/// details` / `/// tab` 不渲染 | `markdown_extensions` 是否含 `pymdownx.blocks.details` / `pymdownx.blocks.tab`；`|` 两侧是否有空格；结尾是否有 `///` |
| `!!!` 提示框不渲染 | 是否启用 `admonition`；内容是否缩进 4 个空格 |
| 数学公式不渲染 | 是否启用 `pymdownx.arithmatex` 且设置 `generic: true` |
| 图片路径失效 | 是否使用 `/assets/...` 绝对路径 |
| `--apply` 后配置未变化 | 文件是否可写；是否先看了检查输出；必要时手动合并建议项 |
| 脚本提示缺少模块 | `pip install pyyaml`；确认 Python 版本 >= 3.8 |

## 反例

- 不要把核心概念、关键步骤折叠进 `/// details`；折叠只用于可选阅读内容。
- 不要所有强调都用 `!!! warning`；按严重程度区分 `tip` / `note` / `warning` / `danger`。
- 不要把有先后依赖的步骤放进 `/// tab`；用顺序列表。
- Details 标题要有信息量，不要写“点击查看详情”。
- 不要对未确认的目录直接运行 `format.py`，也不要跳过 `git diff` 复核。
- 不要在没有用户同意时用 `--apply` 重写 `mkdocs.yml`。
