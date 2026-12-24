# Clack Plus

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/forks)
[![Last commit](https://img.shields.io/github/last-commit/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/commits)
[![Issues](https://img.shields.io/github/issues/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/issues)

[English](README.md) | **简体中文**

一只住在桌面上的猫，你敲键盘它也跟着敲。

macOS 13+ · Apple 芯片与 Intel · 约 1 MB · 无需账号、不收集数据

## 下载

到 [Releases](../../releases) 下载 `.dmg`，喜欢解压版就下 `.zip`。

## 安装

1. 打开磁盘映像，把 **Clack Plus** 拖进「应用程序」。
2. 这个版本没有做公证，首次打开系统会拦截：打开「系统设置 → 隐私与安全性」，往下找到 Clack Plus，点 **仍要打开**。右键点 App 选「打开」也可以。
3. 它会要求**输入监控**权限。到「隐私与安全性 → 输入监控」勾选 Clack Plus，然后回到它的欢迎窗口点 **重新启动**。
4. 可选：再给一个**辅助功能**权限，这样能精确识别密码框，不用退化成系统级的安全输入标志。

## 功能

- **跟着你敲键盘**：每个按键会在小键盘上亮起，头顶冒名字气泡
- **会困也会醒**：长时间不动会打盹，你一动就醒
- **自动回避**：有应用全屏、指定的应用在前台、或系统正在录屏时自动消失，结束后自己回来
- **藏 30 分钟**：需要安静一会儿的时候
- **密码框遮挡**：不显示键名也不显示字符。它从头到尾只收到键码，收不到字符
- **八只猫**，带交接动画和自动换猫
- **大小 30%–200%**、左右镜像、减少动态
- **全局快捷键**，全部可改
- **点击穿透**，不挡你点东西

## 快捷键

| 动作 | 默认 |
| --- | --- |
| 显示 / 隐藏 | ⌃⌥C |
| 变大 / 变小 | ⌃⌥= / ⌃⌥- |
| 设置 | ⌃⌥, |
| 藏起键名 | ⌃⌥P |
| 不挡点击 | ⌃⌥T |
| 藏 30 分钟 | ⌃⌥H |

这些都能在「设置 → 快捷键」里改。

## 隐私

键码和光标位置只在本机用来驱动动画。不保存按键历史，不读剪贴板，不联网。

## 致谢

猫咪场景和美术来自 [Clack Clack](https://github.com/Chingyim/Clack-Clack)（作者 Chingyim），在此致谢。Clack Plus 是在这套场景外面重写的独立 macOS 外壳；本仓库只发布安装包，不含源码。

## 已知限制

- 没做公证，首次启动需要「仍要打开」那一步。
- 第三方会议软件（Zoom、飞书等）不会自动识别，请在「设置 → 用这些应用时」里添加。
- 密码框精确识别需要辅助功能权限；没有权限时用系统级安全输入标志兜底。

## 许可证

采用 [MITNC-1.0](LICENSE)（MIT + No Claude）许可：除 Anthropic, PBC 及其关联方外，任何人均可按 MIT 式条款使用。
