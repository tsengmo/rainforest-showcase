# 115 智慧雨林人才計畫｜公開展示頁

【產品網站】（GitHub Pages，建 repo 後啟用） · [下載最新版 APK／EXE](https://github.com/tsengmo/rainforest-showcase/releases/latest) · [所有版本](https://github.com/tsengmo/rainforest-showcase/releases)

長照 AIoT 十八主題（T1–T13、A–E 組）展示：照顧紀錄、活動教案、感測警示、復健遊戲。各主題含儀表板、Android APK、Windows EXE。展示資料為模擬情境，實際照護判斷請以專業人員評估為準。原始碼與計畫文件為私人保存，本 repo 只放展示頁與下載。

## 下載與驗證

1. 到 [最新 Release](https://github.com/tsengmo/rainforest-showcase/releases/latest) 下載 APK／EXE 與 `SHA256SUMS.txt`。
2. Windows PowerShell 比對校驗碼：`Get-FileHash .\檔案名稱 -Algorithm SHA256`
3. 未簽章程式首次執行可能出現 SmartScreen 警告，確認校驗碼相符後選「其他資訊 → 仍要執行」。

## 驗證狀態

- 18 主題儀表板、APK、EXE 連結與檔案完整性已驗證（2026-12-28，18/18 通過）。
- T12／E 組 PIR 感測為實體硬體；其餘感測情境以模擬資料展示，卡片上標示「模擬展示」。
- 韌體未逐一實機驗證，不宣稱實機完成。

## 主題清單

| 主題 | 名稱 |
|---|---|
| T1 | 一次輸入多處輸出照顧紀錄助理 |
| T2 | 活動教案產生器 |
| T3 | 照片篩選與人臉模糊 |
| T4 | 照顧計畫評估知識庫 |
| T5 | SBAR 交班助理 |
| T6 | 多語言照顧助理 |
| T7 | 智慧飲水杯 |
| T8 | 一鍵事件紀錄器 |
| T9 | RFID 點名與跌倒警示 |
| T10 | 姿勢提醒 |
| T11 | Muscle Training Game |
| T12 | 社區獨居關懷感測 |
| T13 | 量測儀表板與報告 |
| A組 | 照顧紀錄與交班 |
| B組 | 飲水與如廁追蹤 |
| C組 | 踏步復健報告 |
| D組 | 評估知識與教案 |
| E組 | T12 社區獨居與偽獨居關懷儀表板（PIR 版） |

## 網站

靜態展示頁，開啟 `index.html` 即可預覽，不需建置工具。

## 授權

MIT License，見 LICENSE（建 repo 時補）。
