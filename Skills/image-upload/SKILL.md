---
name: image-upload
description: 把 Markdown/HTML/TXT 文档中的本地或网络图片上传到图床，并把原文链接原地替换为远程直链；支持单图上传、全量转存（mirror）、内容指纹去重与多图床切换。只要用户提到「上传图片/图片外链/图床/图床化/转存图片/把文档图片搬到图床/替换本地图片链接」，或说 "mirror images"、"upload images to image host"、"replace local image links"，就使用本技能；即使用户没有明确说「图床」也应触发。
---

# 图床化 Skill

扫描文档中的图片引用，上传到图床（ImgBB / Freeimage / UploadMe / ImgLink），把本地路径或旧外链替换为远程直链。

## 前置条件

- Node.js >= 18（使用内置 `fetch` / `FormData`，无需 npm 依赖）。
- 任一图床的 API Key；未配置时默认使用 ImgLink。
- 脚本位于 `<skill_dir>/scripts/upload.mjs`，`<skill_dir>` 指本 Skill 的绝对路径。

## 执行步骤

### Step 1 — 确定模式

- **document**：用户指定一篇文档 -> 扫描本地图片引用（`![](./...)` / `<img src="...">`）。
- **single**：用户指定单张图片 -> 直接上传并返回 URL。
- **mirror**：用户要求「全量转存 / 把文档里所有图片（含网络图片）搬到我的图床」-> 本地图片 + 文档内远程 URL 图片一起转存。

支持文档扩展名：`.md`、`.markdown`、`.html`、`.htm`、`.txt`。完成标准：模式和目标路径已明确。

### Step 2 — 配置图床

`upload.mjs` 会自动加载 `.env`，搜索顺序（命中第一个即停止）：

1. 当前工作目录 `.env`
2. Skill 根目录 `.env`
3. `~/.claude/.env`
4. `~/.env`

读取 `IMAGE_UPLOAD_PROVIDER`（默认 `imglink`）和对应 Key：`IMGLINK_API_KEY` / `IMGBB_API_KEY` / `FREEIMAGE_API_KEY` / `UPLOADME_API_KEY`。

若报 `Missing *_API_KEY`：

1. 按 [`references/providers.md`](references/providers.md) 给出对应图床的 Key 获取链接；
2. 询问用户粘贴 Key；
3. 写入搜索顺序中第一个已存在的 `.env`；若都不存在，写 `~/.claude/.env`。若写入的是项目内 `.env`，提醒用户不要提交密钥；
4. 静默重试上传。

完成标准：provider 已确认，对应 Key 已就绪；或用户明确放弃。

### Step 3 — 上传

```bash
# document：仅打印映射表
node <skill_dir>/scripts/upload.mjs /path/to/document.md

# document：原地替换链接
node <skill_dir>/scripts/upload.mjs /path/to/document.md --replace

# mirror：含网络图片，原地替换
node <skill_dir>/scripts/upload.mjs /path/to/document.md --mirror --replace

# single
node <skill_dir>/scripts/upload.mjs /path/to/image.png

# 指定图床 / 查看全部图床
node <skill_dir>/scripts/upload.mjs /path/to/image.png --provider imgbb
node <skill_dir>/scripts/upload.mjs --list
```

`--name` 可在 single 模式指定上传文件名；`--list` 列出 provider 与上限。

**格式与上限**（脚本按 MIME 魔数 + 扩展名校验；四家均支持 JPEG/PNG/GIF/WebP/BMP）：

| 图床 | 单文件上限 | 额外格式 |
| :--- | :--- | :--- |
| ImgLink（默认） | 50 MB | SVG、ICO、AVIF |
| ImgBB | 32 MB | - |
| Freeimage | 64 MB | - |
| UploadMe | 64 MB（游客 32 MB） | AVIF |

- SVG / ICO 只有 ImgLink 支持；AVIF 只有 ImgLink 与 UploadMe 支持。脚本不会自动逐图切换图床：当前 provider 不支持时，该图上传失败并保留原链接；改用 `--provider imglink` 重跑，或先手动上传该图。
- 超过上限或缺失的本地文件会记录警告并跳过，其余图片继续上传。
- **内容去重**：上传前按 `provider:sha256(内容)` 查询技能根目录 `.image-upload-cache.json`；命中且 HEAD 存活则复用直链，失效则重新上传。同一内容跨文档/跨次运行不会重复占用图床，也避开 Chevereto 的 `101 Duplicated upload`。
- **mirror 幂等**：远程 URL 的 host 已是目标图床直链域名时跳过；远程下载失败只影响该图。

完成标准：所有扫描到的图片都有上传结果（成功 URL 或明确的跳过/失败理由），无遗漏。

### Step 4 — 输出结果

- **document（无 `--replace`）**：输出映射表 `本地路径 -> 远程直链 -> Markdown 引用`。
- **document（有 `--replace`）**：确认文档已写回，报告替换数量。
- **single**：返回 URL、`![name](url)`、`<img src="url">`、`[IMG]url[/IMG]`；图床返回时附带 viewer/delete 链接。

完成标准：结果已展示给用户；替换模式下文档已实际写回磁盘。

需要图床端点、鉴权细节、Key 申请地址或排障时，加载 [`references/providers.md`](references/providers.md)。
