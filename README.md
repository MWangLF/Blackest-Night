# Blackest Night

本库收录 MWangLF 开发的 Dalamud 插件。Blackest Night 自身不提供任何插件，仅以单个 Dalamud 插件仓库的形式，提供对所有收录插件的统一访问入口。

## 安装

- 在游戏内输入 `/xlsettings`，进入 **实验性功能**（Experimental）标签页。
- 跳过 DevPlugins 区域，找到 **自定义插件库**（Custom Plugin Repositories）。
- 将以下地址粘贴到第一个空白输入框：

```
https://raw.githubusercontent.com/MWangLF/Blackest-Night/main/repo.json
```

- 点击 + 号添加，并确认新条目右侧的勾选已启用。
- 点击右下角的保存图标。

完成以上步骤后，在 `/xlplugins` 的「可用插件」中即可看到所有收录插件。这里不会自动安装任何插件，只是让它们可选；你可以自行选择要安装的插件。

## [DJstudio](https://github.com/MWangLF/DJstudio)

- 本地曲库、播放队列与 Penumbra 动作音效替换。
- 由 MWangLF 开发。
- 内置 MP3 / OGG / WAV 等解码与 Vorbis / MS ADPCM 编码，无需安装 FFmpeg。

## [XcpCam](https://github.com/MWangLF/XcpCam)

- FFXIV GPose 可视化运镜编辑。
- 由 MWangLF 开发。
- 实时预览、联动播放与烘焙需配合 [Brio](https://github.com/Etheirys/Brio) 使用。
