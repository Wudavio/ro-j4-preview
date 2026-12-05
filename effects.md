> **非官方粉絲創作**，與 Gravity 無任何關係。Ragnarok Online 的角色、圖示與其他素材，版權屬 Gravity Co., Ltd. 及原作者所有。

# 四轉技能特效對照大集合（手繪版 × RO 原始特效）

16 職業、48 招。RO 原始特效：完整 43 招、缺部分檔案 0 招、沒有 5 招。設計內容見[四轉職業設計](./)。

## 怎麼看這兩欄

| 欄位 | 做法 |
|---|---|
| 手繪版 | 訓練場實際施放錄製（`j4fx/` 模組，目前採用版） |
| RO 原始特效 | 客戶端 `.str` 檔經 `tools/strgif` **離線合成**成 APNG（全彩）到訓練場背景上，不是遊戲內實錄 |

原始特效的限制：

- 檔名對照取自 [roBrowserLegacy](https://github.com/MrAntares/roBrowserLegacy)，檔案取自 [ragassets](https://github.com/adsonpleal/ragassets) 公開站（拉丁美洲版客戶端）。版權屬 Gravity。
- **播放速度放慢為原本的 1/3**（官方特效多半不到 1 秒），要比較長度請自行換算。
- **背景壓暗到一半亮度**，淡色特效才看得清楚；十字聖雨的雨滴依 Lv10 密度隨機落點呈現 2 秒。蜃氣用地面分身的起手、持續、收尾三段合成。
- 擺放位置是簡化的：施法特效放在角色、主特效放在目標點、命中特效放在木樁；多段或多屬性的招依序每 0.4 秒播一段。未與官方客戶端比對。
- 只合成 `.str`；對照表裡的 sprite、3D、程序生成類特效沒有畫。沒有音效。
- 合成器只用龍息爆發和遊戲內實錄比對過。

## 1. 盧恩騎士 → 龍騎士 Dragon Knight（主色：暗金＋熔岩紅）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![6001](j4-assets/skill6001.png)<br>**龍息爆發 Dragonic Breath**<br>ID 6001 | <img src="j4-gif/dragon_knight_1_v4.gif" alt="龍息爆發 Dragonic Breath 手繪版" width="320"> | <img src="j4-gif/official/dragon_knight_1.png" alt="龍息爆發 Dragonic Breath 原始特效" width="320"> |
| ![5208](j4-assets/skill5208.png)<br>**斬裂狂潮 Hack and Slasher**<br>ID 5208 | <img src="j4-gif/dragon_knight_2_v2.gif" alt="斬裂狂潮 Hack and Slasher 手繪版" width="320"> | <img src="j4-gif/official/dragon_knight_2.png" alt="斬裂狂潮 Hack and Slasher 原始特效" width="320"> |
| ![5201](j4-assets/skill5201.png)<br>**魔龍僕武 Servant Weapon**<br>ID 5201 | <img src="j4-gif/dragon_knight_3_v2.gif" alt="魔龍僕武 Servant Weapon 手繪版" width="320"> | <img src="j4-gif/official/dragon_knight_3.png" alt="魔龍僕武 Servant Weapon 原始特效" width="320"> |

## 2. 皇家衛士 → 帝國聖衛軍 Imperial Guard（主色：白金＋天藍）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5263](j4-assets/skill5263.png)<br>**大審判 Grand Judgement**<br>ID 5263 | <img src="j4-gif/imperial_guard_1_v2.gif" alt="大審判 Grand Judgement 手繪版" width="320"> | <img src="j4-gif/official/imperial_guard_1.png" alt="大審判 Grand Judgement 原始特效" width="320"> |
| ![5265](j4-assets/skill5265.png)<br>**盾擊射 Shield Shooting**<br>ID 5265 | <img src="j4-gif/imperial_guard_2_v2.gif" alt="盾擊射 Shield Shooting 手繪版" width="320"> | <img src="j4-gif/official/imperial_guard_2.png" alt="盾擊射 Shield Shooting 原始特效" width="320"> |
| ![5267](j4-assets/skill5267.png)<br>**十字聖雨 Cross Rain**<br>ID 5267 | <img src="j4-gif/imperial_guard_3_v2.gif" alt="十字聖雨 Cross Rain 手繪版" width="320"> | <img src="j4-gif/official/imperial_guard_3.png" alt="十字聖雨 Cross Rain 原始特效" width="320"> |

## 3. 咒術士 → 禁咒魔導士 Arch Mage（主色：紫晶＋星金）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5230](j4-assets/skill5230.png)<br>**星辰打擊 Astral Strike**<br>ID 5230 | <img src="j4-gif/arch_mage_1_v2.gif" alt="星辰打擊 Astral Strike 手繪版" width="320"> | <img src="j4-gif/official/arch_mage_1.png" alt="星辰打擊 Astral Strike 原始特效" width="320"> |
| ![5235](j4-assets/skill5235.png) ![5237](j4-assets/skill5237.png)<br>**赤焰箭／凍結斬 Crimson Arrow／Frozen Slash**<br>ID 5235、5237 | <img src="j4-gif/arch_mage_2_v2.gif" alt="赤焰箭／凍結斬 Crimson Arrow／Frozen Slash 手繪版" width="320"> | <img src="j4-gif/official/arch_mage_2.png" alt="赤焰箭／凍結斬 Crimson Arrow／Frozen Slash 原始特效" width="320"> |
| ![5215](j4-assets/skill5215.png)<br>**毀滅颶風 Destructive Hurricane**<br>ID 5215 | <img src="j4-gif/arch_mage_3_v2.gif" alt="毀滅颶風 Destructive Hurricane 手繪版" width="320"> | <img src="j4-gif/official/arch_mage_3.png" alt="毀滅颶風 Destructive Hurricane 原始特效" width="320"> |

## 4. 妖術師 → 元素支配者 Elemental Master（主色：四元素漸層＋白）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5380](j4-assets/skill5380.png)<br>**元素粉碎 Elemental Buster**<br>ID 5380 | <img src="j4-gif/elemental_master_1_v2.gif" alt="元素粉碎 Elemental Buster 手繪版" width="320"> | <img src="j4-gif/official/elemental_master_1.png" alt="元素粉碎 Elemental Buster 原始特效" width="320"> |
| ![5369](j4-assets/skill5369.png) ![5370](j4-assets/skill5370.png)<br>**鑽石風暴／雷電大地 Diamond Storm／Lightning Land**<br>ID 5369、5370 | <img src="j4-gif/elemental_master_2_v2.gif" alt="鑽石風暴／雷電大地 Diamond Storm／Lightning Land 手繪版" width="320"> | <img src="j4-gif/official/elemental_master_2.png" alt="鑽石風暴／雷電大地 Diamond Storm／Lightning Land 原始特效" width="320"> |
| ![5371](j4-assets/skill5371.png)<br>**劇毒沼澤 Venom Swamp**<br>ID 5371 | <img src="j4-gif/elemental_master_3_v2.gif" alt="劇毒沼澤 Venom Swamp 手繪版" width="320"> | <img src="j4-gif/official/elemental_master_3.png" alt="劇毒沼澤 Venom Swamp 原始特效" width="320"> |

## 5. 遊俠 → 風鷹狩獵者 Windhawk（主色：翡翠綠＋銀白）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5330](j4-assets/skill5330.png)<br>**疾風暴 Gale Storm**<br>ID 5330 | <img src="j4-gif/windhawk_1_v2.gif" alt="疾風暴 Gale Storm 手繪版" width="320"> | <img src="j4-gif/official/windhawk_1.png" alt="疾風暴 Gale Storm 原始特效" width="320"> |
| ![5329](j4-assets/skill5329.png)<br>**獵鷹迴旋 Hawk Boomerang**<br>ID 5329 | <img src="j4-gif/windhawk_2_v2.gif" alt="獵鷹迴旋 Hawk Boomerang 手繪版" width="320"> | 無<br>官方沒有動畫，只有音效（[roBrowserLegacy 的紀錄](https://github.com/MrAntares/roBrowserLegacy/pull/1449)） |
| **野性步伐 Wild Walk**<br>ID 6520 | <img src="j4-gif/windhawk_3_v2.gif" alt="野性步伐 Wild Walk 手繪版" width="320"> | 無<br>美術只在 iRO 2026-02 客戶端，公開素材站沒有（[說明](https://github.com/MrAntares/roBrowserLegacy/pull/1465)） |

## 6. 宮廷樂師 → 天籟頌者 Troubadour／Trouvere（主色：玫瑰金＋夜藍）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5356](j4-assets/skill5356.png)<br>**金屬狂怒 Metallic Fury**<br>ID 5356 | <img src="j4-gif/troubadour_1_v2.gif" alt="金屬狂怒 Metallic Fury 手繪版" width="320"> | <img src="j4-gif/official/troubadour_1.png" alt="金屬狂怒 Metallic Fury 原始特效" width="320"> |
| ![5355](j4-assets/skill5355.png)<br>**節奏射擊 Rhythm Shooting**<br>ID 5355 | <img src="j4-gif/troubadour_2_v2.gif" alt="節奏射擊 Rhythm Shooting 手繪版" width="320"> | <img src="j4-gif/official/troubadour_2.png" alt="節奏射擊 Rhythm Shooting 原始特效" width="320"> |
| ![5353](j4-assets/skill5353.png)<br>**玫瑰綻放 Rose Blossom**<br>ID 5353 | <img src="j4-gif/troubadour_3_v2.gif" alt="玫瑰綻放 Rose Blossom 手繪版" width="320"> | <img src="j4-gif/official/troubadour_3.png" alt="玫瑰綻放 Rose Blossom 原始特效" width="320"> |

## 7. 大主教 → 樞機主教 Cardinal（主色：聖白＋琥珀）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5273](j4-assets/skill5273.png)<br>**神裁 Arbitrium**<br>ID 5273 | <img src="j4-gif/cardinal_1_v2.gif" alt="神裁 Arbitrium 手繪版" width="320"> | <img src="j4-gif/official/cardinal_1.png" alt="神裁 Arbitrium 原始特效" width="320"> |
| **聖花 Divinus Flos**<br>ID 6518 | <img src="j4-gif/cardinal_2_v2.gif" alt="聖花 Divinus Flos 手繪版" width="320"> | 無<br>美術只在 iRO 2026-02 客戶端，公開素材站沒有；[這個 PR 有實機截圖](https://github.com/MrAntares/roBrowserLegacy/pull/1445) |
| ![5279](j4-assets/skill5279.png)<br>**聖靈風暴 Pneumaticus Procella**<br>ID 5279 | <img src="j4-gif/cardinal_3_v2.gif" alt="聖靈風暴 Pneumaticus Procella 手繪版" width="320"> | <img src="j4-gif/official/cardinal_3.png" alt="聖靈風暴 Pneumaticus Procella 原始特效" width="320"> |

## 8. 修羅 → 聖裁者 Inquisitor（主色：烈焰橘＋經文金）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5251](j4-assets/skill5251.png)<br>**第三懲戒 Third Punish**<br>ID 5251 | <img src="j4-gif/inquisitor_1_v2.gif" alt="第三懲戒 Third Punish 手繪版" width="320"> | <img src="j4-gif/official/inquisitor_1.png" alt="第三懲戒 Third Punish 原始特效" width="320"> |
| ![5245](j4-assets/skill5245.png) ![5250](j4-assets/skill5250.png)<br>**第一烙印→第二審判 First Brand→Second Judgement**<br>ID 5245、5250 | <img src="j4-gif/inquisitor_2_v2.gif" alt="第一烙印→第二審判 First Brand→Second Judgement 手繪版" width="320"> | <img src="j4-gif/official/inquisitor_2.png" alt="第一烙印→第二審判 First Brand→Second Judgement 原始特效" width="320"> |
| ![5244](j4-assets/skill5244.png)<br>**爆氣衝擊 Explosion Blaster**<br>ID 5244 | <img src="j4-gif/inquisitor_3_v2.gif" alt="爆氣衝擊 Explosion Blaster 手繪版" width="320"> | <img src="j4-gif/official/inquisitor_3.png" alt="爆氣衝擊 Explosion Blaster 原始特效" width="320"> |

## 9. 十字斬首者 → 十字影武 Shadow Cross（主色：血紅＋墨黑）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5289](j4-assets/skill5289.png)<br>**永恆斬 Eternal Slash**<br>ID 5289 | <img src="j4-gif/shadow_cross_1_v2.gif" alt="永恆斬 Eternal Slash 手繪版" width="320"> | <img src="j4-gif/official/shadow_cross_1.png" alt="永恆斬 Eternal Slash 原始特效" width="320"> |
| ![5287](j4-assets/skill5287.png)<br>**野性衝擊 Savage Impact**<br>ID 5287 | <img src="j4-gif/shadow_cross_2_v2.gif" alt="野性衝擊 Savage Impact 手繪版" width="320"> | <img src="j4-gif/official/shadow_cross_2.png" alt="野性衝擊 Savage Impact 原始特效" width="320"> |
| ![5291](j4-assets/skill5291.png)<br>**影刺 Shadow Stab**<br>ID 5291 | <img src="j4-gif/shadow_cross_3_v2.gif" alt="影刺 Shadow Stab 手繪版" width="320"> | <img src="j4-gif/official/shadow_cross_3.png" alt="影刺 Shadow Stab 原始特效" width="320"> |

## 10. 魅影追蹤者 → 深淵追跡者 Abyss Chaser（主色：深紫＋鬼火綠）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5321](j4-assets/skill5321.png)<br>**深淵方陣 Abyss Square**<br>ID 5321 | <img src="j4-gif/abyss_chaser_1_v2.gif" alt="深淵方陣 Abyss Square 手繪版" width="320"> | <img src="j4-gif/official/abyss_chaser_1.png" alt="深淵方陣 Abyss Square 原始特效" width="320"> |
| ![5314](j4-assets/skill5314.png)<br>**深淵匕首 Abyss Dagger**<br>ID 5314 | <img src="j4-gif/abyss_chaser_2_v2.gif" alt="深淵匕首 Abyss Dagger 手繪版" width="320"> | <img src="j4-gif/official/abyss_chaser_2.png" alt="深淵匕首 Abyss Dagger 原始特效" width="320"> |
| ![5315](j4-assets/skill5315.png)<br>**厄運突擊 Unlucky Rush**<br>ID 5315 | <img src="j4-gif/abyss_chaser_3_v2.gif" alt="厄運突擊 Unlucky Rush 手繪版" width="320"> | <img src="j4-gif/official/abyss_chaser_3.png" alt="厄運突擊 Unlucky Rush 原始特效" width="320"> |

## 11. 機械工匠 → 機甲神匠 Meister（主色：鋼藍＋熾白電光）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| **能量砲擊 Energy Cannonade**<br>ID 6508 | <img src="j4-gif/meister_1_v2.gif" alt="能量砲擊 Energy Cannonade 手繪版" width="320"> | 無<br>美術只在 iRO 2026-02 客戶端，公開素材站沒有（[說明](https://github.com/MrAntares/roBrowserLegacy/pull/1465)） |
| ![5295](j4-assets/skill5295.png) ![5296](j4-assets/skill5296.png)<br>**斧踏震→衝擊地震 Axe Stomp→Rush Quake**<br>ID 5295、5296 | <img src="j4-gif/meister_2_v2.gif" alt="斧踏震→衝擊地震 Axe Stomp→Rush Quake 手繪版" width="320"> | <img src="j4-gif/official/meister_2.png" alt="斧踏震→衝擊地震 Axe Stomp→Rush Quake 原始特效" width="320"> |
| ![5298](j4-assets/skill5298.png)<br>**攻擊機械 Attack Machine**<br>ID 5298 | <img src="j4-gif/meister_3_v2.gif" alt="攻擊機械 Attack Machine 手繪版" width="320"> | <img src="j4-gif/official/meister_3.png" alt="攻擊機械 Attack Machine 原始特效" width="320"> |

## 12. 基因學者 → 生命締造者 Biolo（主色：毒綠＋琥珀黃）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![6006](j4-assets/skill6006.png)<br>**狂亂荊棘 Mayhemic Thorns**<br>ID 6006 | <img src="j4-gif/biolo_1_v2.gif" alt="狂亂荊棘 Mayhemic Thorns 手繪版" width="320"> | <img src="j4-gif/official/biolo_1.png" alt="狂亂荊棘 Mayhemic Thorns 原始特效" width="320"> |
| ![5340](j4-assets/skill5340.png) ![5341](j4-assets/skill5341.png) ![5342](j4-assets/skill5342.png) ![5343](j4-assets/skill5343.png)<br>**酸化區域 Acidified Zone**<br>ID 5340、5341、5342、5343 | <img src="j4-gif/biolo_2_v2.gif" alt="酸化區域 Acidified Zone 手繪版" width="320"> | <img src="j4-gif/official/biolo_2.png" alt="酸化區域 Acidified Zone 原始特效" width="320"> |
| ![6005](j4-assets/skill6005.png)<br>**爆裂粉塵 Explosive Powder**<br>ID 6005 | <img src="j4-gif/biolo_3_v2.gif" alt="爆裂粉塵 Explosive Powder 手繪版" width="320"> | <img src="j4-gif/official/biolo_3.png" alt="爆裂粉塵 Explosive Powder 原始特效" width="320"> |

## 13. 拳皇 → 天帝 Sky Emperor（主色：日金＋月銀）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5474](j4-assets/skill5474.png)<br>**全天之星 All in the Sky**<br>ID 5474 | <img src="j4-gif/sky_emperor_1_v2.gif" alt="全天之星 All in the Sky 手繪版" width="320"> | <img src="j4-gif/official/sky_emperor_1.png" alt="全天之星 All in the Sky 原始特效" width="320"> |
| ![5465](j4-assets/skill5465.png) ![5468](j4-assets/skill5468.png)<br>**旭日／明月踢 Rising Sun／Rising Moon**<br>ID 5465、5468 | <img src="j4-gif/sky_emperor_2_v2.gif" alt="旭日／明月踢 Rising Sun／Rising Moon 手繪版" width="320"> | <img src="j4-gif/official/sky_emperor_2.png" alt="旭日／明月踢 Rising Sun／Rising Moon 原始特效" width="320"> |
| **星光踢 Star Light Kick**<br>ID 5504 | <img src="j4-gif/sky_emperor_3_v2.gif" alt="星光踢 Star Light Kick 手繪版" width="320"> | 無<br>美術只在 iRO 2026-02 客戶端，公開素材站沒有；[這個 PR 有實機截圖](https://github.com/MrAntares/roBrowserLegacy/pull/1457) |

## 14. 獵靈士 → 魂靈師 Soul Ascetic（主色：符紙黃＋幽青）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5430](j4-assets/skill5430.png)<br>**四方神符 Talisman of Four Bearing God**<br>ID 5430 | <img src="j4-gif/soul_ascetic_1_v2.gif" alt="四方神符 Talisman of Four Bearing God 手繪版" width="320"> | <img src="j4-gif/official/soul_ascetic_1.png" alt="四方神符 Talisman of Four Bearing God 原始特效" width="320"> |
| ![5426](j4-assets/skill5426.png) ![5427](j4-assets/skill5427.png) ![5428](j4-assets/skill5428.png) ![5429](j4-assets/skill5429.png)<br>**四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise**<br>ID 5426、5427、5428、5429 | <img src="j4-gif/soul_ascetic_2_v2.gif" alt="四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise 手繪版" width="320"> | <img src="j4-gif/official/soul_ascetic_2.png" alt="四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise 原始特效" width="320"> |
| ![5431](j4-assets/skill5431.png)<br>**五行陣 Circle of Directions and Elementals**<br>ID 5431 | <img src="j4-gif/soul_ascetic_3_v2.gif" alt="五行陣 Circle of Directions and Elementals 手繪版" width="320"> | <img src="j4-gif/official/soul_ascetic_3.png" alt="五行陣 Circle of Directions and Elementals 原始特效" width="320"> |

## 15. 影狼／朧 → 蜃氣樓 Shinkiro／不知火 Shiranui（主色：緋紅＋霧紫）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5494](j4-assets/skill5494.png)<br>**夢魘 Kunai — Nightmare**<br>ID 5494 | <img src="j4-gif/shinkiro_1_v2.gif" alt="夢魘 Kunai — Nightmare 手繪版" width="320"> | <img src="j4-gif/official/shinkiro_1.png" alt="夢魘 Kunai — Nightmare 原始特效" width="320"> |
| ![5487](j4-assets/skill5487.png)<br>**苦無折射 Kunai — Refraction**<br>ID 5487 | <img src="j4-gif/shinkiro_2_v2.gif" alt="苦無折射 Kunai — Refraction 手繪版" width="320"> | <img src="j4-gif/official/shinkiro_2.png" alt="苦無折射 Kunai — Refraction 原始特效" width="320"> |
| ![5479](j4-assets/skill5479.png)<br>**蜃氣 Mirage**<br>ID 5479 | <img src="j4-gif/shinkiro_3_v2.gif" alt="蜃氣 Mirage 手繪版" width="320"> | <img src="j4-gif/official/shinkiro_3.png" alt="蜃氣 Mirage 原始特效" width="320"> |

## 16. 反叛者 → 夜行者 Night Watch（主色：硝煙灰＋霓虹紅）

| 技能 | 手繪版 | RO 原始特效 |
|---|:-:|:-:|
| ![5406](j4-assets/skill5406.png)<br>**唯一一發 Only One Bullet**<br>ID 5406 | <img src="j4-gif/night_watch_1_v2.gif" alt="唯一一發 Only One Bullet 手繪版" width="320"> | <img src="j4-gif/official/night_watch_1.png" alt="唯一一發 Only One Bullet 原始特效" width="320"> |
| ![5407](j4-assets/skill5407.png)<br>**螺旋射擊 Spiral Shooting**<br>ID 5407 | <img src="j4-gif/night_watch_2_v2.gif" alt="螺旋射擊 Spiral Shooting 手繪版" width="320"> | <img src="j4-gif/official/night_watch_2.png" alt="螺旋射擊 Spiral Shooting 原始特效" width="320"> |
| ![5412](j4-assets/skill5412.png)<br>**手榴彈齊落 Grenades Dropping**<br>ID 5412 | <img src="j4-gif/night_watch_3_v2.gif" alt="手榴彈齊落 Grenades Dropping 手繪版" width="320"> | <img src="j4-gif/official/night_watch_3.png" alt="手榴彈齊落 Grenades Dropping 原始特效" width="320"> |
