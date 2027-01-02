# 龍舟專題（DragonBoat）

本專題以影像分析龍舟划槳動作：偵測船槳兩端點，計算入水／出水角度與回槳時間，並透過網站呈現分析結果（NDHU 專題）。

## 文件導覽

| 主題 | 文件 |
|---|---|
| **專案現況與待辦事項** | [STATUS.md](/STATUS.md) |
| 專案時程與甘特圖 | [docs/timeline/](/docs/timeline/README.md) |
| 成員分工與貢獻紀錄 | [docs/timeline/people.md](/docs/timeline/people.md) |
| 系統架構、名詞定義與報告要求 | [docs/project/overview.md](/docs/project/overview.md) |
| 決策紀錄 | [docs/adr/](/docs/adr/README.md) |
| 會議紀錄 | [docs/meeting/](/docs/meeting/README.md) |
| 每週進度彙整 | [docs/reports/](/docs/reports/README.md) |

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
├── STATUS.md          # 專案現況與待辦事項（待辦事項統一記錄於此）
├── docs/
│   ├── timeline/      # 里程碑、甘特圖、分工與貢獻紀錄
│   ├── project/       # 系統總覽
│   ├── adr/           # 決策紀錄
│   ├── meeting/       # 會議紀錄索引
│   ├── reports/       # 每週進度彙整
│   └── references/    # 前屆專題成果
├── tasks/             # 任務說明（龍舟專題階段）
├── notebooks/         # 專題初期參考 notebook
└── archive/           # 前期題目資料（11-12 以前）
```

## 更新方式

專案現況、甘特圖、分工紀錄與每週彙整由專題 AI 助理於每週五依 Discord 討論、會議紀錄及各 repo 彙整；**草稿先於 Discord 提交確認，經同意後始建立 PR**。內容如有錯漏，請於 Discord 回報。

## 協作規則

1. Discord 負責討論，一議題一個 Thread。
2. 沒有寫進 `docs/adr/` 或 `STATUS.md` 的決定，視為還沒決定。
3. 每個任務先寫完成條件再開工。
4. 產出要進 repo 或 Hugging Face，任務才算完成。
5. 每項資訊只有一個家，其他地方放連結。

權重與資料集放在 Hugging Face，不放在本 repo。含真人人臉的資料不公開。
