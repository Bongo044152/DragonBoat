# 龍舟專題

> 本 repo 原名 Facial_recognition（舊題目：人臉防偽），12-19 改名為 DragonBoat，目前是龍舟專題的文件庫。現況見 [STATUS.md](/STATUS.md)。

## 從哪裡開始

| 想知道 | 對應位置 |
|---|---|
| 現在的任務與進度 | [`STATUS.md`](/STATUS.md) |
| 為什麼這樣決定 | [`docs/adr/`](/docs/adr/) |
| 實驗做了什麼、結果如何 | [`tasks/`](/tasks/) |
| 階段彙整 | [`docs/reports/`](/docs/reports/) |
| 跟助教開會的會議紀錄 | [`docs/meeting/`](/docs/meeting/README.md) |

## 目錄結構

```
├── README.md
├── STATUS.md                # 任務表、待議
├── docs/
│   ├── adr/                 # 決策紀錄
│   ├── meeting/             # 跟助教開會的會議紀錄
│   └── reports/             # 階段彙整
├── tasks/
│   └── T-xxx/               # 一任務一資料夾
└── src/                     # 可能的原始碼
```

## 協作規則

1. Discord 負責討論，一議題一個 Thread。
2. 沒有寫進 `docs/adr/` 或 `STATUS.md` 的決定，視為還沒決定。
3. 每個任務先寫完成條件再開工。
4. 產出要進 repo 或 Hugging Face，任務才算完成。
5. 每項資訊只有一個家，其他地方放連結。

## 執行方式

TODO：待 `src/` 的技術選型與目錄定案後補上。

## 連結

- 展示網站：<https://www.dragon.bongo.men/>（程式碼：[Bongo044152/dragon-boat-website](https://github.com/Bongo044152/dragon-boat-website)）
- 室內龍舟實驗：[Bongo044152/dragon_yolo_indoor_exp](https://github.com/Bongo044152/dragon_yolo_indoor_exp)
- 室內模型 YOLOv11-pose 權重：[ndhu411321220/dragonboat-weights](https://huggingface.co/ndhu411321220/dragonboat-weights)
- 室內資料集：[ndhu411321220/dragonboat-dataset](https://huggingface.co/datasets/ndhu411321220/dragonboat-dataset)
<!-- - 需求文件：[`docs/requirements/`](/docs/requirements/) -->

權重與資料集放在 Hugging Face，不放在本 repo。
含真人人臉的資料不公開。
