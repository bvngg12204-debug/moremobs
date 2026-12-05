# More Mobs

> 给 Minecraft 26.3 加 8 种自创生物的 Fabric 模组：苔灵、烬灵、霜牙、琥珀蜗牛、沙蝎、辉蛾、孢背兽、雪企鹅，附赠一套 10 个成就的成就树。

**More Mobs** adds eight hand-made creatures to Minecraft 26.3 with a Fabric mod — each one has its own model, texture, spawn rules, loot table and a small signature mechanic, plus a 10-advancement tree.

<!-- 有能力的話再補一張 3–4 秒預覽 GIF 到這裡（放在 docs/preview.gif），這是陌生人決定要不要下載的最強依據 -->

| | |
| --- | --- |
| 游戏版本 | Minecraft 26.3 |
| 加载器 | Fabric（需 Fabric API） |
| 类型 | 生物 / 玩法 |
| 需要客户端 | 是（客户端与服务端都要装） |
| 许可证 | MIT |

## 下载

1. 从本仓库 [Releases](https://github.com/bvngg12204-debug/moremobs/releases) 下载 `moremobs-1.2.0+26.3.jar`
2. 从 Modrinth 下载 [Fabric API](https://modrinth.com/mod/fabric-api)
3. 两个 jar 一起放进 `.minecraft/mods`

> 如果你也用 CurseForge / Modrinth 分发，把页面链接补在上面；只放 GitHub 也完全可以。

## 环境要求

| 项目 | 版本 |
| --- | --- |
| Minecraft | 26.3 |
| Fabric Loader | 0.20.1 或更高 |
| Fabric API | 0.169.0+26.3（或兼容 26.3 的更新版本） |
| Java | 25 |

## 安装

1. 安装 Minecraft 26.3 与 Fabric Loader。
2. 将 [Fabric API](https://modrinth.com/mod/fabric-api) 和本模组的 jar 一起放入 `.minecraft/mods`。
3. 启动游戏。客户端也必须安装本模组，否则无法显示新生物，并可能在遇到新生物时断开连接。

## 新增生物

### 苔灵 Mossling

| 属性 | 内容 |
| --- | --- |
| 类型 | 被动生物 |
| 生命值 | 10 |
| 生成 | 森林类生物群系（权重 10，2–4 只）；繁茂洞穴（权重 6，1–3 只） |
| 食物 | 发光浆果 |
| 繁殖 | 用发光浆果喂食两只成年苔灵 |
| 掉落 | 0–2 个发光浆果 |
| 特点 | 苔藓覆盖的小型森林精灵，移动较快，会跟随手持发光浆果的玩家；可用剪刀剪下 1–2 个苔藓毯，苔藓 5 分钟后再生 |

### 烬灵 Emberling

| 属性 | 内容 |
| --- | --- |
| 类型 | 敌对生物 |
| 生命值 | 16 |
| 攻击力 | 4 |
| 生成 | 下界所有生物群系（权重 8，1–3 只） |
| 特点 | 免疫火焰；近战命中会使目标着火 4 秒；死亡时爆裂，点燃 3 格内的生物 3 秒；身体周围散发火焰粒子 |
| 掉落 | 0–1 个烈焰粉、0–1 个岩浆膏 |

### 霜牙 Frostfang

| 属性 | 内容 |
| --- | --- |
| 类型 | 敌对生物 |
| 生命值 | 20 |
| 攻击力 | 5 |
| 生成 | 积雪平原、冰刺之地、积雪针叶林、积雪沙滩、雪林、积雪山坡（权重 5，1–2 只） |
| 特点 | 狼形冰霜掠食者；命中附加 5 秒缓慢 II；战斗中每 20 秒嚎叫，使附近霜牙获得 8 秒速度 I、玩家获得 4 秒缓慢 I；身体周围散发雪花粒子 |
| 掉落 | 0–2 根骨头、0–2 个雪球 |

### 琥珀蜗牛 Amber Snail

| 属性 | 内容 |
| --- | --- |
| 类型 | 被动生物 |
| 生命值 | 12 |
| 生成 | 沼泽、红树林沼泽、沙滩（权重 8，1–3 只） |
| 食物 | 胡萝卜 |
| 繁殖 | 用胡萝卜喂食两只成年琥珀蜗牛 |
| 掉落 | 0–2 个黏液球 |
| 特点 | 移动缓慢，背着螺旋状琥珀色外壳；受击时缩壳，获得 4 秒抗性提升 II 和 2 秒缓慢 III，冷却 12 秒 |

### 沙蝎 Sandstinger

| 属性 | 内容 |
| --- | --- |
| 类型 | 敌对生物 |
| 生命值 | 14 |
| 攻击力 | 3 |
| 生成 | 沙漠、恶地、侵蚀恶地、疏林恶地（权重 8，1–2 只） |
| 特点 | 沙漠伏击者；毒刺命中附加 4 秒中毒，自身免疫中毒；没有目标且站在沙子或陶瓦上时会潜伏，获得短暂隐身与抗性提升 |
| 掉落 | 0–2 根线、0–1 个蜘蛛眼 |

### 辉蛾 Glimmermoth

| 属性 | 内容 |
| --- | --- |
| 类型 | 被动生物（飞行） |
| 生命值 | 6 |
| 生成 | 繁茂洞穴（权重 10，2–4 只）；花林（权重 5，1–3 只） |
| 特点 | 在洞穴与花林间飞行的发光飞蛾；受击时释放致盲闪光，使 4 格内的生物获得 3 秒失明，自身获得 5 秒发光，冷却 10 秒 |
| 掉落 | 0–2 个荧石粉、0–1 个发光墨囊 |

### 孢背兽 Sporeback

| 属性 | 内容 |
| --- | --- |
| 类型 | 被动生物 |
| 生命值 | 12 |
| 生成 | 蘑菇岛（权重 12，2–4 只）；黑森林（权重 3，1–2 只） |
| 食物 | 红蘑菇、棕色蘑菇 |
| 繁殖 | 用蘑菇喂食两只成年孢背兽 |
| 掉落 | 0–2 个红蘑菇、0–2 个棕色蘑菇 |
| 特点 | 背上长着蘑菇的野猪；可用剪刀采下 1–2 个蘑菇，5 分钟后重新长出；受击时释放毒孢子云，使 3 格内的生物中毒 5 秒，冷却 8 秒 |

### 雪企鹅 Snowpenguin

| 属性 | 内容 |
| --- | --- |
| 类型 | 被动生物 |
| 生命值 | 10 |
| 生成 | 积雪沙滩、冰刺之地、积雪平原（权重 8，2–4 只） |
| 食物 | 所有鱼类（`minecraft:fishes` 标签） |
| 繁殖 | 用鱼喂食两只成年雪企鹅 |
| 掉落 | 0–2 条鳕鱼、0–2 根羽毛 |
| 特点 | 摇摇摆摆的冰原企鹅；站在冰面上时获得隐藏的速度 II，脚下会扬起雪花 |

## 成就

成就树根节点为 **更多生物**（`moremobs:root`），进入世界即可点亮。8 个生物成就可以任意顺序完成，全部完成后解锁挑战成就 **万物图鉴**。

| 成就 | 达成条件 | 经验 |
| --- | --- | --- |
| 苔藓理发师 | 用剪刀给成年苔灵剪下苔藓毯 | 10 |
| 采菇人 | 用剪刀从孢背兽背上采下蘑菇 | 10 |
| 琥珀牧场 | 用胡萝卜繁殖两只琥珀蜗牛 | 15 |
| 冰上伙伴 | 用鱼繁殖两只雪企鹅 | 15 |
| 余烬熄灭 | 击败一只烬灵 | 20 |
| 霜牙落败 | 击败一只霜牙 | 25 |
| 沙中之刺 | 击败一只沙蝎 | 20 |
| 闪光鳞粉 | 攻击一只辉蛾 | 10 |
| 万物图鉴 | 完成以上全部 8 个生物成就 | 100 |

## 特殊机制

- **苔灵剪苔**：手持剪刀右键成年苔灵，获得 1–2 个苔藓毯。苔藓需要 5 分钟重新长出；冷却会随实体保存，重新加载世界不会重置。
- **烬灵余烬爆裂**：烬灵死亡时产生不破坏方块的火焰爆裂，点燃周围 3 格内的生物 3 秒。
- **霜牙冰霜嚎叫**：霜牙锁定目标后，每 20 秒嚎叫一次。8 格内的霜牙获得 8 秒速度 I，玩家获得 4 秒缓慢 I。
- **琥珀蜗牛缩壳**：受到伤害时触发缩壳，获得 4 秒抗性提升 II 和 2 秒缓慢 III，冷却 12 秒。
- **沙蝎潜伏**：没有目标、站在沙子或陶瓦上时进入潜伏，获得隐身与抗性提升；发现目标后立即现身追击。
- **辉蛾闪光**：受到伤害时释放致盲闪光，让周围生物失明，自身短暂发光，冷却 10 秒。
- **孢背兽孢子**：受到伤害时释放毒孢子云，让周围生物中毒，冷却 8 秒。
- **雪企鹅滑冰**：站在冰面上时获得隐藏的速度 II，移动明显加快。

## 刷怪蛋

8 种生物均有刷怪蛋，位于创造模式物品栏的 **“刷怪蛋”** 页签：

- 苔灵刷怪蛋
- 烬灵刷怪蛋
- 霜牙刷怪蛋
- 琥珀蜗牛刷怪蛋
- 沙蝎刷怪蛋
- 辉蛾刷怪蛋
- 孢背兽刷怪蛋
- 雪企鹅刷怪蛋

也可以使用命令直接生成：

```mcfunction
/summon moremobs:mossling
/summon moremobs:emberling
/summon moremobs:frostfang
/summon moremobs:amber_snail
/summon moremobs:sandstinger
/summon moremobs:glimmermoth
/summon moremobs:sporeback
/summon moremobs:snowpenguin
```

## 已知限制

- 只在 26.3 上测试过，其他版本不保证可用。
- 26.3 中 `SpawnPlacements.register` 是私有方法，本模组通过 `moremobs.classtweaker` 开放该方法；与其他同样修改该方法的模组共存时可能冲突。
- 敌对生物均设置了 `notInPeaceful`，和平模式下不会生成烬灵、霜牙、沙蝎。

## 从源码构建

需要 JDK 25。项目自带 Gradle Wrapper：

```powershell
$env:JAVA_HOME="你的 JDK 25 安装目录"
.\gradlew.bat build
```

构建产物位于 `build/libs/` 下，文件名形如 `moremobs-<version>.jar`，版本号取自 `gradle.properties` 的 `version`。

首次运行 Wrapper 会自动下载 Gradle；`gradle.properties` 中的 `loom_version` 目前是 `1.19-SNAPSHOT`，如果快照拉取失败或构建报错，把它换成 Fabric Loom 的最新发布版本即可。

> 说明：访问拓宽配置位于 `src/main/resources/moremobs.classtweaker`，已在 `fabric.mod.json` 的 `accessWidener` 字段和 `build.gradle` 的 `loom.accessWidenerPath` 中注册。

## 项目结构

```
src/main/java/com/linawa/moremobs/
├── MoreMobs.java                 模组入口
├── entity/                       8 个生物实体
├── registry/ModEntities.java     实体类型与属性注册
├── registry/ModItems.java        刷怪蛋注册与创意栏注入
└── world/ModSpawns.java          生成位置与生物群系生成规则

src/client/java/com/linawa/moremobs/client/
├── MoreMobsClient.java           客户端入口
├── ModModelLayers.java           模型层注册
├── model/                        8 个实体模型
└── renderer/                     8 个实体渲染器

src/main/resources/
├── assets/moremobs/              语言、物品模型、纹理、图标
├── data/moremobs/advancement/    成就定义
├── data/moremobs/loot_table/     战利品表
├── fabric.mod.json               模组元数据
└── moremobs.classtweaker         访问拓宽配置

tools/
├── TextureGen.java               程序化生成实体纹理、刷怪蛋与图标
└── RconTest.java                 开发期用的 RCON 冒烟测试（不参与构建）
```

生物纹理与图标由 `tools/TextureGen.java` 确定性生成（固定随机种子），运行 `java tools/TextureGen.java` 可复现同一批贴图。

## 继续添加生物

1. 在 `entity/` 下新建实体类，继承 `Animal`、`Monster` 或其他合适的基类。
2. 在 `ModEntities` 中注册 `EntityType` 与属性，并在 `ModSpawns` 中登记生成位置和生物群系。
3. 在 `ModItems` 中注册刷怪蛋，并加入 `CreativeModeTabs.SPAWN_EGGS`。
4. 在客户端 `model/`、`renderer/` 与 `ModModelLayers` 中添加模型和渲染器。
5. 添加语言文件、刷怪蛋物品模型、实体纹理、战利品表与成就 JSON。

注意：26.3 使用官方未混淆名称，资源 ID 类型为 `net.minecraft.resources.Identifier`，数据包目录使用单数形式（如 `loot_table/`、`advancement/`）。

## 反馈

有 bug、平衡建议，或者想要新生物，开一个 issue 就行 — 中文英文都可以。Pull request 同样欢迎。

## 许可证

基于 [MIT](LICENSE) 开源。可自由使用、修改、再分发，包括二次整合进自己的整合包，保留版权声明即可。

## 版本记录

- **1.2.0** — 当前版本，8 种生物 + 10 个成就。
- 从 1.1.0 升级时，请先删除 `mods` 中旧的 `moremobs-1.1.0.jar`，避免两个版本同时加载。存档可以继续使用。
