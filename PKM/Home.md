---
type: moc
title: 知识库入口
created: 2026-10-19
updated: 2026-12-03
tags: [moc, index]
---

# 知识库入口

这是 PKM 的主入口（MOC）。WorkBuddy 与 Obsidian 读写同一个目录里的 Markdown 文件，没有中间层、没有同步服务。

## 目录结构

| 目录 | 用途 | 产出方 |
| --- | --- | --- |
| `Inbox/` | 快速收集，未整理，定期清空 | 双方 |
| `Daily/` | 日记，命名 `YYYY-MM-DD.md` | 双方 |
| `Notes/` | 常青笔记，一个主题一篇 | 双方 |
| `Projects/` | 进行中的项目，有产出和期限 | 双方 |
| `Resources/` | 剪藏、资料、参考 | 你为主 |
| `Attachments/` | 图片与附件 | Obsidian 自动 |
| `Templates/` | 模板，不参与检索 | 手动 |
| `ZCITC_Domestication/` | zcjc-platform 国产化改造知识子库（唯一读取入口） | 双方 |

## 笔记索引

### Inbox（待整理）
- [[小学生跑步锻炼教程]]
- [[质监站费用配置处理]]

### 常青笔记
- 暂无。QwenWork 技能安装记录已归并于国产化改造子库：[[QwenWork-CSharp专家技能安装]]

### ZCITC 国产化改造子库
入口：[[README]]（读取顺序见其中说明）

1. [[国产化改造-问题归类总结]] — 问题分类索引 + 标准做法 + 判定原则（首选入口）
2. [[zcjc-platform-架构与常见坑]] — 底层机制
3. [[zcjc-platform-修复任务记录]] — 逐页修复史
4. [[QwenWork-CSharp专家技能安装]] — 工具配置记录

### 模板与样板
- [[笔记模板]]
- [[Diary]]
- [[欢迎]]

> 模板不参与日常检索。`[[笔记名]]` 此处为双链格式示例，非真实链接。

## 与 WorkBuddy 协作的约定

1. 新笔记默认落在 `Inbox/`，确认长期价值后再移入 `Notes/`
2. 每篇笔记带 YAML frontmatter，至少含 `created` 和 `tags`
3. 内部引用一律用双链（如 [[国产化改造-问题归类总结]]），不用 Markdown 链接
4. 日记固定写入 `Daily/YYYY-MM-DD.md`
5. `.workbuddy/` 是 AI 记忆目录，已从 Obsidian 排除
6. 不要两端同时编辑同一个文件
7. zcjc-platform 国产化改造问题先读 [[README]]

## 待办

- [ ] Templater 设置里把 Template folder 指向 `Templates`

## 最近更新

```dataview
TABLE created AS 创建, tags AS 标签
FROM !"Templates"
WHERE created
SORT created DESC
LIMIT 10
```
