# My Little Budget — App 打包專案 (Android / iOS)

這是用 Capacitor 包裝好的專案。App 內容在 `www/index.html`（完全離線，資料存在手機本機）。
Logo 與圖示在 `logo/` 和 `assets/`。

## Android（APK）— 最簡單：用 GitHub 雲端打包，不用裝任何東西
1. 在 GitHub 建一個新倉庫，把整個資料夾上傳（保留 `.github` 資料夾）。
2. 到倉庫的 Actions → "Build Android APK" → Run workflow。
3. 約 5–10 分鐘後，在該次執行頁面底部的 Artifacts 下載 `MyLittleBudget-debug-apk`，解壓得到 .apk，傳到手機安裝（需允許「安裝未知來源應用」）。
   這是除錯版 APK，可自用安裝；要上架 Google Play 需另做簽名的 AAB。

### 或在自己電腦打包（需 Node 18+、Android Studio）
```
npm install
npm run android
npx cap open android      # Android Studio → Build → Build APK(s)
```

## iOS（需要 Mac + Xcode；上架或裝到真機需要 Apple Developer 帳號）
```
npm install
npm run ios
npx cap open ios          # Xcode → 選擇 Team → Run / Archive
```
沒有 Mac 的話，可用雲端 Mac 打包服務（例如 Codemagic、Appflow），上傳這個專案即可。

## 之後改 App 內容
修改 `www/index.html` 後執行 `npx cap sync` 再重新打包即可。
## 注意
- 資料存在 App 本機；換手機請先用 App 內「備份 / 還原」複製 JSON。
- App 識別碼 `com.mylittlebudget.app` 可在 `capacitor.config.json` 修改。
