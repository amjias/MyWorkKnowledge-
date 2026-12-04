---
created: 2026-12-03
type: note
status: active
tags:
  - zcjc-platform
  - ASP.NET
  - WebForms
  - Infragistics
  - 架构
---

# zcjc-platform 项目架构与常见坑

> 本文件为 QwenWork 短期记忆（MEMORY.md）中 zcjc-platform 相关内容的持久化归档。
> 项目路径：`E:\gitProject\buliding\zcjc-platform`（模块 ZCJC.DetectDevice / DetectCompany / DetectPerson）

## 项目概况

- 传统 ASP.NET WebForms 项目（.aspx / .aspx.cs，.NET Framework 4.x）。
- 网格控件：Infragistics UltraWebGrid / WebDataGrid（程序集 Infragistics45.Web.v23.1）。
- 页面基类 `FGQPage`，数据访问层 `DAL.DetectDevice.*`，存储过程调用。

## 关键架构

### IgUtil.cs（共享网格布局工具）

- 位置：`src\ZCJC\Infragistics\IgUtil.cs`（ZCWSWT 下另有一份同名副本）。
- `InitializeUltraWebGridLayout(...)` 从数据库 `Sys_GridViews` / `Sys_GridFields` 读取网格配置（按 UrlTableName + TableName 键），动态构建列、设置行为。
- `ExistsCheckBox` 控制复选框列（`AddedCheckBox`）显隐：`ultraGridColumn.Hidden = !existsCheckBox`（IgUtil.cs:260）。
- 字体/背景颜色从配置读取，映射为 CSS 类 `igg_Color_xxx` / `igg_BackGroundColor_xxx` 挂到列（td）上（IgUtil.cs:427-437）。
- **颜色 CSS 类 styles.css 只定义了 Red / Blue / Green 三种**（925-947 行）；填其他颜色值（如 Yellow、#FF0000、中文）会静默无效。
- 行级颜色（如 InitializeRow 里 `e.Row.CssClass += IgFont.Color + "Red"`）与列级配置颜色叠加时，td 直接命中的类优先于 tr 继承。

### 配置缓存

- `Sys_GridFields_Query` 将字段配置缓存于 `DistCache`（key = `GridViewGUID + "SGFQ"`）。
- **改网格配置（GridSetting）后需清缓存 / 重启应用才生效**，否则页面读旧配置。

### GridSetting 配置工具

- 在外部工具站点（`ConfigManager.TOOLSURL + "UltraGrid/GridSetting.aspx"`），仓库内没有源码。

## 常见坑（已验证）

### ① onclick 属性内嵌英文双引号 →「服务器标记不正确」

- 典型写法：`onclick="if(!confirm('你确定执行"提交审核"吗？')) return;..."`
- ASP.NET 解析属性时在第一个内部引号处截断，报「服务器标记不正确」。
- **修复**：内部英文双引号改中文全角引号（`“提交审核”`）。
- DetectDevice 目录已修 4 处活代码（Declare_Right / Adjust_Declare_List / Adjust_Declare_Right / Declare_List），另有 4 处在 `<%-- --%>` 注释内无需修。
- 排查时必须区分活代码与 `<%-- --%>` 注释内的死代码，只修活的。

### ② EditingCore 子行为不会自动实例化

- WebDataGrid 的 `EditingCore` 子行为（RowAdding / CellEditing / RowDeleting）必须在 .aspx 标记中显式声明（`<ig:EditingCore><Behaviors>...`），或代码 `Behaviors.Add(new XxxBehavior())`。
- 标记里未声明则 `grid.Behaviors.EditingCore.Behaviors.RowAdding` 为 null，`IgUtil.InitializeUltraWebGridLayout` 访问 `.ColumnSettings` 时 NullReferenceException（部分在 try 外直接崩页面，部分被 `catch {}` 吞掉导致布局初始化中断）。
- 代码与标记映射：`grid.Behaviors.EditingCore` ↔ `<ig:EditingCore>`；`.Behaviors` ↔ 内层 `<Behaviors>`；`.RowAdding` ↔ `<ig:RowAdding>`；嵌套对象属性用连字符写法（如 `EditModeActions-EnableF2`）。

### ③ EditingClientEvents 悬空引用

- `<EditingClientEvents RowAdded="VisibleMenuUpdate" .../>` 引用的 JS 函数必须在页面脚本块中定义，否则网格新增行/改值/删行时抛 JS 错误。
- 标准实现（同目录页面通用）：`function VisibleMenuUpdate() { window.document.all("menuUpdate").style.display = ""; }`；无需切换显隐的页面用空实现占位。

### ④ 配置键组成（排查网格配置问题时用）

- `UrlTableName = Request.RawUrl` 最后一段（转小写、去下划线）+ `Data.TableName`。
- 例：`/fledvicesadjustreminder.aspx` + 表名。
- `Sys_GridFields` 中列名与数据源列不一致的行会被 IgUtil 静默跳过（`continue`），不报错。
