---
date: 2026-12-04
tags: [任务记录, Git, GitHub, 知识库同步]
分类: Projects
---

# MyKnowledge 同步到 GitHub 配置记录

## 任务目标

将本地知识库 `E:\MyKnowledge` 同步到 GitHub 仓库 `amjias/MyKnowledge`。

## 关键决策

- **远程仓库已有另一套知识库**（`English/`、`错题本/`，由 `backup.bat` 自动备份，main 分支），与本地内容不同。
- 经确认选择：**本地内容推送到独立分支 `pkm`**，远程 `main` 分支保持不变，两套内容互不干扰。
- 同步范围：全部目录（KPM、PKM、Standard、Templates、.workbuddy），排除 Obsidian 本地缓存。

## 最终配置

| 项目 | 值 |
| --- | --- |
| 本地仓库 | `E:\MyKnowledge`（2026-12-04 初始化） |
| 本地分支 | `main` |
| 远程 | `origin` → `https://github.com/amjias/MyKnowledge.git` |
| 跟踪关系 | 本地 `main` → `origin/pkm` |
| 首次提交 | `dbd16ed`，63 个文件 |
| 提交身份 | 罗百峰 \<luobf@zcitc.com\>（仓库级配置） |

`.gitignore` 排除项：`**/.obsidian/workspace.json`、`**/.obsidian/workspace-mobile.json`、`**/.obsidian/cache`、`**/.trash/`、`.DS_Store`、`Thumbs.db`。

## 以后如何同步

在 `E:\MyKnowledge` 下执行：

```bash
git add -A
git commit -m "更新说明"
git push
```

因跟踪关系已设为 `origin/pkm`，直接 `git push` 即推到 pkm 分支，不会影响 main 上的英语学习知识库。

## 注意事项

- 远程 `main` 分支由另一目录的 `backup.bat` 自动备份使用，**不要**把本地 main 推到远程 main。
- 身份验证使用 GitHub PAT（已提供，未写入任何配置文件或笔记）；远程 URL 中不含 Token。若后续推送提示认证失败，需重新提供 Token 或配置 Git Credential Manager。
- 在 QwenWork 沙箱中操作该仓库需加 `-c safe.directory=E:/MyKnowledge`（目录所有者与沙箱用户不同）；推送需本机执行（沙箱 TLS 受限）。