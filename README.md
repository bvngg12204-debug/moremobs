More Mobs

首次运行 Wrapper 会自动下载 Gradle；gradle.properties 中的 loom_version 目前是 1.19-SNAPSHOT，如果快照拉取失败或构建报错，把它换成 Fabric Loom 的最新发布版本即可。

说明：访问拓宽配置位于 src/main/resources/moremobs.classtweaker，已在 fabric.mod.json 的 accessWidener 字段和 build.gradle 的 loom.accessWidenerPath 中注册。

项目结构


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

生物纹理与图标由 tools/TextureGen.java 确定性生成（固定随机种子），运行 java tools/TextureGen.java 可复现同一批贴图。

继续添加生物

1.在 entity/ 下新建实体类，继承 Animal、Monster 或其他合适的基类。
2.在 ModEntities 中注册 EntityType 与属性，并在 ModSpawns 中登记生成位置和生物群系。
3.在 ModItems 中注册刷怪蛋，并加入 CreativeModeTabs.SPAWN_EGGS。
4.在客户端 model/、renderer/ 与 ModModelLayers 中添加模型和渲染器。
5.添加语言文件、刷怪蛋物品模型、实体纹理、战利品表与成就 JSON。

注意：26.3 使用官方未混淆名称，资源 ID 类型为 net.minecraft.resources.Identifier，数据包目录使用单数形式（如 loot_table/、advancement/）。

反馈

有 bug、平衡建议，或者想要新生物，开一个 issue 就行 — 中文英文都可以。Pull request 同样欢迎。

许可证

基于 MIT 开源。可自由使用、修改、再分发，包括二次整合进自己的整合包，保留版权声明即可。

版本记录

•1.2.0 — 当前版本，8 种生物 + 10 个成就。
•从 1.1.0 升级时，请先删除 mods 中旧的 moremobs-1.1.0.jar，避免两个版本同时加载。存档可以继续使用。
