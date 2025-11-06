# Scratch Blocks 開發環境設定指南

## 專案概述
Scratch Blocks 是一個基於 Google Blockly 的視覺化程式設計庫，用於建立創意計算介面。這是 MIT Scratch 團隊的官方積木編輯器。

## 快速開始

### 1. 基本執行
```bash
# 安裝相依套件
npm install

# 建置專案（會有一些警告，但不影響使用）
npm run prepublish

# 啟動本地伺服器
python3 -m http.server 8080
```

### 2. 訪問示範頁面

專案包含多個示範頁面：

- **基本示範**: http://localhost:8080/demo.html
- **獨立執行版**: http://localhost:8080/demo-standalone.html  
- **完整匯出版**: http://localhost:8080/demo-export.html （推薦）

## 主要功能

### 積木編輯器
- 拖放式視覺化程式設計
- 支援垂直和水平兩種積木排列方式
- 內建多種積木類別：動作、外觀、聲音、事件、控制、偵測、運算

### 執行環境
- 簡化版 Scratch VM 實作
- 即時執行積木程式
- 視覺化舞台顯示執行結果
- 執行輸出控制台

### 匯出功能
- **Scratch 3.0 (.sb3)**: 可匯入 Scratch 編輯器的專案檔
- **XML**: Blockly 原生格式，可儲存和載入
- **原始碼檢視**: JavaScript、JSON、XML 三種格式

## 檔案結構

```
scratch-blocks-develop/
├── dist/                 # 編譯後的檔案
│   ├── horizontal.js    # 水平積木版本
│   └── vertical.js      # 垂直積木版本
├── blocks_common/       # 共用積木定義
├── blocks_vertical/     # 垂直積木定義
├── blocks_horizontal/   # 水平積木定義
├── core/               # 核心程式碼
├── media/              # 媒體資源（圖示、聲音）
├── msg/                # 多語言訊息
├── gh-pages/           # GitHub Pages 資源
│   └── playgrounds/    # 測試遊樂場
├── demo.html           # 基本示範頁面
├── demo-standalone.html # 獨立執行版本
└── demo-export.html    # 完整匯出版本
```

## 開發說明

### 建置系統
- 使用 Python `build.py` 進行建置
- Webpack 打包 JavaScript 模組
- Google Closure Compiler 進行程式碼壓縮

### 已知問題與解決方案

1. **建置警告**
   - SyntaxWarning: 可以忽略，不影響功能
   - Java Runtime 錯誤: 使用遠端編譯器即可

2. **積木無法顯示**
   - 確保使用正確的 HTML 檔案（demo-export.html）
   - 檢查瀏覽器 Console 是否有錯誤

3. **媒體資源載入失敗**
   - 確保 media/ 資料夾存在
   - 檢查路徑設定是否正確

## 進階功能

### 自訂積木
```javascript
// 定義新的積木類型
Blockly.Blocks['my_custom_block'] = {
  init: function() {
    this.jsonInit({
      "type": "my_custom_block",
      "message0": "自訂功能 %1",
      "args0": [{
        "type": "input_value",
        "name": "VALUE",
        "check": "Number"
      }],
      "previousStatement": null,
      "nextStatement": null,
      "colour": "#FF6B6B"
    });
  }
};
```

### 整合 Scratch VM
專案包含簡化版 VM 實作，支援：
- 基本動作控制（移動、轉向）
- 外觀控制（說話、顯示/隱藏）
- 流程控制（等待、重複）
- 事件處理（綠旗點擊）

### 匯出格式說明

#### Scratch 3.0 JSON 結構
```json
{
  "targets": [{
    "blocks": {
      "block_id": {
        "opcode": "motion_movesteps",
        "inputs": {
          "STEPS": [1, "10"]
        },
        "fields": {},
        "next": "next_block_id",
        "parent": null,
        "topLevel": true
      }
    }
  }]
}
```

## 測試與除錯

### 快捷鍵
- `Ctrl + Enter`: 執行程式
- `Esc`: 停止執行

### 除錯工具
1. 瀏覽器開發者工具 Console
2. 執行輸出視窗
3. JSON 檢視器查看積木結構

## 相關資源

- [官方 GitHub](https://github.com/scratchfoundation/scratch-blocks)
- [Scratch Wiki](https://en.scratch-wiki.info/wiki/Scratch_Blocks)
- [Blockly 文件](https://developers.google.com/blockly)
- [Scratch VM](https://github.com/scratchfoundation/scratch-vm)

## 常見問題

**Q: 如何將積木程式匯入真正的 Scratch？**
A: 使用 demo-export.html 的「匯出 .sb3」功能，但注意這是簡化版，可能需要在 Scratch 中調整。

**Q: 為什麼積木無法執行？**
A: 確認已點擊綠旗按鈕，並檢查是否有「當綠旗被點擊」事件積木。

**Q: 可以新增自訂積木嗎？**
A: 可以，參考「自訂積木」章節的程式碼範例。

**Q: 支援哪些瀏覽器？**
A: 現代瀏覽器皆支援（Chrome、Firefox、Safari、Edge）。

## 維護說明

定期更新相依套件：
```bash
npm update
```

重新建置：
```bash
python3 build.py
npm run prepublish
```

## 授權
Apache License 2.0 - MIT Scratch Team