# 條碼掃描器(Android Chrome 網頁版)

用 Android 手機的 Chrome 開啟網頁,就能用相機掃描 1D / 2D 條碼並顯示內容,不需要安裝 App。

- 只有一個檔案:`index.html`(HTML + CSS + JavaScript),不需任何外部函式庫或建置工具
- 辨識引擎:Chrome 內建的 [Barcode Detection API](https://developer.mozilla.org/docs/Web/API/Barcode_Detection_API)(`BarcodeDetector`)
- 掃描與辨識都在手機上完成,不會上傳影像或條碼內容

## 支援的條碼

| 類型 | 格式 |
|---|---|
| 1D | Code 128、Code 39、Code 93、Codabar、EAN-13、EAN-8、ITF、UPC-A、UPC-E |
| 2D | QR Code、Data Matrix、PDF417、Aztec |

實際支援的格式由手機決定,程式會自動略過不支援的格式。

## 使用條件

| 條件 | 說明 |
|---|---|
| 裝置 | Android 手機 |
| 瀏覽器 | **Chrome**(或 Edge 等同樣支援 `BarcodeDetector` 的 Chromium 瀏覽器)。Firefox 不支援 |
| 開啟方式 | **必須以 `https://` 開啟**。Chrome 只允許安全連線的網頁使用相機,直接開啟手機裡的檔案(`file://`)無法掃描 |

## 使用方式

1. 用 Android Chrome 開啟部署好的網址(例如 `https://你的網站/index.html`)。
2. 按「📷 掃描」。第一次使用時 Chrome 會詢問相機權限,請選「允許」。
3. 把條碼對準畫面中的綠框。辨識成功時手機會震動,自動回到主畫面並顯示內容。
4. 要再掃一次就再按「📷 掃描」。
5. 掃描中按「取消」或手機的返回鍵,可以關閉相機回到主畫面。

掃描技巧:手機與條碼保持約 10~20 公分;1D 條碼盡量與畫面保持水平;光線不足時盡量移到明亮處。

## 部署

網頁只有 `index.html` 一個檔案,放到任何 **https** 網站都能使用。

### 方法一:GitHub Pages(免費)

1. 在 GitHub 建立一個 repository,上傳 `index.html`。
2. 進入 repository 的 Settings → Pages。
3. Source 選 `Deploy from a branch`,Branch 選 `main`、資料夾選 `/ (root)`,按 Save。
4. 約一分鐘後,網址會顯示在同一頁,格式為 `https://<帳號>.github.io/<repository 名稱>/`。

> GitHub Pages 的免費方案必須是公開 repository。網頁中沒有任何機密資料,但網址任何人都能開啟。

### 方法二:公司內部的 https 伺服器

把 `index.html` 複製到伺服器的網站目錄即可(IIS、Nginx、Apache 皆可)。伺服器必須使用有效的 https 憑證,手機才能開啟相機。

### 開發時在手機上測試(不需部署)

Chrome 也允許 `http://localhost` 使用相機,可以用 USB 線把電腦的本機伺服器轉給手機:

1. 手機開啟「開發人員選項」中的「USB 偵錯」,用 USB 線接上電腦。
2. 在本專案資料夾啟動本機伺服器(需安裝 Python):
   ```powershell
   python -m http.server 8080
   ```
3. 另開一個視窗,把手機的 8080 埠轉到電腦(`adb` 位於 Android SDK 的 `platform-tools` 資料夾):
   ```powershell
   adb reverse tcp:8080 tcp:8080
   ```
4. 在手機 Chrome 開啟 `http://localhost:8080/index.html`。
5. 在電腦 Chrome 開啟 `chrome://inspect`,可以看到手機網頁的 Console 與錯誤訊息。

## 可調整的參數

位於 `index.html` 的 `<script>` 開頭:

| 參數 | 預設 | 說明 |
|---|---|---|
| `FORMATS` | 1D + 2D 共 13 種 | 要辨識的格式。**只保留實際用到的格式**(例如只留 `'code_128'`)是提升速度與準確度最有效的方法 |
| `CAMERA_WIDTH` / `CAMERA_HEIGHT` | `1920` / `1080` | 相機解析度的理想值。條碼很細時可試 `3840` / `2160`;手機發熱時改 `1280` / `720` |
| `DETECT_INTERVAL_MS` | `100` | 兩次辨識之間的間隔(毫秒)。數字越小反應越快,但較耗電 |

## 程式運作說明

```
按「掃描」
  → getDetector():檢查 https、BarcodeDetector 是否存在,建立辨識器(只保留手機支援的格式)
  → getUserMedia():開啟後鏡頭,並嘗試開啟連續自動對焦
  → 顯示全螢幕相機畫面,加入一筆瀏覽記錄(讓返回鍵等同取消)
  → detectLoop():每 DETECT_INTERVAL_MS 毫秒對影像呼叫 detector.detect()
  → 辨識到條碼:onDetected() 震動、顯示內容 → stopScan() 關閉相機
```

| 函式 | 作用 |
|---|---|
| `getDetector()` | 檢查執行環境,建立並快取 `BarcodeDetector`;不支援時拋出說明錯誤 |
| `startScan()` | 開啟相機、顯示掃描畫面、開始辨識迴圈 |
| `detectLoop()` | 對目前畫面辨識一次;沒結果就排程下一次 |
| `onDetected(value)` | 震動、顯示結果、返回主畫面 |
| `stopScan()` | 停止辨識迴圈、關閉相機、隱藏掃描畫面 |
| `cameraErrorMessage(err)` | 把相機錯誤(權限被拒、找不到相機、相機被佔用)轉成中文訊息 |

其他行為:

- 掃描中切換到其他 App 或關閉螢幕,會自動停止掃描並釋放相機。
- 綠色框只是對位引導,辨識範圍是整個相機畫面。

## 常見問題

| 訊息或現象 | 原因與解法 |
|---|---|
| 「請以 https:// 開啟本網頁才能使用相機」 | 用 `http://`(非 localhost)或 `file://` 開啟。請改用 https 網址 |
| 「此瀏覽器不支援條碼辨識,請使用 Android 版 Chrome」 | 瀏覽器沒有 `BarcodeDetector`,例如 Firefox、iPhone、電腦版 Chrome。請改用 Android Chrome |
| 「相機權限被拒絕」 | 曾拒絕權限。在 Chrome 網址列左側的圖示 → 權限 → 相機,改為允許 |
| 「相機正被其他程式使用中」 | 關閉其他正在使用相機的 App 後再試 |
| 掃不到或很慢 | 縮減 `FORMATS` 只留實際用到的格式;調整距離與光線 |
