# line-desktop-mcp — 專案守則

> 2026-09-12 自全域 `~/.claude/rules/lessons.md` 搬入兩條 2026-07-10 教訓（Sung 裁示：專案專屬條目回各專案）。

## 2026-07-10 用 `--force` 繞過閒置門檻跑 GUI 接管掃描（使用者滑鼠被 hijack 30+ 分鐘）
- 症狀：LINE OCR 掃描用 `--force` 在使用者工作中啟動；使用者輸入與腳本捲動互相干擾，側邊欄列舉的「捲到底」判定永不成立 → 無限捲動迴圈，游標被釘在原地 30+ 分鐘，且腳本零輸出無從察覺。
- 根因：兩層。(a) 判斷錯誤：idle gate 是產品的核心安全設計，「使用者說視窗開好了」≠「同意現在被接管」，不該為了驗收方便繞過；(b) 工程缺陷：GUI 自動化迴圈無總時限、無迭代上限、無中途使用者活動偵測、無 kill switch，一卡就是永遠。
- 修法：(1) GUI 接管類自動化**永遠不主動 `--force`**，要驗收就等真閒置或明確問使用者「現在可以接管幾分鐘嗎」；(2) 任何 GUI 自動化迴圈必須有：總 watchdog、每階段/每迭代上限、abort 哨兵檔、游標位置不符即中止；(3) 長時間背景 GUI 任務要有週期性進度輸出，沉默=無法搶救。
- 歸檔：本 repo 修復 commit。

## 2026-07-10 Qt 系 app（LINE Desktop）AX tree 拿不到 — 不是權限問題，是啟動順序
- 症狀：Accessibility 權限已開、CGWindowList 看得到 LINE 主視窗 onscreen，但 System Events 對 process "LINE" 數 windows = 0，AXFocusedWindow 回傳壞物件（«class »）。
- 根因：Qt/CEF 系 app 只在「啟動當下偵測到無障礙用戶端」才初始化 AX bridge；app 比權限先啟動就永遠半殘，事後設 AXManualAccessibility/AXEnhancedUserInterface 都救不回。
- 修法：重啟目標 app（先確認使用者沒在用）。診斷順序：CGWindowList（Swift/CG 層）先確認視窗存在 → 再看 System Events，兩邊不一致即此病，別浪費時間調 AppleScript。
- 順記（AppleScript 生成碼兩雷）：識別碼禁底線開頭（`set _x to` 會編譯錯 -2741）、handler 用頂層變數必須雙邊宣告 global。
