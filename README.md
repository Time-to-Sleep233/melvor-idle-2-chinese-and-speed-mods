# Melvor Idle 2：简体中文汉化与加速 MOD

两个可独立安装的非官方 MOD，面向 Windows 上的 Steam 抢先体验版（EA，App ID `3218350`），不适用于独立 Demo。

## 下载

- [简体中文汉化 v0.6.23](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/releases/download/ea-0.11.9-mods-2026-12-16/MelvorIdle2-zhCN-v0.6.23-EA-0.11.9.zip)
- [加速 MOD v0.3.19-test](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/releases/download/ea-0.11.9-mods-2026-12-16/MelvorIdle2-Speed-v0.3.19-test-EA-0.11.9.zip)

适用于 **Steam EA v0.11.9-alpha / Build 27435141**。其他版本请选用[历史版本](downloads)，不要跨 Build 安装，也不要下载 GitHub 自动生成的源码 ZIP。

## 版本与用途

| MOD | 版本 | 功能 |
| --- | --- | --- |
| 简体中文汉化 | v0.6.23 | 适配新版语言资源，补充新增菜单和说明，保留原生优先汉化和长说明换行。 |
| 加速 MOD | v0.3.19-test | 适配 Godot 4.8。按住 ⋮⋮ 拖动面板，右键复位；F8 切换倍速，F9 显隐。离线结算时隐藏面板并暂停热键。 |

离线补丁生效时，可选 72 小时（默认，保留更长的原版加成）或无限时。F7 切换离线是否沿用上次退出时的倍速。悬停在离线上限选项上可查看时间换算说明。

## 安装与卸载

1. 退出游戏，先备份自己的存档。两个 MOD 可只装其中一个。
2. 分别完整解压到不同文件夹，运行各自的 `一键安装.bat`。加速安装器会分别报告在线脚本和离线补丁状态；汉化可运行 `安装检查.bat` 核对。
3. 从 Steam 启动。要移除某一款 MOD，退出游戏后使用该 Build 对应包里的 `一键卸载.bat`。

不要用旧备份 DLL 覆盖新版游戏。离线补丁只适配上表 Build；若当前 DLL 缺失或无法识别，安装器不会补写或强行覆盖。异常可运行 `运行诊断.bat`。

**测试范围：**隔离环境通过两包合装、旧版覆盖升级、分别卸载与原版恢复；汉化通过 422 条动态文本回归，加速验证 2×／50× 和 72 小时／无限时两档离线计时。未用真实存档验证具体掉落或经验收益。

## 遇到问题

请[提交问题反馈](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/issues/new?template=mod-report.yml)，写明游戏版本、MOD 版本和复现步骤。不需要附存档或账号信息。

本项目与 Games by Malcs、Jagex 或 Steam 无隶属关系。游戏及第三方素材的权利归各自权利人；本仓库未为这些内容授予开源许可。
