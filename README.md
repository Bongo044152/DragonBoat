# 龍舟專題（DragonBoat）

用影片分析龍舟划槳：偵測槳的兩個端點，算出入水／出水角度與回槳時間，並在網站上呈現（NDHU 專題）。

## 想知道什麼，看哪裡

| 想知道 | 看這裡 |
|---|---|
| **現在做到哪、誰要做什麼** | [STATUS.md](/STATUS.md) |
| 時間軸與甘特圖（給教授看） | [docs/timeline/](/docs/timeline/README.md) |
| 每個人做了什麼 | [docs/timeline/people.md](/docs/timeline/people.md) |
| 系統怎麼運作、名詞定義、報告要求 | [docs/project/overview.md](/docs/project/overview.md) |
| 為什麼這樣決定 | [docs/adr/](/docs/adr/README.md) |
| 會議紀錄 | [docs/meeting/](/docs/meeting/README.md) |
| 每週發生了什麼 | [docs/reports/](/docs/reports/README.md) |

## 相關連結

| 項目 | 位置 |
|---|---|
| 展示網站 | <https://www.dragon.bongo.men/> |
| 網站程式與網站待辦 | [dragon-boat-website](https://github.com/Bongo044152/dragon-boat-website) |
| 模型實驗紀錄與決策 | [dragon_yolo_indoor_exp](https://github.com/Bongo044152/dragon_yolo_indoor_exp) |
| 權重 | [ndhu411321220/dragonboat-weights](https://huggingface.co/ndhu411321220/dragonboat-weights) |
| 資料集 | [ndhu411321220/dragonboat-dataset](https://huggingface.co/datasets/ndhu411321220/dragonboat-dataset) |

## 目錄

```
├── STATUS.md          # 現況與待辦（待辦只寫在這裡）
├── docs/
│   ├── timeline/      # 里程碑、甘特圖、分工紀錄
│   ├── project/       # 系統總覽
│   ├── adr/           # 決策紀錄
│   ├── meeting/       # 會議紀錄索引
│   ├── reports/       # 週彙整
│   └── references/    # 前屆成果
├── tasks/             # 任務說明（龍舟期）
├── notebooks/         # 起步用的參考 notebook
└── archive/           # 舊題目時期（11-12 以前）
```

## 更新方式

STATUS、甘特圖、分工紀錄與週彙整由 bot 每週五依 Discord、會議紀錄與各 repo 整理，**先在 Discord 給草稿，同意後才開 PR**。寫錯或漏記，直接在 Discord 跟 bot 說。

## 協作規則

1. Discord 負責討論，一議題一個 Thread。
2. 沒有寫進 `docs/adr/` 或 `STATUS.md` 的決定，視為還沒決定。
3. 每個任務先寫完成條件再開工。
4. 產出要進 repo 或 Hugging Face，任務才算完成。
5. 每項資訊只有一個家，其他地方放連結。

權重與資料集放在 Hugging Face，不放在本 repo。含真人人臉的資料不公開。
