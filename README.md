# 达拉然大劫案与古墓惊魂

SoloStone 双冒险源码 · PR #369

[中文页面](https://hearthside-sandbox.github.io/solostone-dalaran-uldum/) · [English](https://hearthside-sandbox.github.io/solostone-dalaran-uldum/en.html)

## 双冒险安装补丁 adventure.4（SoloStone Mod 基线 1.1.0 · TOM V2.0）

[下载达拉然与奥丹姆双冒险补丁（24.3 MiB）](https://hearthside-sandbox.github.io/solostone-dalaran-uldum/downloads/SoloStone-Mod-Adventures-adventure.4.zip)

适用于 SoloStone Mod 全量基线 1.1.0（TOM V2.0 核心，宿主 AB4DD415、引擎 E1CF2FAA）和炉石客户端 37.0.0.254477。退出游戏和启动器，解压后运行「检查兼容性.cmd」，通过后运行「导入双冒险补丁.cmd」。选择包含 install.json 和 app 的安装根目录。重启后从「游戏模式」进入两个冒险。还原工具为「还原导入前核心.cmd」。

导入脚本不再写死基线版本：支持的基线、补丁哈希和冲突模组都写在补丁的 manifest.json 里，适配新基线只需换 DLL 和清单（做法见 source/ 里的 release-adventure/README.md）。装过旧版补丁的直接导入，会先还原旧补丁再升级；用基线安装器覆盖过核心的，旧导入记录会自动归档。装有 DIY 模组（HearthCardSkills / HearthCardDiy）时导入会被拒绝，请先移走。

补丁的 source/ 目录是 TOM V2.0 源码与双冒险的三方合并结果。冒险流程 9 组、405 个战斗场景（719 张卡）、TOM V2.0 回归 6 组 59 条断言，以及模拟导入、重复导入、升级、还原测试已通过。游戏内画面和 Boss 语音待实机确认。

adventure.4 修正：首领场上有奥秘时（无所不知的威尔特“预言”放出的寒冰屏障、贸易亲王的闪避或买来的奥秘、玩家的奥秘）不再整回合不出牌，贸易亲王满手牌不出牌也是这个原因；隐形斗篷对被变形的己方随从也给潜行；伊莉斯的力量两个抉择选项都能用；石狐雕像选中的随从不再从画面上消失。

adventure.3 修正：融合怪探险家（古墓惊魂芬利英雄技能召唤的随从）上场后生命值与卡面一致，为 2/2；奥丹姆鲍勃酒馆里展示的随从只作展示，不再触发光环、扳机和战吼等效果。

SHA-256 为 604bcb7b8a162ee12631234f04b84d5beefdd31a27ee646c8d10eda804c62165。

旧版：[基线 1.0.3（TOM R2）补丁](https://hearthside-sandbox.github.io/solostone-dalaran-uldum/downloads/SoloStone-Mod-1.0.3-TOM-R2-Adventures-1.0.3-adventure.1.zip)，SHA-256 8576e241d6287ffee059174bacfb2735613053ac3ab65dc63873c7ccb08c790a。

## 原始 PR #369 源码

此页收录 PR 提交 5ff7032 的全部 133 个变更文件，包含 87 个新增和 46 个修改。

[下载变更源码 ZIP](https://github.com/hearthside-sandbox/solostone-dalaran-uldum/archive/648c5584009150bf112eb851d5226853919812d7.zip) · [下载配套完整源码](https://github.com/blamefire159-debug/SoloStone/archive/5ff7032ae79ec4dbae6503c3def89ded50ab0708.zip) · [查看原始 PR](https://github.com/KeyStarr/SoloStone/pull/369)

## 使用方式

下载变更源码后，解压并打开 files/，其中的文件沿用 SoloStone 源码目录结构。源码基线为 b94071d。需要编译时，可以直接使用配套完整源码。

## 变更文件

<details>
<summary>冒险数据（6 个文件）</summary>

- 新增 · [data/adventure/heist-pools.txt](files/data/adventure/heist-pools.txt)
- 新增 · [data/adventure/heist/boss-decks.json](files/data/adventure/heist/boss-decks.json)
- 新增 · [data/adventure/heist/loot-bundles.json](files/data/adventure/heist/loot-bundles.json)
- 新增 · [data/adventure/uldum-pools.txt](files/data/adventure/uldum-pools.txt)
- 新增 · [data/adventure/uldum/boss-decks.json](files/data/adventure/uldum/boss-decks.json)
- 新增 · [data/adventure/uldum/loot-bundles.json](files/data/adventure/uldum/loot-bundles.json)

</details>

<details>
<summary>战斗引擎（65 个文件）</summary>

- 修改 · [engine/SabberStoneCore/SabberStoneCore.csproj](files/engine/SabberStoneCore/SabberStoneCore.csproj)
- 修改 · [engine/SabberStoneCore/src/Actions/Attack.cs](files/engine/SabberStoneCore/src/Actions/Attack.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/BossRules.cs](files/engine/SabberStoneCore/src/Actions/BossRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/Copy.cs](files/engine/SabberStoneCore/src/Actions/Copy.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/CostRules.cs](files/engine/SabberStoneCore/src/Actions/CostRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/DiscoverRealRules.cs](files/engine/SabberStoneCore/src/Actions/DiscoverRealRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/Draw.cs](files/engine/SabberStoneCore/src/Actions/Draw.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/DrawReplacementRules.cs](files/engine/SabberStoneCore/src/Actions/DrawReplacementRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/Generic.cs](files/engine/SabberStoneCore/src/Actions/Generic.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/HeroPower.cs](files/engine/SabberStoneCore/src/Actions/HeroPower.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/PlayLockRules.cs](files/engine/SabberStoneCore/src/Actions/PlayLockRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/RepeatRules.cs](files/engine/SabberStoneCore/src/Actions/RepeatRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/RunDeckRules.cs](files/engine/SabberStoneCore/src/Actions/RunDeckRules.cs)
- 修改 · [engine/SabberStoneCore/src/Actions/StartOfGameRules.cs](files/engine/SabberStoneCore/src/Actions/StartOfGameRules.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/AdventureJson.cs](files/engine/SabberStoneCore/src/Adventure/AdventureJson.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/AdventureRunDeck.cs](files/engine/SabberStoneCore/src/Adventure/AdventureRunDeck.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/AdventureScenario.cs](files/engine/SabberStoneCore/src/Adventure/AdventureScenario.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/DungeonRunService.cs](files/engine/SabberStoneCore/src/Adventure/DungeonRunService.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/HeistCatalog.cs](files/engine/SabberStoneCore/src/Adventure/HeistCatalog.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/HeistDeckSave.cs](files/engine/SabberStoneCore/src/Adventure/HeistDeckSave.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/HeistPools.cs](files/engine/SabberStoneCore/src/Adventure/HeistPools.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/IDungeonRunService.cs](files/engine/SabberStoneCore/src/Adventure/IDungeonRunService.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/TombsCatalog.cs](files/engine/SabberStoneCore/src/Adventure/TombsCatalog.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/TombsFinale.cs](files/engine/SabberStoneCore/src/Adventure/TombsFinale.cs)
- 新增 · [engine/SabberStoneCore/src/Adventure/TombsRunService.cs](files/engine/SabberStoneCore/src/Adventure/TombsRunService.cs)
- 修改 · [engine/SabberStoneCore/src/CardSets/Client/Adventures/DungeonRun/DungeonRunActiveTreasures.cs](files/engine/SabberStoneCore/src/CardSets/Client/Adventures/DungeonRun/DungeonRunActiveTreasures.cs)
- 修改 · [engine/SabberStoneCore/src/CardSets/Client/Adventures/DungeonRun/DungeonRunTreasures.cs](files/engine/SabberStoneCore/src/CardSets/Client/Adventures/DungeonRun/DungeonRunTreasures.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/EliteTaurenChieftain.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/EliteTaurenChieftain.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards1.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards1.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards2.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards2.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards3.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards3.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards4.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards4.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards5.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCards5.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCommon.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistCommon.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistDeckCards.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistDeckCards.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistKit.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistKit.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistRules.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HeistRules.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/HexLordMalacrass.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/HexLordMalacrass.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/NineLives.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/NineLives.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/SwampqueenHagatha.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/SwampqueenHagatha.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses1.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses1.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses2.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses2.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses3.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsBosses3.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsCommon.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsCommon.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsHeroes.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsHeroes.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsKit.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsKit.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsPlagueLords.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsPlagueLords.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsSanctum.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsSanctum.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTavern.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTavern.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTreasures.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTreasures.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTwists.cs](files/engine/SabberStoneCore/src/CardSets/Completion/Adventure/TombsTwists.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/CompletionCards.cs](files/engine/SabberStoneCore/src/CardSets/Completion/CompletionCards.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/PortKit.cs](files/engine/SabberStoneCore/src/CardSets/Completion/PortKit.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/U1Common.cs](files/engine/SabberStoneCore/src/CardSets/Completion/U1Common.cs)
- 新增 · [engine/SabberStoneCore/src/CardSets/Completion/ZephrysHeuristic.cs](files/engine/SabberStoneCore/src/CardSets/Completion/ZephrysHeuristic.cs)
- 修改 · [engine/SabberStoneCore/src/CardSets/Standard/Expert1CardsGen.cs](files/engine/SabberStoneCore/src/CardSets/Standard/Expert1CardsGen.cs)
- 修改 · [engine/SabberStoneCore/src/Enchants/AuraEffects.cs](files/engine/SabberStoneCore/src/Enchants/AuraEffects.cs)
- 修改 · [engine/SabberStoneCore/src/Enchants/Effect.cs](files/engine/SabberStoneCore/src/Enchants/Effect.cs)
- 修改 · [engine/SabberStoneCore/src/Loader/CardContainer.cs](files/engine/SabberStoneCore/src/Loader/CardContainer.cs)
- 修改 · [engine/SabberStoneCore/src/Model/Cards.cs](files/engine/SabberStoneCore/src/Model/Cards.cs)
- 修改 · [engine/SabberStoneCore/src/Model/Entities/EntityData.cs](files/engine/SabberStoneCore/src/Model/Entities/EntityData.cs)
- 修改 · [engine/SabberStoneCore/src/Model/Entities/HeroPower.cs](files/engine/SabberStoneCore/src/Model/Entities/HeroPower.cs)
- 修改 · [engine/SabberStoneCore/src/Model/Game.cs](files/engine/SabberStoneCore/src/Model/Game.cs)
- 修改 · [engine/SabberStoneCore/src/Model/Zones/DeckZone.cs](files/engine/SabberStoneCore/src/Model/Zones/DeckZone.cs)
- 修改 · [engine/SabberStoneCore/src/Tasks/SimpleTasks/ReplaceHeroPower.cs](files/engine/SabberStoneCore/src/Tasks/SimpleTasks/ReplaceHeroPower.cs)

</details>

<details>
<summary>客户端插件（14 个文件）</summary>

- 修改 · [plugin/ClientBridge.cs](files/plugin/ClientBridge.cs)
- 修改 · [plugin/NativeMatch.cs](files/plugin/NativeMatch.cs)
- 修改 · [plugin/NativeModesMenu.cs](files/plugin/NativeModesMenu.cs)
- 修改 · [plugin/NativeRunModes.cs](files/plugin/NativeRunModes.cs)
- 修改 · [plugin/NativeUIProbe.cs](files/plugin/NativeUIProbe.cs)
- 修改 · [plugin/Npc/DeathValueData.cs](files/plugin/Npc/DeathValueData.cs)
- 修改 · [plugin/Npc/DebugScenario.cs](files/plugin/Npc/DebugScenario.cs)
- 修改 · [plugin/Npc/EncounterSpec.cs](files/plugin/Npc/EncounterSpec.cs)
- 修改 · [plugin/Npc/TriggerValueData.cs](files/plugin/Npc/TriggerValueData.cs)
- 新增 · [plugin/adventure/AdventureEncounter.cs](files/plugin/adventure/AdventureEncounter.cs)
- 新增 · [plugin/adventure/AdventureMissionRules.cs](files/plugin/adventure/AdventureMissionRules.cs)
- 新增 · [plugin/adventure/AdventureSaveFile.cs](files/plugin/adventure/AdventureSaveFile.cs)
- 新增 · [plugin/adventure/NativeAdventure.cs](files/plugin/adventure/NativeAdventure.cs)
- 修改 · [plugin/client-bindings.txt](files/plugin/client-bindings.txt)

</details>

<details>
<summary>测试（46 个文件）</summary>

- 新增 · [tests/adventure/AdventureTests.csproj](files/tests/adventure/AdventureTests.csproj)
- 新增 · [tests/adventure/HeistHeroicRunTests.cs](files/tests/adventure/HeistHeroicRunTests.cs)
- 新增 · [tests/adventure/Program.cs](files/tests/adventure/Program.cs)
- 新增 · [tests/adventure/RunServiceTests.cs](files/tests/adventure/RunServiceTests.cs)
- 新增 · [tests/adventure/TombsRunTests.cs](files/tests/adventure/TombsRunTests.cs)
- 修改 · [tests/ai-golden/DoomedMinionTests.cs](files/tests/ai-golden/DoomedMinionTests.cs)
- 新增 · [tests/card-lab/card_lab.py](files/tests/card-lab/card_lab.py)
- 新增 · [tests/card-lab/live-cases.json](files/tests/card-lab/live-cases.json)
- 新增 · [tests/card-lab/live_cases.py](files/tests/card-lab/live_cases.py)
- 新增 · [tests/card-lab/package_source.py](files/tests/card-lab/package_source.py)
- 新增 · [tests/completion/Adventure/HeistBossTestsA.cs](files/tests/completion/Adventure/HeistBossTestsA.cs)
- 新增 · [tests/completion/Adventure/HeistBossTestsB.cs](files/tests/completion/Adventure/HeistBossTestsB.cs)
- 新增 · [tests/completion/Adventure/HeistBossTestsC.cs](files/tests/completion/Adventure/HeistBossTestsC.cs)
- 新增 · [tests/completion/Adventure/HeistDeckTests.cs](files/tests/completion/Adventure/HeistDeckTests.cs)
- 新增 · [tests/completion/Adventure/HeistGeneratedCardTests.cs](files/tests/completion/Adventure/HeistGeneratedCardTests.cs)
- 新增 · [tests/completion/Adventure/HeistHeroPowerTests.cs](files/tests/completion/Adventure/HeistHeroPowerTests.cs)
- 新增 · [tests/completion/Adventure/HeistHeroicBossTests.cs](files/tests/completion/Adventure/HeistHeroicBossTests.cs)
- 新增 · [tests/completion/Adventure/HeistTavernTests.cs](files/tests/completion/Adventure/HeistTavernTests.cs)
- 新增 · [tests/completion/Adventure/HeistTestKit.cs](files/tests/completion/Adventure/HeistTestKit.cs)
- 新增 · [tests/completion/Adventure/HeistTreasureTests.cs](files/tests/completion/Adventure/HeistTreasureTests.cs)
- 新增 · [tests/completion/Adventure/HeistTreasureTestsB.cs](files/tests/completion/Adventure/HeistTreasureTestsB.cs)
- 新增 · [tests/completion/Adventure/TombsBossTestsA.cs](files/tests/completion/Adventure/TombsBossTestsA.cs)
- 新增 · [tests/completion/Adventure/TombsBossTestsB.cs](files/tests/completion/Adventure/TombsBossTestsB.cs)
- 新增 · [tests/completion/Adventure/TombsBossTestsC.cs](files/tests/completion/Adventure/TombsBossTestsC.cs)
- 新增 · [tests/completion/Adventure/TombsHeroTests.cs](files/tests/completion/Adventure/TombsHeroTests.cs)
- 新增 · [tests/completion/Adventure/TombsPlagueLordTests.cs](files/tests/completion/Adventure/TombsPlagueLordTests.cs)
- 新增 · [tests/completion/Adventure/TombsTavernTests.cs](files/tests/completion/Adventure/TombsTavernTests.cs)
- 新增 · [tests/completion/Adventure/TombsTestKit.cs](files/tests/completion/Adventure/TombsTestKit.cs)
- 新增 · [tests/completion/Adventure/TombsTreasureTests.cs](files/tests/completion/Adventure/TombsTreasureTests.cs)
- 新增 · [tests/completion/CardLabScenarios.cs](files/tests/completion/CardLabScenarios.cs)
- 新增 · [tests/completion/CompletionTests.csproj](files/tests/completion/CompletionTests.csproj)
- 新增 · [tests/completion/Harness.cs](files/tests/completion/Harness.cs)
- 新增 · [tests/completion/Program.cs](files/tests/completion/Program.cs)
- 修改 · [tests/engine-proof/ReprintIdentitySourceCheck.cs](files/tests/engine-proof/ReprintIdentitySourceCheck.cs)
- 新增 · [tests/native-bindings-logic/AdventureMissionRulesTests.cs](files/tests/native-bindings-logic/AdventureMissionRulesTests.cs)
- 新增 · [tests/native-bindings-logic/AdventureSaveFileTests.cs](files/tests/native-bindings-logic/AdventureSaveFileTests.cs)
- 修改 · [tests/native-bindings-logic/NativeBindingsLogicTests.csproj](files/tests/native-bindings-logic/NativeBindingsLogicTests.csproj)
- 修改 · [tests/native-bindings-logic/Program.cs](files/tests/native-bindings-logic/Program.cs)
- 新增 · [tests/native-match/CardLabAdmission.cs](files/tests/native-match/CardLabAdmission.cs)
- 修改 · [tests/native-match/DebugScenarioTests.cs](files/tests/native-match/DebugScenarioTests.cs)
- 新增 · [tests/native-match/HeistChapterAdmission.cs](files/tests/native-match/HeistChapterAdmission.cs)
- 修改 · [tests/native-match/NativeMatchTests.csproj](files/tests/native-match/NativeMatchTests.csproj)
- 修改 · [tests/native-match/Program.cs](files/tests/native-match/Program.cs)
- 新增 · [tests/native-match/TombsChapterAdmission.cs](files/tests/native-match/TombsChapterAdmission.cs)
- 新增 · [tests/native-match/TombsPlagueLordAdmission.cs](files/tests/native-match/TombsPlagueLordAdmission.cs)
- 修改 · [tests/run.py](files/tests/run.py)

</details>

<details>
<summary>项目文件（2 个文件）</summary>

- 修改 · [.gitignore](files/.gitignore)
- 修改 · [NOTICE](files/NOTICE)

</details>

许可证与归属说明见 [LICENSE](LICENSE)、[附加许可](LICENSE-ADDITIONAL-PERMISSION.md)、[第三方许可](LICENSES/) 和 [NOTICE](files/NOTICE)。
