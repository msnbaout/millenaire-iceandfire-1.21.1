# v1.4.2

客户端整合包更新：自动启用 ZGC。

## 下载

- `millenaire-iceandfire-1.21.1-client-1.4.2.mrpack`（推荐，HMCL 直接导入）
- `millenaire-iceandfire-1.21.1-manual-1.4.2.zip`（备用）

## 本版本内容

- 在整合包 `overrides/.hmcl/config/instance-game-settings.json` 中加入 HMCL 实例配置：
  - `jvmOptions = "-XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:+ZGenerational"`
  - `noOptimizingJVMOptions = true`
- 使用 HMCL 3.16.4 导入后会自动启用 ZGC，无需手动填写 JVM 参数
  - HMCL 3.16.4 下载：https://github.com/HMCL-dev/HMCL/releases/tag/v3.16.4
  - 不要用 3.18.0.370 预发布版导入本包
- 手动安装包同步包含 `.hmcl` 配置
- 客户端 17 个模组和服务端核心配置保持不变

## 注意

- 自动 ZGC 配置只对 HMCL 生效；其他启动器需要在启动参数里手动设置
- 如果 HMCL 版本不是 3.16.4，或者自动配置没有生效，请在版本 JVM 参数里关闭自动优化后手动填入上面的参数
- 服务端专用模组（SkinRestorer、Key 箱子锁）不需要安装到客户端

## 环境

- Minecraft 1.21.1
- NeoForge 21.1.235
- Java 21
- HMCL 3.16.4

## 校验

- mrpack SHA-256: `3112d683cfa0ba7e3bd2af6f9daa70524af810cb6db2c79d996a527db517d973`
- 手动安装包 SHA-256: `f8f55a02decd4553e0c0aa96baa82193cc558155140e8549458d8b6bb49159ad`
