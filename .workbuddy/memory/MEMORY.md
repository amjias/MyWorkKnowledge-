# 项目长期记忆

## 知识库 = Obsidian
- 工作区根：`E:\MyKnowledge`；Obsidian vault 根：`E:\MyKnowledge\KPM`（含 `.obsidian\`）
- 打通方式：直接读写本地 `.md`，与 Obsidian 共用同一份文件，无插件/同步/API
- 已装插件：dataview、templater、excalidraw、calendar、omnisearch、obsidian-git、pandoc、markmind
- 库入口：`KPM/Home.md`（MOC）

## 目录约定（vault 内，全路径以 `E:\MyKnowledge\KPM\` 开头）
`Inbox/` 收集 · `Daily/` 日记 · `Notes/` 常青笔记 · `Projects/` 项目 · `Resources/` 资料 · `Attachments/` 附件 · `Templates/` 模板

## 写作规范（产出笔记时必须遵守）
1. 新笔记写在 `Inbox/`，确认长期价值后移入 `Notes/`
2. 每篇带 YAML frontmatter，至少含 `created`（YYYY-MM-DD）、`type`、`tags`
3. 内部引用用双链 `[[笔记名]]`，不用 Markdown 链接
4. 日记写入 `Daily/YYYY-MM-DD.md`，沿用 `Templates/Diary.md`：frontmatter `date / time / tags: [daily]`，正文「今日目标 / 记录 / 复盘总结」，模板变量填真实日期
5. 通用笔记用 `Templates/笔记模板.md`
6. 批量修改笔记前，提醒用户先用 obsidian-git 提交

## 已配置的 Obsidian 设置
- `.obsidian/app.json`：新文件落 Inbox、附件落 Attachments、wikilink 模式、排除 `.workbuddy/`
- `.obsidian/daily-notes.json`：日记目录 `Daily`、格式 `YYYY-MM-DD`、模板 `Templates/Diary`

## 注意事项
- Obsidian 运行时会覆盖 `.obsidian/*.json`，改配置前必须关闭 Obsidian，改后重启
- 不要两端同时编辑同一个文件

## 待用户确认
- 是否把工作区切到 vault 根 `E:\MyKnowledge\KPM`
- 是否同步到 WorkBuddy 云端资料库
