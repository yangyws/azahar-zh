<b>AzaharPlus（繁體中文共存版）</b> 是基於 Azahar 3DS 模擬器開發的擴充功能分支。

[繁體中文 (台灣)](README.md) | [English](README.en.md)

各版本與對應的 Azahar 相同，並額外提供以下特性：
- 相容所有遊戲檔案：只要能在任何 Citra 分支執行的檔案，皆可在 AzaharPlus 執行。
- 可直接從官方伺服器下載系統檔案，不需準備實體 3DS 主機。
- 相容較舊款 CPU（不強制要求 SSE4.2 指令集）。
- 相容 Android 9 系統。
- **ZipPass**：透過 ZIP 壓縮檔交換擦身通訊（StreetPass）資料的新方式。
- 內建金手指（Cheats）功能。
- 支援 Amiibo 生成。
- 與其他 Citra 分支之間有更好的連線多人相容性。

Azahar 標誌版權歸屬 PabloMK7 與 angyartanddraw 所有。
---

![Azahar Emulator](https://azahar-emu.org/resources/images/logo/azahar-name-and-logo.svg)
![Plus](https://cdn-icons-png.flaticon.com/128/226/226974.png)

![GitHub Release](https://img.shields.io/github/v/release/AzaharPlus/AzaharPlus?label=Current%20Release)
![GitHub Downloads](https://img.shields.io/github/downloads/AzaharPlus/AzaharPlus/total?logo=github&label=GitHub%20Downloads)

# 安裝說明

請至 [Releases](https://github.com/AzaharPlus/AzaharPlus/releases) 下載最新版本。

### Android 版本
Android 建置版本提供兩種封裝模式：
- **取代版（Replace）**：使用與 Azahar 相同的應用程式 ID，會覆蓋取代裝置上原有的 Azahar；顯示名稱為「AzaharPlus」，圖示背景為藍色（若您有前端啟動器會指定啟動 Azahar，建議選此版本）。
- **共存版（Coexist）**：使用獨立的新應用程式 ID，可與原版 Azahar 同時安裝共存不衝突；顯示名稱為「+AzaharPlus+」，圖示背景為紅色。

### Cocoon 前端
搭配 Cocoon 使用的最簡單方式，是移除原版 Azahar 後安裝取代版 AzaharPlus，Cocoon 即可直接辨識為 Azahar。

### Batocera
若要在 Batocera 使用 AzaharPlus，可安裝 Batocera Unofficial Add-ons：  
https://github.com/batocera-unofficial-addons/batocera-unofficial-addons

# ZipPass

ZipPass 可讓您以 ZIP 壓縮檔形式分享擦身通訊（StreetPass）資料。<br>
桌面版位於 `File > ZipPass`；Android 版位於主選單中。

- 只能在未執行任何遊戲時使用。
- 需要已安裝系統檔案並啟用 LLE 模組。
- 需先在遊戲內啟用擦身通訊功能。
- 匯出功能會將所有遊戲的擦身通訊資料儲存為 `xxx.pass.zip` 檔案。
- 匯入功能可選取單一或多個 `xxx.pass.zip` 檔案並模擬擦身配對。
- 匯入時可選取任意數量的檔案，但每款遊戲的佇列均有上限，超過部分將被忽略。
- 此功能仍屬實驗性質；若遇到問題，選單中提供關閉所有遊戲擦身通訊的功能（不會遺失資料，只需再重新啟用即可）。
- 社群資料交流討論區：[ZipPass Exchange](https://github.com/AzaharPlus/AzaharPlus/discussions/117)

# 建置說明

編譯與建置教學請參閱儲存庫 [Wiki](https://github.com/AzaharPlus/AzaharPlus/wiki/Building-From-Source)。

# 最低系統需求

### 桌面版（Desktop）
```
作業系統：Windows 10（64 位元）或現代 64 位元 Linux
處理器：x86-64 / ARM64 CPU（不支援 Windows on ARM）；PassMark 單核心效能需高於 1,800
顯示卡：支援 OpenGL 4.3 或 Vulkan 1.1
記憶體：2GB RAM（建議 4GB）
```

### Android 版
```
作業系統：Android 9.0 以上（64 位元）
處理器：Snapdragon 835 SoC 或同級以上
顯示卡：支援 OpenGL ES 3.2 或 Vulkan 1.1
記憶體：2GB RAM（建議 4GB）
```

# 專案連結
- GitHub：https://github.com/AzaharPlus/AzaharPlus
- Radicle：[rad:z3A98CGFJYqHnttims4N7jYNzRoDu](https://radicle.network/nodes/rosa.radicle.network/rad%3Az3A98CGFJYqHnttims4N7jYNzRoDu)
