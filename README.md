<h1 align="center">Win7 Chaos Simulator (comvirus)</h1>

<p align="center">
  <strong>Playable Retro Windows 7 Aero Popup Malware Survival Simulator (Zero-Dependency HTML5 / CSS3 / JS)</strong><br />
  擬真 Windows 7 網路病毒彈窗轟炸生存模擬器 — 在系統崩潰前完成防毒軟體下載與安裝
</p>

<p align="center">
  <a href="https://uyen666.github.io/comvirus/"><img src="https://img.shields.io/badge/Play%20Live-GitHub%20Pages-2ea043.svg?style=flat-square" alt="Play Live" /></a>
  <img src="https://img.shields.io/badge/Style-Windows%207%20Aero-0078D7.svg?style=flat-square" alt="Windows 7 Aero" />
  <img src="https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-E34F26.svg?style=flat-square" alt="HTML5 CSS3 JS" />
</p>

<p align="center">
  <a href="https://uyen666.github.io/comvirus/"><strong>▶ Play Now / 線上試玩</strong></a> · <a href="#-english">English</a> · <a href="#-繁體中文">繁體中文</a>
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Win7 Chaos Simulator gameplay preview" width="760" />
</p>

---

## 🇺🇸 English

### Overview

**Win7 Chaos Simulator** is a zero-dependency browser survival game recreating a 2000s Windows 7 Aero desktop under an escalating malware attack. Close timed viral popups before their self-destruct bars hit zero, dodge fake phishing ads, and navigate Internet Explorer to download and install **Super Antivirus 2026** across 7 increasingly frantic stages.

- **Play Instantly**: Open the [Live Demo on GitHub Pages](https://uyen666.github.io/comvirus/) (click once anywhere to unlock browser Web Audio), or double-click `index.html` locally.

---

## 🇹🇼 繁體中文

一個基於 Vanilla HTML / CSS / JavaScript 開發的擬真 **Windows 7 網路病毒生存模擬遊戲**。支援直接於 [GitHub Pages 線上遊玩](https://uyen666.github.io/comvirus/)。

## 💻 專案簡介

在《Win7 Chaos Simulator》中，你將體驗 2000 年代經典的作業系統環境與網路病毒危機。系統已遭到多重木馬與蠕蟲病毒感染，視窗會隨著時間推移以越來越快的速度彈出並進入倒數計時。一旦未能在期限內關閉彈窗，系統將遭病毒淹沒引發跳嚇崩潰（Jump Scare GameOver）。

---

## 🏗️ 專案架構

本專案採用單檔案輕量化架構設計，主體邏輯與介面皆封裝於 [`index.html`](index.html) 中：

```
網路病毒宣傳/
├── index.html     # 主程式 (包含 HTML 結構、CSS Aero 擬真樣式與 JS 遊戲邏輯)
└── README.md      # 專案說明文件
```

### 系統模組劃分 (Architecture Overview)

```mermaid
flowchart TD
    A[index.html] --> B[UI & CSS 視態層]
    A --> C[JavaScript 遊戲核心 Engine]
    A --> D[Audio 音效模組]

    B --> B1[Aero 擬真桌面 / 工作列 / 開始功能表]
    B --> B2[彈窗 Window & 倒數計時條]
    B --> B3[Internet Explorer 擬真瀏覽器]
    B --> B4[Installer 安裝精靈 UI]
    B --> B5[GameOver 驚悚畫面 & Victory 勝利畫面]

    C --> C1[Game Loop & 定時彈窗生成器]
    C --> C2[Task Stage 主線階段狀態機]
    C --> C3[鍵盤擬真打字處理器]
    C --> C4[勝負判定與 Jump Scare 邏輯]

    D --> D1[Windows Error 音效]
    D --> D2[Tada 勝利音效]
    D --> D3[Zombie Screaming 尖叫聲]
```

---

## ✨ 核心功能與特色

1. **擬真 Windows 7 介面 (Win7 Aero Style)**
   - 重現古典藍色漸層標題列、玻璃模糊質感（backdrop-filter）、標準工作列與時鐘系統。
2. **動態彈窗轟炸機制 (Dynamic Popup Spawner)**
   - 遊戲共有 7 個階段（Stage 0~6），隨著任務推進，病毒彈窗的生成間隔會從 **3000ms 逐步縮短至 1500ms**。
3. **倒數自爆死亡線 (Popup Timer Bar)**
   - 每個生成的小視窗附帶 **5 秒（後期 6 秒）** 的紅色倒數進度條，倒數結束前若未手動關閉，會立即觸發 GameOver。
4. **鍵盤模擬打字 (Fake Keyboard Handler)**
   - 模擬真實搜尋經驗，玩家在瀏覽器搜尋框中敲擊任意鍵即可自動依序輸入指定搜尋關鍵字。
5. **釣魚網站與假廣告陷阱 (Phishing Links & Ads)**
   - 搜尋結果中混雜詐騙連結（如 `Free Antivirus 100% LEGIT`、`Win a Free iPhone`），誤點會觸發額外彈窗干擾。
6. **驚悚失敗體驗 (Jump Scare GameOver)**
   - 若關閉不及或系統崩潰，遊戲會配合女性殭屍尖叫音效（`audioScream`）與全螢幕恐怖動圖提供高能視覺衝擊。

---

## 🎮 遊戲方法與通關指南

### 核心目標
**在系統被病毒彈窗淹沒前，成功下載並安裝「Super Antivirus 2026」！**

### 遊戲階段流程 (Stage Walkthrough)

| 階段 | 步驟 | 操作說明 |
| :--- | :--- | :--- |
| **Stage 0** | **開啟瀏覽器** | 雙擊桌面上的 **🌐 Internet Explorer** 圖示。 |
| **Stage 1** | **輸入關鍵字** | 點擊搜尋框後，**隨意敲擊鍵盤任意鍵**，自動完成 `download super antivirus free` 輸入。 |
| **Stage 2** | **辨識官方連結** | 在搜尋結果頁中，點擊正版連結 **「Super Antivirus Official Site」**（⚠️ 避開 100% LEGIT 詐騙與 iPhone 抽獎廣告！）。 |
| **Stage 3** | **下載安裝檔** | 在官網頁面點擊 **「DOWNLOAD INSTALLER (.exe)」** 大按鈕。 |
| **Stage 4** | **桌面尋找檔案** | 等待下載完成通知後，回到桌面點擊新出現的 **📦 setup.exe** 圖示。 |
| **Stage 5** | **啟動安裝精靈** | 勾選 **「I agree to the terms and conditions」** 同意條款，並點擊 **Install >>**。 |
| **Stage 6** | **極限防禦安裝** | 安裝進度條開始讀取，此階段彈窗生成速度達到最快（1.5秒/個）。持續快速關閉彈窗直到進度達到 **100%**。 |
| **Stage 7** | **系統安全 (勝利)** | 成功安裝防毒軟體，清除所有病毒並解鎖勝利畫面 🎉 |

### 💡 生存技巧
- **優先處置急迫彈窗**：時刻關注每個視窗底部的紅色倒數條，優先關閉倒數即將歸零的視窗。
- **點擊位置**：點擊視窗右上角的 **`X`** 或內容區的 **`Si`** 按鈕均可成功銷毀彈窗。
- **視窗數量限制**：畫面上同時最多容許 7 個彈窗，保持桌面乾淨才能輕鬆操作主線任務。

---

## 🚀 使用方法與執行方式

### 需求條件
- 任何支援 HTML5 / ES6 的現代網頁瀏覽器（如 Google Chrome、Microsoft Edge、Mozilla Firefox、Safari 等）。
- 無需安裝任何額外 Node.js 環境或後端伺服器。

### 執行步驟
1. **取得專案**：
   將專案資料夾下載至本地端。
2. **開啟遊戲**：
   直接使用瀏覽器雙擊開啟 [`index.html`](index.html)。
3. **啟動音效**：
   開啟頁面後，**在畫面上任意點擊一次**以解鎖瀏覽器的音效自動播放限制（Autoplay policy），確保遊戲驚悚音效與錯誤聲正常播放。

---

## 🛠️ 開發技術說明

- **核心技術**：HTML5, CSS3, JavaScript (ES6+ Vanilla JS)
- **DOM 操作**：透過原生 JavaScript 動態建立、掛載與移除 DOM 視窗節點。
- **樣式設計**：
  - CSS Flexbox 佈局
  - Linear/Radial Gradients 擬真 Win7 按鈕與標題列
  - `backdrop-filter: blur(5px)` 毛玻璃效果
  - `@keyframes popIn` 彈窗動畫
- **音效處理**：HTML5 `Audio` API（cloneNode 多音軌重疊播放、音量調控與事件解鎖機制）
