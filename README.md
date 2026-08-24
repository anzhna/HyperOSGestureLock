# HyperOSGestureLock

> 小米 HyperOS / MIUI 更换第三方桌面后，强制锁定系统为全面屏手势导航。

基于 [@N01-r0](https://github.com/N01-r0) 的 HyperOSGesture v3.1 修改的精简版 LSPosed 模块：**只保留"锁定全面屏手势"这一个功能**，移除了原模块自带的整套手势控制（手势接管、手势执行等），避免与其他手势类应用冲突。感谢原作者的工作。

> 本模块**不附带任何手势功能**，只负责锁定导航方式。如需手势控制，推荐搭配 [Gulugulu](https://github.com/aaronzzx/gulugulu/releases)（第三方手势软件）使用。

## 背景

小米 HyperOS / MIUI 在检测到默认桌面不是系统桌面（com.miui.home）时，会强制把导航方式降级为三大键导航。本模块通过 Hook 拦截该检测，使更换第三方桌面（如 Nova、Niagara 等）后依然保持全面屏手势。

## 下载

- 直接下载 APK：[gesture.apk](gesture.apk)（点击仓库首页文件列表中的 `gesture.apk`，进入后点右侧 **Download raw file** 按钮）

## 用法

1. 卸载原版模块（如有），安装 `gesture.apk`
2. 打开 LSPosed → 模块 → 启用本模块
3. 勾选作用域：**小米桌面（com.miui.home）** 和 **设置（com.android.settings）**
4. 重启手机

> 由于重打包后签名与原版不一致，无法覆盖安装，必须先卸载原版；卸载会清除 LSPosed 中的启用状态和作用域记录，所以装完后需要重新勾选并重启。

## 兼容性

- 适配 **HyperOS 3**（测试环境），其他版本不保证可用。
- 基于原模块 HyperOSGesture v3.1 修改，MIUI 及其他 HyperOS 版本可能失效。
- 如遇无效，可尝试还原系统桌面验证是否为系统版本不兼容。

## 免责声明

- 本项目为第三方修改版，原模块著作权归原作者 [@N01-r0](https://github.com/N01-r0) 所有，仅供学习交流。
- 修改方式：对原 APK 反编译后，以二进制指令补丁移除手势控制相关代码，保留导航锁定逻辑，随后重打包并重新签名。
- 请自行承担使用风险。

---

# HyperOSGestureLock (English)

Force full-screen gesture navigation on HyperOS / MIUI when using third-party launchers.

A lock-only build of [HyperOSGesture v3.1](https://github.com/N01-r0) by @N01-r0 (all credits to the original author). The entire built-in gesture-control feature set (gesture takeover & execution) has been removed via binary instruction patching, keeping only the navigation-lock logic — so it won't conflict with your other gesture apps.

> This module ships **no gesture features** — it only locks the navigation mode. For gesture control, [Gulugulu](https://github.com/aaronzzx/gulugulu/releases) is a good companion app.

## Download

- Direct APK download: [gesture.apk](gesture.apk) (open `gesture.apk` in the repo file list, then click the **Download raw file** button on the right)

## Usage

1. Uninstall the original module (if installed), then install `gesture.apk`
2. Enable the module in LSPosed
3. Set scope to **MIUI Home (com.miui.home)** and **Settings (com.android.settings)**
4. Reboot

## Compatibility

- Targeted at **HyperOS 3** (tested environment). Other versions are NOT guaranteed.
- Modified from HyperOSGesture v3.1; MIUI and other HyperOS versions may not work.

## Disclaimer

Unofficial modified build, for educational purposes only. Use at your own risk.
