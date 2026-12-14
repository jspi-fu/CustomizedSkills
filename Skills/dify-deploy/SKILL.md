---
name: dify-deploy
description: 通过 ADMIN_API_KEY 调用 Dify Console Admin API，脚本化创建应用、导出 DSL、从本地文件或 URL 导入/覆盖 DSL，并自动确认异步导入终态。只要任务涉及对 Dify 实例的编程式操作——创建 workflow/advanced-chat 应用、备份或导出 yml、把工作流导入或更新到自建 Dify、批量部署、排查 Console API 的 401 或连接失败——即使用户没有点名本技能，也应使用。触发词：Dify 部署、导入 DSL、导出 DSL、Dify Console API、Admin API、ADMIN_API_KEY、导入工作流、更新 Dify 应用、Dify 自动化、deploy to Dify、import DSL、export workflow、Dify API。
---

# Dify Console Admin API（Node.js 驱动模式）

通过 `ADMIN_API_KEY` 调用 Dify Console API，完成应用创建与 DSL 导入导出。所有请求都用 Node.js 执行：大体积 DSL YAML 直接放进命令行会超出长度上限或产生转义错误，Node.js 读取文件后作为 JSON body 发送可避免这两类问题。

## 前置条件

- Node.js >= 18（使用内置全局 `fetch`）。
- 可访问的 Dify 实例，且服务端 `.env` 已启用 `ADMIN_API_KEY_ENABLE=true`。
- 只有运行 `scripts/fetch_keys.js` 时需要本机 Docker。

## Phase 1：配置加载

配置固定保存在当前工作区的 `.dify_key/config.json`：

```json
{
  "DIFY_BASE_URL": "http://127.0.0.1:5001",
  "ADMIN_API_KEY": "sk-admin-xxx",
  "WORKSPACE_ID": "d4e26a01-162f-4366-9a25-1c2c1bdd15dz"
}
```

`DIFY_BASE_URL` 填 Console 入口（如 `http://localhost`）或 API 直连地址（如 `http://127.0.0.1:5001`），不要带 `/console/api` 后缀。

### 自动获取

在**工作区根目录**执行（脚本会把配置写到当前目录的 `.dify_key/`）：

```bash
node "<skill_dir>/scripts/fetch_keys.js"
node "<skill_dir>/scripts/fetch_keys.js" "D:\dify\docker"
```

- 不带参数：通过运行中的 Docker 容器自动定位 Dify 部署目录和 `.env`。
- 带参数：直接指定包含 `.env` 的目录。
- 脚本会读取 `CONSOLE_API_URL`、`ADMIN_API_KEY`，查询数据库 `tenants` 表获取 `WORKSPACE_ID`，写入配置文件，并把 `.dify_key/` 追加到 `.gitignore`。
- 退出码非 0 表示有 Key 未获取；此时按 [README.md](README.md) 手动补齐，再继续。

读取配置后先确认三个字段都非空；任何请求都不要把 `ADMIN_API_KEY` 输出到终端或最终回复。

## Phase 2：鉴权与请求封装

所有请求带以下头：

- `Authorization: Bearer ${ADMIN_API_KEY}`
- `X-WORKSPACE-ID: ${WORKSPACE_ID}`
- 有 JSON body 时带 `Content-Type: application/json`

```javascript
const fs = require('fs');
const config = JSON.parse(fs.readFileSync('.dify_key/config.json', 'utf8'));
const baseUrl = config.DIFY_BASE_URL.replace(/\/+$/, '');

async function api(path, { method = 'GET', body } = {}) {
  const res = await fetch(`${baseUrl}${path}`, {
    method,
    headers: {
      Authorization: `Bearer ${config.ADMIN_API_KEY}`,
      'X-WORKSPACE-ID': config.WORKSPACE_ID,
      ...(body ? { 'Content-Type': 'application/json' } : {})
    },
    body: body ? JSON.stringify(body) : undefined
  });
  const data = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(`${method} ${path} -> ${res.status}: ${JSON.stringify(data)}`);
  return { status: res.status, data };
}
```

## 分支 A：创建应用

```javascript
async function createApp(appName, description = '') {
  const { status, data } = await api('/console/api/apps', {
    method: 'POST',
    body: { name: appName, mode: 'workflow', description }
  });
  if (status === 201) {
    console.log(`应用创建成功! App ID: ${data.id}`);
    return data;
  }
  throw new Error(`创建失败 [${status}]: ${JSON.stringify(data)}`);
}
```

完成标准：HTTP `201`，返回新应用的 `id`。需要 chatflow 时把 `mode` 改为 `advanced-chat`。

## 分支 B：导出 DSL

```javascript
async function exportDSL(appId, outputPath, includeSecret = false) {
  const { status, data } = await api(
    `/console/api/apps/${appId}/export?include_secret=${includeSecret}`
  );
  if (!data.data) throw new Error(`导出失败 [${status}]: 响应中没有 DSL 内容`);
  fs.writeFileSync(outputPath, data.data, 'utf8');
  console.log(`DSL 成功导出至: ${outputPath}`);
  return outputPath;
}
```

完成标准：HTTP `200`，本地文件写入非空 YAML。覆盖导入前先导出备份；`includeSecret` 默认 `false`，避免把密钥写入磁盘。

## 分支 C：导入或覆盖 DSL

```javascript
async function importDSL(yamlFilePath, targetAppId = null) {
  const payload = {
    mode: 'yaml-content',
    yaml_content: fs.readFileSync(yamlFilePath, 'utf8')
  };
  if (targetAppId) payload.app_id = targetAppId;
  const { status, data } = await api('/console/api/apps/imports', { method: 'POST', body: payload });
  return handleImportResponse(status, data);
}
```

从 URL 导入时沿用同一流程，把 payload 换成 `{ mode: 'yaml-url', yaml_url: '<url>' }`。传入 `targetAppId` 即覆盖现有应用；覆盖前必须先用分支 B 备份。

## Phase 3：异步导入终态确认

大 DSL 可能返回 HTTP `202` 且 `status: "pending"`。必须调用 confirm，直到状态收敛：

```javascript
async function handleImportResponse(statusCode, responseJson) {
  if (responseJson.status === 'pending' || statusCode === 202) {
    const importId = responseJson.id || responseJson.import_id;
    console.log(`导入任务排队中 (Import ID: ${importId})，开始 Confirm...`);
    const { data } = await api(`/console/api/apps/imports/${importId}/confirm`, {
      method: 'POST',
      body: {}
    });
    if (data.status === 'failed') {
      throw new Error(`Confirm 失败: ${JSON.stringify(data)}`);
    }
    console.log(`导入完成! App ID: ${data.app_id}`);
    return data;
  }
  if (statusCode === 200 || statusCode === 201) {
    console.log(`DSL 导入完成! App ID: ${responseJson.app_id || responseJson.id}`);
    return responseJson;
  }
  throw new Error(`导入异常 [${statusCode}]: ${JSON.stringify(responseJson)}`);
}
```

完成标准：最终 `status` 为 `completed` 或 `completed-with-warnings`，并拿到 `app_id`。`completed-with-warnings` 通常表示 DSL 与实例存在微版本差异，可以继续验证应用。

## 异常排查

- `401 Invalid token`
  1. 检查 `.dify_key/config.json` 中 `ADMIN_API_KEY` 是否正确。
  2. 确认服务端 `.env` 已配置 `ADMIN_API_KEY_ENABLE=true` 和 `ADMIN_API_KEY`。
  3. 服务端改完 `.env` 必须重启 API 进程：`docker compose up -d --force-recreate api`；Docker 面板里的 restart 不会重载 `.env`。
- `Connection refused`
  - 检查 `DIFY_BASE_URL` 是否可达；本地 Docker 常用 `http://localhost` 或 `http://127.0.0.1:5001`。
- 导入后应用内容为空
  - 确认 `yaml_content` 非空；覆盖导入时确认 `app_id` 属于当前工作区。
