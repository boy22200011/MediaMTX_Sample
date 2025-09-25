# MediaMTX 播放器（Vue 版 + docker-compose 一鍵啟動）

此專案以「啟動 MediaMTX 服務」為主，並提供一個「僅供測試用」的前端播放器介面；播放器不會將 RTSP 串流註冊到 MediaMTX，它只用來驗證既有路徑的直播/回放是否可用。

此專案提供 MediaMTX 的前端測試介面與 docker-compose 一鍵啟動：
- 直播（HLS）播放、WebRTC 連結顯示
- 回放區段查詢、回放播放、片段下載（Blob 下載）
- 多攝影機清單（localStorage 保存）、JSON 匯出/匯入
- 截圖、縮圖牆、操作日誌（時間戳/自動滾動/去重）

靜態網頁服務會隨 docker-compose 一起啟動，透過 `http://<HOST>:8099` 存取 `player-vue.html`。

## 一鍵啟動
1) 調整 `mediamtx.yml`（必要時）

2) 啟動服務
```bash
docker compose up -d
```

3) 開啟瀏覽器：`http://<HOST>:8099`

4) 左側新增攝影機並設定：
- 協定：`http` / `https`
- 伺服器：MediaMTX 主機（IP/網域）
- 埠：HLS 8888、WebRTC 8889、Playback 9996（可調整）
- 路徑：直播 `live path`，回放 `record path`（例如 `cam_live` / `cam_source`）

## 回放 API 與時區
- 查詢區段：`/list?path=<path>&start=<RFC3339>&end=<RFC3339>`
- 取片播放/下載：`/get?path=<path>&start=<RFC3339>&duration=<seconds>`

時間格式（RFC3339）：
- 預設使用 UTC（Z），例如 `2025-09-25T07:50:00Z`（適合 MediaMTX 在 Linux/UTC+0）
- 亦可切換本地偏移（如 `+08:00`），例如 `2025-09-25T15:50:00+08:00`
- 頁面有「使用 UTC」勾選可切換；請依你的 MediaMTX 時區規格選擇

## 透過 Control API 新增路徑（錄影與 Web 直播）
以下示範使用 9997 Control API 動態新增兩條路徑：
- `cam_source`：來源為攝影機 RTSP，啟用 record，持續錄影（供回放用）
- `cam_live`：來源轉接自 `cam_source`，啟用 `sourceOnDemand`（供 Web 端 HLS/WebRTC 播放）

請依你的環境替換 `host`、`source`、認證資訊。

新增錄影用路徑（cam_source）：
```bash
curl --location 'http://<HOST>:9997/v3/config/paths/add/cam_source' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <BASE64(admin:password)>' \
  --data-raw '{
    "source": "rtsp://<USER>:<PASS>@<CAM_IP>:554/rtsp/streaming?channel=01&subtype=1",
    "rtspTransport": "tcp",
    "record": true,
    "sourceOnDemand": false
}'
```

新增 Web 播放用路徑（cam_live，從本機 8554 取 `cam_source`）：
```bash
curl --location 'http://<HOST>:9997/v3/config/paths/add/cam_live' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <BASE64(admin:password)>' \
  --data-raw '{
    "source": "rtsp://127.0.0.1:8554/cam_source",
    "rtspTransport": "tcp",
    "sourceOnDemand": true
}'
```

欄位說明：
- `source`：路徑的上游來源。`cam_source` 指向攝影機；`cam_live` 指向本機 RTSP 的 `cam_source`。
- `rtspTransport`：`tcp` 通常較穩定。
- `record: true`：啟用錄影（對應 Playback 伺服器 9996）。
- `sourceOnDemand`：只有在有人觀看時才向上游取流（適合 Web 端 live）。

與前端欄位對應（`player-vue.html`）：
- 直播路徑（live path）：`cam_live`
- 回放路徑（record path）：`cam_source`

注意事項：
- `Authorization` 採 Basic Auth，內容為 `base64(username:password)`；請與你的 MediaMTX 設定一致。
- 開放必要埠位：HLS 8888、WebRTC 8889/8189、Playback 9996、Control API 9997。
- 若你以 `docker-compose` 啟動，埠位已在 compose 中對外映射。

## 下載行為（避免直接在分頁開啟）
- 使用 Fetch 取得 Blob，以 Object URL 觸發下載（副檔名 `.mp4`）
- 若被 CORS 阻擋，會自動以新分頁開啟 URL
- 若瀏覽器阻擋自動下載，請允許此網站自動下載或在網址列允許下載彈出視窗

## 服務埠對照（docker-compose）
- 8554：RTSP（TCP/UDP）
- 1935：RTMP
- 8888：HLS
- 8889：WebRTC HTTP
- 8189：WebRTC ICE（UDP）
- 9996：Playback（回放）
- 9997：Control API
- 9998：Metrics
- 8099：前端測試頁（Nginx 靜態站台）

## 檔案
- `player-vue.html`：Vue 3 + Hls.js，前端單頁
- `docker-compose.yml`：包含 MediaMTX 與 Nginx（8099）的服務
- `mediamtx.yml`：MediaMTX 伺服器設定
- `player.html`：原始純 JS 版本（對照用）

## 瀏覽器與相容性
- 建議使用 Chrome/Edge/Safari/Firefox 最新版
- HLS：Safari 原生支援，其餘瀏覽器透過 Hls.js 播放
- 自動播放若被阻擋，請手動按播放或允許自動播放

## 常見問題
- 回放時間偏移：請切換「使用 UTC」或改用本地偏移，依後端規格
- CORS：請確保 Playback/HLS/WebRTC 已允許跨域或走同網域反向代理

