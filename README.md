# Limbus E.G.O Gifts — Plugin ResourcePack

> Face the sin, Save the E.G.O.

搭配 [Limbus E.G.O Gift](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) 插件（Paper）使用的 Minecraft 資源包，內含 Limbus Company 中登場之 E.G.O **飾品（Gift）** 的貼圖與 `item-model` 定義。

- **遊戲版本**：Minecraft **1.21.4+**
- **pack_format**：`46`（支援範圍 `15 ~ 100`）
- **技術**：使用 1.21.4 的 `item-model` 元件（`assets/gifts/items/<id>.json`），已不再使用舊版 `custom_model_data`。

---

## 目錄結構

所有飾品共用單一 namespace `gifts`：

```
assets/
├── gifts/
│   ├── items/         # 1.21.4 item-model 定義（每個飾品一份 .json）
│   ├── models/item/   # 物品模型
│   └── textures/item/ # 飾品貼圖
└── minecraft/         # 覆寫 vanilla 資源（atlases 等）
```

> ⚠️ Namespace **必須**為小寫 `gifts`（對應 Windows FS 上的 `assets/gifts/` 資料夾）。原始開發資料夾曾以 `Gifts/` 命名，正式發布時已統一小寫化。

---

## 收錄飾品

目前共收錄 **80+ 個** E.G.O 飾品，涵蓋《Limbus Company》主線與活動中登場的道具，包含但不限於：

- 火光花、塵歸塵、黑色樂譜、藍色 Zippo 打火機
- 輝煌的殘影 / 閃耀的殘影 / 昏暗的殘影
- 破碎羅盤、桶裝烈酒、首席管家的秘籍
- 明鏡止水、冰冷的幻想、近身格鬥手冊、結晶血液
- 彼方之星、夢中的電子羊、決鬥教材第 3 冊、黑檀胸針
- 綠色鞘翅、留戀、花塚、冰封的哀號、金甕、苦難、卯足、歸途
- 拉．曼查樂園自由通行券 / 常規通行券、遊行的面具、水中月
- 精神汙染氣體 / 精神汙染加速氣體、神諭、鬱火、幻痛
- 破碎之夏的殘片、破碎之卵的殘片、緣分殘片
- 證明的羽飾、破布、安息、破滅、有煙火藥、酸味的酒香、檀香梅枝
- 異文符咒、碎裂的骨片、強韌丸、復仇帳簿、靜蓮丸
- 精神遮蔽力場、試煉規劃指南 …等

> 完整飾品列表、對應中文名對照請見 [Limbus E.G.O Gifts 插件本體](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) 的原始碼與 config。

---

## 安裝方式

### 方法 1：由插件自動發送（推薦）

只要伺服器安裝了 `Limbus E.G.O Gifts` 插件，玩家進伺服器時會自動下載本資源包（或由外部 ResourcePackManager 合併分發）。**玩家端無須手動安裝**。

### 方法 2：手動安裝

1. 前往 [Releases](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases) 下載最新版 `.zip`。
2. 放入 `.minecraft/resourcepacks/`。
3. 在 Minecraft 內啟用即可。

### 方法 3：自行打包

從本 repo 直接下載原始檔（或 `git clone`）後，把 `assets/`、`pack.mcmeta`、`pack.png` **內容**（不含外層資料夾）壓成 `.zip` 即可使用。

---

## 版本 & 發布流程

- 每次新增飾品貼圖或修改模型後，於資源包 repo 建立新的 Release（例如 `v2.6`），並上傳打包好的 `.zip`。
- 對應 Java 插件（`LimbusEGOGift.java`）主類別的 `PACK_URL` 與 `PACK_HASH` 需同步更新（SHA-1）。
- 詳細流程見開發者的工作流程指南。

---

## 授權 / 致謝

- 授權依 `LICENSE.csv` 為準。
- 本資源包中的角色、飾品名稱、原始設定等版權屬 **Project Moon / Limbus Company** 所有；本專案為非商業性同人資源包，僅供 Minecraft 玩家在自架伺服器內使用。
