> **非官方粉絲創作**，與 Gravity 無任何關係。Ragnarok Online 的角色、圖示與其他素材，版權屬 Gravity Co., Ltd. 及原作者所有。

**➡ [四轉技能特效對照大集合（手繪版 × RO 原始特效 × RO 魔改版）](effects.html)**

# 四轉職業設計（草案 v3，2026-12-05）

> 狀態：**設計審核中，尚未實作**。外觀與圖示已找到來源並下載樣圖（見「十五、素材」），是否正式採用待決定。
> 依據：rAthena `db/re/skill_tree.yml`、`skill_db.yml`、`job_stats.yml`、`job_exp.yml`（2026-12-05 master）。中文為**暫定譯名**。
>
> **v2 → v3 變更**
> 1. 轉職條件改為 **Base 90＋三轉 Job 70**。
> 2. 四轉 Job Lv 上限由 50 改為 **60**：v2 的 50 是憑記憶採用官方四轉初版上限，**不是 rAthena 資料**；rAthena 現行 `job_exp.yml` 四轉 `MaxJobLevel` 為 60（三轉 70、二轉 50）。
> 3. 新增 **第二神祇欄**：副本內角色等級 50 後，可額外選一個四轉技能的神祇。
> 4. **AP 重新設計**：擊殺任何怪物都會累積。
> 5. 每個職業的 **3 招都有自己的神祇**（共 48 位）。
> 6. 特效規則加嚴：**不得使用任何共用技能特效模組**，每招三段式華麗特效。

## 一、與官方 RO、原版 Survivors、HANS 的關係

| 項目 | 官方 RO（rAthena） | 原版 Survivors／HANS | 本設計 |
|---|---|---|---|
| 轉職條件 | Base 200＋三轉 Job 70 | HANS 三轉：Base 70＋二轉 Job 50＋打倒巴風特 | **Base 90＋三轉 Job 70** |
| Job Lv 上限 | 二轉 50、三轉 70、四轉 60 | 原版二轉 50、預留三轉 70 | **四轉 60** |
| 技能 | 每轉 10～20 招，有前置 | 天賦樹／HANS 三轉 6 招 | **3 招，各有神祇；前置暫不啟用（保留設計說明）** |
| 資源 | AP | 無 | **AP（全職業共用，擊殺累積）** |
| 素質 | POW／STA／WIS／SPL／CON／CRT | 無 | **6 項特性素質** |
| 技能欄 | — | 4／5／6 | **7** |
| Base 上限 | 275 | 99 | **不提高（99）** |

## 二、共通規則

| 項目 | 設計 |
|---|---|
| 轉職 | 廣場「四轉導師」，Base Lv 90＋三轉 Job Lv 70；四轉 Job Lv 1→60 另外練 |
| 保留 | 一～三轉技能、天賦、神祇全部保留 |
| 技能欄 | +1 格（共 7 格） |
| HP／強度 | HP ×1.3；rank 4 沿用二轉強度曲線 |
| 數值基準 | 四轉本體傷害 ≈ 同職業三轉最強單招 1.2～1.4 倍；神祇 Lv8 約本體 2～3 倍、衍生傷害不超過主傷害 |
| 軟上限 | 全部吃現有總增傷、暴傷、ATK/MATK、冷卻 80%（普攻 0.1 秒）軟上限 |

## 三、神祇規則（含第二神祇欄）

- 每個四轉技能都有自己的神祇，三階（Lv1、Lv4、Lv7 解鎖第 1／2／3 階，最高 Lv8），和三轉相同。
- **第一神祇欄**（原本就有）：照舊只能選一～三轉技能的神祇，**不包含四轉技能**。
- **第二神祇欄（四轉專屬）**：副本內**角色等級達到 50**時，四轉角色額外出現一次「選擇四轉神祇」，只能選本場已取得的四轉技能；之後的神祇升級卡會平均分給兩個欄位。
- 四轉技能的神祇只能放在第二神祇欄；兩欄的技能範圍不重疊。
- 「等級 50」指**副本內的角色等級**（升級選卡的那個等級），已確認。

## 四、AP（Activity Point）v3

v2 只有命中累積，小怪清得快的時候反而放不了幾次。v3 改成以擊殺為主：

| 項目 | 設計 |
|---|---|
| 上限 | 200（WIS 每點 +1） |
| 擊殺累積 | **一般怪 +1**、菁英 +5、小王 +20、MVP +50；融合怪依代表的隻數計算 |
| 首領戰補充 | 對首領造成傷害時每秒 +2（避免打王時沒有小怪可殺） |
| 消耗 | 招牌大招 60～80、戰術技 20～40、循環主力 0（只吃冷卻） |
| 施放 | AP 足夠且冷卻好了才施放；AP 不夠時該招等待，不進入冷卻 |
| 滿值 | AP 滿時擊殺不再累積，HUD 的 AP 條發光提示 |
| 開場 | 每場從 0 開始；續玩沿用存檔 |

**節奏試算**（實作後在訓練場驗證）：中後期每秒約擊殺 3～10 隻，招牌大招（AP 60～80、冷卻約 10 秒）大約每 8～25 秒放一次；打王時靠首領戰補充，約每 30 秒一次。

## 五、特性素質（Trait）

| 素質 | 本服效果（加進現有軟上限池） |
|---|---|
| POW | 物理技能傷害 +0.3%／點 |
| SPL | 魔法技能傷害 +0.3%／點 |
| CON | 物理與魔法技能傷害 +0.15%／點 |
| CRT | 暴擊傷害 +0.5%／點、治療量 +0.3%／點 |
| STA | 受到傷害 -0.15%／點、最大 HP +0.5%／點 |
| WIS | 受到魔法傷害 -0.2%／點、AP 上限 +1／點 |

取得方式：①四轉 Job Lv 1～60 依 rAthena `BonusStats` 自動成長（下表為 Job Lv 60 總量）；②每升 1 級給 1 點自由點數（共 60 點），每項上限 60，可花卡普拉點數重置。

| 職業 | POW | STA | WIS | SPL | CON | CRT |
|---|---|---|---|---|---|---|
| 龍騎士 | 10 | 7 | 3 | 5 | 7 | 8 |
| 帝國聖衛軍 | 8 | 11 | 6 | 8 | 4 | 3 |
| 禁咒魔導士 | 0 | 8 | 8 | 14 | 9 | 1 |
| 元素支配者 | 3 | 8 | 8 | 12 | 6 | 3 |
| 風鷹狩獵者 | 10 | 5 | 5 | 4 | 11 | 5 |
| 天籟頌者 | 7 | 7 | 4 | 7 | 11 | 4 |
| 樞機主教 | 8 | 5 | 5 | 10 | 5 | 7 |
| 聖裁者 | 11 | 8 | 6 | 3 | 6 | 6 |
| 十字影武 | 12 | 8 | 4 | 0 | 8 | 8 |
| 深淵追跡者 | 9 | 8 | 4 | 8 | 5 | 6 |
| 機甲神匠 | 10 | 10 | 6 | 0 | 7 | 7 |
| 生命締造者 | 8 | 5 | 4 | 4 | 7 | 12 |
| 天帝 | 12 | 14 | 3 | 0 | 8 | 7 |
| 魂靈師 | 0 | 4 | 8 | 13 | 8 | 3 |
| 蜃氣樓／不知火 | 10 | 10 | 5 | 1 | 6 | 8 |
| 夜行者 | 11 | 6 | 6 | 0 | 11 | 6 |

## 六、技能前置（暫不啟用）

- **目前不啟用前置**：四轉轉職後，3 招全部直接進入升級選卡池。
- 各招表格中的「前置」說明**保留**，作為倖存者版的設計說明，日後要加回前置時直接照用：
  - 前置招式要在本場已取得並強化到第 3 次，四轉招式才會出現在選卡裡。
  - 官方前置不在本服 3 招範圍內時，換成本地對應的三轉招式（括號內為 rAthena 官方前置）。

## 七、特效規則（v3 加嚴）

> 各招下方的 GIF 是在訓練場錄製的**特效預覽**：角色沿用目前的盧恩騎士圖像，特效模組在 `server/internal/clientpatch/j4fx/`（共用繪圖底層為 `_kit.js`；龍騎士的斬裂狂潮與魔龍僕武自帶一份），尚未接進實際技能與傷害判定。龍息爆發的化身已改用四轉龍（job 4280）。

1. **禁止使用 `vfx_core.js` 的 11 種共用特效預設**（魔法陣爆圈、地面法陣、直線光束、交叉斬、殘影衝刺、閃電鏈、處決標記、環繞衛星、光環上升、聖光十字柱、錐形吐息），**連點綴也不行**。
2. 招式的專屬造型在**該職業自己的模組**裡繪製（漸層手繪貼圖＋柔光粒子）。跨職業只共用基本繪圖元件與基本粒子（光點、光環、光條、星芒、晶片、羽毛、RO 火焰序列），不共用任何招式或造型模組。
3. RO 原版 `str_*` 貼圖只可當命中點火花，每招最多 1 種。
4. 每招**三段式**：預兆（蓄力、地面徵兆）→ 爆發（主造型）→ 餘韻（殘留、碎片、光塵），至少 3 層疊加元素。
5. 招牌大招另需：全螢幕閃光或色調、鏡頭震動、專屬配色（每職業一組主色＋輔色，不與其他四轉重複）。
6. 神祇第 3 階要有額外的視覺升級（造型變大、變色或多一段演出）。

---

各職業有兩張表：**角色與素材**（站姿、職業圖示、坐騎）與**技能與特效**（圖示、特效預覽、說明）。說明欄含**定位**／**前置**（暫不啟用，僅為設計說明；括號為官方前置）／**AP**／**機制**／**特效（預兆 → 爆發 → 餘韻）**／神祇三階。技能 ID 取自 rAthena `skill_db.yml`。

## 八、劍士系

### 1. 盧恩騎士 → 龍騎士 Dragon Knight（主色：暗金＋熔岩紅）

#### 角色與素材

| 男 `4252` | 女 `4252` | 職業圖示 | 坐騎 `4280`（男） |
|:-:|:-:|:-:|:-:|
| ![4252 男](j4-assets/job4252_m.png) | ![4252 女](j4-assets/job4252_f.png) | ![icon 4252](j4-assets/icon4252.png) | ![mount 4280](j4-assets/mount4280.png) |

| 騎龍側面 | 騎龍走路 | 騎龍攻擊 |
|:-:|:-:|:-:|
| ![側面](j4-assets/dk4280_side.png) | ![走路](j4-assets/dk4280_walk.gif) | ![攻擊](j4-assets/dk4280_atk.gif) |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![6001](j4-assets/skill6001.png)<br>**龍息爆發 Dragonic Breath**<br>ID 6001<br>招牌大招<br>AP 60，額外消耗至多 60 AP、每 10 點 +10%<br>前置：三轉龍之氣息（官方：龍之氣息 Lv10） | <img src="j4-gif/dragon_knight_1_v4.gif" alt="龍息爆發 Dragonic Breath" width="280"> | **機制**：前方扇形龍炎，對燃燒目標 +25%。<br><br>**特效**：火柱從天落下、腳下展開雙層金色法陣 → RO 原版龍坐騎在身後放大現身，張口噴出扇形龍炎 → 化身碎成餘燼，地面持續延燒。<br><br>**神祇「尼德霍格」**：①傷害 +12%／級；②龍炎留下 3 秒熔岩地帶；③額外消耗的 AP 上限改為 120，滿額時化身放大並轉為金龍。 |
| ![5208](j4-assets/skill5208.png)<br>**斬裂狂潮 Hack and Slasher**<br>ID 5208<br>戰術技<br>AP 30<br>前置：無（官方：雙手劍精通） | <img src="j4-gif/dragon_knight_2_v2.gif" alt="斬裂狂潮 Hack and Slasher" width="280"> | **機制**：長矛連續橫掃 3 次並擊退，第 3 次對首領附加破甲。<br><br>**特效**：龍氣聚向刀身 → 三道帶深紅底、熾金刃緣的烈焰巨弧（第 3 道迴旋一整圈） → 地面呈放射狀裂開並噴出火苗。<br><br>**神祇「法夫納」**：①範圍 +8%／級；②每次橫掃回復 2 AP；③第 3 次橫掃改為 360° 龍尾掃。 |
| ![5201](j4-assets/skill5201.png)<br>**魔龍僕武 Servant Weapon**<br>ID 5201<br>循環主力<br>AP —<br>前置：無 | <img src="j4-gif/dragon_knight_3_v2.gif" alt="魔龍僕武 Servant Weapon" width="280"> | **機制**：3 把龍骨長矛環繞 12 秒，自動刺向最近敵人。<br><br>**特效**：火柱落下召出龍矛 → 龍矛拖著焰尾在雙層火環上環繞，輪流貫刺並炸出火花 → 消失時化焰飛散。<br><br>**神祇「赫拉斯瓦爾格」**：①長矛傷害 +10%／級；②長矛數 +2；③每 5 次刺擊召喚一次龍骨長矛雨。 |

### 2. 皇家衛士 → 帝國聖衛軍 Imperial Guard（主色：白金＋天藍）

#### 角色與素材

| 男 `4258` | 女 `4258` | 職業圖示 | 坐騎 `4281`（男） |
|:-:|:-:|:-:|:-:|
| ![4258 男](j4-assets/job4258_m.png) | ![4258 女](j4-assets/job4258_f.png) | ![icon 4258](j4-assets/icon4258.png) | ![mount 4281](j4-assets/mount4281.png) |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5263](j4-assets/skill5263.png)<br>**大審判 Grand Judgement**<br>ID 5263<br>招牌大招<br>AP 70<br>前置：盾擊射（官方：Overslash、槍劍精通） | <img src="j4-gif/imperial_guard_1_v2.gif" alt="大審判 Grand Judgement" width="280"> | **機制**：前方巨型十字烙印後引爆，威信期間 +30%。<br><br>**特效**：地面浮現帶聖紋的十字輪廓並逐段點亮 → 十字四端立起光盾、中央垂直落下聖槍後同時炸裂 → 十字焦痕持續發光、天藍光羽飄落。<br><br>**神祇「提爾」**：①傷害 +12%／級；②烙印範圍內敵人暈眩 1 秒；③引爆兩次（第二次 50%）。 |
| ![5265](j4-assets/skill5265.png)<br>**盾擊射 Shield Shooting**<br>ID 5265<br>循環主力<br>AP —<br>前置：三轉盾壓 | <img src="j4-gif/imperial_guard_2_v2.gif" alt="盾擊射 Shield Shooting" width="280"> | **機制**：旋轉鳶形盾在 3 名敵人間彈跳回手，破甲目標多彈 1 次。<br><br>**特效**：盾面紋章亮起 → 旋轉鳶形盾拖曳白金殘影彈跳，每次碰撞炸出盾形光紋 → 回手時盾面閃光。<br><br>**神祇「烏勒爾之盾」**：①彈跳 +1／2 級；②每次彈跳回復 1 AP；③同時擲出兩面盾。 |
| ![5267](j4-assets/skill5267.png)<br>**十字聖雨 Cross Rain**<br>ID 5267<br>戰術技<br>AP 30<br>前置：無（官方：盾牌精通） | <img src="j4-gif/imperial_guard_3_v2.gif" alt="十字聖雨 Cross Rain" width="280"> | **機制**：8 秒每秒落下十字聖槍，你受傷 -10%。<br><br>**特效**：天空裂出金色雲隙 → 十字聖槍成排墜落插地、落點綻放光環 → 聖槍逐漸化為光柱消散。<br><br>**神祇「海姆達爾」**：①聖槍數 +1／2 級；②格擋時多落 2 把；③最後一秒落下巨型十字聖槍。 |

## 九、法師系

### 3. 咒術士 → 禁咒魔導士 Arch Mage（主色：紫晶＋星金）

#### 角色與素材

| 男 `4255` | 女 `4255` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4255 男](j4-assets/job4255_m.png) | ![4255 女](j4-assets/job4255_f.png) | ![icon 4255](j4-assets/icon4255.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5230](j4-assets/skill5230.png)<br>**星辰打擊 Astral Strike**<br>ID 5230<br>招牌大招<br>AP 70<br>前置：三轉彗星（官方：彗星 Lv5 等） | <img src="j4-gif/arch_mage_1_v2.gif" alt="星辰打擊 Astral Strike" width="280"> | **機制**：每種元素印記 +25%，四種齊全觸發元素崩解。<br><br>**特效**：頭頂展開紫金星盤並緩慢旋轉 → 一束星光垂直貫穿，四色符文沿光束螺旋 → 崩解時四色光環向外擴散成星塵。<br><br>**神祇「奧丁」**：①傷害 +12%／級；②元素崩解範圍 +40%；③星盤再落下 3 道小型星光。 |
| ![5235](j4-assets/skill5235.png) ![5237](j4-assets/skill5237.png)<br>**赤焰箭／凍結斬 Crimson Arrow／Frozen Slash**<br>ID 5235、5237<br>循環主力<br>AP —<br>前置：無 | <img src="j4-gif/arch_mage_2_v2.gif" alt="赤焰箭／凍結斬 Crimson Arrow／Frozen Slash" width="280"> | **機制**：每次輪替火／水，補上目標缺少的元素印記。<br><br>**特效**：火：手中凝聚火羽 → 拖焰赤紅魔力箭分裂成三支 → 命中點火花綻放；冰：地面結霜 → 竄出新月形冰刃 → 冰刃碎成冰晶。<br><br>**神祇「洛基之火與霜」**：①傷害 +10%／級；②每次施放同時附加兩種印記；③每第 4 次施放火冰同時發動。 |
| ![5215](j4-assets/skill5215.png)<br>**毀滅颶風 Destructive Hurricane**<br>ID 5215<br>戰術技<br>AP 30<br>前置：三轉四元漩渦（官方：龍捲風暴） | <img src="j4-gif/arch_mage_3_v2.gif" alt="毀滅颶風 Destructive Hurricane" width="280"> | **機制**：怪群中心 4 秒颶風吸怪並附加風印記。<br><br>**特效**：地面落葉與符文碎片開始旋轉 → 多層漏斗氣流柱拔起，內部閃爍紫色雷光 → 颶風崩散成向外的螺旋氣流。<br><br>**神祇「維德佛爾尼爾」**：①範圍 +8%／級；②颶風結束時落下一次元素崩解；③颶風隨你移動。 |

### 4. 妖術師 → 元素支配者 Elemental Master（主色：四元素漸層＋白）

#### 角色與素材

| 男 `4261` | 女 `4261` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4261 男](j4-assets/job4261_m.png) | ![4261 女](j4-assets/job4261_f.png) | ![icon 4261](j4-assets/icon4261.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5380](j4-assets/skill5380.png)<br>**元素粉碎 Elemental Buster**<br>ID 5380<br>招牌大招<br>AP 70<br>前置：三轉元素精靈 | <img src="j4-gif/elemental_master_1_v2.gif" alt="元素粉碎 Elemental Buster" width="280"> | **機制**：依精靈元素改變形態，精靈在場時 +40%。<br><br>**特效**：精靈王浮到身後巨大化 → 火：火鳥俯衝／水：冰龍捲／風：雷暴柱／地：岩槍林 → 留下該元素的殘留地形 2 秒。（預覽 GIF 只錄了火型態；水、風、地三型尚未製作）<br><br>**神祇「蘇爾特與尤彌爾」**：①傷害 +12%／級；②精靈輪替時觸發一次 30% 元素粉碎；③兩種元素形態同時發動。 |
| ![5369](j4-assets/skill5369.png) ![5370](j4-assets/skill5370.png)<br>**鑽石風暴／雷電大地 Diamond Storm／Lightning Land**<br>ID 5369、5370<br>循環主力<br>AP —<br>前置：無（官方：魔法書精通） | <img src="j4-gif/elemental_master_2_v2.gif" alt="鑽石風暴／雷電大地 Diamond Storm／Lightning Land" width="280"> | **機制**：依精靈元素在精靈位置展開 3 秒領域。<br><br>**特效**：精靈腳下展開元素徽記 → 鑽石：冰晶菱形雨；雷電：地面電路紋逐格點亮 → 領域收束成一點閃光。<br><br>**神祇「芙蕾雅的晶雷」**：①領域持續 +0.3 秒／級；②領域內敵人受念力陣傷害 +20%；③兩種領域同時展開。 |
| ![5371](j4-assets/skill5371.png)<br>**劇毒沼澤 Venom Swamp**<br>ID 5371<br>戰術技<br>AP 25<br>前置：無（官方：魔法書精通） | <img src="j4-gif/elemental_master_3_v2.gif" alt="劇毒沼澤 Venom Swamp" width="280"> | **機制**：4 秒毒沼緩速並使敵人受念力陣傷害 +20%。<br><br>**特效**：地面滲出墨綠液體 → 沼澤冒出骷髏氣泡、毒藤伸出 → 乾涸後留下龜裂紋路。<br><br>**神祇「赫爾的沼澤」**：①毒傷 +12%／級；②沼澤中死亡的敵人爆出毒霧；③沼澤擴大並跟隨精靈。 |

## 十、弓箭手系

### 5. 遊俠 → 風鷹狩獵者 Windhawk（主色：翡翠綠＋銀白）

#### 角色與素材

| 男 `4257` | 女 `4257` | 職業圖示 | 坐騎 `4278`（男） |
|:-:|:-:|:-:|:-:|
| ![4257 男](j4-assets/job4257_m.png) | ![4257 女](j4-assets/job4257_f.png) | ![icon 4257](j4-assets/icon4257.png) | ![mount 4278](j4-assets/mount4278.png) |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5330](j4-assets/skill5330.png)<br>**疾風暴 Gale Storm**<br>ID 5330<br>招牌大招<br>AP 60<br>前置：三轉瞄準重箭（官方：Crescive Bolt） | <img src="j4-gif/windhawk_1_v2.gif" alt="疾風暴 Gale Storm" width="280"> | **機制**：錐形風壓箭陣，陷阱定身／座狼咬痕目標 ×1.8。<br><br>**特效**：腳下捲起翡翠風環、弓弦拉滿發光 → 數十支箭以螺旋風壓推進，尾端捲出白色風渦 → 命中處留下羽毛形狀的風痕。<br><br>**神祇「烏勒爾」**：①傷害 +12%／級；②每命中一個標記目標返還 2 AP；③箭陣結束時獵鷹群俯衝收尾。 |
| ![5329](j4-assets/skill5329.png)<br>**獵鷹迴旋 Hawk Boomerang**<br>ID 5329<br>循環主力<br>AP —<br>前置：無（官方：獵鷹突擊） | <img src="j4-gif/windhawk_2_v2.gif" alt="獵鷹迴旋 Hawk Boomerang" width="280"> | **機制**：獵鷹往返各打一次，標記目標 3 秒。<br><br>**特效**：獵鷹振翅起飛 → 展翼獵鷹沿弧線飛行，翼尖拖出羽毛殘影 → 回到肩上時灑落銀白羽毛。<br><br>**神祇「赫拉斯瓦爾格之翼」**：①傷害 +10%／級；②獵鷹 +1 隻；③獵鷹回程時俯衝追擊標記目標。 |
| （抓不到圖示）<br>**野性步伐 Wild Walk**<br>ID 6520<br>戰術技<br>AP 20<br>前置：獵鷹迴旋（官方：自然親和、獵鷹突擊） | <img src="j4-gif/windhawk_3_v2.gif" alt="野性步伐 Wild Walk" width="280"> | **機制**：5 秒移速 +30%，沿途留下陷阱。<br><br>**特效**：腳下浮現狼爪與鷹羽交錯的足印 → 每步濺起翡翠風紋 → 結束時足印同時亮起。<br><br>**神祇「斯卡蒂」**：①持續 +0.3 秒／級；②陷阱觸發時獵鷹俯衝；③結束時所有足印同時爆發。 |

### 6. 宮廷樂師 → 天籟頌者 Troubadour／Trouvere（主色：玫瑰金＋夜藍）

#### 角色與素材

| 天籟頌者（男） `4263` | Trouvere（女） `4264` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4263 天籟頌者（男）](j4-assets/job4263_m.png) | ![4264 Trouvere（女）](j4-assets/job4264_f.png) | ![icon 4263](j4-assets/icon4263.png) ![icon 4264](j4-assets/icon4264.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5356](j4-assets/skill5356.png)<br>**金屬狂怒 Metallic Fury**<br>ID 5356<br>招牌大招<br>AP 60<br>前置：三轉金屬聲波（官方：Sound Blend） | <img src="j4-gif/troubadour_1_v2.gif" alt="金屬狂怒 Metallic Fury" width="280"> | **機制**：引爆全部殘響音符，每顆再射一道音刃。<br><br>**特效**：巨大金屬音叉從地面升起、叉齒高速震動 → 鋸齒聲波一圈圈放射，音符依序炸開成音刃 → 空中留下閃爍的五線譜殘影。<br><br>**神祇「布拉基」**：①傷害 +12%／級；②每引爆 5 顆音符返還 5 AP；③音叉第二次敲響。 |
| ![5355](j4-assets/skill5355.png)<br>**節奏射擊 Rhythm Shooting**<br>ID 5355<br>循環主力<br>AP —<br>前置：無 | <img src="j4-gif/troubadour_2_v2.gif" alt="節奏射擊 Rhythm Shooting" width="280"> | **機制**：依節拍連射 4 發，第 4 發生成 1 顆殘響音符。<br><br>**特效**：腳下節拍器光圈跳動 → 每發子彈帶節拍光點，第 4 發爆出五線譜圓環 → 生成的音符緩緩旋轉。<br><br>**神祇「伊登的節拍」**：①傷害 +10%／級；②第 2、4 發都生成音符；③連射改為 8 發。 |
| ![5353](j4-assets/skill5353.png)<br>**玫瑰綻放 Rose Blossom**<br>ID 5353<br>戰術技<br>AP 30<br>前置：節奏射擊（官方：節奏射擊 Lv3） | <img src="j4-gif/troubadour_3_v2.gif" alt="玫瑰綻放 Rose Blossom" width="280"> | **機制**：玫瑰 3 秒後綻放：暈眩 1 秒、受傷 +15%。<br><br>**特效**：帶刺藤蔓纏成圈 → 中央花苞逐瓣綻開、花瓣旋轉飛散 → 地面留下玫瑰花瓣地毯。<br><br>**神祇「芙蕾雅的玫瑰」**：①範圍 +8%／級；②綻放時生成 2 顆音符；③同時綻放三朵。 |

## 十一、服事系

### 7. 大主教 → 樞機主教 Cardinal（主色：聖白＋琥珀）

#### 角色與素材

| 男 `4256` | 女 `4256` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4256 男](j4-assets/job4256_m.png) | ![4256 女](j4-assets/job4256_f.png) | ![icon 4256](j4-assets/icon4256.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5273](j4-assets/skill5273.png)<br>**神裁 Arbitrium**<br>ID 5273<br>招牌大招<br>AP 60<br>前置：三轉謳歌（官方：謳歌 Lv5、Framen） | <img src="j4-gif/cardinal_1_v2.gif" alt="神裁 Arbitrium" width="280"> | **機制**：雙段聖光，第二段對祈禱印記 ×1.6 並擴散。<br><br>**特效**：目標頭頂浮現傾斜的金色天秤 → 兩道光柱依序落下，第二道擴散成光環 → 天秤碎成光羽飄落。<br><br>**神祇「瓦爾基麗」**：①傷害 +12%／級；②額外 1 道光柱；③天秤兩端各落下一道。 |
| （抓不到圖示）<br>**聖花 Divinus Flos**<br>ID 6518<br>循環主力<br>AP —<br>前置：三轉謳歌 | <img src="j4-gif/cardinal_2_v2.gif" alt="聖花 Divinus Flos" width="280"> | **機制**：腳下聖花灼燒敵人並回復，世界樹在場時花瓣 +2。<br><br>**特效**：地面浮現光芽 → 白金蓮花逐層展開、花瓣邊緣燃起聖焰 → 花瓣滴落光點並緩慢消散。<br><br>**神祇「巴德爾」**：①傷害與治療 +10%／級；②溢出治療轉護盾；③蓮花綻放兩次。 |
| ![5279](j4-assets/skill5279.png)<br>**聖靈風暴 Pneumaticus Procella**<br>ID 5279<br>戰術技<br>AP 40<br>前置：神裁（官方：神裁 Lv10） | <img src="j4-gif/cardinal_3_v2.gif" alt="聖靈風暴 Pneumaticus Procella" width="280"> | **機制**：6 秒隊伍受傷 -15%，受擊對攻擊者反射聖光。<br><br>**特效**：腳下升起羽毛旋風 → 半透明羽翼環繞全身，受擊時羽毛飛出 → 結束時羽翼展開一次後消散。<br><br>**神祇「弗麗嘉」**：①減傷 +1%／級；②期間祈禱印記不消失；③結束時對周圍降下一次 50% 神裁。 |

### 8. 修羅 → 聖裁者 Inquisitor（主色：烈焰橘＋經文金）

#### 角色與素材

| 男 `4262` | 女 `4262` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4262 男](j4-assets/job4262_m.png) | ![4262 女](j4-assets/job4262_f.png) | ![icon 4262](j4-assets/icon4262.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5251](j4-assets/skill5251.png)<br>**第三懲戒 Third Punish**<br>ID 5251<br>招牌大招<br>AP 70<br>前置：第一烙印（官方：Second Faith） | <img src="j4-gif/inquisitor_1_v2.gif" alt="第三懲戒 Third Punish" width="280"> | **機制**：消耗 5 顆氣彈；前兩段都命中時 ×1.5。<br><br>**特效**：天空浮現三圈金色經文環 → 巨大金色拳印從天壓下，地面炸出經文裂紋 → 經文字元飄浮後化為火星。<br><br>**神祇「提爾」**：①傷害 +12%／級；②氣彈消耗 -2；③拳印落下兩次。 |
| ![5245](j4-assets/skill5245.png) ![5250](j4-assets/skill5250.png)<br>**第一烙印→第二審判 First Brand→Second Judgement**<br>ID 5245、5250<br>循環主力<br>AP —<br>前置：無 | <img src="j4-gif/inquisitor_2_v2.gif" alt="第一烙印→第二審判 First Brand→Second Judgement" width="280"> | **機制**：兩段連續技：烙印後引爆，每次回復 1 顆氣彈。<br><br>**特效**：掌心火焰凝聚 → 目標身上燃起掌紋烙印，第二段時掌紋碎成金色火星 → 碎片繞目標旋轉後消失。<br><br>**神祇「瓦利」**：①傷害 +10%／級；②引爆時回復 2 顆氣彈；③烙印擴散到附近 2 名敵人。 |
| ![5244](j4-assets/skill5244.png)<br>**爆氣衝擊 Explosion Blaster**<br>ID 5244<br>戰術技<br>AP 30<br>前置：三轉潛龍昇天（官方：Oleum Sanctum） | <img src="j4-gif/inquisitor_3_v2.gif" alt="爆氣衝擊 Explosion Blaster" width="280"> | **機制**：8 秒修羅技能命中附帶小爆炸（15%）並擊退小怪。<br><br>**特效**：全身燃起橘紅氣焰 → 每次命中爆出拳形衝擊波 → 結束時氣焰向上收束成火柱。<br><br>**神祇「維達」**：①爆炸傷害 +10%／級；②期間虎皇拳冷卻 -40%；③結束時自動打出一次 50% 第三懲戒。 |

## 十二、盜賊系

### 9. 十字斬首者 → 十字影武 Shadow Cross（主色：血紅＋墨黑）

#### 角色與素材

| 男 `4254` | 女 `4254` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4254 男](j4-assets/job4254_m.png) | ![4254 女](j4-assets/job4254_f.png) | ![icon 4254](j4-assets/icon4254.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5289](j4-assets/skill5289.png)<br>**永恆斬 Eternal Slash**<br>ID 5289<br>招牌大招<br>AP 60<br>前置：三轉迴旋刀刃（官方：Dancing Knife 等） | <img src="j4-gif/shadow_cross_1_v2.gif" alt="永恆斬 Eternal Slash" width="280"> | **機制**：每層迴旋計數多一刀（最多 10），最後一刀處決 HP ≤15% 非首領。<br><br>**特效**：目標周圍浮現環狀排列的拳刃殘影 → 殘影依序刺入，最後收束成巨大黑紅十字 → 十字裂開噴出血霧與暗影碎片。<br><br>**神祇「霍德爾」**：①每刀 +4%／級；②處決返還 3 層迴旋計數；③十字收束時對周圍再斬一圈。 |
| ![5287](j4-assets/skill5287.png)<br>**野性衝擊 Savage Impact**<br>ID 5287<br>循環主力<br>AP —<br>前置：三轉十字斬（官方：十字斬 Lv5） | <img src="j4-gif/shadow_cross_2_v2.gif" alt="野性衝擊 Savage Impact" width="280"> | **機制**：瞬步雙刃上挑，深淵傷痕目標多一次重擊。<br><br>**特效**：腳下影子拉長 → 由下往上的雙刃新月斬，刃痕呈暗紫裂縫 → 裂縫緩慢合攏、滲出暗影。<br><br>**神祇「耶夢加得之牙」**：①傷害 +10%／級；②附加 1 層劇毒；③上挑後追加一次下劈。 |
| ![5291](j4-assets/skill5291.png)<br>**影刺 Shadow Stab**<br>ID 5291<br>戰術技<br>AP 30<br>前置：永恆斬（官方：永恆斬 Lv3 等） | <img src="j4-gif/shadow_cross_3_v2.gif" alt="影刺 Shadow Stab" width="280"> | **機制**：隱身 2 秒，下一擊必暴並附加 2 層劇毒。<br><br>**特效**：角色沉入地面化為影子 → 從目標影子竄出，暗影尖刺從地面刺穿 → 尖刺縮回、影子恢復。<br><br>**神祇「洛基之影」**：①暴擊傷害 +8%／級；②期間迴旋刀刃冷卻歸零一次；③從影子竄出時連刺 3 名敵人。 |

### 10. 魅影追蹤者 → 深淵追跡者 Abyss Chaser（主色：深紫＋鬼火綠）

#### 角色與素材

| 男 `4260` | 女 `4260` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4260 男](j4-assets/job4260_m.png) | ![4260 女](j4-assets/job4260_f.png) | ![icon 4260](j4-assets/icon4260.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5321](j4-assets/skill5321.png)<br>**深淵方陣 Abyss Square**<br>ID 5321<br>招牌大招<br>AP 70<br>前置：三轉惡魔面具（官方：From The Abyss） | <img src="j4-gif/abyss_chaser_1_v2.gif" alt="深淵方陣 Abyss Square" width="280"> | **機制**：5 秒深淵領域，面具目標每秒受額外傷害，你的技能 +20%。<br><br>**特效**：地面浮現紫黑棋盤方陣、格線逐條點亮 → 格線伸出暗影手臂抓住敵人 → 方陣塌陷成一個深淵漩渦後閉合。<br><br>**神祇「赫爾」**：①傷害 +12%／級；②結束時把負面狀態傳染給附近敵人；③方陣擴大一圈。 |
| ![5314](j4-assets/skill5314.png)<br>**深淵匕首 Abyss Dagger**<br>ID 5314<br>循環主力<br>AP —<br>前置：三轉暗影亂舞（官方：Fatal Menace Lv5） | <img src="j4-gif/abyss_chaser_2_v2.gif" alt="深淵匕首 Abyss Dagger" width="280"> | **機制**：3 把匕首，命中後從目標影子再刺一次（50%）。<br><br>**特效**：手中扇形展開三把鬼火匕首 → 匕首穿過目標後從其影子倒插出來 → 留下鬼火殘焰。<br><br>**神祇「法爾巴提」**：①傷害 +10%／級；②匕首 +1 把；③影子倒刺改為 100%。 |
| ![5315](j4-assets/skill5315.png)<br>**厄運突擊 Unlucky Rush**<br>ID 5315<br>戰術技<br>AP 30<br>前置：深淵匕首（官方：深淵匕首 Lv3） | <img src="j4-gif/abyss_chaser_3_v2.gif" alt="厄運突擊 Unlucky Rush" width="280"> | **機制**：衝刺穿過怪群，路徑敵人隨機獲得負面狀態。<br><br>**特效**：腳下散出撲克牌 → 衝刺路徑拖曳撲克牌與骰子殘影 → 牌面翻開顯示各種負面符號。<br><br>**神祇「洛基的骰子」**：①負面狀態持續 +0.2 秒／級；②每張牌觸發時回復 1 AP；③衝刺後原路返回再衝一次。 |

## 十三、商人系

### 11. 機械工匠 → 機甲神匠 Meister（主色：鋼藍＋熾白電光）

#### 角色與素材

| 男 `4253` | 女 `4253` | 職業圖示 | 坐騎 `4279`（男） |
|:-:|:-:|:-:|:-:|
| ![4253 男](j4-assets/job4253_m.png) | ![4253 女](j4-assets/job4253_f.png) | ![icon 4253](j4-assets/icon4253.png) | ![mount 4279](j4-assets/mount4279.png) |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| （抓不到圖示）<br>**能量砲擊 Energy Cannonade**<br>ID 6508<br>招牌大招<br>AP 70<br>前置：三轉哨戒砲台（官方：Triple Laser） | <img src="j4-gif/meister_1_v2.gif" alt="能量砲擊 Energy Cannonade" width="280"> | **機制**：機甲與所有砲台齊射，每座砲台 +20%。<br><br>**特效**：機甲背部展開雙砲管、蒸汽噴出、充能光環逐層亮起 → 粗大能量束與砲台光束同時射出 → 地面熔痕與飄散的電弧。<br><br>**神祇「伏爾甘」**：①傷害 +12%／級；②砲擊後砲台持續時間重置；③能量束改為橫掃。 |
| ![5295](j4-assets/skill5295.png) ![5296](j4-assets/skill5296.png)<br>**斧踏震→衝擊地震 Axe Stomp→Rush Quake**<br>ID 5295、5296<br>循環主力<br>AP 第二段 30<br>前置：無（官方：雙手斧精通） | <img src="j4-gif/meister_2_v2.gif" alt="斧踏震→衝擊地震 Axe Stomp→Rush Quake" width="280"> | **機制**：雙斧重踏；AP 足夠時升級為擴散地震（範圍 ×1.5）。<br><br>**特效**：雙斧高舉、齒輪紋浮現 → 重踏時地面放射狀齒輪紋裂開 → 裂縫噴出蒸汽與碎石。<br><br>**神祇「布洛克」**：①範圍 +8%／級；②地震使敵人暈眩 0.5 秒；③地震連震兩次。 |
| ![5298](j4-assets/skill5298.png)<br>**攻擊機械 Attack Machine**<br>ID 5298<br>戰術技<br>AP 30<br>前置：斧踏震（官方：斧踏震、機械製造） | <img src="j4-gif/meister_3_v2.gif" alt="攻擊機械 Attack Machine" width="280"> | **機制**：部署移動戰鬥機械 10 秒，追擊並嘲諷小怪。<br><br>**特效**：地面展開投放框 → 帶履帶與旋轉鋸刃的小機械衝出、鋸刃火花四濺 → 時間到時自爆成零件雨。<br><br>**神祇「辛德里」**：①機械傷害 +10%／級；②同時部署 2 台；③自爆傷害 ×3。 |

### 12. 基因學者 → 生命締造者 Biolo（主色：毒綠＋琥珀黃）

#### 角色與素材

| 男 `4259` | 女 `4259` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4259 男](j4-assets/job4259_m.png) | ![4259 女](j4-assets/job4259_f.png) | ![icon 4259](j4-assets/icon4259.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![6006](j4-assets/skill6006.png)<br>**狂亂荊棘 Mayhemic Thorns**<br>ID 6006<br>招牌大招<br>AP 70<br>前置：爆裂粉塵（官方：爆裂粉塵 Lv3） | <img src="j4-gif/biolo_1_v2.gif" alt="狂亂荊棘 Mayhemic Thorns" width="280"> | **機制**：巨型荊棘網纏繞穿刺，食人花在場時荊棘 ×2。<br><br>**特效**：地面隆起、根鬚竄動 → 扭曲藤蔓鑽出交織成網、尖刺滴毒 → 藤蔓枯萎碎裂、灑落孢子。<br><br>**神祇「芙蕾雅」**：①傷害 +12%／級；②荊棘纏繞 1 秒；③荊棘網中央長出巨型食人花。 |
| ![5340](j4-assets/skill5340.png) ![5341](j4-assets/skill5341.png) ![5342](j4-assets/skill5342.png) ![5343](j4-assets/skill5343.png)<br>**酸化區域 Acidified Zone**<br>ID 5340、5341、5342、5343<br>循環主力<br>AP —<br>前置：無（官方：生物精通） | <img src="j4-gif/biolo_2_v2.gif" alt="酸化區域 Acidified Zone" width="280"> | **機制**：燒瓶形成 3 秒腐蝕區，水／地／風／火輪替。<br><br>**特效**：燒瓶旋轉拋出 → 碎裂後地面冒出對應屬性的氣泡與煙 → 煙霧捲成小漩渦消散。<br><br>**神祇「奈蒂雅」**：①腐蝕傷害 +10%／級；②區域重疊時效果疊加；③一次拋出兩瓶不同屬性。 |
| ![6005](j4-assets/skill6005.png)<br>**爆裂粉塵 Explosive Powder**<br>ID 6005<br>戰術技<br>AP 30<br>前置：三轉強酸火煙瓶（官方：生物精通 Lv3） | <img src="j4-gif/biolo_3_v2.gif" alt="爆裂粉塵 Explosive Powder" width="280"> | **機制**：粉塵 2 秒後遇火屬性引爆並連鎖。<br><br>**特效**：灑出金黃粉塵雲緩慢飄動 → 一團團接連閃燃、火焰沿粉塵蔓延 → 黑煙與餘燼。<br><br>**神祇「洛基之焰」**：①爆炸傷害 +10%／級；②引爆時孢子寄生立刻爆開；③粉塵雲擴大並自動引爆。 |

## 十四、擴充職業

### 13. 拳皇 → 天帝 Sky Emperor（主色：日金＋月銀）

#### 角色與素材

| 男 `4302` | 女 `4302` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4302 男](j4-assets/job4302_m.png) | ![4302 女](j4-assets/job4302_f.png) | ![icon 4302](j4-assets/icon4302.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5474](j4-assets/skill5474.png)<br>**全天之星 All in the Sky**<br>ID 5474<br>招牌大招<br>AP 80<br>前置：旭日／明月踢（官方：旭日、明月踢） | <img src="j4-gif/sky_emperor_1_v2.gif" alt="全天之星 All in the Sky" width="280"> | **機制**：依星盤狀態釋放太陽／月亮／星星形態。<br><br>**特效**：背後展開巨大天球儀、星軌轉動 → 太陽：日冕爆發／月亮：新月斬落／星星：流星雨 → 天球儀收縮成一點光。<br><br>**神祇「蘇爾」**：①傷害 +12%／級；②三種形態都觸發過後強化一次；③同時釋放兩種形態。 |
| ![5465](j4-assets/skill5465.png) ![5468](j4-assets/skill5468.png)<br>**旭日／明月踢 Rising Sun／Rising Moon**<br>ID 5465、5468<br>循環主力<br>AP —<br>前置：無（官方：天空精通） | <img src="j4-gif/sky_emperor_2_v2.gif" alt="旭日／明月踢 Rising Sun／Rising Moon" width="280"> | **機制**：交替施放：旭日點燃、明月烙印，同時切換星盤。<br><br>**特效**：腳下浮現日或月紋 → 旭日：橙紅弧形腿光拖出日冕；明月：銀白新月腿光 → 落地時印紋擴散。<br><br>**神祇「瑪尼」**：①傷害 +10%／級；②每次切換星盤回復 2 AP；③日月踢同時發動。 |
| （抓不到圖示）<br>**星光踢 Star Light Kick**<br>ID 5504<br>戰術技<br>AP 30<br>前置：三轉閃光踢（官方：Star Burst、Star Cannon 等） | <img src="j4-gif/sky_emperor_3_v2.gif" alt="星光踢 Star Light Kick" width="280"> | **機制**：瞬移最強敵人連踢 3 下，3 秒後星點連線爆炸。<br><br>**特效**：身體化為星光瞬移 → 三連踢各留下一顆星點、星點連成星座線 → 星座同時閃爆並灑落星塵。<br><br>**神祇「諾特」**：①爆炸傷害 +10%／級；②星座連線 +2；③爆炸後星點再連成第二個星座。 |

### 14. 獵靈士 → 魂靈師 Soul Ascetic（主色：符紙黃＋幽青）

#### 角色與素材

| 男 `4303` | 女 `4303` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4303 男](j4-assets/job4303_m.png) | ![4303 女](j4-assets/job4303_f.png) | ![icon 4303](j4-assets/icon4303.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5430](j4-assets/skill5430.png)<br>**四方神符 Talisman of Four Bearing God**<br>ID 5430<br>招牌大招<br>AP 70<br>前置：四神符（官方：四神符各 Lv1） | <img src="j4-gif/soul_ascetic_1_v2.gif" alt="四方神符 Talisman of Four Bearing God" width="280"> | **機制**：消耗 4 顆靈魂召喚四神合擊。<br><br>**特效**：四張符咒飛向四方並燃起 → 符咒化為青龍、白虎、朱雀、玄武的巨大剪影向中心衝撞 → 中央爆出四色光柱後化為符紙灰燼。<br><br>**神祇「月讀」**：①傷害 +12%／級；②靈魂消耗 -1；③四神合擊後再追加一次各自的單體攻擊。 |
| ![5426](j4-assets/skill5426.png) ![5427](j4-assets/skill5427.png) ![5428](j4-assets/skill5428.png) ![5429](j4-assets/skill5429.png)<br>**四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise**<br>ID 5426、5427、5428、5429<br>循環主力<br>AP —<br>前置：無（官方：靈魂竊取符） | <img src="j4-gif/soul_ascetic_2_v2.gif" alt="四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise" width="280"> | **機制**：每次輪替一神：龍貫穿、虎爪擊、鳳火焰、龜護盾。<br><br>**特效**：符咒在手中燃起 → 青龍盤旋貫穿／白虎三道爪痕／朱雀火羽／玄武龜甲紋護盾 → 符紙灰燼飄散。<br><br>**神祇「天照」**：①傷害 +10%／級；②輪替一輪後自動施放一次小型四方神符；③每次同時召喚兩神。 |
| ![5431](j4-assets/skill5431.png)<br>**五行陣 Circle of Directions and Elementals**<br>ID 5431<br>戰術技<br>AP 40<br>前置：四神符（官方：四方神符等） | <img src="j4-gif/soul_ascetic_3_v2.gif" alt="五行陣 Circle of Directions and Elementals" width="280"> | **機制**：6 秒陣內詛咒 +30%、得魂 ×2。<br><br>**特效**：地面浮現五角星、五色方位符文逐一點亮 → 陣中五色光柱輪流升起 → 符文熄滅、陣圖碎裂。<br><br>**神祇「須佐之男」**：①持續 +0.3 秒／級；②陣內詛咒爆炸範圍 +50%；③陣隨你移動。 |

### 15. 影狼／朧 → 蜃氣樓 Shinkiro／不知火 Shiranui（主色：緋紅＋霧紫）

#### 角色與素材

| 蜃氣樓（男） `4304` | 不知火（女） `4305` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4304 蜃氣樓（男）](j4-assets/job4304_m.png) | ![4305 不知火（女）](j4-assets/job4305_f.png) | ![icon 4304](j4-assets/icon4304.png) ![icon 4305](j4-assets/icon4305.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5494](j4-assets/skill5494.png)<br>**夢魘 Kunai — Nightmare**<br>ID 5494<br>招牌大招<br>AP 60<br>前置：蜃氣＋苦無折射（官方：蜃氣、苦無三招 Lv5） | <img src="j4-gif/shinkiro_1_v2.gif" alt="夢魘 Kunai — Nightmare" width="280"> | **機制**：敵人陷入幻覺 3 秒，結束時苦無與影分身齊攻。<br><br>**特效**：黑紅花紋的夢境結界展開、敵人頭頂浮現睡眠漩渦 → 結界碎裂，四面八方的苦無與影分身同時刺入 → 花紋凋零成花瓣飄落。<br><br>**神祇「須佐之男之夢」**：①傷害 +12%／級；②結束時重置苦無爆裂冷卻；③幻覺期間敵人互相攻擊。 |
| ![5487](j4-assets/skill5487.png)<br>**苦無折射 Kunai — Refraction**<br>ID 5487<br>循環主力<br>AP —<br>前置：三轉苦無爆裂（官方：苦無迴旋 Lv5） | <img src="j4-gif/shinkiro_2_v2.gif" alt="苦無折射 Kunai — Refraction" width="280"> | **機制**：苦無在敵人間折射 4 次，每次 +10%。<br><br>**特效**：苦無上的符紙燃起 → 苦無沿折線飛行、軌跡發光，折射點綻開火花 → 最後一點爆出符紙碎片。<br><br>**神祇「天狗」**：①傷害 +10%／級；②折射次數 +2；③同時擲出 3 把。 |
| ![5479](j4-assets/skill5479.png)<br>**蜃氣 Mirage**<br>ID 5479<br>戰術技<br>AP 30<br>前置：無 | <img src="j4-gif/shinkiro_3_v2.gif" alt="蜃氣 Mirage" width="280"> | **機制**：2 個幻影 6 秒吸引攻擊，消失時爆炸。<br><br>**特效**：身體周圍熱浪扭曲 → 兩個半透明幻影閃爍分離 → 幻影爆成霧紫花瓣。<br><br>**神祇「狐神」**：①幻影爆炸傷害 +10%／級；②幻影 +1；③幻影會模仿你的苦無攻擊。 |

### 16. 反叛者 → 夜行者 Night Watch（主色：硝煙灰＋霓虹紅）

#### 角色與素材

| 男 `4306` | 女 `4306` | 職業圖示 | 坐騎 |
|:-:|:-:|:-:|:-:|
| ![4306 男](j4-assets/job4306_m.png) | ![4306 女](j4-assets/job4306_f.png) | ![icon 4306](j4-assets/icon4306.png) | — |

#### 技能與特效

| 技能 | 特效預覽 | 內容 |
|---|:-:|---|
| ![5406](j4-assets/skill5406.png)<br>**唯一一發 Only One Bullet**<br>ID 5406<br>招牌大招<br>AP 60<br>前置：螺旋射擊（官方：P.F.I、專注瞄準） | <img src="j4-gif/night_watch_1_v2.gif" alt="唯一一發 Only One Bullet" width="280"> | **機制**：對標記目標穿透狙擊，必暴擊。<br><br>**特效**：畫面邊緣暗角、狙擊鏡十字線從四周收束 → 子彈出膛，筆直白色彈道與一圈圈音爆環 → 彈道殘留成發光線條、彈殼落地叮噹聲。<br><br>**神祇「霍德爾」**：①傷害 +12%／級；②穿透 3 個目標；③命中後子彈反彈再打一次。 |
| ![5407](j4-assets/skill5407.png)<br>**螺旋射擊 Spiral Shooting**<br>ID 5407<br>循環主力<br>AP —<br>前置：三轉血紅標記（官方：P.F.I、專注瞄準） | <img src="j4-gif/night_watch_2_v2.gif" alt="螺旋射擊 Spiral Shooting" width="280"> | **機制**：旋轉散射 12 發，命中標記目標追加爆裂彈。<br><br>**特效**：雙槍高速旋轉 → 彈道呈螺旋展開、槍口焰連閃 → 彈殼環狀拋出落地。<br><br>**神祇「烏勒爾的子彈」**：①傷害 +10%／級；②彈數 +4；③每第 3 次施放改為雙層螺旋。 |
| ![5412](j4-assets/skill5412.png)<br>**手榴彈齊落 Grenades Dropping**<br>ID 5412<br>戰術技<br>AP 30<br>前置：三轉嚎叫地雷（官方：Hasty Fire in the Hole） | <img src="j4-gif/night_watch_3_v2.gif" alt="手榴彈齊落 Grenades Dropping" width="280"> | **機制**：5 顆手榴彈彈跳後依序爆炸，可引爆地雷。<br><br>**特效**：拉環彈飛 → 手榴彈拋物線彈跳、爆炸冒出蘑菇雲 → 地面焦黑、彈片四散。<br><br>**神祇「托爾的雷管」**：①爆炸傷害 +10%／級；②引爆地雷時 ×1.5；③最後一顆變成集束彈。 |

---

## 十五、素材

| 項目 | 現況 | 處理方式 |
|---|---|---|
| 職業／技能／素質資料 | rAthena 有（GPL，只參考名稱、前置、AP、素質成長、等級上限） | 直接參考，不搬程式碼 |
| 四轉角色外觀、職業與技能圖示 | rAthena 不含圖檔、本機無 GRF、HANS 無四轉；**ragassets 公開站抓得到**，樣圖在 `j4-assets/` | 尚未接進角色外觀與圖示；可選：①採用 ragassets 圖；②改用自行取得的 `data.grf`；③沿用三轉外觀＋四轉光環與頭頂徽章 |
| 技能特效 | 照「七、特效規則」在各職業模組手繪 | 畫面除龍息爆發的龍之外不需新素材；音效已接上 34 招 |

### 素材來源（調查日期 2026-12-05）

沒找到授權明確、可直接下載使用的「RO 角色／怪物素材包」。

#### 本文件各素材的出處

| 素材 | 出處 | 存放位置 |
|---|---|---|
| 四轉角色站姿、坐騎圖 | [ragassets 公開站](https://assets.latam-tools.com.br) `/image` | `j4-assets/job*.png`、`mount*.png` |
| 騎龍側面、走路、攻擊 | ragassets `/image`、`/gif`（job 4280） | `j4-assets/dk4280_*` |
| 職業圖示、技能圖示 | ragassets `/icons/job`、`/icons/skill` | `j4-assets/icon*.png`、`skill*.png` |
| 龍息爆發的龍（遊戲內使用） | ragassets（job 4280），`tools/pack_dk_mount.py` 打包 | `hans/overlay/assets/parts/mount_dragon_knight_m.*` |
| 技能特效預覽 GIF | 本機訓練場錄製（特效模組 `j4fx/`） | `j4-gif/` |
| 技能音效（34 招） | ragassets `/effect/sound`；音效名取自 `/effect/skill-map`（ragassets 移植自 roBrowserLegacy） | `hans/overlay/assets/sounds/` |
| 龍息爆發官方特效與音效（候選版） | ragassets `/effect/str`、`/effect/texture`、`/effect/sound`；檔名與音效名取自 roBrowserLegacy [EffectTable.js](https://github.com/MrAntares/roBrowserLegacy/blob/2f9a9d6cf5b04a8ac7a44077080772046e15bcb7/src/DB/Effects/EffectTable.js) | `hans/overlay/assets/str/str_dk_breath*/`、`sounds/dk_dragonic_breath.wav` |
| 原始特效 APNG（43 招） | 同上；逐招檔案清單見[特效對照大集合](effects.html) | `j4-gif/official/` |
| 職業 ID、技能 ID、前置、AP、素質成長、等級上限 | rAthena（見下方「資料依據」） | 本文件內文 |

#### 資料依據（rAthena，GPL；只參考數值與名稱，不含圖檔）

- [db/re/skill_tree.yml](https://github.com/rathena/rathena/blob/master/db/re/skill_tree.yml)、[skill_db.yml](https://github.com/rathena/rathena/blob/master/db/re/skill_db.yml)：技能前置、技能 ID 與英文名
- [db/re/job_stats.yml](https://github.com/rathena/rathena/blob/master/db/re/job_stats.yml)、[job_exp.yml](https://github.com/rathena/rathena/blob/master/db/re/job_exp.yml)：素質成長、Job Lv 上限
- [src/common/mmo.hpp](https://github.com/rathena/rathena/blob/master/src/common/mmo.hpp)：職業 ID（含坐騎）

#### RO 原版素材的來源與工具

| 來源 | 內容 | 取得方式 | 限制 |
|---|---|---|---|
| [ragassets](https://github.com/adsonpleal/ragassets)（本文件使用） | 角色／怪物渲染、技能與道具圖示、卡片圖、音效、BGM | HTTP API，PNG／APNG／GIF／ZIP；可自架。程式標示 MIT | 公開站無 SLA；自架需自備客戶端檔案 |
| [zrenderer](https://github.com/zhad3/zrenderer) | 怪物、NPC、各職業（含頭飾、武器、盾、配色） | CLI 或 HTTP server，有 Docker image，PNG／APNG／ZIP。程式標示 MIT | 必須自備客戶端資源 |
| [Divine Pride API](https://divine-pride.net/tools/api-doc) | 怪物與道具資料 | 需 API key | 查到的是資料與圖示，不是動畫圖 |
| [StrategyWiki](https://strategywiki.org/wiki/Category:Ragnarok_Online_images) | 部分職業圖 | 網頁下載 | 120×120 單張圖 |
| [The Spriters Resource](https://www.spriters-resource.com/pc_computer/ragnarokonline/) | 未確認 | — | 抓取時回 403，內容沒讀到 |
| [Ragnarok Research Lab](https://ragnarokresearchlab.github.io/tools) | 格式文件與開發工具（含 RagLite） | 網頁、GitHub | 不提供素材 |
| [Sprite Viewer](https://sourceforge.net/projects/spriteviewer)、[SpriteEditor](https://sourceforge.net/projects/spriteeditor/) | `.spr` 檢視與編輯工具 | SourceForge | 需自備 sprite 檔；搜尋結果得知，未實測 |

#### 可商用的替代素材（非 RO 畫風）

授權內容來自搜尋結果摘要，使用前要到頁面上再確認。

| 素材包 | 授權摘要 |
|---|---|
| [Monsters Creatures Fantasy](https://luizmelo.itch.io/monsters-creatures-fantasy) | CC0，不需標示作者 |
| [Retro Pixel Monster Asset Pack 2](https://hsmtug.itch.io/retro-pixel-monster-asset-pack-2) | 24 隻怪＋4 隻王，可商用、免標示，不可轉售或散布 |
| [Pixel RPG Characters Pack](https://mithrillor.itch.io/pixel-rpg-character-pack) | 可商用，不可轉售、重新上傳、作 AI 訓練資料或 NFT |
| [RPG Pixel Monsters Assets](https://masuone.itch.io/rpg-pixel-monsters-assets) | 可商用，不可轉售或散布（含修改版） |
| [2D Character Asset Pack](https://loomy-pixie.itch.io/2d-character-asset-pack) | 模組化角色，個人與商用皆可，最低 2 美元 |
| [Pixel Art Monsters（32＋5）](https://nyoki-studio.itch.io/asset-pack-pixel-art-monsters-32-mobs-5-bosses-commercial-use-ok) | 可商用；作者註明有 AI 輔助製作 |

### ragassets 用法（`https://assets.latam-tools.com.br`）

| 用途 | 路徑 |
|---|---|
| 角色站姿 | `/image?job=4252&gender=male&head=1&action=0&frame=0` |
| 角色攻擊動畫 | `/gif?job=4252&head=1&action=40` |
| 怪物 | `/image?job=1779&action=0&frame=0` |
| 技能／職業圖示 | `/icons/skill/{技能 ID}.png`、`/icons/job/{職業 ID}.png` |

- 有 `action`、沒有 `frame` 回動畫；有 `frame` 回單張。方向包含在 `action` 裡。
- 抓不到的技能圖示（404）：`6520` Wild Walk、`6518` Divinus Flos、`6508` Energy Cannonade、`5504` Star Light Kick。原因未查。
- `4263` 只有男版、`4264` 只有女版（以男性參數抓 `4264` 回 500）。

### 龍息爆發的四轉龍（已接上特效）

- 圖：`hans/overlay/assets/parts/mount_dragon_knight_m.{png,json}`，6 格（待機 1、攻擊 5），朝東。用 `python3 tools/pack_dk_mount.py` 重新產生。
- 程式：`server/internal/clientpatch/j4fx/dragon_knight.js`（`mirror/j4preview/` 同步一份）。直接讀 RGBA，不經調色盤；倍率 `S = 1.8`；各格龍嘴座標在 `MOUTH`。
- 驗證：本機訓練場實際施放，無繪製錯誤；預覽重錄為 `j4-gif/dragon_knight_1_v4.gif`。
- 限制：合成圖含騎士，性別與髮型固定（男、`head=1`），不跟玩家外觀變。
- 候選版 `dk_breath_alt.js` 仍用三轉龍，未更動。

### 技能特效素材（2026-12-05 查證）

結論：**四轉官方技能特效抓得到**。[roBrowserLegacy](https://github.com/MrAntares/roBrowserLegacy) 有技能 → `.str` 檔名對照，ragassets 可用檔名抓到圖層資料與貼圖。目前四轉畫面仍採用 `j4fx/` 手繪；龍息爆發另有官方特效候選版供比較。48 招的手繪版與原始特效並排見[特效對照大集合](effects.html)。

> 更正：先前寫「四轉抓不到官方畫面」是錯的。當時只查了 ragassets 的 `/effect/skill-map`，那份對照沒有四轉的視覺特效 ID。

| 來源 | 特效內容 | 四轉可用性 |
|---|---|---|
| roBrowserLegacy `src/DB/Skills/SkillEffect.js`、`src/DB/Effects/EffectTable.js`（GPL-3.0） | 技能 → `.str` 檔名與音效名 | 本文件 48 招中 46 招有畫面檔（167 個不重複檔）、40 招有音效；獵鷹迴旋、蜃氣沒有畫面檔 |
| ragassets `/effect/str?file=<路徑>`、`/effect/texture?file=<路徑>` | `.str` 圖層資料與貼圖（不輸出成圖片或 GIF） | 抽查龍騎士三招的 `.str` 與一張貼圖都抓得到；其餘 43 招未逐一確認 |
| ragassets `/effect/skill-map`、`/effect/table` | 技能 → 特效與音效對照（較舊） | `5201`–`6999` 的 176 筆只有音效 |
| [ragnarokoffline.app](https://github.com/Flux159/ragnarokoffline.app)（GPL-3.0） | 本機跑 rAthena＋roBrowserLegacy 的遊戲程式 | 可在遊戲中看特效；要自備客戶端，不附素材 |
| [rathena `doc/effect_list.md`](https://github.com/rathena/rathena/blob/master/doc/effect_list.md) | 客戶端特效 ID 與名稱（`@effect` 測試用） | 沒有看到四轉技能標示；不含檔案 |
| 專案既有 `mirror/assets/str/` | 一～二轉與通用的 `str_*` 特效 | 依「七、特效規則」只能當命中火花，每招最多 1 種 |

- 龍騎士範例：`/effect/str?file=dragon_knight/dragonic_breath/dragonic_breath/dragonic_breath`（60 fps、9 層、22 張貼圖）；貼圖路徑為同一資料夾加檔名。
- 轉檔用 `tools/convert_ro_str.py`（欄位改名＋加法混色貼圖的黑底轉透明）；直接沿用官方特效要先改「七、特效規則」。目前只轉了龍息爆發。
- 目前接上的音效取自 ragassets 對照：先查 `/effect/skill-map` 的 `wav`，再抓 `/effect/sound?file=<wav>`。roBrowserLegacy 另有部分招式的音效名（例如龍息爆發 `effect/dk_dragonic_breath`），尚未抓。
- **已接上**：34 招、43 個音檔放在 `hans/overlay/assets/sounds/`，登錄於 `manifest.json`；`j4fx/sfx.js`（`mirror/j4preview/` 同步）要在各職業模組之後載入，施放時疊在原本音效上，多鍵的招每 400ms 依序播放。`j4-preview.html` 每招有播放鈕。
- 沒有音效的 14 招：龍息爆發、星辰打擊、元素粉碎、野性步伐、玫瑰綻放、聖花、能量砲擊、狂亂荊棘、爆裂粉塵、旭日／明月踢、星光踢、五行陣、蜃氣、手榴彈齊落。
- GIF 沒有聲音；音效只在訓練場施放與預覽頁播放鈕聽得到。

<details markdown="1">
<summary markdown="span">34 招各自用到的音效檔（ragassets `/effect/sound?file=`）</summary>

| 招式 | 音效名 |
|---|---|
| 斬裂狂潮 Hack and Slasher | `effect/dk_hackandslasher` |
| 魔龍僕武 Servant Weapon | `effect/dk_servantweapon` |
| 大審判 Grand Judgement | `effect/ig_grand_judgement` |
| 盾擊射 Shield Shooting | `effect/ig_shield_shooting` |
| 十字聖雨 Cross Rain | `effect/ig_cross_rain` |
| 赤焰箭／凍結斬 Crimson Arrow／Frozen Slash | `effect/ag_frozen_slash` |
| 毀滅颶風 Destructive Hurricane | `effect/ag_destructive_hurricane` |
| 鑽石風暴／雷電大地 Diamond Storm／Lightning Land | `effect/em_diamond_storm`、`effect/em_lightning_land` |
| 劇毒沼澤 Venom Swamp | `effect/em_venom_swamp` |
| 疾風暴 Gale Storm | `effect/wh_galestorm` |
| 獵鷹迴旋 Hawk Boomerang | `effect/wh_hawkboomerang` |
| 金屬狂怒 Metallic Fury | `effect/tr_metalic_fury` |
| 節奏射擊 Rhythm Shooting | `effect/tr_rhythmshooting` |
| 神裁 Arbitrium | `effect/cd_arbitrium` |
| 聖靈風暴 Pneumaticus Procella | `effect/cd_pneumaticus_procella` |
| 第三懲戒 Third Punish | `effect/iq_third_punish` |
| 第一烙印→第二審判 First Brand→Second Judgement | `effect/iq_first_brand`、`effect/iq_second_judgement` |
| 爆氣衝擊 Explosion Blaster | `effect/iq_exposion_blaster` |
| 永恆斬 Eternal Slash | `effect/shc_eternal_slash` |
| 野性衝擊 Savage Impact | `effect/shc_savage_impact` |
| 影刺 Shadow Stab | `effect/shc_shadow_stab` |
| 深淵方陣 Abyss Square | `effect/abc_abyss_square` |
| 深淵匕首 Abyss Dagger | `effect/abc_abyss_dagger` |
| 厄運突擊 Unlucky Rush | `effect/abc_unlucky_rush` |
| 斧踏震→衝擊地震 Axe Stomp→Rush Quake | `effect/mt_axe_stomp`、`effect/mt_rush_quake` |
| 攻擊機械 Attack Machine | `effect/mt_a_machine` |
| 酸化區域 Acidified Zone | `effect/bo_acidified_zone_water`、`effect/bo_acidified_zone_ground`、`effect/bo_acidified_zone_wind`、`effect/bo_acidified_zone_fire` |
| 全天之星 All in the Sky | `effect/ske_all_in_the_sky` |
| 四方神符 Talisman of Four Bearing God | `effect/soa_talisman_of_four_bearing_god` |
| 四神符（輪替） Blue Dragon／White Tiger／Red Phoenix／Black Tortoise | `effect/soa_talisman_of_blue_dragon`、`effect/soa_talisman_of_white_tiger`、`effect/soa_talisman_of_red_phoenix`、`effect/soa_talisman_of_black_tortoise` |
| 夢魘 Kunai — Nightmare | `effect/ss_hitouakumu` |
| 苦無折射 Kunai — Refraction | `effect/ss_kunaikussetsu` |
| 唯一一發 Only One Bullet | `effect/nw_only_one_bullet` |
| 螺旋射擊 Spiral Shooting | `effect/nw_spiral_shooting` |

</details>

### 來源版本與授權

取用日期 2026-12-05。RO 的角色、怪物、圖示、特效與音效版權屬 Gravity Co., Ltd. 及原作者；下列授權只涵蓋各專案的程式與其整理的資料。

| 實際用到的來源 | 版本 | 授權 | 用在哪 |
|---|---|---|---|
| [ragassets](https://github.com/adsonpleal/ragassets) 與公開站 `https://assets.latam-tools.com.br` | 公開站（拉丁美洲版客戶端），無版本號 | MIT | 角色站姿、坐騎、圖示、音效、特效檔與貼圖 |
| [roBrowserLegacy](https://github.com/MrAntares/roBrowserLegacy)：[SkillEffect.js](https://github.com/MrAntares/roBrowserLegacy/blob/2f9a9d6cf5b04a8ac7a44077080772046e15bcb7/src/DB/Skills/SkillEffect.js)、[EffectTable.js](https://github.com/MrAntares/roBrowserLegacy/blob/2f9a9d6cf5b04a8ac7a44077080772046e15bcb7/src/DB/Effects/EffectTable.js)、[SkillUnit.js](https://github.com/MrAntares/roBrowserLegacy/blob/2f9a9d6cf5b04a8ac7a44077080772046e15bcb7/src/DB/Skills/SkillUnit.js) | `2f9a9d6` | GPL-3.0 | 技能 → 特效檔名與音效名、地面單位特效 |
| roBrowserLegacy PR [1441](https://github.com/MrAntares/roBrowserLegacy/pull/1441)、[1445](https://github.com/MrAntares/roBrowserLegacy/pull/1445)、[1447](https://github.com/MrAntares/roBrowserLegacy/pull/1447)、[1449](https://github.com/MrAntares/roBrowserLegacy/pull/1449)、[1457](https://github.com/MrAntares/roBrowserLegacy/pull/1457)、[1465](https://github.com/MrAntares/roBrowserLegacy/pull/1465) | 2026-10 起合併 | — | 四轉特效現況與缺少原因（只引用說明與連結） |
| [ragnarokoffline.app #309](https://github.com/Flux159/ragnarokoffline.app/issues/309) | 2026-12-05 讀取 | — | 缺美術清單、蜃氣素材資料夾名稱 |
| rAthena：[skill_db.yml](https://github.com/rathena/rathena/blob/1c3305835acb7387463b9e1395c2b58082bc8a1b/db/re/skill_db.yml)、[skill_tree.yml](https://github.com/rathena/rathena/blob/1c3305835acb7387463b9e1395c2b58082bc8a1b/db/re/skill_tree.yml)、[job_stats.yml](https://github.com/rathena/rathena/blob/1c3305835acb7387463b9e1395c2b58082bc8a1b/db/re/job_stats.yml)、[job_exp.yml](https://github.com/rathena/rathena/blob/1c3305835acb7387463b9e1395c2b58082bc8a1b/db/re/job_exp.yml)、[mmo.hpp](https://github.com/rathena/rathena/blob/1c3305835acb7387463b9e1395c2b58082bc8a1b/src/common/mmo.hpp) | `1c33058`（連結版本；設計數值取自同日 master） | GPL-3.0 | 技能、職業 ID、前置、AP、素質、等級上限 |

查過但沒有採用其內容：zrenderer、Divine Pride、StrategyWiki、The Spriters Resource、Ragnarok Research Lab、Sprite Viewer／SpriteEditor、itch.io 素材包、latamvisuais、ragnarokoffline.app 程式本體、rathena `effect_list.md`、roBrowser 公開素材站 `grf.robrowser.com`。

### 使用注意

- RO 原版圖版權屬 Gravity；公開發布或營利前要自行評估，commit 進 repo 前也請先考慮。
- 遊戲執行時不要直接連公開站，要用的圖一次抓好放進專案。
- 角色外觀要接進遊戲，還需轉成遊戲的 part 格式或另寫載入方式，各幀對齊也要處理，尚未實作。
- 坐騎只抓男性站姿（龍另有側面、走路、攻擊）；其他動作與方向未測。

## 十六、實作分批（審核通過後）

| 批次 | 內容 |
|---|---|
| 0 | 共通系統：四轉導師、轉職條件、Job Lv 60、技能欄 +1、HP／強度、AP 條、特性素質與面板、第二神祇欄、外觀暫代 |
| 1 | 龍騎士、帝國聖衛軍、十字影武、禁咒魔導士 |
| 2 | 元素支配者、風鷹狩獵者、樞機主教、聖裁者 |
| 3 | 深淵追跡者、機甲神匠、生命締造者、天籟頌者 |
| 4 | 天帝、魂靈師、蜃氣樓／不知火、夜行者 |

每批在訓練場驗收：神祇 Lv8、零繪製錯誤、零 console 錯誤、數值符合基準、確認沒有呼叫共用特效預設；訓練場需能直接設定 AP、特性素質與第二神祇。

## 十七、待決定

1. 外觀與圖示是否採用 ragassets 的圖，還是改用 GRF 或暫代方案（見「十五、素材」）。
2. AP 累積數值與各招消耗是否接受，或先做出來在訓練場試玩再調。
3. RO 原版 `str_*` 貼圖是否允許當命中火花（本設計允許每招 1 種）。
4. 中文譯名是否對照台版正式名稱修正。
