# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

歐式護照風的奧地利＋慕尼黑旅遊儀表板（React 19 + TS + Vite），以 hsjinde/Osaka-web 為範本改寫。
內容資料來自另一個 repo Austria-vault（Obsidian markdown，本機 `D:\奧地利-vault`），收藏/待辦狀態
存 Cloudflare D1 做跨裝置同步；每日行程可在儀表板上編輯，餐廳／景點／購物／待辦／攻略可在儀表板上新增，都由 Worker commit 回 vault。

行程：暫定 2027/06/13–06/29，維也納 3 → 格拉茨 1 → 鹽湖區（住 Bad Goisern）3 → 薩爾茲堡 2 →
因斯布魯克 2 → 慕尼黑 3 晚；維也納到因斯布魯克自駕，因斯布魯克到慕尼黑火車。

- 網站：GitHub Pages `chougaku.github.io/Austria-web/`；Cloudflare Pages 專案 `austria`（選用）
- 後端：Worker `https://austria-dashboard.chougaku.workers.dev`（2026-10-03 上線，D1 `austria-trip` 在 APAC）
- 產品定位見 `PRODUCT.md`；設計 token（色票、字體、郵戳風格）見 `DESIGN.md`。
  **凡涉及視覺/樣式的改動，動手前先讀 `DESIGN.md`**，遵循其色票與歐式旅券風格定義。

## Commands

Frontend（repo root）：
```
npm install
npm run dev          # 先 build:data 再啟動 vite（讀 NOTES_DIR 指向的本機 vault）
npm run build:data   # 只重跑 vault -> src/data/*.json 的轉譯（tsx scripts/build-data.ts）
npm run build        # tsc -b && vite build
npm run lint         # oxlint（不是 ESLint，規則見 .oxlintrc.json）
npm test             # vitest run（scripts/**/*.test.ts + src/**/*.test.{ts,tsx}）
npm run sync:images  # 攻略／實體圖片同步到 R2（需 R2 相關 env）
```
執行單一測試檔：`npx vitest run src/state/__tests__/store.test.tsx`（或任何路徑）。

Worker（`worker/` 子目錄，**獨立的 npm 專案**，不在 root 的 `npm test` 範圍內）：
```
cd worker
npm test        # vitest run
npm run dev     # wrangler dev
npm run deploy  # wrangler deploy
```

`.env`（repo root，勿提交）欄位見 `.env.example`：`NOTES_DIR`（本機 vault 路徑，
`D:\奧地利-vault`）、`VITE_API_BASE`（Worker URL，留白則前端純 localStorage 離線模式）、
Cloudflare 與 R2 設定。

## Architecture

### 資料管線（vault → 網站）

三段：vault markdown → (`build:data` + Zod 驗證) → `src/data/*.json` → Vite build → 靜態網站。

- `scripts/build-data.ts` 是建置入口：讀 `NOTES_DIR` 下的 vault，呼叫 `scripts/lib/parse-*.ts`
  逐一解析，用 `src/data/schema.ts` 的 Zod schema 驗證後寫出 JSON 到 `src/data/`。
  任一必要來源解析失敗即 `process.exit(1)`（讓 CI 紅燈），但「別人推薦攻略」是 best-effort。
  - 實體（餐廳/景點/購物/交通/住宿/區域）：`vault/wiki/entities/<分類>/*.md`（`<分類>總覽.md` 是索引頁，略過）
  - 每日行程：`vault/wiki/dashboard/每日行程.md`（`## Day N｜日期｜主題` + `> 區域：` + `- 時段｜標題｜備註`）
  - 總覽：`vault/wiki/dashboard/總覽.md`，`scripts/lib/parse-overview.ts` 解析五段：
    `## 基本資訊`（出發/回程 YYYY-MM-DD 等欄位）、`## 住宿`（`- 城市｜MM/DD–MM/DD｜飯店或待訂｜停車｜備註`）、
    `## 移動`（`- MM/DD｜飛機/自駕/火車｜A → B｜備註`）、`## 預訂`（`- 項目｜狀態｜細節`）、`## 交通備註`
  - 待辦：`vault/Austria Trip/行程筆記.md` 的 `## ✅ 待辦`（路徑常數 `TODO_FILE`）
  - 攻略：`vault/原始資料/別人行程/*.md`
  - 圖片：實體、攻略、每日行程時段裡的 vault 圖片（`![[檔名]]`，在 `assets/` 或 `原始資料/attachments/` 裡用檔名找）
    建置時複製進 `public/vault-img/`（gitignore，純 ASCII 檔名）跟網站一起發布，網址寫成相對路徑 `vault-img/…`。
    設了 `R2_PUBLIC_URL_PREFIX` 時實體、攻略改走 R2（key 前綴 `austria/`，`npm run sync:images` 上傳）。
    每日行程時段的圖片接在備註後面（`- 上午｜標題｜備註 ![[a.jpg]]`），解析成 `slot.images: { file, url }[]`，
    `file` 是 vault 的寫法（存回用）、`url` 是網站網址。卡片封面取實體內文第一張圖（`src/lib/images.ts`）。
- `src/data/index.ts` 把建置產出的 JSON 轉型匯出（`entities`/`days`/`todos`/`overview`/`meta`/`guides`），
  是應用程式讀資料的唯一入口，元件不直接 import JSON。
- **這些 JSON 是產物，不是原始碼**：改資料內容要去改 vault（或用行程編輯回寫），不是改這裡的 `.json`。

### 城市與區域（`src/data/areas.ts`）

- `CITIES`：6 座城市，**依行程順序**；路線圖、路線區域列、地圖連線都照這個順序。`base` 標住宿所在區（鹽湖區住巴德戈伊瑟恩 Bad Goisern）。
- `AREAS`：每城一個 `isCity` 區（名稱＝城市名＝市中心/老城）＋城內分區與周邊一日遊點。`name` 就是實體 `area`、
  每日行程 `> 區域：` 的值；`town` 是 Google 地圖搜尋補的拉丁地名。
- `matchArea`：同一段文字**先找分區、找不到才退回城市**（地址最後一定寫城市名）；同層取最後出現的地名。
  **拉丁別名要整個字對上**（`wien` 不咬 `Wiener Schnitzel`），中文照子字串。郵遞區號寫成 `1130 wien` 這種別名。
- `src/data/__tests__/areas.test.ts` 會檢查每日行程、實體、住宿用到的地名都在 AREAS 裡——加新地名先改 areas.ts。

### 多城市行程輔助（`src/lib/trip.ts`）

`dayIso`（「06/15 週二」→ ISO）、`stayOnNight`（入住日 ≤ d < 退房日）、`legsOn`、`routeSegments`（相鄰城市配對總覽的移動）、
`stayOfCity`、`todayIndex`（旅途中每日行程預設停在今天）、`LEG_META`（方式的符號與中文）、`inCity`（城市篩選）。

### 回寫 vault（網站 → vault 的兩條反向路徑）

每日行程編輯：

1. `src/state/itinerary.tsx` 的 `ItineraryProvider` 管編輯狀態，變更即存 localStorage override
   （`austria-itinerary-override`，記錄 `baseBuiltAt`）。override 只在其 `baseBuiltAt` 不早於目前 `meta.builtAt` 時採用。
2. `save()` 用 `src/lib/itinerary-md.ts` 的 `serializeDays` 序列化回 markdown，經 `putItinerary` 打 `PUT /api/itinerary`。
3. Worker 透過 GitHub Contents API 把 `每日行程.md` 的 `## Day` 區塊整段換掉（保留前言），commit 回 Austria-vault。
   sha 衝突回 409，前端顯示「檔案已在他處變更」。
4. vault 的 push 觸發 `repository_dispatch: vault-updated` → 本 repo 重新 build。

從儀表板新增（登入後才打開表單；共用 `src/lib/useAddFlow.ts`＋`src/components/AddFlow.tsx`，API 在 `src/api/add.ts`）：
- 餐廳（美食庫）／景點／購物（景點・購物頁分區標題旁）：`AddPlace` → `POST /api/entity` →
  `worker/src/entity.ts` 寫成跟 vault 範例檔同格式的 markdown，建 `wiki/entities/<分類>/<名稱>.md`。
  位置欄寫「城市 / 區域」（區域選單來自 `areas.ts`），建置時靠它歸區。景點多門票、餐廳多價位。
- 出發前待辦（首頁）：`AddTodo` → `POST /api/todo` → `worker/src/todo.ts` 在行程筆記 `## ✅ 待辦` 段落最後補 `- [ ] …`（帶 sha）。
- 攻略：`AddGuide` → `POST /api/guide` → `worker/src/guide.ts` 建 `原始資料/別人行程/<標題>.md`（frontmatter `author`、`source`）。
- 同名檔／同一句待辦已存在回 409、不覆蓋；檔案名稱用 `worker/src/text.ts` 的 `fileName` 清掉不能用的字元。
- 格式要讓 `scripts/lib/parse-*.ts` 讀得懂，round-trip 測試在 `scripts/lib/__tests__/new-entity.test.ts`。
- 網站要等 vault 觸發的重建跑完（約 1–2 分鐘）才看得到新內容，畫面上先顯示「已新增，重建後出現」。
- 照片／圖片：瀏覽器先縮圖（`src/lib/image-file.ts`：長邊 1600px、JPEG，照 EXIF 轉正，另做 320px 預覽），
  `POST /api/image` 存成 vault 的 `assets/<日期>-<8 碼亂數>.jpg`（commit 帶 `[skip ci]`，不單獨觸發重建），回傳檔名。
  - 新增表單（`ImagePicker`）：送出時才依序上傳（同時送會在同一分支互撞），已傳過的沿用檔名（改名重送不重傳），
    檔名交給 `/api/entity`（`## 照片` 段落，最多 10 張，第一張當封面）或 `/api/guide`（接在內文後，最多 10 張）。
    每日行程每個時段也是最多 10 張。
    Worker 只收 `IMAGE_FILE` 樣式的檔名，免得被塞進別的 markdown。
  - 每日行程編輯（`SlotImages`）：選了就上傳，時段先用本機縮圖（data URL）預覽，按「儲存並提交」才寫進行程檔。
    取消編輯或刪掉照片，已上傳的檔還留在 vault 的 `assets/`（沒有被引用就不會出現在網站上）。

從儀表板刪除（登入後才出現的垃圾桶 `DeleteButton`，先 `window.confirm`）：
- 餐廳／景點／購物卡片（`EntityActions`：收藏＋刪除）、攻略標題列、首頁待辦每一行。
- `POST /api/delete`（`worker/src/remove.ts` 驗證）：實體、攻略連同它嵌入的、從儀表板上傳的照片（`assets/<日期-亂數>.jpg`）
  用 Git Data API 一筆 commit 刪掉；待辦是從 `## ✅ 待辦` 拿掉那一行（帶 sha）。找不到回 404（前端當成功），
  分支剛被推新東西回 409。只能刪 `wiki/entities/{餐廳,景點,購物}/` 與 `原始資料/別人行程/` 底下的檔，總覽頁不行。
- 資料是建置時打包的，刪掉後先記在 localStorage `austria-deleted`（`src/lib/deleted.ts`，跟著 `meta.builtAt`，
  網站重建後作廢）把項目藏起來，各頁的列表、計數都會先扣掉。vault 是 git，刪錯可以從歷史救回。

從儀表板編輯餐廳／景點／購物（詳細頁 `EntityDetail` 的「編輯」，表單同 `AddPlace`，帶 `edit` 就是編輯模式）：
- 前端只送**動過的欄位**（`changes`）、拿掉的舊照片（`removeImages`＝`entity.images[].file`）、新上傳的（`addImages`）——
  網站還沒重建前連續改兩次，沒動的欄位不會被舊值蓋回去。
- `POST /api/entity/update` → `worker/src/entity-edit.ts` 的 `applyEntityEdit` 只改那幾處：frontmatter 的 `title`／`updated`、
  開頭那段簡介、`## 基本資訊` 裡對應的那幾行（空字串＝刪那行）、拿掉圖片引用、新照片接在 `## 照片`；
  手寫的其他段落（交通、評分、營業時間…）照舊。改名時檔名跟著換（同名已存在回 409），D1 的收藏 `fav:<舊id>` 搬到新 id。
  新檔、刪舊檔、刪掉的上傳照片用 Git Data API 一筆 commit（讀檔也讀同一個 head，非 fast-forward 回 409）。
- 建置時每筆地點記下 `images: { file, url }[]`（vault 寫法＋網站網址），編輯才知道要拿掉哪個檔。
- 評分（5 顆星，`src/components/Stars.tsx`：`Stars` 顯示、`StarInput` 點選）：寫在 `## 基本資訊` 的 `- 評分：4`，
  解析成 `entity.rating`。新增／編輯表單都有；詳細頁登入後直接點星星就存（`QuickRating` → 只送 `changes.rating`）。
  手寫的小數（4.4）顯示四顆多一點；表單沒去點星星就不送，小數不會被改成整數。卡片保留評分郵戳，名稱下多一排星星。

從儀表板編輯攻略（攻略卡片標題列的「編輯」，登入後才有）：
- 網站上的攻略是建置過的版本（wikilink 拿掉、圖換成網站網址），拿去改會寫壞 vault，所以先 `GET /api/guide?id=`
  從 vault 讀原文（`worker/src/guide-edit.ts` 的 `splitGuide`：作者、原文網址、內文、從儀表板上傳的圖）。
- `POST /api/guide/update`：只送動過的（標題＝檔名，改了就換檔名、典藏 `guide:<id>` 跟著搬）；上傳的圖固定接在內文最後，
  拿掉的從 `assets/` 刪；內文裡別的圖、wikilink 照原樣。一筆 commit。
- 攻略解析（`parse-guide.ts`）要先 `embedsToImageMarkdown` 再 `stripWikilinks`，不然 `![[圖]]` 會被拆成「!圖」。

從儀表板改待辦的字（首頁每一行的鉛筆）：`POST /api/todo/update`（`renameTodo`：勾選框照舊、同名 409），
D1 的勾選記錄 key 是文字雜湊（`todoKey`），Worker 跟著搬。網站重建前先顯示新字：localStorage `austria-todo-renames`
（`src/lib/deleted.ts` 的 `markTodoRenamed`／`useTodoRenames`，跟著 `meta.builtAt` 作廢）。

### 狀態同步（收藏/待辦）

`src/state/store.tsx` 的 `TripStateProvider`（`useTripState`）是收藏/待辦唯一狀態來源（localStorage key `austria-trip-state`）。
本地永遠先寫 localStorage，若 `configured()`（有 `VITE_API_BASE` 且有 token）才同步到 Worker；
啟動與切回前景（距上次 ≥15 秒）會先補送離線佇列再拉遠端 merge（遠端優先）。沒有 token＝唯讀；Worker 打不通＝離線模式。

### 登入/權限

共用密碼制：`POST /api/login` 用密碼（Worker secret `DASH_PASSWORD`）換寫入 token（即 `DASH_TOKEN`），
存 localStorage（`austria-dash-token`）。`?setup=<token>` 可一鍵完成新裝置設定。
頁首「登入編輯」只在有 `VITE_API_BASE` 時出現。secret 沒設時 Worker 一律擋（登入回 503、寫入回 401），
前端把 503／連不上顯示成「連不上伺服器」，401 才是「密碼錯誤」。換 `DASH_PASSWORD` 不會登出已登入的裝置（token 沒變），
要全部登出得換 `DASH_TOKEN`。密碼本身只存在 Cloudflare secret，**不要寫進 repo（兩個 repo 都公開）**。

### Worker（`worker/src/index.ts`，Hono + D1）

- 單一資料表 `state(key, value, updated_at)`（`worker/schema.sql`）。
- 路由：`GET /api/state`、`PUT /api/state/:key`、`POST /api/login`、`PUT /api/itinerary`、`POST /api/entity`、`POST /api/todo`、`POST /api/guide`、`POST /api/image`、`POST /api/delete`、`POST /api/entity/update`、`GET /api/guide`、`POST /api/guide/update`、`POST /api/todo/update`。
- `GET /api/state` 與 `POST /api/login` 免驗證，其餘要 `Authorization: Bearer <DASH_TOKEN>`。
- CORS 白名單來自 `wrangler.toml` 的 `ALLOWED_ORIGINS`（逗號分隔，預設 `austria.pages.dev` 與 `chougaku.github.io`），
  本機任意 port 放行。綁自訂網域時改這裡。
- `wrangler.toml`：D1 綁定 `DB`（database `austria-trip`，id 已填）；`workers_dev = true`、`preview_urls = false`；
  `[vars]` 有 `GH_OWNER=Chougaku`/`GH_REPO=Austria-vault`/`GH_BRANCH`/`GH_ITINERARY_PATH`。
- Worker secrets（存在 Cloudflare，本機取不到）：`DASH_TOKEN`、`DASH_PASSWORD`、`GITHUB_TOKEN`（要能寫 Austria-vault）。

### 部署（`.github/workflows/deploy.yml`）

push 到 main、收到 vault 的 `repository_dispatch: vault-updated`、或手動觸發：
- `build` + `deploy`：checkout 本 repo + `Chougaku/Austria-vault`（私有時用 secret `VAULT_READ_TOKEN`）→ build:data → build → GitHub Pages
- `deploy-cf-pages`：只在 variable `CF_PAGES_ENABLED == 'true'` 時跑；設了 `R2_PUBLIC_URL_PREFIX` 才跑 sync:images；
  `pages deploy dist --project-name austria`。需要 secrets `CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`。
- Variables：`VITE_API_BASE`（Worker 網址）、`R2_PUBLIC_URL_PREFIX`、`CLOUDFLARE_R2_BUCKET_NAME`。

舊網頁自救：GitHub Pages 讓瀏覽器快取 HTML 10 分鐘，但每次重建（含網站上存行程觸發的）都會刪掉舊的帶 hash 檔案，
拿著快取舊網頁的人會一片空白。`index.html` 開頭的內嵌腳本偵測到自家 `/assets/` 載不到（或 `vite:preloadError`）
就帶 `?_r=` 換網址重抓，30 秒內再失敗改顯示提示；`main.tsx` 載入成功後把 `_r` 從網址拿掉。測試在 `src/__tests__/stale-page-recovery.test.ts`。

分享預覽（LINE 縮圖）：`index.html` 的 `og:*` 標籤＋`public/og-image.jpg`（1200×1200，LINE 會裁成正方形）。
`og:image` 必須是完整網址，換網域要一起改；LINE 有快取，換圖後舊預覽要等快取過期或在網址後加 `?v=2` 重新分享。

`vite.config.ts` 的 `base` 依 `VITE_CF_PAGES` 切換 `/`（Cloudflare Pages）或 `/Austria-web/`（GitHub Pages）。

### 頁面/元件

`src/App.tsx` 用 `location.hash` 做無 router 的分頁切換，分頁定義在 `src/lib/tabs.ts`。
- `Home`：會動的立體地景 `DioramaScene`（火車、汽車、船、散步的人、摩天輪；旅券票根與行程摘要釘在島底下兩角）
  → `RouteHero`（手繪路線圖；手機換蛇形版）→ 住宿 6 段、移動、預訂、待辦、收藏。
  素材由 `scripts/diorama/build.cjs` 產生，動畫在 `src/lib/diorama-motion.ts`／`diorama-poses.ts`，細節見 `DESIGN.md`「立體地景」。
- `DailyPlan`：17 天日期列（換城日標方式符號）、標題下「當天移動＋今晚住哪」、時間軸／卡片／地圖三檢視。
- `Food` / `Places`：類型＋城市篩選（`CityChips`）；登入後可新增（`Food` 餐廳、`Places` 景點／購物）。`Guides`、`Home` 的待辦也能新增。`Transport`：路段時間軸＋自駕／火車／市內三區。
  卡片整張可點（`onCardClick` 略過卡片裡的按鈕、連結；標題是給鍵盤用的按鈕），打開 `EntityDetail`：
  上面 `Gallery`（scroll-snap 左右滑＋箭頭＋張數，從封面滑到第幾張就停在第幾張），下面 vault 內文（`withoutImages` 拿掉照片段落），
  點照片開 `PhotoViewer` 全螢幕（方向鍵換張）。彈出視窗共用 `Modal`（portal 到 body、Esc 只關最上層、鎖背景捲動、手機是底部單子）。
  每日行程時段照片（`SlotPhotos`）也是點了開 `PhotoViewer`。
- `AreaMap`：Leaflet 地圖（郵戳依螢幕距離自動合併、畫路線）＋`AreaRail` 路線區域列＋周邊一日遊。
共用小元件在 `src/components/`（`Chip`、`Heart`、`MapLink`、`Stamp`、`WishList`、`MarkdownBody`、`EntityPicker` 等）。

## Notes

- 測試框架是 Vitest（不是 Jest），元件測試用 `@testing-library/react` + `jsdom`。依實際 vault 內容變動的測試請 mock `../data`。
- 專案內有 `.claude/skills/cloudflare-use`（D1 / R2 操作優先用它）與 `entity-images`（幫實體找圖、嵌圖）技能。

## 偏好

- 與使用者溝通一律使用**繁體中文**（程式碼、識別字、檔名維持原文）。
