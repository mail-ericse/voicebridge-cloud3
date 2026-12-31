# 聲音之橋 VoiceBridge Cloud

![VoiceBridge logo](https://share.leleai.bond/f/JQ8VGAN6)

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/lcyeric123/VoiceBridge-Cloud)

開源配音翻譯工具雲端版：貼上影片鏈接，用你自己 Kaggle 顯卡橋接，
全自動下載、拆音、STT、分講者、翻譯、原聲克隆配音、合成。

## 部署
1. Cloudflare 新增 Workers，連接 GitHub，選擇本項目，確認。
2. 建立 Cloudflare 數據庫（D1），綁定到 Workers，影片同任務存入數據庫。
3. 首次使用：歡迎 → 用戶協議 → 綁定 Kaggle API → 安裝筆記本 `voicebridge` → 完成。

## 主界面
左上角 logo、設定、任務列表、右下角橙色加號生成新任務；
進階選項：翻譯路線、畫質 1080/720、顯卡數量、開啓動畫、水印、唱歌保留原唱。

## 架構
Workers 界面/用戶/排隊，D1 數據庫存用戶、任務、成片；
顯卡橋接派用戶自己 Kaggle 筆記本，模型存 Kaggle 硬盤掛載，用完熄機唔燒額度。

Apache-2.0 開源。主項目：https://github.com/lcyeric123/VoiceBridge

登錄：只用密碼，喺 Cloudflare 變數設定 `PASSWORD`，唔需要用戶名稱。

## D1 數據庫變數點弄
1. Cloudflare 左邊選單 → Workers & Pages → D1 SQL Database → Create database。
2. 數據庫名稱填 `voicebridge`，按 Create。
3. 入 Workers 項目 → Settings → Bindings → Add binding → D1 database。
4. Variable name（變數名）填 `DB`，D1 database 揀 `voicebridge`，按 Deploy/Save。
5. 之後程式用 `env.DB` 存任務同影片記錄。
唔好將 database_id 寫入 GitHub，綁定喺 Cloudflare 後台做就得。

## 密碼變數
Workers 項目 → Settings → Variables and Secrets → Add variable：
名稱 `PASSWORD`，值自己定一個密碼。登錄只用密碼，唔需要用戶名稱。
