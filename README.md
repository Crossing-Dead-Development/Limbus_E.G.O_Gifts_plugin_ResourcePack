# Limbus E.G.O Gifts — Plugin ResourcePack

> Face the sin, Save the E.G.O.

[![Latest](https://img.shields.io/badge/latest-v2.6-blue)](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases/latest)
[![MC](https://img.shields.io/badge/Minecraft-1.21.4%2B-green)](https://minecraft.net)
[![pack_format](https://img.shields.io/badge/pack__format-46-orange)]()

---

## 🌏 中文版

搭配 [Limbus E.G.O Gift](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) 插件（Paper）使用的 Minecraft 資源包，內含 Limbus Company 中登場之 **E.G.O 飾品（Gift）** 的貼圖與 `item-model` 定義。

### 📦 最新版本：`v2.6`

- **更新**：紡錘（`thread`）與狂氣（`lunacy`）材質重繪。
- **下載**：[Limbus_E.G.O_Gifts_plugin_ResourcePack.v2.6.zip](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases/download/v2.6/Limbus_E.G.O_Gifts_plugin_ResourcePack.v2.6.zip)
- **收錄飾品數量**：**86 個**（`assets/gifts/items/` 底下每個 `.json` 對應一個飾品）

### 🔧 環境需求

| 項目 | 值 |
|---|---|
| 遊戲版本 | Minecraft **1.21.4+** |
| pack_format | `46`（支援範圍 `15 ~ 100`） |
| 模型元件 | 1.21.4 的 `item-model`（`assets/gifts/items/<id>.json`），**不再使用**舊版 `custom_model_data` |

### 📁 目錄結構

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

### 🎁 收錄飾品（節選）

目前共收錄 **86 個** E.G.O 飾品，涵蓋《Limbus Company》主線與活動中登場的道具，例如：

- 火光花、塵歸塵、黑色樂譜、藍色 Zippo 打火機
- 輝煌的殘影、閃耀的殘影、昏暗的殘影
- 破碎羅盤、桶裝烈酒、首席管家的秘籍
- 明鏡止水、冰冷的幻想、近身格鬥手冊、結晶血液
- 彼方之星、夢中的電子羊、決鬥教材第 3 冊、黑檀胸針
- 綠色鞘翅、留戀、花塚、冰封的哀號、金甕、苦難、卯足、歸途
- 拉．曼查樂園自由通行券 / 常規通行券、遊行的面具、水中月
- 精神汙染氣體 / 精神汙染加速氣體、神諭、鬱火、幻痛
- 破碎之夏的殘片、破碎之卵的殘片、緣分殘片
- 證明的羽飾、破布、安息、破滅、有煙火藥、酸味的酒香、檀香梅枝
- 異文符咒、碎裂的骨片、強韌丸、復仇帳簿、靜蓮丸
- **紡錘（v2.6 重繪）**、**狂氣（v2.6 重繪）**、精神遮蔽力場、試煉規劃指南 …等

> 完整飾品清單、對應中文名對照請見 [Limbus E.G.O Gifts 插件本體](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) 的原始碼與 config。

### 📥 安裝方式

**方法 1：由插件自動發送（推薦）** — 伺服器安裝了 Limbus E.G.O Gifts 插件後，玩家進伺服器時會自動下載本資源包（或由外部 ResourcePackManager 合併分發），玩家端無須手動安裝。

**方法 2：手動安裝** — 前往 [Releases](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases) 下載最新版 `.zip`，放入 `.minecraft/resourcepacks/` 後在 Minecraft 內啟用。

**方法 3：自行打包** — `git clone` 本 repo 後，把 `assets/`、`pack.mcmeta`、`pack.png` **內容**（不含外層資料夾）壓成 `.zip` 即可。

### 🚀 版本 & 發布流程

- 每次新增飾品貼圖或修改模型後，於本 repo 建立新的 Release（例如 `v2.6`）並上傳打包好的 `.zip`。
- 對應 Java 插件（`LimbusEGOGift.java`）主類別的 `PACK_URL` 與 `PACK_HASH` 需同步更新（SHA-1）。

### 📜 授權 / 致謝

- 授權依 `LICENSE.csv` 為準。
- 角色、飾品名稱、原始設定等版權屬 **Project Moon / Limbus Company** 所有；本專案為非商業性同人資源包。

---

## 🌏 English

A Minecraft resource pack paired with the [Limbus E.G.O Gift](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) Paper plugin. Ships textures and `item-model` definitions for the **E.G.O Gifts** from *Limbus Company*.

### 📦 Latest release: `v2.6`

- **Updated**: redrew textures for **Thread** (`thread`) and **Lunacy** (`lunacy`).
- **Download**: [Limbus_E.G.O_Gifts_plugin_ResourcePack.v2.6.zip](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases/download/v2.6/Limbus_E.G.O_Gifts_plugin_ResourcePack.v2.6.zip)
- **Gift count**: **86** entries (one `.json` per gift under `assets/gifts/items/`).

### 🔧 Requirements

| Field | Value |
|---|---|
| Minecraft | **1.21.4+** |
| pack_format | `46` (supports `15 ~ 100`) |
| Model system | 1.21.4 `item-model` component (`assets/gifts/items/<id>.json`). Legacy `custom_model_data` is **not** used. |

### 📁 Layout

All gifts share the single namespace `gifts`:

```
assets/
├── gifts/
│   ├── items/         # 1.21.4 item-model defs (one .json per gift)
│   ├── models/item/   # item models
│   └── textures/item/ # gift textures
└── minecraft/         # vanilla overrides (atlases, etc.)
```

> ⚠️ The namespace **must** be lowercase `gifts` (matches `assets/gifts/` on Windows FS). Early dev folders were named `Gifts/`; that was normalized before release.

### 🎁 Gift roster (excerpt)

The pack ships **86** E.G.O Gifts spanning the *Limbus Company* main story and events. A sampler:

- Ardent Flower, Ashes to Ashes, Black Sheet Music, Blue Zippo Lighter
- Brilliant Vestige, Twinkling Vestige, Faint Vestige, Dark Vestige
- Broken Compass, Cask Spirits, Chief Butler's Secret Arts
- Clear Mirror & Calm Water, Cold Illusion, CQC Manual, Crystallized Blood
- Distant Star, Dreaming Electric Sheep, Dueling Manual Book 3, Ebony Brooch
- Emerald Elytra, Finifugality, Flower Mound, Frozen Cries, Golden Urn
- La Manchaland All-Day / Standard Pass, Mask of the Parade, Moon in the Water
- Mental Corruption (Boosting) Gas, Oracle, Lunacy, Phantom Pain
- Piece of a Torn Summer, Piece of a Crumbled Egg, Piece of Relationship
- Plume of Proof, Rags, Rest, Ruin, Smoking Gunpowder, Sour Liquor Aroma
- Strange Glyph Talisman, Tangled Bones, Tenacity Bolus, Book of Vengeance
- **Thread (redrawn in v2.6)**, **Lunacy (redrawn in v2.6)**, Trauma Shield, Trial Plan Guide … and more.

Full name mapping (EN ⇄ Traditional Chinese) lives in the [main plugin repo](https://github.com/EvansGoethe/Limbus-E.G.O-Gifts) source & config.

### 📥 Installation

**Option 1 — auto-served by the plugin (recommended).** The plugin pushes the pack to every player on join. No client-side work needed.

**Option 2 — manual.** Grab the latest `.zip` from [Releases](https://github.com/EvansGoethe/Limbus_E.G.O_Gifts_plugin_ResourcePack/releases), drop it into `.minecraft/resourcepacks/`, enable in-game.

**Option 3 — build it yourself.** `git clone` this repo, then zip the **contents** of `assets/`, `pack.mcmeta`, `pack.png` (without the outer folder) into a `.zip`.

### 🚀 Release workflow

- Each texture / model change → new Release (e.g. `v2.6`), upload the packed `.zip`.
- Update `PACK_URL` and `PACK_HASH` (SHA-1) in the plugin's main class (`LimbusEGOGift.java`).

### 📜 License / credits

- See `LICENSE.csv`.
- Characters, gift names, and original designs are © **Project Moon / Limbus Company**. This is a non-commercial fan resource pack.
