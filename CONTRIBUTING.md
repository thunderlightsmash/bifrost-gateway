# 协作与开发规范

本仓库由 3 人协作开发。基于 Bifrost v1.21.0（Apache-2.0）二次开发，上游来源见 [UPSTREAM.md](UPSTREAM.md)。

## 分支模型

采用简化的 trunk-based 流程：

- `main`：唯一长期分支，受保护，**禁止直接 push**，所有改动走 PR。
- 功能分支：从 `main` 切出，短生命周期，合并后删除。
  - `feat/<topic>` 新功能
  - `fix/<topic>` 缺陷修复
  - `chore/<topic>` 依赖、构建、文档、配置等杂务
- 合并方式统一使用 **Squash merge**，保持 `main` 线性历史。

## 提交与 PR 规范

- PR 标题遵循 Conventional Commits：`feat: ...` / `fix: ...` / `chore: ...` / `docs: ...` / `refactor: ...`。
- 每个 PR 至少 **1 人 Review 通过** 才能合并；涉及公共接口、配置结构、数据库 schema 的改动建议 2 人 Review。
- PR 描述使用仓库自带的 [PR 模板](.github/pull_request_template.md)，写清改动、验证方式和影响面。
- 小步提交、单一职责；跨模块的大改动先开 Issue 对齐方案再动手。
- 修改上游原有文件时保持最小 diff，便于后续同步上游补丁（见 `UPSTREAM.md`）。

## 本地开发

环境要求与上游一致：

- Go 1.27.4+（`core/`、`transports/` 等 Go 模块）
- Node.js 26（`ui/`，见 `.nvmrc`；可用 nvm 切换）
- 常用命令（详见 `Makefile` 与 `AGENTS.md`）：

```bash
make dev          # 启动 UI + API 本地开发环境
make build        # 构建 UI 与 bifrost-http 二进制
make run          # 构建并运行 bifrost-http
cd core && go test ./...
```

## 禁止提交的内容

以下内容已在 `.gitignore` 中，请不要强制加入版本库：

- `.env`、任何真实 API Key / 凭据、私有配置
- 本地运行数据：`*.db`、`*.db-wal`、`*.db-shm`、`data/`、`logs/`
- `node_modules/`、构建产物 `dist/`、临时目录

## 目录速览

| 目录 | 说明 |
| --- | --- |
| `core/` | 核心：Provider 抽象、路由、回退、缓存等 |
| `framework/` | 插件与中间件框架 |
| `transports/bifrost-http/` | HTTP 数据面服务（主入口） |
| `plugins/` | 内置插件（缓存、遥测、治理等） |
| `ui/` | 管理控制台（React） |
| `docs/` | 文档（`docs/media` 未导入） |
| `tests/` | 集成 / E2E 测试 |

## 代码归属

`.github/CODEOWNERS` 默认由仓库管理员兜底审核；新增模块负责人后在此补充具体路径的 Owner。
