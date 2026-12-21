# 星光動漫時鐘 — iOS 安裝說明

這個資料夾已經整理成**完全離線可用、無外部依賴**的 iOS PWA（網頁應用程式）版本，包含：

- `index.html`：主程式（純內嵌 CSS + JavaScript，含 iPhone 安全區適配、直橫向床頭鐘排版、螢幕常亮 Wake Lock、夜間調暗模式、整點報時與偏好記憶）
- `manifest.json`：主畫面 App 設定檔
- `sw.js`：離線快取 Service Worker
- `apple-touch-icon.png` / `icon-192.png` / `icon-512.png`：動漫風主畫面圖示

---

## 方法一：安裝到 iPhone 主畫面（最推薦）

iOS Safari 規定 PWA 需要透過 **HTTPS 網址**才能完整安裝並啟用離線快取。最快免寫程式的做法：

1. 把整個 `anime-clock-ios` 資料夾拖曳上傳到免費靜態託管服務，例如：
   - **Netlify Drop**：打開 https://app.netlify.com/drop 直接把資料夾拖進去，幾秒鐘就能拿到專屬 `https://...` 網址。
   - 或 **GitHub Pages** / **Cloudflare Pages** / **Vercel**。
2. 用 iPhone 的 **Safari** 開啟該網址。
3. 點擊下方工具列的 **「分享」圖示**（方框加向上箭頭）。
4. 往下滑選擇 **「加入主畫面」** → 點右上角 **「新增」**。
5. 回到 iPhone 桌面就能看到星光時鐘圖示！點擊即可**全螢幕啟動、無網址列、離線也能用**。

> 小提醒：若要當床頭時鐘使用，可打開左下方的 **「常亮」** 按鈕，防止 iPhone 螢幕自動休眠（需 iOS 16.4 以上），也可點 **「夜燈」** 降低畫面亮度保護眼睛。

---

## 注意：直接傳 `.html` 到「檔案」App 的限制

iOS 的「檔案」App 預覽 HTML 時通常不會正常執行 JavaScript 或全螢幕 PWA 功能。若不想上傳網址，建議在 App Store 安裝支援本地網頁的檢視器 App 再開啟 `index.html`，但整體體驗仍以**方法一（加入主畫面）**最佳。
