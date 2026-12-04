---
created: 2026-12-03
type: index
status: active
tags:
  - 知识库入口
  - zcjc-platform
  - 国产化改造
---

# ZCITC 国产化改造知识库

> **本目录是 zcjc-platform 国产化改造相关知识的唯一读取入口。**
> 后续遇到本项目国产化改造（Infragistics UltraWebGrid → WebDataGrid 23.1 升级）相关问题时，
> **先从此目录读取**，再结合项目源码与工作日志。

## 读取顺序

1. **`国产化改造-问题归类总结.md`** — 首选入口。用户历次询问问题的分类索引 + 标准做法 + 判定原则 + 通用排查心法。先按类别定位问题，再按其中给出的做法处理。
2. **`zcjc-platform-架构与常见坑.md`** — 底层机制。IgUtil 网格布局、Sys_GridViews/Sys_GridFields 配置缓存、GridSetting、字体颜色链路等。
3. **`zcjc-platform-修复任务记录.md`** — 具体页面逐条修复史，按时间线归档，可查同类页面以前是否处理过。
4. **`QwenWork-CSharp专家技能安装.md`** — 工具配置记录。

## 目录范围

- 项目路径：`E:\gitProject\buliding\zcjc-platform\src\ZCJC`
- 重点目录：`DetectDevice` / `DetectCompany` / `DetectPerson`
- 技术栈：ASP.NET Web Forms（.NET Framework 4.5.2）+ Infragistics NetAdvantage Web 23.1
- 网格控件：`UltraWebGrid1`（WebDataGrid）

## 维护约定

- 新处理的国产化改造问题，按类别补充到 `国产化改造-问题归类总结.md`；涉及新机制的写入架构文件，具体页面修复写入修复记录。
- 判定原则类知识（如 RowAdding 添加条件）以长期记忆与归类总结中的标注为准。
