# 2027_busan

## 鐵律：景點與餐廳連結

在網頁新增景點或餐廳時，必須同時提供該地點的 Google Maps 和 Naver Map 連結；若使用搜尋連結，須確認搜尋內容對應正確地點。所有地圖連結的顯示文字統一為 `google map`、`naver map`。

Google 地圖連結應使用官方跨平台 Maps URL；搜尋地點時使用 `https://www.google.com/maps/search/?api=1&query=...`，並提供店名或地址。若使用 Place ID，另以 `query_place_id` 傳入，不要把 `place_id` 當作搜尋文字；`query` 仍必須保留，作為找不到 Place ID 時的備用搜尋。

## 地圖嵌入準則

行程頁的路線地圖使用 **Leaflet + OpenStreetMap**，實作在 `index.html` 的 `initRouteMap()`。

1. **函式庫**：從 unpkg 載入 Leaflet 1.9.4（CSS 與 JS），並加上 SRI 驗證。
2. **圖磚**：使用官方 OSM 圖磚 `https://tile.openstreetmap.org/{z}/{x}/{y}.png`，並保留 `© OpenStreetMap contributors` 授權標示。
3. **不要用 `file://` 開啟**：OSM 圖磚政策要求請求帶有 Referer，`file://` 沒有，會顯示 `403 Access blocked`。請改用 `http(s)://` 開啟：
   - 本機預覽：`npx serve`、`python -m http.server` 或 VS Code Live Server，再開 `http://localhost:<port>/`。
   - 正式發布：部署到 GitHub Pages 等 `https://` 網址。
4. **不要換成其他免費圖磚**：CARTO 需要 API key，OSM France HOT 不穩定（HTTP 500），已測試不適用。
5. **地點標示**：用 `L.divIcon` 的編號圖釘加虛線路線，座標為概略值（`dayOneStops`），以 `fitBounds` 自動縮放。
6. **切換日期**：離開含地圖的日子前要 `dayMap.remove()`，避免重複初始化。
7. **Fallback**：Leaflet 載入失敗時顯示 `#route-map-fallback` 的 SVG 示意圖，並提供 Google 地圖連結。
8. **用量限制**：僅供個人小流量使用，不要大量預載或批次下載圖磚。

## 每日行程版面準則

1. **日期導覽**：日期保持在行程卡上方橫向排列，不佔用主卡片左右欄。
2. **桌面版主卡片**：左側固定約 260px，作為有實際資訊的當日摘要，包含日期主題、主要節點數、起點與終點；右側承載時程、地圖與交通等詳細內容。
3. **平板與手機**：寬度 980px 以下日期改為可水平捲動；760px 以下行程卡改為上下單欄，左側摘要縮為頂部橫幅。
4. **整體寬度**：頁面主容體使用寬螢幕上限 1440px，縮小側邊空白並保留 24px 以上外距。
5. **展開細節地圖**：「南浦洞、光復路、BIFF 廣場」展開後嵌入迷你 Leaflet 地圖，並在展開／收合時建立或移除地圖實例，避免重複初始化。

## 換匯指南

「換匯指南」分頁整理南浦洞與西面的換錢所、概略位置及付款提醒；點選分頁後才建立 Leaflet 地圖，可切換區域，並透過店家清單或圖釘開啟 Google 和 Naver 地圖，不另外提供店家或參考網站連結。部分地圖連結以店名或地址搜尋，請核對結果。店家資訊、地址、營業時間與優惠會變動，出發前應再次確認；釜山換錢所的參考地址尤其需要確認。

## 購物行程

「購物行程」分頁優先收錄能接上既定路線的地點：南浦洞（第一天）、Centum City（第二天看展後選配）、東釜山 Outlet（第四天）及西面／田浦住宿周邊。遠離行程的金海 Outlet、釜山大學前與海理團路不列入。每個地點需提供 Google Maps 與 Naver Map 搜尋連結；店址、門市、營業時間、退稅資格及季節折扣均可能變動，應標示出發前確認。