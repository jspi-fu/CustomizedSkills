# dify-deploy 的三个 Key 怎么获取

优先运行 `scripts/fetch_keys.js` 自动获取（需要本机 Docker）：

```bash
node "<skill_dir>/scripts/fetch_keys.js" [dify_docker_dir]
```

自动获取失败时，按本文手动配置 `.dify_key/config.json`。本技能面向自部署 Dify：`ADMIN_API_KEY` 是服务端 `.env` 的配置项，Dify Cloud 无法设置该变量。

## 1. `DIFY_BASE_URL` — Dify Console 地址

这是你部署的 Dify 服务的 Console 入口：

- **自部署（本地开发）**：通常是 `http://localhost`，也可以直连 API 容器 `http://127.0.0.1:5001`
- **自部署（线上）**：例如 `https://dify.example.com`
- 不要带 `/console/api`、`/v1` 或 `/apps` 后缀

如果本地部署自定义过访问 URL，把进入工作区后的网址去掉尾部 `/apps` 即可。

---

## 2. `ADMIN_API_KEY` — 管理员 API 密钥

这是在 Dify 服务端的 `.env` 配置文件中手动设置的。获取步骤：

1. 找到 Dify 部署目录下的 `.env` 文件（通常在 `dify/docker/.env` 或 `dify/api/.env`）。
2. 确认以下两项已配置：

   ```env
   ADMIN_API_KEY_ENABLE=true
   ADMIN_API_KEY=your-admin-key
   ```

   ![.env修改演示](https://bsyimg.luoca.net/imgtc/20260606/9702c9448ad0c7a5b7eb358a04eac3d6.webp)

3. 如果没有设置，请在 `.env` 中手动添加这两项，并自定义密钥字符串（如 `sk-admin-xxxxx`），然后**重启 API 进程**使其生效：

   ```bash
   cd /d "你的dify docker部署源码路径，如~\dify\dify\docker"
   docker compose up -d --force-recreate api
   ```

> 注意：
> - 必须重启 API 进程；在 Docker 可视化面板中按 restart 不会重载 `.env`，请用命令行执行上面的命令。
> - 如果请求返回 `401 Invalid token`，说明 key 未启用、值不对，或修改后未重启服务。请再次检查变量、文件保存和 API 进程重启情况。

---

## 3. `WORKSPACE_ID` — 工作区 ID

这是 Dify 数据库中 `tenants` 表的 `id` 字段。获取方式：

### 方法一（推荐）：浏览器开发者工具

1. 登录 Dify 网页端，按 `F12` 打开开发者工具 → Network（网络）标签。
2. 筛选器中选择 `Fetch/XHR`。
3. 按 `F5` 刷新界面，找到名称为 `workspaces` 的接口。
4. 在右侧预览中点击 `响应`。
5. 响应中的 `id` 字段即为 `WORKSPACE_ID`：

   ```json
   {
     "workspaces": [
       {
         "id": "d4e26a01-162f-4366-9a25-1c2c1bdd15dz",
         "name": "admin's Workspace",
         "current": true
       }
     ]
   }
   ```

   ![获取 WORKSPACE_ID 演示](https://bsyimg.luoca.net/imgtc/20260606/ea2bd5a314829bf9492744389eb15477.webp)

### 方法二：直接查数据库

如果你有数据库访问权限，查询 `tenants` 表即可。

1. 进入 Dify 的 docker 目录，连接数据库（容器名以实际为准）：

   ```bash
   docker exec -it docker-db-1 psql -U postgres -d dify
   ```

2. 查询工作区 ID：

   ```sql
   SELECT id, name FROM tenants;
   ```

   第一列 UUID 即 `WORKSPACE_ID`。输入 `\q` 退出数据库。
