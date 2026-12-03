# HyperSIM

**让控制中心的「移动数据」卡片显示真正的流量余量和话费余额，而不只是「已用 6.36 GB」。**

[![release](https://img.shields.io/github/v/release/Epiphany311/HyperSIM?color=2B57C9&label=release)](https://github.com/Epiphany311/HyperSIM/releases/latest)
[![platform](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](#支持范围)
[![framework](https://img.shields.io/badge/LSPosed-required-8A2BE2)](#安装)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<img src="docs/screenshots/home.jpg" width="300" alt="HyperSIM 主页：中国广电卡通用流量 50.26 GB、话费余额 11.28 元">
<img src="docs/screenshots/control_center.jpg" width="300" alt="控制中心移动数据卡片：双卡分别显示剩余流量与余额">

<sub>左：模块主页，余量与话费直接展示，可一键跳转运营商 App；右：控制中心「移动数据」卡片，双卡按 SIM 分别识别。</sub>

## 它解决什么

澎湃OS 的控制中心里，「移动数据」卡片只告诉你已经用了多少。想知道还剩多少、话费还有多少，得专门打开运营商 App 再查一遍。

HyperSIM 读取运营商 App 的余量查询结果，把**通用流量剩余**和**话费余额**补进控制中心卡片与「手机管家」，并跟随系统统计的用量自动扣减；固定流量模式下还会自动校正套餐总额与已用量。多卡环境按 SIM 分别识别，不会把副卡的数混到主卡上。

> An LSPosed module that fills in the remaining data allowance and phone bill for China Mobile / Unicom / Telecom / Broadnet in the HyperOS control center.

## 支持范围

| 系统 | 对应模块 | 适配品牌 |
|---|---|---|
| 澎湃OS / HyperOS | **HyperSIM** | 小米、Redmi |
| OriginOS | **OriginSIM** | vivo、iQOO |
| ColorOS / realme UI | **ColorSIM** | OPPO、一加、真我 |
| HarmonyOS | **HarmonySIM** | 华为、荣耀 |

- 运营商：中国移动、中国联通、中国电信、中国广电
- 系统：Android 10 及以上
- 四套模块共用同一套源码，按品牌参数化构建，功能与界面一致

## 安装

1. 到 [Releases](https://github.com/Epiphany311/HyperSIM/releases/latest) 下载对应品牌的 `.apk` 直接安装（覆盖安装即可，无需整机软重启）
2. 在 LSPosed / Vector 启用模块，作用域勾选 **手机管家**（HyperSIM 还需勾选运营商 App）
3. 强制停止手机管家，让作用域生效
4. 开启无障碍服务 `HyperSIM 余量读取`，打开运营商 App 进到余量查询页触发一次读取

安装要求：**LSPosed / Vector 框架 + 对应运营商 App**，v1.1.5 起为标准 APK 模块，无需再刷入 KernelSU / Magisk 模块包。

## 更多功能

- 自动定时刷新（受系统后台策略限制，手动读取为保底方案）
- 多语言界面：跟随系统 / 简体中文 / 繁體中文（台灣） / 繁體中文（香港） / English / 日本語 / 한국어 / Português / Français / Русский / Deutsch / Español
- 主题模式：跟随系统 / 浅色 / 深色；Material 风格 UI，主页 / 留言板 / 推荐 / 设置多标签页面
- 配置备份、恢复与重置（仅备份偏好，不含流量话费快照）
- 留言板：发表与浏览留言、作者徽章、管理员置顶 / 删除、留言自动翻译
- 推荐项目：在线浏览 GitHub 上的 Xposed 相关开源项目，分页懒加载、缓存兜底
- 支持作者投币、关于页每日一句随机名句
- 内置：检查更新、代码仓库跳转、无障碍快捷跳转、手动数额校正

## 常见问题

**需要 root 吗？**
需要 LSPosed 环境（Magisk / KernelSU / APatch 均可），免 root 方案不适用。

**会把我的话费数据上传吗？**
不会。余量、话费只存本机快照，模块不上传任何用量数据；留言板是独立可选功能，仅在你主动发帖时联网。

**为什么有时候数字不刷新？**
自动刷新受系统省电与后台启动限制，可能被系统掐断。把模块与运营商 App 设为「不受电池限制」可明显改善，手动读取是保底路径。

**和旧版 KSU zip 冲突吗？**
老用户请先在 KernelSU 移除旧模块、在 LSPosed 取消旧作用域，再装新 APK，避免重复 Hook。

**支持双卡 / 副卡吗？**
支持，按 SIM 分别读取与展示。部分机型副卡余量取决于运营商 App 是否提供该卡查询入口。

## 反馈

- Bug 与功能建议：[Issues](https://github.com/Epiphany311/HyperSIM/issues)
- 使用问题与更新通知：酷安（@椛见月）
- 版本历史：[CHANGELOG.md](CHANGELOG.md)

## 关于本项目

基于 [Lw5959/hyper-china-mobile-usage](https://github.com/Lw5959/hyper-china-mobile-usage) 二次开发，已获原作者许可；上游版权归原作者所有，本项目新增与修改部分采用 [MIT](LICENSE) 许可。

自动定时刷新受系统省电与后台策略影响，不保证完全稳定；本项目仅供技术学习交流，使用风险由使用者自行承担。

## 本地构建

JDK 17+、Android SDK Platform 36、Build Tools 37.0.0。

```sh
export ANDROID_SDK_ROOT=/path/to/android-sdk
./scripts/test.sh
./scripts/build.sh
```

产物在 `dist/`：KSU 模块 ZIP 与可直接安装的 APK 各一份。已有 Xposed API 82 JAR 时可用 `XPOSED_API_JAR` 指定路径。
