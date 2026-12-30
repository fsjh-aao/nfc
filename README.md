# 🎫 NFC 學生證闖關券領取系統（GitHub Pages + Firebase Firestore）

專為校園園遊會、校慶闖關、抽獎券發放設計的**極速分散式防重複領取系統**。  
多支 Android 手機同時感應學生證，約 **0.1～0.3 秒**即時判定是否已領取過，完全零冷啟動、免費額度極大、免裝 App。

---

## ✨ 系統特色

1. **多支手機即時同步，絕對不重複領取**
   * 以學生證 NFC 實體卡號（UID）作為 Firestore 唯一主鍵，透過 `runTransaction` 原子交易寫入。
   * 就算兩支手機在同一毫秒逼同一張學生證，也只會放行其中一支，另一支立刻顯示 **「⛔ 你已領取過！（含原領取時間與發放站點）」**。
2. **聲光＋震動＋全螢幕變色（吵雜現場必備）**
   * 🟢 **領取成功**：全螢幕亮綠 ＋ 清脆叮咚聲 ＋ 短震動（1.6 秒自動恢復待刷）。
   * 🔴 **已領取過**：全螢幕亮紅 ＋ 低音警告雙響 ＋ 長連震（顯示幾點幾分在哪個站點領過）。
   * 內建 **2.5 秒同卡防抖**：避免卡片貼在手機背面太久，剛領完就被自己誤報「已領取過」。
3. **跨裝置相容＋手動備援**
   * **Android 手機（Chrome）**：免裝 App，點「啟動 NFC 感應」直接貼學生證。
   * **iPhone / 筆電 / 忘帶學生證**：內建手動輸入學號與 USB 桌用 NFC 讀卡機（HID 模擬鍵盤）輸入框，共用同一份雲端防重複資料庫。
4. **免清資料重複使用**
   * 支援在右上角 `⚙️ 設定` 或網址參數切換活動場次代碼（例如 `?event=2026_sports&station=入口A`），也可直接做各站專屬 QR Code 給志工掃開即用。

---

## 🚀 5 分鐘上線步驟

### 步驟一：建立 Firebase Firestore（免費方案）
1. 前往 [Firebase Console](https://console.firebase.google.com/)，點「新增專案」（例如命名 `fsjh-nfc-coupon`）。
2. 左側選單 → **建置 (Build) → Firestore Database** → 點「建立資料庫」：
   * 位置選擇 **`asia-east1`（台灣彰化機房，延遲最低！）**。
   * 先選「以正式版模式啟動」。
3. 切到 Firestore 的 **「規則 (Rules)」** 分頁，將本資料夾中 `firestore.rules` 的內容完整貼上並點 **「發布」**。
4. 點左上角齒輪 → **「專案設定」** → 捲到下方「您的應用程式」→ 點 `</>`（網頁）圖示新增一個網頁應用程式，複製裡面的 `firebaseConfig` 物件。

### 步驟二：貼上設定到 `index.html`
打開本資料夾的 `index.html`，找到約第 420 行的 `FIREBASE_CONFIG`，把剛才複製的 6 個欄位貼進去：

```javascript
const FIREBASE_CONFIG = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

### 步驟三：放上 GitHub Pages（取得免費 HTTPS 網址）
1. 在 GitHub 建立一個新的 Repository（例如 `nfc-coupon`，設為 Public 即可免費開啟 Pages）。
2. 將修改好的 `index.html` 上傳（或 `git push`）到該 Repo 的 `main` 分支根目錄。
3. 到該 Repo 的 **Settings → Pages**：
   * Source 選 `Deploy from a branch`
   * Branch 選 `main` / `/ (root)` → 按 **Save**。
4. 等約 1 分鐘即會取得 HTTPS 網址，例如：  
   `https://<你的帳號>.github.io/nfc-coupon/`

---

## 📱 現場使用小技巧

* **各站點快捷網址（可直接轉成 QR Code 貼在工作證上）**：
  * 入口 A：`https://<你的帳號>.github.io/nfc-coupon/?event=2026_fair&station=入口A`
  * 入口 B：`https://<你的帳號>.github.io/nfc-coupon/?event=2026_fair&station=入口B`
* **手機感應位置**：大部分 Android 手機的 NFC 天線在**背面中上方（鏡頭附近）**，開工前請志工先拿自己悠遊卡／學生證試刷一次抓手感。
* **活動結束核銷**：任一支手機點右上角 `⚙️ 設定 / 匯出` → **`📥 匯出全場 CSV`**，即可下載完整領取清冊（含卡號、站點、領取時間）。
* **先試掃 NFC 再綁 Firebase**：在還沒填入 `FIREBASE_CONFIG` 之前，把 `index.html` 放上 GitHub Pages 就會自動進入「本機測試模式」，可以先拿 Android 手機試掃學生證確認讀卡順暢！
