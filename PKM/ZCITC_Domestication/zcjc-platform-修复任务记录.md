---
created: 2026-12-03
type: note
status: done
tags:
  - zcjc-platform
  - ZCJC.DetectDevice
  - 修复记录
---

# zcjc-platform 修复任务记录

> QwenWork 在该项目上完成的修复与排查记录（按时间顺序汇总归档）。

## 1. FL_E_Devices_Declare_Detail「服务器标记不正确」

- 文件：`src\ZCJC\DetectDevice\FL_E_Devices_Declare_Detail.aspx` 第 88 行。
- 原因：`onclick` 属性内 `confirm('你确定执行"撤销提交"吗？')` 嵌套英文双引号。
- 修复：内部改为中文全角引号 `“撤销提交”`。

## 2. FL_E_Devices_Declare_Detail 页面逻辑修复（4 处）

后端 `FL_E_Devices_Declare_Detail.aspx.cs`：

1. **主键列引用错误**（约第 88 行）：`_Data.Tables[1].Columns[dataPK]` → `_Data.Tables[0].Columns[dataPK]`。原代码用 Tables[1] 的列设置 Tables[0] 主键，运行时抛 ArgumentException。
2. **批量提交循环错误**（约第 210 行）：`tbl.Rows[0]["DevicePutOnGUID"]` → `row["DevicePutOnGUID"]`。foreach 内固定取第一行，导致「提交审核」重复提交第一条、漏掉其余记录。

前端 `FL_E_Devices_Declare_Detail.aspx`：

3. **提交按钮悬空引用**（第 84 行）：`onclick="OnSubmit();"` → `onclick="window.document.all('btnOnSubmit').click();"`。`OnSubmit` 全项目未定义，改为直接触发隐藏的 `btnOnSubmit` 服务端按钮。
4. **网格事件悬空引用**：`EditingClientEvents` 绑定的 `VisibleMenuUpdate` 未定义，补空实现。

另备注：`defaultfocus="XXSearchStr"` 及 `OnValid()`/`OnEnter()` 引用的 `XXSearchStr`、`ibtnQuery` 为搜索列表模板残留死代码，无调用不影响运行，未改动。

## 3. FL_E_Devices_Class_Select 复选框列不显示（分析结论）

- 根因在数据库网格视图配置，不是前台 .aspx。
- `.aspx` 声明了 `<ig:UnboundCheckBoxField Key="AddedCheckBox" .../>`，但 `IgUtil.cs:230/260` 用数据库 `Sys_GridViews` 的 `ExistsCheckBox` 字段覆盖显隐。
- 解决：通过页面「设置」（GridSetting）勾选显示复选框，或直接改库把对应记录 `ExistsCheckBox` 置 1。
- 该页调用 `InitializeUltraWebGridLayout(!permitEditFlag, ...)` 为只读模式，复选框仍可勾选（IgUtil.cs:263-272），新增/删除禁用。

## 4. FL_E_Devices_Class_Select 加载不到 RowAdding（分析结论）

- 根因：该页 `.aspx` 第 134 行 `<ig:EditingCore BatchUpdating="true" />` 未声明子行为，运行时 `EditingCore.Behaviors` 为空，`RowAdding`/`CellEditing` 为 null。
- `IgUtil` 列构建循环（114 行，try 外）、144 行、263 行（try 外）均会 NullReferenceException。
- 修复方案：标记补全 `<ig:RowAdding/> <ig:CellEditing/> <ig:RowDeleting/>`（选择场景 Enabled=false）。

## 5. FL_E_Devices_Adjust_Reminder 网格颜色不生效（分析结论）

- 颜色两条链路：① GridSetting 配置 → IgUtil → CSS 类 `igg_Color_xxx` / `igg_BackGroundColor_xxx`（styles.css 只定义 Red/Blue/Green）；② 代码写死的行级颜色（InitializeRow，蓝=MaxValidUntilDate 为空，红=一个月内到期）。
- 排查顺序：确认颜色值为 Red/Blue/Green（英文、长度>1）→ 清 DistCache（key=`GridViewGUID+"SGFQ"`）/重启 → 核对 Sys_GridFields 列名与 `FL_E_Devices_Adjust_Reminder_Query` 返回列一致（UrlTableName=`/fledvicesadjustreminder.aspx`+表名）→ 需要更多颜色则在 styles.css 补类。

## 6. FL_E_Devices_Declare_Right「服务器标记不正确」+ 同类批量修复

- 文件：`FL_E_Devices_Declare_Right.aspx` 第 113 行，`confirm('你确定执行"提交审核"吗？')` 嵌套英文双引号。
- 修复：内部改中文全角引号，与问题 1 同类。
- 全 DetectDevice 排查出 8 处相同写法，修 4 处活代码：
  - FL_E_Devices_Declare_Right.aspx（113 行）✅
  - FL_E_Devices_Adjust_Declare_List.aspx（109 行）✅
  - FL_E_Devices_Adjust_Declare_Right.aspx（113 行）✅
  - FL_E_Devices_Declare_List.aspx（109 行）✅
  - 另外 4 处在 `<%-- --%>` 注释内（Adjust_Declared_List 93 / Adjust_Detail_List 99 / Declared_List 92 / Devices_List 98），不解析无需修。

## 7. EditingClientEvents 悬空引用（VisibleMenuUpdate）批量修复

排查范围：DetectDevice、DetectCompany、DetectPerson 三个目录。修复 3 个文件（均在 DetectDevice）：

- `FL_E_Devices_Declare_Add.aspx`（133 行）：补标准实现（网格新增行/改值时显示「确认添加」菜单）。
- `FL_E_Devices_Adjust_Declare_Add.aspx`（128 行）：同上。
- `FL_E_Devices_SelectForConsignSN.aspx`（126 行）：补空实现占位（「确认选择」按钮始终可见）。

标准实现：

```javascript
function VisibleMenuUpdate() {
    window.document.all("menuUpdate").style.display = "";
}
```

其余页面均有定义；`FL_E_Devices_SelectByReportID.aspx` 的 `UltraWebGrid1_CellUpdateHandler`（64 行）有定义，正常。DetectCompany、DetectPerson 全部正常。

## 8. QwenWork「C# 专家」技能安装（前置任务）

- 将 WorkBuddy 市场单个 agent 型专家转换为 QwenWork 技能 `csharp-expert`。
- 落点：`C:\Users\amjias\.qwenworkcn\skills\csharp-expert\`，注册状态 `source: user`、启用。
- 详细记录见同目录 `QwenWork-CSharp专家技能安装.md`。
