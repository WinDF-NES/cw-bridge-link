# SevenEndpoint 联动（Class Widgets 2）

把本机 [SevenEndpoint Security Console](https://github.com/WinDF-NES/SevenEndpointConsole) 的安全状态、实时扫描进度和课程联动，按自定义规则投射到 Class Widgets 2 桌面小组件。

只读取本机 Bridge（`127.0.0.1`），不上传任何数据。

## 功能

- **安全状态**组件：显示防护状态、引擎在线情况、拦截与隔离计数
- **实时扫描**组件：显示扫描进度、当前文件、命中结果
- **课程联动**组件：按规则把状态同步到课程组件
- **规则引擎**：`all` / `any` 条件组合，可配置目标组件与触发动作
- **通知**：扫描开始/结束、发现威胁、离线时弹出应用内提醒
- **设置页**：Bridge 端口配置、通知调试、规则管理

## 安装

在 Class Widgets 2 插件广场搜索「SevenEndpoint 联动」安装，或手动安装本仓库 Release 中的 `.cwplugin`。

## 前置条件

1. 运行 SevenEndpoint Security Console，并在插件页开启本机 Bridge（默认端口 `29527`，仅绑定 `127.0.0.1`）
2. Class Widgets 2 API ≥ 0.6.0

控制台未启动或 Bridge 未开启时，组件显示灰色「未连接」；控制台已连接但引擎未运行时显示灰色「引擎离线」。

## 配置

在 Class Widgets 2 中进入本插件设置页：

- **Bridge**：端口默认 `29527`，与控制台插件页保持一致
- **规则**：按需组合状态条件与目标组件
- **通知调试**：可发送测试通知、查看通道诊断（应用内 / 系统通知）

## 项目主页

- 控制台与文档：<https://github.com/WinDF-NES/SevenEndpointConsole>
- 作者：WinDF / NewEra Studio
