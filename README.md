# WARDEN HOLO HUD (`v1.0.0`)

Next-gen sci-fi holographic visor HUD, **Circular Minimap**, and **Interactive 2D/3D Tactical Map** for **GTFO** (BepInEx 6 IL2CPP), rendered via a zero-lag GPU-accelerated WebView2 overlay (`GTFOHoloOverlay.exe`, auto-launches & closes with `GTFO.exe`).

- **Official Showcase & 20 Live Previews**: https://gtfomod-ctyg.soulnotes.workers.dev/warden-holohud
- **Direct Download (`v1.0.0`)**: [Releases → `WardenHoloHUD-1.0.0.zip`](https://github.com/TABOOPIRE/WardenHoloHUD/releases/tag/v1.0.0)
- **Languages**: 繁體中文 / 简体中文 / English (`F9` instant live switch)

---

## 二十大核心特點（20 Core Features）

1. **全息介面總覽與低血紅光警報** — 整合任務雷達、指南針、ECG 心電圖與低血警示。
2. **2D／3D 全息戰術地圖與右鍵 PIN** — `[V]` 切換 3D/2D、`[Q/E]` 旋轉、`[Z/X]` 傾角與四色標記。
3. **戰術地圖即時同步部署設施** — 已部署自動砲台（含彈藥％）、絆雷與強化劑寶物即時上圖。
4. **終端機公平探索全息顯示** — 遠距顯示 `TERMINAL_???`，走近解鎖真實編號並同步地圖。
5. **Bioscan 掃描與警報波次倒數** — 頂部波次倒數、中央掃描環進度與小隊掃描狀態。
6. **3D 安全門全息狀態標籤** — 視線內顯示區域編號、距離與小隊就緒（絕不透視未揭曉警報）。
7. **全息駭入解鎖介面** — 高對比光柵條、層數指示燈與高亮鎖定區，暗黑環境精準解鎖。
8. **智能開鏡專注模式（ADS）** — 舉槍瞄準自動淡化外圍面板，僅保留關鍵血量與彈藥。
9. **強化劑寶物拾取解碼提示** — 依寶物種類自動變色播報拾取者、關卡熱度與進度。
10. **F9 即時預覽設定選單** — 主題色＋自訂色碼、版面預設、`.whud` 匯出入與三語即時切換。
11. **開鏡準心微型彈藥弧** — 開鏡激戰時於準心旁浮現極簡彈藥弧與殘彈數字。
12. **3D 全息敵人標記（五段自訂）** — 視線外維持 `HOSTILE` 匿名，直視即時解鎖敵種與血條。
13. **3D 資源箱物資卡與全息互動框** — 開箱顯示剩餘物資與次數（零透視），翻新 `[E]` 互動面板。
14. **圓形全息戰術小地圖** — 支援 1.5x 展開放大、20M／28M／38M／50M 四段縮放與透明度自訂。
15. **精簡模式（Minimalist Layout）** — 一鍵切換低干擾極簡佈局，右下角只顯示武器彈藥量及小地圖。
16. **C-Foam 滿膠封門 ＆ 絆雷 3D 標記** — 封門 100% 即時標示距離，同步顯示門旁絆雷警示。
17. **C-Foam 噴膠即時百分比** — 噴膠時即時跳動累積％數，精準控膠不浪費工具彈藥。
18. **殘膠破損預警與砲台 3D 彈藥卡** — 泡沫受損轉琥珀色「殘膠」預警，同框顯示絆雷與砲台發數。
19. **自動砲台開火雙聯動警示** — 砲台接敵時 3D 標籤與底部小隊卡同步亮起「開火」警示。
20. **全息聊天框與倒地救援警報** — 左下隊友通訊框＋倒地 3D 救援進度牌與小隊卡 `DOWN` 聯動。

---

## Hotkeys & Requirements

- **`F7`**：切換原版 HUD ｜ **`F8`**：開關疊加層 ｜ **`F9`**：開啟即時預覽設定（繁／簡／英）
- **TAB 地圖**：`V` 切換 3D/2D · `Q/E` 旋轉 · `Z/X` 傾角 · `R` 重置 · 右鍵放置 PIN（`1–4` 類型、`C` 清除）
- **需求**：`BepInExPack_GTFO 3.2.4+`、Windows 10/11（WebView2 + [.NET Desktop Runtime 6.0+](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)）、遊戲設為 **無邊框視窗模式（Borderless Windowed）**。
- **安裝**：於 Thunderstore Mod Manager / r2modman → **Settings → Profile → Import local mod** 匯入 `WardenHoloHUD-1.0.0.zip`（詳見[圖文安裝教學](https://gtfomod-ctyg.soulnotes.workers.dev/install)）。
- **相容性**：請勿與 `CTYG L4D2HUD` 或 `GTFO 2017HUD` 同時啟用。
