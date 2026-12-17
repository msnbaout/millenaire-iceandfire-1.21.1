# 千年村庄 × 冰火传说 1.21.1 客户端整合包

Minecraft 1.21.1 · NeoForge 21.1.235 · Java 21

这是一个面向朋友联机用的客户端整合包，包含千年村庄（Millénaire）、冰火传说（Ice and Fire）、史诗地形兼容层、Distant Horizons 远景、Jade 信息显示和小地图等模组。

## 下载

- **推荐：** [最新 Release](https://github.com/msnbaout/millenaire-iceandfire-1.21.1/releases/latest)
  - 下载 `millenaire-iceandfire-1.21.1-client-1.4.2.mrpack`
- **手动安装备用：**
  - 下载 `millenaire-iceandfire-1.21.1-manual-1.4.2.zip`
- **文档：**
  - [客户端说明书](docs/客户端说明书.txt)
  - [游玩说明书](docs/游玩说明书.txt)
  - [模组清单](mods-list.txt)

当前版本：**1.4.2**  
客户端模组数量：**17**

## 安装

### 方式 A：HMCL 导入（推荐）

1. 打开 HMCL。
2. 把 `.mrpack` 拖进 HMCL 窗口，或从“安装整合包”选择它。
3. 启动安装好的版本。

整合包内置了 HMCL 实例 JVM 配置，使用 **HMCL 3.16.4** 导入后会自动启用 ZGC，不需要手动填参数。

HMCL 3.16.4 下载：https://github.com/HMCL-dev/HMCL/releases/tag/v3.16.4

> 不要使用 `3.18.0.370` 这类预发布版导入本包；之前该版本出现过无法识别 `.mrpack` 的问题。

### 方式 B：手动安装

1. 用 HMCL 安装 Minecraft 1.21.1。
2. 安装 NeoForge 21.1.235。
3. 解压手动安装包，把 `mods`、`config`、`.hmcl` 文件夹和 `options.txt` 放到版本目录。
4. 启动游戏。

## 包含内容

- 核心模组：Millénaire、Ice and Fire、Rampart
- 世界生成：Epic Terrain Compatible、WorldGenFeatureFix
- 客户端辅助：Sodium 系列、JEI、Xaero's Minimap、MouseTweaks、Iris、Distant Horizons、Jade
- 光影：Complementary Reimagined r5.10.1，由 Modrinth 下载并在配置中默认启用
- 性能/画面设置：渲染距离 6、模拟距离 8、最大帧率 120、DH LOD 半径 160 区块

## 连接服务器

服务器地址由服主单独提供，本仓库不包含服务器 IP、存档或管理账号。客户端的 `servers.dat` 也未包含在包内，请自行在多人游戏里添加地址。

服务端专用模组（例如 SkinRestorer、Key 箱子锁）不需要安装到客户端。

## 注意

- 服务端和客户端使用的核心模组、NeoForge 版本必须一致。
- 光影包归 Complementary Development 所有，本整合包通过 Modrinth 引用，不直接修改其内容。
- 本整合包中的各个模组版权归各自作者所有，发布与使用请遵守对应模组的许可协议。
- 遇到问题先看该版本目录下的 `logs/latest.log` 或仓库里的说明书。

## 版本

- **1.4.2**
  - 整合包内置 HMCL 实例配置，自动启用 ZGC
  - 需要 HMCL 3.16.4；自动配置不生效时可按说明书手动设置
  - 手动安装包同步包含 `.hmcl` 配置
- **1.4.1**
  - 加入 Jade 1.21.1 NeoForge 15.11.0
  - 加入 DH 路径修复配置 `serverFolderNameMode = "IP_ONLY"`
  - DH 客户端 LOD 半径调整为 160
  - Iris 默认选择 Complementary Reimagined
  - 优化默认 `options.txt`
  - 更新客户端说明书和手动安装包

## 文件校验

`millenaire-iceandfire-1.21.1-client-1.4.2.mrpack`

```text
SHA-256: 3112d683cfa0ba7e3bd2af6f9daa70524af810cb6db2c79d996a527db517d973
```

`millenaire-iceandfire-1.21.1-manual-1.4.2.zip`

```text
SHA-256: f8f55a02decd4553e0c0aa96baa82193cc558155140e8549458d8b6bb49159ad
```

## 性能建议

- 整合包已内置 HMCL 的 ZGC 配置（`.hmcl/config/instance-game-settings.json`）；HMCL 3.16.4 导入后自动生效，同时关闭 HMCL 自动优化 JVM 参数。
- 双人时如果帧数下降，先按 F3 看 FPS 和 ping；画面掉帧优先降低光影或客户端 DH 半径。
- 服务端 TPS 可用 /neoforge tps 查看。

## 自动 ZGC 兼容性

| 启动器 | 自动 ZGC | 说明 |
|---|---|---|
| HMCL 3.16.4 | 已验证 | 当前整合包按此版本导入验证 |
| HMCL 3.17.3 | 同一实例配置格式 | 正常情况下同样自动读取；如导入有问题，改用 3.16.4 |
| HMCL 3.18.0.370 | 不建议 | 这是预发布版，之前出现过无法识别本整合包的问题 |
| PCL2 / Prism / MultiMC / 官方启动器 | 不支持自动 | 这些启动器不会读取 `.hmcl` 配置，需要在实例 JVM 参数里手动填写 |

手动 JVM 参数：

```text
-XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:+ZGenerational
```

并关闭启动器的自动优化 JVM 参数。