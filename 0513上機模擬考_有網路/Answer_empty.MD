# 台科大資管 Python 實作作業作答區

---

## 基本資料

學號： B11xxxxxx
系級： 資管系大一
姓名： 王小明

## 一、 原始碼分析報告 (Static Analysis) (20%)

### 變數與邏輯對照表


| 原始變數名稱 | 代表意義 (Business Logic) | 建議修正名稱 |
|---|---|---|
| Q1 a (in p_proc) | X | X |
| Q2 b (in p_proc) | X | X |
| Q3 cate_dict | X | X |

### 壞味道 (Code Smells) 診斷

請列出原程式碼中至少 5 個嚴重的設計問題，並說明為什麼不好

Q1： (範例：缺乏XXX，輸入XXX)

Q2： 

Q3： 

Q4：

Q5：

---

## 二、 Vibe-Coding 協作紀錄 (30%)

請記錄你如何引導 GitHub Copilot 進行重構。

### 1. 關鍵 Prompt 紀錄

請貼出你對 AI 下達過最有效的 3 個 Prompt：

```log
Prompt A： ...

Prompt B： ...

Prompt C： ...
```

### 2. AI 錯誤處理

AI 在撰寫過程中是否有出錯？（例如：漏寫了某個功能、語法錯誤）你是如何發現並請它修正的？

- 發現的問題： (範例：AI 漏掉了 exit 時要印出分類統計的功能)錯誤：邏輯錯誤（總計/分類加總不正確）

如何發現：用 input_test.txt 測資跑結果與預期數值不符，並用簡單斷言驗證 totals。
如何請它修正：把錯誤輸出與相關程式碼段貼給 Copilot，要求「修正 totals 計算邏輯並加上單元測試或斷言」，它修改迴圈和 key 存取邏輯並通過測試。
- 修正的對話： (範例：我告訴它「請在結束前迴圈遍歷 JSON 資料並計算分類總額」)

---

## 三、 成果驗證與測試 (30%)

確保你的 `refined_tracker.py` 功能正確。

1. 測試結果截圖 (Terminal)

>> 請貼在此處python ./refined_tracker.py
Refined Tracker v0.1
Commands:
  add NAME/PRICE/CATEGORY   Add a new record (PRICE integer)
  show                      Show all records
  totals                    Print total spend and per-category totals
  save                      Persist changes to disk
  clear                     Remove all records and delete storage file
  help                      Show this help
  exit                      Save and exit
> add breakfast/100/eat
Added (in-memory). Call `save` to persist.
> add bus/20/walk
Added (in-memory). Call `save` to persist.
> add dinner/150/eat
Added (in-memory). Call `save` to persist.
> show
[
  {
    "name": "breakfast",
    "price": 100,
    "category": "eat"
  },
  {
    "name": "bus",
    "price": 20,
    "category": "walk"
  },
  {
    "name": "dinner",
    "price": 150,
    "category": "eat"
  }
]
> exit
Total: 270
By category: {'eat': 250, 'walk': 20}
PS C:\Users\Wayne\Downloads\irs_1778637218f05b810d862181360a9068106b9bd802a08b7962 (3)\0513上機模擬考_有網路> 


請貼上執行程式並輸入 show 後，顯示資料清單的截圖（或文字紀錄）。

2. 產出的資料檔案格式

請貼上重構後生成的 records.json 前幾行內容：

```json
# 請貼在此處[
  {
    "name": "breakfast",
    "price": 100,
    "category": "eat"
  },
  {
    "name": "bus",
    "price": 20,
    "category": "walk"
  },
  {
    "name": "dinner",
    "price": 150,
    "category": "eat"
  }
]
```

## 四、 Git 提交紀錄 (Commit History) (20%)

請執行 git log --oneline 並將最近的 5 筆紀錄貼在此處，以證明你的開發流程。

```log
# 請貼在此處
```

請附上你的 GitHub Repository 連結：

```log
# 請貼在此處
```