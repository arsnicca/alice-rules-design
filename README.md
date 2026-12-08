# 爱丽丝法则

**2D 横版动作冒险 · TapTap 聚光灯 GameJam · 2026.10.01–2026.10.21**

**我的职责**　关卡策划 / 战斗策划。我负责魔王城、发条王国和毛绒王国的关卡设计，并在 Unity 中亲自搭建、测试与调整难度。我还负责 Boss 技能、数值和行为状态机，以及普通敌人的 AI 行为逻辑，由程序同事完成战斗功能的技术实现。

[TapTap PC 试玩及团队署名](https://www.taptap.cn/app/986373) · [地图开发日志](https://www.taptap.cn/moment/861551422389355949) · [返回作品集](https://github.com/arsnicca)

## 设计案例

玩家通过组合词条改写世界规则。我用能力获取顺序安排地图探索，让玩家先拿到能力，再在地形中学会使用它，并用探索所得打开下一段路径。

- **毛绒王国**　巨型兔子既是大型蹦床，也是三向探索的枢纽。玩家在上方平台练习重力失效，找到关键剧情道具后回到中心，再沿兔子洞进入剧场，迎战此前充当蹦床的巨型兔子。
- **魔王城**　初版的跳跃难度过高，路线也偏线性。我降低跳跃难度、增加探索回路，并用重力失效时速度方向固定的特点重做一部分挑战。二次试玩中，整体流程更顺畅，利用重力机制找走法的过程也更有趣。

| 设计资料 | 可查看的内容 |
| --- | --- |
| [规则系统](design/systems.md) | 词条和重力机制、核心玩法循环、复测用例 |
| [关卡设计](design/levels.md) | 毛绒枢纽与 Boss 入口解锁、发条区备选布局、魔王城试玩迭代 |
| [战斗设计](design/combat.md) | 毛绒兔 Boss 的技能与演出、发条 Boss 的阶段与回溯规则 |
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
