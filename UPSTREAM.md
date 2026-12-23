# 上游来源与同步说明

本仓库是基于开源项目 **Bifrost** 的内部二次开发仓库，不是 GitHub Fork。

| 项目 | 值 |
| --- | --- |
| 上游仓库 | https://github.com/maximhq/bifrost |
| 上游分支 | `main` |
| 快照提交 | `50e52da3920e09377b1af84de81d8cf2c2444c78`（2026-12-18，`changelogs`） |
| 上游版本 | v1.21.0（见 `core/version`） |
| 许可证 | Apache-2.0（见 `LICENSE`） |
| 导入日期 | 2026-12-23 |
| 导入方式 | 单次快照提交（squash 导入，不携带上游 git 历史） |

## 与上游的差异

导入时按团队需要做了以下裁剪，其余文件与上游快照一致：

1. 排除了 `docs/media/`（演示用 GIF/MP4，约 604MB），`docs/` 下的文档正文、OpenAPI 等均保留。
2. 移除了上游平台专属的 `.github/` 配置：`workflows/`（依赖上游自建 runner `builder-8-32` 与发布密钥）、`ISSUE_TEMPLATE/`、`dependabot.yml`、`labeler.yml`、`labels.yml`、`actionlint.yaml`。
3. 替换了 `.github/CODEOWNERS` 为本团队成员；保留了通用的 `.github/pull_request_template.md`。
4. 新增 `UPSTREAM.md`（本文件）、`CONTRIBUTING.md`，并在 `README.md` 顶部加了内部仓库说明。

## 许可证与合规

- 本仓库继续以 Apache-2.0 发布，`LICENSE` 原样保留，不得删除。
- 修改上游文件时，在提交说明中写清动机；对外分发二进制时需附带上游的版权与许可声明（见 `LICENSE`、`THIRD_PARTY_NOTICES.md`）。

## 如何跟进上游更新

由于本仓库是单次快照、与上游没有共同 git 历史，**不要直接 `git merge upstream/main`**（会把上游全部历史合并进来，冲突难以处理）。推荐流程：

```bash
# 仅用于按需查看上游代码，不建议长期保留 fetch 配置
git remote add upstream https://github.com/maximhq/bifrost.git
git fetch upstream main --depth=1
git diff HEAD upstream/main -- core/ transports/
```

1. 关注上游 Releases / `docs/changelogs`，评估安全修复与重要功能。
2. 新建分支（如 `chore/sync-upstream-1.22`），用 `git diff` 对照上游目标版本，只挑选需要的补丁手工合入。
3. 对本仓库改动较大的上游文件，优先把我们的改动收敛为独立、小范围的提交，降低后续同步成本。

> 需要确认上游某个快照对应的 commit 时，可用 `core/version`、`README.md` 的 blob 哈希与上游提交树比对定位。
