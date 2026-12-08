# 《爱丽丝法则》地图图集

[返回项目](../README.md) · [关卡设计](../design/levels.md) · [原始地图手稿](#原始地图手稿) · [Unity 场景地图](#unity-场景地图)

开发期手稿记录路线、机关和遭遇的最初安排。Unity 场景结构图来自本地工程的关卡网格，可对照手稿看实际搭建的空间。团队的公开地图日志介绍了中心小镇、三个教学王国和最终区域。[地图开发日志](https://www.taptap.cn/moment/861551422389355949) · [TapTap PC 试玩](https://www.taptap.cn/app/986373)

## 原始地图手稿

### 横向总图

开发期《地图手稿》整页包含毛绒和发条区域的彩色标注，以及左右两段重复出现的灰色底稿。灰色底稿的来源和分区归属待核对，完整图保留原有构图和标注。

[![原始横向总图预览，点击打开完整幅面](maps/original-overview.png)](maps/original-overview-full.png)

[完整总图 · 8442 × 2042](maps/original-overview-full.png) · [左侧细节](maps/original-overview-left.png) · [右侧细节](maps/original-overview-right.png)

### 毛绒王国手稿

区域专页上半部分画出弹跳点、重力作用段和竖直通道，下半部分记录兔子 Boss 的姿态和攻击草案。

[![毛绒王国原始手稿，点击查看高清](plush-layout-study.png)](maps/plush-sketch-full.png)

### 发条王国手稿

区域专页将时钟遭遇和平台房间从主图中引出，右下角并列三个平台摆放方案，用来比较高度、间距和危险边界。

[![发条王国原始手稿，点击查看高清](clockwork-layout-study.png)](maps/clockwork-sketch-full.png)

## Unity 场景地图

六张结构图覆盖本地工程构建配置中的全部游戏分区。深蓝是 `Logic` 图层的瓦片占位，青蓝是 `Ice` 图层，绿点是能定位的存档点、出生点或车站，橙点是选取的机关，紫点是 Boss 遭遇标记。各图按场景坐标单独绘制，比例尺沿用 Unity 单位。图中展示静态地形网格和部分已命名对象的位置。实机表现见 [TapTap PC 试玩](https://www.taptap.cn/app/986373)。

| 游戏分区 | 工程场景 | 可对照的内容 |
| --- | --- | --- |
| [起始教学区](#起始教学区) | `Level_Start_01` | 起始平台、竖向空间、存档点 |
| [中心小镇](#中心小镇) | `Level_Center` | 镇内上下层、车站、存档点 |
| [积木王国](#积木王国) | `Level_Building_01` | 冰面区、Boss 遭遇区、车站 |
| [毛绒王国](#毛绒王国) | `plush` | 层叠通道、纸飞机发射器、伸展平台 |
| [发条王国](#发条王国) | `springnew` | 单向门、重力升降机关、弹簧平台 |
| [魔王城](#魔王城) | `castle` | 轨道升降平台、可破坏门与末段多层空间 |

场景名和分区按工程的 `EditorBuildSettings` 与 `PartitionCatalog` 核对。工程内另有一个空的 `clockworkKingdom` 场景，发条区的地形在构建启用的 `springnew` 中。

### 起始教学区

左下方的平台段连着一处存档点。右侧地形包含高低差较大的竖向空间，底部还有向下延伸的通道。

![起始教学区地形和存档点](maps/tutorial-scene.png)

### 中心小镇

镇内空间分成数层。图中标注了中部的存档点，以及右下方的车站。中心城镇的工会、市集与居民见[团队地图日志](https://www.taptap.cn/moment/861551422389355949)。

![中心小镇地形、车站和存档点](maps/central-town-scene.png)

### 积木王国

左侧标出了冰面瓦片。右侧宽阔空间保留了积木 Boss 遭遇位置、房间内出生点和靠外的车站。

![积木王国地形、冰面、车站和积木 Boss 遭遇标记](maps/brick-kingdom-scene.png)

### 毛绒王国

左侧是多层折返通道，右侧伸出较长的路线。机关点包括受击后伸展的平台、纸飞机发射器与多按钮门。可与[毛绒王国手稿](#毛绒王国手稿)并看。

![毛绒王国地形、存档点和机关点](maps/plush-kingdom-scene.png)

### 发条王国

下方密集的小空间容纳多处单向门。中后段分布着轨道升降平台、重力升降机关和弹簧。可与[发条王国手稿](#发条王国手稿)中的平台布置和时钟遭遇比较。

![发条王国地形、弹簧平台、车站和其他机关点](maps/clockwork-kingdom-scene.png)

### 魔王城

纵向地形起伏贯穿分区。中部有多处轨道升降平台，后段由可破坏门和多层空间分隔。

![魔王城地形、轨道升降平台与门的位置](maps/demon-castle-scene.png)
