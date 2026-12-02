# HyperOSGestureLock

> 小米 HyperOS / MIUI 更换第三方桌面后，保持全面屏手势、去掉三键导航条。

基于 [@N01-r0](https://github.com/N01-r0) 的 HyperOSGesture v3.1 修改的精简版：**只保留导航方式这一个功能**，移除了原模块自带的整套手势控制（手势接管、手势执行等），避免与其他手势类应用冲突。感谢原作者的工作。

> 本项目**不附带任何手势功能**。如需手势控制，推荐搭配 [Gulugulu](https://github.com/aaronzzx/gulugulu/releases) 使用。

## 背景

小米 HyperOS / MIUI 在检测到默认桌面不是系统桌面（com.miui.home）时，会强制把导航方式降级为三大键导航。

- **HyperOS 3 及更早**：可以 Hook 系统设置与桌面侧的相关方法，让系统保持全面屏手势。
- **HyperOS 4（澎湃4）**：系统桌面已被重写为 Flutter/Rust 应用，原模块依赖的 Java 层 Hook 全部失效，APK 方案不再可用。本仓库改用 root 层方案——在开机早期设置 `qemu.hw.mainkeys=1`，让系统**根本不创建三键导航条窗口**。

## 下载

| 系统 | 文件 | 形式 |
|---|---|---|
| HyperOS 3 | [gesture.apk](gesture.apk) | LSPosed 模块 |
| HyperOS 4（澎湃4） | [HyperOS-NoNavBar-v1.0.zip](HyperOS-NoNavBar-v1.0.zip) | KernelSU / Magisk 模块 |

> 下载方式：点击文件名进入文件页，再点右侧 **Download raw file** 按钮。

## 用法

### HyperOS 3（LSPosed）

1. 卸载原版模块（如有），安装 `gesture.apk`
2. 打开 LSPosed → 模块 → 启用本模块
3. 勾选作用域：**小米桌面（com.miui.home）** 和 **设置（com.android.settings）**
4. 重启手机

> 由于重打包后签名与原版不一致，无法覆盖安装，必须先卸载原版；卸载会清除 LSPosed 中的启用状态和作用域记录，所以装完后需要重新勾选并重启。

### HyperOS 4（KernelSU / Magisk）

1. 在 KernelSU 或 Magisk 中安装 `HyperOS-NoNavBar-v1.0.zip`（**不要解压**，直接选择这个 zip 安装）
2. 重启手机
3. 如需恢复：在模块管理器里卸载该模块，重启即可（属性不会落盘，无残留）

> 此方案会同时移除系统自带的底部手势区，导航需要由第三方手势应用（如 Gulugulu）完成。

## 原理

- **HyperOS 3**：Hook 系统设置与桌面侧的相关方法，阻止系统把 `navigation_mode` 改成三键。
- **HyperOS 4**：在 `post-fs-data` 阶段写入 `qemu.hw.mainkeys=1`。`WindowManagerService` 在构造时读取该属性并决定三键导航条是否存在，因此那个窗口永远不会被创建——与 `navigation_mode` 的当前取值无关，系统之后怎么改设置都不会影响。

## 兼容性

- **HyperOS 3**：基于原模块 HyperOSGesture v3.1 修改，已验证可用；MIUI 及其他 HyperOS 版本不保证。
- **HyperOS 4**：`qemu.hw.mainkeys` 是 AOSP 长期存在的开关，与 HyperOS 具体版本无关，已在 OS4.0.0.x（Android 17）上实测可用。
- 两个方案都只负责导航方式，不包含任何手势功能。

## 免责声明

- 本项目为第三方修改版，原模块著作权归原作者 [@N01-r0](https://github.com/N01-r0) 所有，仅供学习交流。
- APK 的修改方式：对原 APK 反编译后，以二进制指令补丁移除手势控制相关代码，保留导航锁定逻辑，随后重打包并重新签名。
- 请自行承担使用风险。

---

# HyperOSGestureLock (English)

Force full-screen gesture navigation and remove the 3-button navigation bar on HyperOS / MIUI when using third-party launchers.

A trimmed build of [HyperOSGesture v3.1](https://github.com/N01-r0) by @N01-r0 (all credits to the original author). The entire built-in gesture-control feature set has been removed, keeping only the navigation logic — so it won't conflict with your other gesture apps.

> This project ships **no gesture features**. For gesture control, [Gulugulu](https://github.com/aaronzzx/gulugulu/releases) is a good companion app.

## Background

When the default launcher is not the system launcher (com.miui.home), MIUI / HyperOS forces navigation mode to the 3-button layout.

- **HyperOS 3 and earlier**: the detection can be hooked, so gesture navigation is preserved.
- **HyperOS 4 (beta)**: the system launcher was rewritten in Flutter/Rust and all launcher-side Java hooks are gone, so the APK approach no longer works. This repo now uses a root-level approach instead — setting `qemu.hw.mainkeys=1` early at boot, so the system **never creates the 3-button navigation bar window**.

## Download

| System | File | Type |
|---|---|---|
| HyperOS 3 | [gesture.apk](gesture.apk) | LSPosed module |
| HyperOS 4 | [HyperOS-NoNavBar-v1.0.zip](HyperOS-NoNavBar-v1.0.zip) | KernelSU / Magisk module |

> Click a file name, then use the **Download raw file** button on the right.

## Usage

### HyperOS 3 (LSPosed)

1. Uninstall the original module (if installed), then install `gesture.apk`
2. Enable the module in LSPosed
3. Set scope to **MIUI Home (com.miui.home)** and **Settings (com.android.settings)**
4. Reboot

> The re-signed APK cannot be installed over the original one, so uninstall it first; uninstalling clears the LSPosed enable state and scope, so re-select them afterwards.

### HyperOS 4 (KernelSU / Magisk)

1. Install `HyperOS-NoNavBar-v1.0.zip` in KernelSU or Magisk (**do not unzip**, pick the zip directly)
2. Reboot
3. To revert: uninstall the module and reboot (the property is not persisted, nothing is left behind)

> This also removes the system's built-in bottom gesture area, so navigation must be provided by a third-party gesture app such as Gulugulu.

## How it works

- **HyperOS 3**: hooks the relevant methods on the settings and launcher side to stop the system from switching `navigation_mode` to 3-button.
- **HyperOS 4**: writes `qemu.hw.mainkeys=1` during `post-fs-data`. `WindowManagerService` reads this property when it is constructed and decides whether a navigation bar exists, so the bar window is never created — regardless of the current `navigation_mode` value.

## Compatibility

- **HyperOS 3**: modified from HyperOSGesture v3.1, verified working. MIUI and other HyperOS versions are not guaranteed.
- **HyperOS 4**: `qemu.hw.mainkeys` is a long-standing AOSP switch independent of the HyperOS version; verified on OS4.0.0.x (Android 17).
- Neither package contains any gesture feature.

## Disclaimer

Unofficial modified build, for educational purposes only. All credit for the original module goes to [@N01-r0](https://github.com/N01-r0). Use at your own risk.
