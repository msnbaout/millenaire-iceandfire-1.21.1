# v1.4.1

客户端整合包更新。

## 下载

- `millenaire-iceandfire-1.21.1-client-1.4.1.mrpack`（推荐，HMCL 直接导入）
- `millenaire-iceandfire-1.21.1-manual-1.4.1.zip`（备用）

## 本版本内容

- 客户端 17 个模组，与服务端核心模组保持一致
- 加入 Jade 1.21.1 NeoForge 15.11.0
- 包含已调好的 Distant Horizons 客户端配置
  - `serverFolderNameMode = "IP_ONLY"`，避免离线服务器长路径导致 SQLite 报错
  - `lodChunkRenderDistanceRadius = 160`
- Iris 默认选择 Complementary Reimagined
- 优化默认 `options.txt`：渲染距离 6、模拟距离 8、最大帧率 120
- 服务端专用模组（SkinRestorer、Key 箱子锁）不需要安装到客户端

## 环境

- Minecraft 1.21.1
- NeoForge 21.1.235
- Java 21

## 校验

- mrpack SHA-256: `028045cf60dfd81dc0315403fb4d50faaa40305e01ab5d64acfc8af78316ba38`
- 手动安装包 SHA-256: `6779708f70f06eff0ac3e4cd9df9c0f28ad243200bdade894395782266f7f0a2`
