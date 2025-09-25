# MediaMTX 前端播放器（Vue 版）

這個專案提供一個基於 Vue 3 的純前端播放器頁面，用來操作 MediaMTX：
- 多攝影機清單維護（本地儲存）
- 直播（HLS）播放與 WebRTC 連結顯示
- 回放區段查詢、回放播放、片段下載（Blob 下載）
- 截圖與縮圖牆、操作日誌

主要頁面：`player-vue.html`

## 功能總覽
- 攝影機清單：新增/編輯/刪除、JSON 匯出/匯入（localStorage 保存）
- 播放直播：使用 Hls.js（或 Safari 原生 HLS）
- WebRTC：顯示可點擊連結在新分頁開啟
- 回放：
  - 查詢區段：`/list?path=...&start=...&end=...`
  - 播放/下載片段：`/get?path=...&start=...&duration=...`
  - 時區切換：「使用 UTC」勾選時送出 `Z`（UTC+0），否則送本地偏移（如 `+08:00`）
  - 下載採用 Fetch Blob，避免瀏覽器直接開啟影片頁面
- 截圖：從 `<video>` 擷取畫面為 PNG，並顯示縮圖
- 日誌：顯示操作紀錄（時間戳、去重、滾動到底）

## 快速開始
1. 準備 MediaMTX（已開啟以下服務）
   - HLS：預設 `http(s)://<HOST>:8888/<livePath>/index.m3u8`
   - WebRTC：預設 `http(s)://<HOST>:8889/<livePath>`
   - Playback：`http(s)://<HOST>:9996`
2. 直接以瀏覽器開啟 `player-vue.html`
3. 在左側新增一台攝影機，填入：協定、主機、HLS/WebRTC/Playback 埠、直播路徑、回放路徑
4. 直播：按「播放直播」
5. 回放：
   - 設定開始/結束時間或開始時間與下載秒數
   - 根據 MediaMTX 實際需求切換「使用 UTC」
   - 「列出區間」查詢；「播放回放」在頁面播放；「下載片段」以 Blob 方式直接下載

## 參數與時區
- 預設使用 UTC（Z）送出回放時間，以符合 MediaMTX 在 Linux（UTC+0）環境常見配置。
- 若你的 MediaMTX 文件建議使用本地帶偏移（如 `+08:00`），關閉「使用 UTC」即可。
- RFC3339 範例：
  - UTC：`2025-09-25T07:50:00Z`
  - 本地 +08：`2025-09-25T15:50:00+08:00`

## 下載行為
- 下載改為以 Fetch 取得二進位 Blob，再以 Object URL 觸發瀏覽器下載。
- 若遇到 CORS 阻擋，會自動退回以新分頁開啟 URL；若伺服器回應 `Content-Disposition: attachment`，瀏覽器也會直接觸發下載。
- 若瀏覽器阻擋自動下載，請允許此網站自動下載或在網址列允許下載彈出視窗。

## 設定說明
- 攝影機欄位：
  - 協定：`http` / `https`
  - 伺服器：IP 或網域
  - HLS/WebRTC/Playback 埠：預設分別 8888/8889/9996，可依實際調整
  - 直播路徑（live path）：例如 `cam_live`
  - 回放路徑（record path）：例如 `cam_source`

## 檔案結構
- `player-vue.html`：主頁面（Vue 3 + Hls.js，無打包，CDN 直載）
- `player.html`：原始純 JS 版本（供參考）
- `mediamtx.yml`、`docker-compose.yml`：與 MediaMTX 環境相關（如需要）

## 相容性
- 建議使用現代瀏覽器（Chrome/Edge/Safari/Firefox 最新版）
- HLS：Safari 原生支援；其他瀏覽器透過 Hls.js

## 常見問題
- 播放無法自動開始：瀏覽器自動播放政策所致，請手動按播放或允許自動播放。
- CORS 問題：請確認 Playback/HLS/WebRTC 服務已允許跨域或改為相同網域/反向代理。
- 回放時差 8 小時：切換「使用 UTC」或改用本地帶偏移，依後端規格為主。

## 授權
此專案為內部用途樣板，未特別指定授權。如需外部開源，請補上授權條款。
