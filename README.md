# 爱丽丝法则

**2D 横版动作冒险 · TapTap 聚光灯 GameJam · 2026.10.01–2026.10.21**

**我的职责**　关卡策划 / 战斗策划。负责地图和流程规划、关卡手绘及 Unity 关卡搭建，参与整理敌人和 Boss 行为、动画与场景需求。

[TapTap PC 试玩及团队署名](https://www.taptap.cn/app/986373) · [地图开发日志](https://www.taptap.cn/moment/861551422389355949) · [返回作品集](https://github.com/arsnicca)

## 设计案例

玩家通过组合词条改写世界规则。我的关卡设计围绕一个问题展开：**如何让玩家从地形看出何时需要反转重力，何时应该让重力失效？** 我把这两种机制分别放进需要判断落点和离地方向的路段，再逐步和平台、危险边界组合。工期收紧时，我用弹簧替换了未能按期交付的跳跃桩，并调整受影响关卡的跨越路线。

| 设计资料 | 可查看的内容 |
| --- | --- |
| [规则系统](design/systems.md) | 词条和重力机制、核心玩法循环、复测用例 |
| [关卡设计](design/levels.md) | 毛绒与发条区域的教学节拍、平台布局及组件替换 |
| [战斗设计](design/combat.md) | 发条 Boss 设计稿的阶段、输出窗口、回溯规则与原始状态图 |
| [地图图集](evidence/map-sketches.md) | 完整地图手稿、毛绒与发条专页、Unity 工程六个分区的结构图 |

## 地图图集

[![开发期间的横向地图总稿，包含毛绒和发条区域的标注](evidence/maps/original-overview.png)](evidence/map-sketches.md#原始地图手稿)

[查看完整原始总图](evidence/maps/original-overview-full.png) · [查看全部六张 Unity 场景图](evidence/map-sketches.md#unity-场景地图)

| 起始教学区 | 中心小镇 | 积木王国 |
| --- | --- | --- |
| [![起始教学区场景结构图](evidence/maps/tutorial-scene.png)](evidence/map-sketches.md#起始教学区) | [![中心小镇场景结构图](evidence/maps/central-town-scene.png)](evidence/map-sketches.md#中心小镇) | [![积木王国场景结构图](evidence/maps/brick-kingdom-scene.png)](evidence/map-sketches.md#积木王国) |
| **毛绒王国** | **发条王国** | **魔王城** |
| [![毛绒王国场景结构图](evidence/maps/plush-kingdom-scene.png)](evidence/map-sketches.md#毛绒王国) | [![发条王国场景结构图](evidence/maps/clockwork-kingdom-scene.png)](evidence/map-sketches.md#发条王国) | [![魔王城场景结构图](evidence/maps/demon-castle-scene.png)](evidence/map-sketches.md#魔王城) |

## 文档参考

关卡页用主线和节拍串起空间设计，战斗页把阶段规则和状态图放在同一处。 [The Level Design Book · Pacing](https://book.leveldesignbook.com/process/preproduction/pacing) · [The Level Design Book · Encounter](https://book.leveldesignbook.com/process/combat/encounter) · [Stone Librande · One-Page Designs](https://stonetronix.com/gdc-2010/)
