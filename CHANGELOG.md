# Changelog

本專案的版本與變更紀錄。版本真實來源為 **git tag + [GitHub Releases](https://github.com/sses09935/apple-pcc-privacy-explainers/releases)**；線上版另有自動產生的[版本紀錄頁](https://apple-pcc-explainers.web.app/versions.html)（由 git tag 與 `build/build-html.mjs` 的 `VERSION_NOTES` 產生）。本檔為對應的靜態摘要，新增版本時請與 `VERSION_NOTES` 一併更新。

格式參考 [Keep a Changelog](https://keepachangelog.com/)，版本依 [Semantic Versioning](https://semver.org/lang/zh-TW/)。所有版本的 PDF 內容與來源**皆以 Apple 官方來源為唯一依據**；技術事實、`content/knowledge-base.md` 與 `sources/*` 自 v1.0.0 起零變動。

> **版本線**：本 repo 於 2026-06-30 重建為單一 baseline commit 起點。`v1.0.0` 與 `v2.0.0` 指向**同一個 baseline commit**（無 tag 間 diff；[1.0.0] 條目保留原 2026-06-22 初版發布內容的描述）；`v2.0.0` 整併先前的設計系統、雙語與可讀性／查核模式工作，對齊 `apple-afm3-explainers` 版本線；**`v2.1.0` 起為正常逐版演進**。現行版本以 [Releases](https://github.com/sses09935/apple-pcc-privacy-explainers/releases) 為準。

## [2.2.0] — 2026-07-08

PDF＋Web 可讀性 pass（**純呈現層**；技術事實、KB 與所有來源零變動，六份 PDF 註腳數 16/10/0 不變）。

### Added
- **PDF 書籤＋tagged PDF**：`page.pdf({ outline:true, tagged:true })`——h1–h3 自動生成側欄書籤（開發者版 53 條）；tagged 結構供螢幕閱讀器／文字重排。
- **PDF 內部連結**：`[S0X]` 上標可點跳到文末註腳、註腳 `↩` 回跳首次引用處（開發者版內部連結 219 個）；與 Web 註腳行為對齊。
- **Web 長文導航**：`.side-toc`（≥1240px 固定側欄＋scrollspy 高亮目前章節）＋`.back-top`（回到頂部，尊重 `prefers-reduced-motion`）。
- **Web 字級檔**：`.font-step`（A−/A+，90–120% 只縮放正文；`localStorage['pcc-font-scale']` 持久、paint 前套用）。
- **自託管 Noto Sans TC**（variable wght 400–800、105 切片、SIL OFL 1.1，`site/fonts/`）：非 Apple 平台的 CJK 字型兜底；Apple 平台仍用 PingFang、幾乎零額外下載；**網站維持零外部請求**。

### Changed
- **PDF 行長收斂**：`--measure: 150mm`（≈38–40 全形字／行，原 A4 淨寬 ≈45 字偏長）；英文版行高 1.62→1.52＋`hyphens:auto`。六份頁數仍在區間：繁中 32/16/14、英文 34/16/14。
- **修正圖卡綁定 bug**：開發者版與 AI 使用者版（含英文版）草稿的「圖片＋圖說同段落」寫法未被 `wrapFigures`／`figuresAndImages` 吸收——圖卡框（`figure`）從未生效、圖說以 `<em>`（CJK 合成偽斜體）殘留。修正後 PDF＋Web 圖說一律 `figcaption` 直立呈現（大眾版原本即正確）。
- **暗色下圖表**改以「白卡上的圖」呈現（圖為亮色資產、與 PDF 共用；不重製暗色圖）。
- 段落 `text-wrap:pretty`、標題 `text-wrap:balance`（漸進增強，不支援則靜默略過）。
- `build/debug-web.mjs` 新增 side-toc／back-top／font-step／自託管字型（含 OFL）／dark figure／en hyphens 檢查（CSS selector 檢查 18 項全綠）。

### Notes
- 未動 `content/**`、`sources/**`、`assets/**`；`git diff v1.0.0 -- content/knowledge-base.md sources` 仍為空。
- PDF 版面因行長／圖卡修正而重排（頁數 31/15/13→32/16/14、38/19/14→34/16/14），內容命題不變。

## [2.1.0] — 2026-07-04

Web 可讀性與跨裝置 pass（**純呈現層、Web only**；PDF 與核心事實層同 v2.0.0）。

### Added
- **亮／暗色彩方案（dark mode）**：`<html data-color-scheme>` ＋ nav `.scheme-toggle`；手動選擇持久化（`localStorage['pcc-color-scheme']`）、未選擇時跟隨系統並即時切換；`DESIGN.md` §4.5 dark tokens ＋ §20 行為規格；三受眾 accent 各有暗色版本；**PDF 不受影響（一律亮色）**。
- 無障礙收尾：`.skip-link`（鍵盤跳至內容）、mobile 觸控目標 ≥ 44px（reader-toggle／language-switcher／scheme-toggle）、全域 `:focus-visible` 兜底（零特異性）。
- `?debug=1` banner 顯示 scheme；`build/debug-web.mjs` 新增 scheme toggle／skip link／dark tokens 檢查。

### Changed
- **Reading 模式 source pill 有效對比 2.61:1 → 3.57:1（light）／4.15:1（dark）**；「≥ 3:1」成為 `DESIGN.md` §19 驗收線——降權重不等於降可見度。
- 中頻寬（641–900px）nav 收斂與 mobile nav 換行整理。
- 修正網站繁中 PDF 下載連結 404（v2.0.0 asset 改名 `-zh-Hant` 後 `build-html.mjs` 未跟上；首頁卡片＋文章頁共 6 連結）。
- 敘事一致性修正：README（下載連結／build 指令／版本線章節）、release notes、wiki、新增 `NOTICE`（詳見 repo 歷史 2026-07-03–04）。

### Notes
- 已知限制：D／M／G 系列 SVG 為亮色資產，暗色下圖卡內為白底圖（與 PDF 一致）；無 JS 時色彩方案為 light。
- 未動 `content/**`、`sources/**`、`assets/**`、PDF 管線；`git diff v1.0.0 -- content/knowledge-base.md sources` 仍為空。

## [2.0.0] — 2026-06-30

Bilingual PCC Readability and Audit Mode System — 整併 v1.0.0 以來的雙語、可讀性設計系統與查核模式工作為現行 canonical 版本（核心事實層 `content/knowledge-base.md`、`sources/*` 自 v1.0.0 起 **零變動**）。

### Added
- 新增英文版 PCC Web（`site/en/`）與 PDF 輸出，繁體中文 ↔ 英文語言切換；共 6 份雙語 PDF。
- 新增英文圖表／插圖變體（`assets/{diagrams,illustrations}/en/`），由 `build/i18n-svg.mjs` 從繁體中文圖檔生成（僅翻譯文字、幾何不變）。
- 新增雙語治理與術語表文件（source-aligned translation，未新增繁中沒有的 claim）。
- 新增 Reading／Audit 兩種閱讀模式：查核模式強化來源引用、邊界／誤解／警告 callout、狀態膠囊、TOC 與 footer metadata；模式狀態存於 `<html data-reader-mode>` + localStorage（跨頁、雙語、行動裝置；PDF 不含切換）。
- 新增 opt-in `?debug=1` debug banner（目前模式／語言／來源引用與 callout 數／版本／commit；預設關閉、無外部請求）與 `build/debug-web.mjs` 全域 Web 除錯腳本。
- 新增 `DESIGN.md`（PDF／Web 視覺單一規格）、`design/diagram-style.md`，與 `docs/wiki/*`（claim→source→KB→audience→diagram 導航，僅導航、不新增事實）。

### Changed
- 統一 PCC PDF／Web 可讀性設計系統：封面 accent rule、來源引用膠囊徽章（PDF）／可點擊 source pill（Web）、圖卡框、五型 callout、章首先講結論／誤解／takeaway，三受眾明顯視覺差異。
- 改善 Web 閱讀流程、TOC 行為、callout 一致性、來源引用與表格可讀性；新增或精修章節 summary、誤解 callout 與 takeaway。
- 加入明確的設計與知識參考（google-labs-code/design.md、OpenKnowledge／OKB、Material for MkDocs、GOV.UK Design System、GitHub Primer、U.S. Web Design System）。
- 將 `DESIGN.md` 升為人類＋AI-agent 工作流的 PCC PDF／Web 設計 source of truth；新增 source-bounded、agent-safe 的知識治理註記。
- footer／版本 metadata 與版本紀錄頁（`versions.html`）對齊 `apple-afm3-explainers` 版本線；元件契約名稱（`.callout-*`、`.status-pill`、`.reader-*`、`.language-switcher` 等）保持相容，知識邊界維持分離。
- 維持事實來源邊界，未新增任何技術 claim。

### Notes
- 英文版為 source-aligned translation，不得引入繁中來源文字所無的 claim。
- 外部系統僅作為設計、文件與知識治理靈感參考；本 repo 不複製 Apple 官方視覺識別、不匯入 GPL 程式碼，保留自有內容模型、來源邊界與 PDF／Web 實作。

## [1.0.0] — 2026-06-22

首次公開發布：三份受眾不同的繁體中文 PCC 隱私解說。

- 三份解說 PDF（開發者 30 頁／AI 使用者 14 頁／普羅大眾 13 頁）＋ Web 站台（Firebase）。
- 單一事實庫逐條附 Apple 官方來源、來源索引（type／年份／網域）、內文↔來源雙向註腳。
- 來源純度／引用完整性／來源 schema 稽核（本地 `npm --prefix build run qa`）＋ 防漂移 Firebase 部署；SEO（sitemap／robots／canonical／OG）。Apache-2.0。

[2.2.0]: https://github.com/sses09935/apple-pcc-privacy-explainers/releases/tag/v2.2.0
[2.1.0]: https://github.com/sses09935/apple-pcc-privacy-explainers/releases/tag/v2.1.0
[2.0.0]: https://github.com/sses09935/apple-pcc-privacy-explainers/releases/tag/v2.0.0
[1.0.0]: https://github.com/sses09935/apple-pcc-privacy-explainers/releases/tag/v1.0.0
