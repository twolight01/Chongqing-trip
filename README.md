# 重慶．南川．酉陽．黔江 8 日旅遊書

團號 1216｜115 年（2026）12/16 – 12/23 考察參訪團的手機版旅遊書。

純靜態網頁（一個 `index.html` 加上 `img/` 照片資料夾），不需要安裝或建置，可以直接用 GitHub Pages 發佈。

## 內容

- 集合資訊與聯絡人（可一鍵撥號）
- 去回程航班
- 每日行程：照片、三餐、住宿、景點介紹（D1–D8 頁籤）
- 住宿飯店一覽
- 各地氣溫與穿著建議
- 出入境旅客須知
- 個人備忘錄（只存在自己手機的瀏覽器）

旅遊期間（12/16–12/23）打開網頁時，會自動顯示「今天是第 N 天」。

## 用 GitHub Pages 發佈

1. 在 GitHub 建立一個新的 repository，例如 `chongqing-trip`。
2. 把這個資料夾裡的所有檔案（`index.html`、`README.md`、`img/`）上傳到 repository 根目錄。
   - 網頁操作：repository 頁面 → **Add file → Upload files** → 把檔案和 `img` 資料夾拖進去 → **Commit changes**。
3. 到 **Settings → Pages**，在 **Build and deployment** 的 Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
4. 等一兩分鐘，頁面上方會出現網址，格式為：
   `https://<你的帳號>.github.io/chongqing-trip/`
5. 把網址傳到團員群組即可。

## 本機預覽

直接用瀏覽器打開 `index.html` 即可。

## 修改內容

- 每日行程、景點介紹：`index.html` 下方 `<script>` 裡的 `D` 陣列。
- 飯店資料：同一段 script 裡的 `H` 陣列。
- 集合、航班、須知：直接改 `index.html` 裡對應的 HTML 段落。
- 照片：替換 `img/` 中同名的 `.jpg` 檔（`d1a.jpg` = 第 1 天第 1 張，依此類推）。

## 注意

公開的 repository 和 GitHub Pages 網址任何人都看得到，頁面內含聯絡人手機號碼。若不希望公開，請考慮移除電話，或改用私人分享方式。
