# stankey

> 🌐 [English](README.md) | 繁體中文

給 3ds Max／AutoCAD 工作流程使用的 AutoHotkey 指令啟動器，以及一組 MAXScript 工具函式。

## 運作方式

按 **左 Shift + Space** 開啟小輸入框，輸入指令碼（`key/` 下的資料夾名稱）：

- 若目前作用中的應用程式有對應的子資料夾（例如 `key/<command>/3dsMax` 或 `key/<command>/acad`），會執行該資料夾中第一個非 `.bak` 的檔案。
- 否則使用 `key/<command>/` 中第一個非 `.bak` 的檔案。
- `.ms` 檔案不會直接啟動：腳本會把 `filein "<path>"` 貼到 3ds Max 的 MAXScript editor（控制項 `MXS_Scintilla2`），再送出 NumpadEnter。其他檔案（`.ahk`、`.bat`、`.exe` 等）則用 `Run` 啟動。
- 指令留空時，若同一個應用程式仍在前景，會重複上一個指令。

`key/` 內有 240 多個指令資料夾；`maxScriptFunction/` 是 3ds Max 可重用的工具（找父／子物件、清除重複材質、依攝影機渲染等）。

## 開始使用

原本的安裝步驟：

1. 下載 ZIP 並解壓縮（例如到 `C:\stankey-master\`）。
2. 安裝 AutoHotkey（v1 語法——這些腳本使用 AHK v1）。
3. 修改腳本上方寫死的路徑：
   - `stanKey.ahk` 的 `stanCodeFolder := "c:\stankey-master\key\"`
   - `stan.ahk` 內其他機器專屬路徑，例如 `d:\punchCard\`
4. 執行 `stanKey.ahk`（或執行 `stan.ahk` 使用完整啟動流程）。

這是一個 2017 年的個人工作流程工具。部分腳本參照本機資料夾與已安裝的應用程式；使用前請調整路徑與指令。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `stanKey.ahk` | 綁定 Shift+Space 的主要指令啟動器 |
| `spacekeyOnTopOnly.ahk` | 只在目標程式位於前景時才啟動的版本 |
| `stan.ahk` | 啟動 Outlook、AutoCAD、3ds Max 等工具的啟動流程 |
| `stanMouseKey.ahk` | 鍵盤驅動滑鼠的輔助工具 |
| `key/` | 指令捷徑（依應用程式分資料夾的腳本／檔案） |
| `maxScriptFunction/` | 可重用的 MAXScript 工具 |

## 測試／驗證

沒有自動化測試；這是依賴 AutoHotkey 與已安裝應用程式的 Windows 桌面自動化工具。請在 Windows 實機或虛擬機手動驗證：

1. 執行 `stanKey.ahk`，確認 Shift+Space 會開啟指令對話框。
2. 在已開啟的 3ds Max MAXScript editor 測試 `.ms` 指令，確認 `filein` 會貼上並執行。
3. 測試非 `.ms` 指令（例如 `.bat`），確認會啟動。
4. 確認指令留空時只會在同一應用程式重複上一個指令。
5. 測試只存在於 `key/<command>/` 與有應用程式子資料夾的指令。
6. 備份會被指令修改的場景或檔案。

## 備註／限制

- 使用寫死的路徑與 Windows API（`WinActive`、`ControlSend`、`InputBox`），無法直接移植。
- AHK v1 語法；不修改就無法用在 AutoHotkey v2。
- 部分指令依賴 3ds Max 2018 的視窗 class。

## 授權

GPL-3.0 — 見 `LICENSE`。
