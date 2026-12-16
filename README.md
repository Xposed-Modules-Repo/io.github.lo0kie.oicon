# OIconDark

OIconDark 是一个面向 ColorOS 的无界面 LSPosed 模块，用于增强桌面、设置和智能侧边栏的暗色图标。

在系统暗色图标开启且使用默认矩形图标主题时，模块接管 ColorOS 图标组装，移除大面积纯色底板、保留图标细节，并使用系统同款暗色渐变背景。系统原生暗色主题图标保持不变。

## 支持范围

- 作用域：`com.android.launcher`、`com.android.settings`、`com.coloros.smartsidebar`
- 需要 ColorOS 图标接口
- Android 13 及以上

## 安装

1. 从本仓库 Releases 安装 APK
2. 在 LSPosed 中启用 OIconDark
3. 勾选桌面、设置和智能侧边栏
4. 对应进程重新创建后生效
5. 桌面有缓存图标机制，启用后需要手动切换到亮色再切到暗色

## 源码与许可

- 源码与问题反馈：https://github.com/lo0kie/OIconDark-lsposed
- 许可证：MIT
