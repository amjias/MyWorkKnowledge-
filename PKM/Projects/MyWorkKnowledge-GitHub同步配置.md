---
date: 2026-12-04
tags: [任务记录, Git, GitHub, 知识库同步]
---

# MyKnowledge 同步到 GitHub 配置记录

## 任务目标

将本地知识库 `E:\MyKnowledge` 同步到 GitHub 专用仓库 `amjias/MyWorkKnowledge-`。

## 关键过程

- 最初目标仓库为 `amjias/MyKnowledge`，但该仓库 main 分支已被另一目录（英语学习知识库，含 `English/`、`错题本/`、自动备份脚本 `backup.bat`）占用，本地内容曾推送到其 `pkm` 分支以避免冲突。
- 2026-12-04 应本人要求，远程仓库改为专用仓库 `amjias/MyWorkKnowledge-`（空仓库），本地内容完整推送到其 **main** 分支，不再使用 pkm 分支。
- 原 `KPM` 子目录已从本地移除，归档笔记现存放于 `PKM/Projects/`。

## 最终配置

| 项目 | 值 |
| --- | --- |
| 本地仓库 | `E:\MyKnowledge`（2026-12-04 初始化） |
| 分支 | 本地 `main` → 远程 `main` |
| 远程 | `origin` → `https://github.com/amjias/MyWorkKnowledge-.git` |
| push.default | simple（直接 `git push` 即推 main） |
| 提交身份 | 罗百峰 \<luobf@zcitc.com\>（仓库级配置） |

`.gitignore` 排除项：`**/.obsidian/workspace.json`、`**/.obsidian/workspace-mobile.json`、`**/.obsidian/cache`、`**/.trash/`、`.DS_Store`、`Thumbs.db`。

## 以后如何同步

在 `E:\MyKnowledge` 下执行：

```bash
git add -A
git commit -m "更新说明"
git push
```

## 注意事项

- `amjias/MyKnowledge`（旧仓库）main 分支由另一目录的 `backup.bat` 自动备份使用，勿动；其上的 `pkm` 分支为旧同步残留，可在旧仓库中删除。
- 身份验证使用 GitHub Fine-grained PAT（仅授权本仓库，Contents 读写）；Token 只当次使用，不写入任何配置文件或笔记。
- github.com 连接偶发被重置（api.github.com 正常），推送失败时稍等重试即可。
- 在 QwenWork 沙箱中操作该仓库需加 `-c safe.directory=E:/MyKnowledge`；推送需在本机执行（沙箱 TLS 受限）。