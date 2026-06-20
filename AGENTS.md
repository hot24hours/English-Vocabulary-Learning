# English Vocabulary Learning — AGENTS.md

## 專案入口

專案名稱：English Vocabulary Learning
專案用途：英語學習APP開發
主要工作目錄：G:\我的雲端硬碟\AI\Vocabulary Learning
GitHub repo：https://github.com/hot24hours/English-Vocabulary-Learning
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：G:\我的雲端硬碟\AI\Obsidian Secondbrain
專案歷史檔：專案總管/English Vocabulary Learning/專案工作流程.md
收工時優先更新：同上

> 注意：專案歷史檔是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 專案工作室 + 三方同步

- 專案工作室：G:\我的雲端硬碟\AI\Vocabulary Learning
- GitHub：https://github.com/hot24hours/English-Vocabulary-Learning
- Obsidian：G:\我的雲端硬碟\AI\Obsidian Secondbrain + 專案總管/English Vocabulary Learning/專案工作流程.md
- Firebase：ai-studying-99fb3

## Firebase 設定

- Firebase project id：ai-studying-99fb3
- Firebase CLI 專案別名：default
- 本機連接檔：.firebaserc
- 尚未建立 firebase.json；等 APP 框架與部署輸出資料夾確定後再建立。

## 部署

- 主要部署目標：Firebase
- GitHub Pages：不啟用

## 同步規則

開工時：

- 使用 `startup-sync` 流程。
- 讀本檔。
- 讀 Obsidian 歷史檔。
- 檢查 Git 狀態。
- 不自動 pull / commit / push。

收工時：

- 使用 `shutdown-sync` 流程。
- 更新 Obsidian 歷史檔。
- 如規則、路徑、專案邊界改變才更新本檔。
- 需要時 commit + push GitHub。

新專案初始化時：

- 使用 `project-init-sync` 流程。

## 不要做

- 不要把每日進度寫進 AGENTS.md。
- 不要自動納入無關 git 變更。
- 不要把 API key、token、密碼寫進 repo。
- 不要儲存學生姓名；正式資料只用座號與班級代號。

