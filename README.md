# Melvor Idle 2：简体中文汉化与加速 MOD

两个可独立安装的非官方 MOD，面向 Windows 上的 Steam 抢先体验版（EA，App ID `3218350`），不适用于独立 Demo。

## 下载

- [下载简体中文汉化 v0.6.14](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/releases/download/release-2026-11-23-zhcn-v0.6.14/MelvorIdle2-zhCN-v0.6.14-footer-countdown.zip)
- [下载加速 MOD v0.3.17-test（安装体验测试版）](https://raw.githubusercontent.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/52c5c157fda7947c2bc2a465076f268fd8c17ccd/downloads/MelvorIdle2-Speed-v0.3.17-test-EA-0.11.7.zip)
  不想用测试版？可继续下载[上一版 v0.3.16](https://raw.githubusercontent.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/09891bf254d686ed174d9a534758bf1c251c3989/downloads/MelvorIdle2-Speed-v0.3.16-EA-0.11.7.zip)。

也可分别查看[汉化发布页](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/releases/tag/release-2026-11-23-zhcn-v0.6.14)与[旧版加速 MOD 发布页](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/releases/tag/release-2026-11-19-r1)。请下载 MOD 安装包，不要下载 GitHub 自动生成的源码压缩包。

## 版本与用途

| MOD | 版本 | Steam 游戏版本 | 功能 |
| --- | --- | --- | --- |
| 简体中文汉化 | v0.6.14 | `0.11.6-alpha.1` / Build `26724394` | 在已有中文词条的基础上补译、校对。本版修复底部升级倒计时更新时引起的界面伸缩，保留中文时间单位。 |
| 加速 MOD | v0.3.17-test | 0.11.7-alpha / Build 26886380 | 安装器自动检查在线脚本与离线补丁。按住 ⋮⋮ 拖动面板，位置自动保存；右键点 ⋮⋮ 复位。F8 切换倍速，F9 隐藏或显示。 |

离线补丁生效时，可选 72 小时（默认，保留更长的原版加成）或无限时。F7 切换离线是否沿用上次退出时的倍速。从 v0.3.14 升级时，旧的「原版」和「48 小时」会改为 72 小时，不会自动开启无限时。EA 更新可能改变兼容性，不要在版本不匹配时强行安装离线补丁。

## 安装与卸载

1. 退出游戏，先备份自己的存档。两个 MOD 可以只选其中一个。
2. 把每个 ZIP **完整解压到不同的文件夹**，不要在压缩包预览中运行脚本。
3. **加速 MOD：**双击 `一键安装.bat` 即可。安装器会分别报告在线脚本和离线补丁的状态，不必再跑 `安装检查.bat`。识别到受支持的旧版且原版备份完整时，可直接覆盖升级，不必先卸载。**汉化 MOD：**在汉化包自己的文件夹运行 `一键安装.bat`，再运行 `安装检查.bat`。
4. 从 Steam 启动游戏。要移除某个 MOD，退出游戏后运行**该 MOD** 文件夹里的 `一键卸载.bat`。

离线补丁只适配上表中的 Steam Build。该 Build 下，如果原生 DLL 缺失或无法识别，安装器不会补写或覆盖它，只安装在线脚本；如果认出旧补丁但原版备份丢失或损坏，则停止升级，保留现状。遇到异常可运行 `运行诊断.bat`，不要自行替换 DLL。

**测试范围：**本测试版验证了安装、覆盖升级和失败回滚。安装通过不等于游戏已加载 MOD，也不能证明实际离线收益。要验证离线跟随，请进角色设好倍率，正常退出后再进同一角色，查看游戏里的结算时间和收益。

## 遇到问题

遇到游戏版本不匹配，请核对 Steam Build，不要强装。误译、加速异常或安装失败都可以[提交问题反馈](https://github.com/Time-to-Sleep233/melvor-idle-2-chinese-and-speed-mods/issues/new?template=mod-report.yml)。请写明游戏和 MOD 的版本、问题发生在哪一步；公开反馈不需要附存档或账号信息。

本项目与 Games by Malcs、Jagex 或 Steam 无隶属关系。游戏及第三方素材的权利归各自权利人；本仓库未为这些内容授予开源许可。
