---
created: 2026-12-02
type: note
status: done
tags:
  - QwenWork
  - C#
  - 技能
  - 工具配置
---

# QwenWork 安装「C# 专家」技能

## 背景

将 WorkBuddy 市场的 `csharp-expert` 专家（Agent 型，单个 AI 专家）应用到 QwenWork（QwenWorkCN）环境。

源路径：`C:\Users\amjias\.workbuddy\plugins\marketplaces\my-experts\plugins\csharp-expert`

## 处理方式

- 该专家是单个 agent，QwenWork 对应载体为**技能（skill）**，而非多技能插件套件。
- 通过 `qwenwork_skill_manage`（action=create）发布为技能 `csharp-expert`。
- 补齐中英双语元数据与 `.skill-metadata.yaml`（3 条推荐 prompt）。

## 落点

- 技能目录：`C:\Users\amjias\.qwenworkcn\skills\csharp-expert\`
  - `SKILL.md`
  - `.skill-metadata.yaml`
- 注册状态：`source: user`，未禁用

## 专家能力要点（原样保留）

- 动手前先确认 .NET 版本与项目类型
- 先读老代码，识别命名/分层/异常处理习惯，新代码向老代码看齐
- 优先 async/await，贯穿 CancellationToken，禁止 .Result/.Wait()
- EF Core 优化：AsNoTracking、投影、N+1 治理
- 只做 .NET/C#，不承接 Java/Go
