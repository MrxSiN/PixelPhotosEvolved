<div align="center">

<img src="docs/icon.svg" width="120" alt="Pixel Photos Evolved">

# Pixel Photos Evolved

**無限原始畫質備份，支援 Video Boost**

Google 相簿 → 你的個人資料相片 → **Pixel Photos Evolved**。

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

<br>

[![Release](https://img.shields.io/github/v/release/MrxSiN/PixelPhotosEvolved?include_prereleases&color=5B3DF5&label=release&style=for-the-badge)](https://github.com/MrxSiN/PixelPhotosEvolved/releases)
[![Downloads](https://img.shields.io/github/downloads/MrxSiN/PixelPhotosEvolved/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/MrxSiN/PixelPhotosEvolved/releases)
[![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](https://developer.android.com)
[![Google Photos](https://img.shields.io/badge/Google%20Photos-8.4.0-3DDC84?style=for-the-badge)](#相容性)
[![libxposed](https://img.shields.io/badge/libxposed-API%20102-5B3DF5?style=for-the-badge)](https://github.com/libxposed/api)
[![Source](https://img.shields.io/badge/source-XAX%20%2B%20Brainfuck-5B3DF5?style=for-the-badge)](#建置)
[![Licence](https://img.shields.io/github/license/MrxSiN/PixelPhotosEvolved?color=5B3DF5&style=for-the-badge)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=fff&style=for-the-badge)](https://github.com/sponsors/MrxSiN)

</div>

---

> [!NOTE]
> **已在 Android 17（API 37）、Pixel 8 Pro / Pixel 11 Pro、Vector 2.2 / libxposed API 102 上搭配 Google 相簿
> 8.4.0.1038368332（`52841751`, 1.1.9-dev） / 8.3.0.1035852144（`52801743`, 1.1.8）測試。** PPE 透過 DexKit 尋找它要掛鉤的每個相簿類別，因此大多數相簿
> 更新不需要重新建置模組。如果找不到某個類別，相簿會維持原本的行為，**相容性與診斷**頁面會顯示哪些功能無法使用。
> 詳情請參閱 [DexKit 報告](report/dexkit-1.4.1.md)（英文）。

> [!IMPORTANT]
> 備份資格和儲存空間的計算方式由 Google 在伺服器上決定。本模組只會改變這支手機上的 Google 相簿所回報的內容，
> 無法保證無限儲存空間，使用它也可能違反 Google 服務條款。開啟任何備份選項後，請檢查帳戶的儲存空間。

<table>
<tr>
<td width="33%" align="center" valign="top"><img src="docs/screenshots/profile-menu.png" width="250"><br><sub>個人資料選單中的專屬卡片</sub></td>
<td width="33%" align="center" valign="top"><img src="docs/screenshots/settings.png" width="250"><br><sub>與 Google 相簿設定風格一致</sub></td>
<td width="33%" align="center" valign="top"><img src="docs/screenshots/diagnostics.png" width="250"><br><sub>相容性與診斷</sub></td>
</tr>
</table>

## 設計理念

大多數模組會另外給你一個設定應用程式。本模組沒有：沒有啟動器圖示，也沒有設定 Activity。它的頁面從 Google 相簿
個人資料選單中的專屬卡片開啟，位於 **你在 Google 相簿中的資料** 上方，並與其分開。它使用相簿本身的字型、色彩、
開關和動畫，並將設定儲存在相簿本身的資料目錄中。

|  | |
|---|---|
| 🧭 **就在你熟悉的位置** | 個人資料相片 → Pixel Photos Evolved。按返回即回到選單。 |
| 🎨 **外觀與相簿一致** | 相簿的字級系統、卡片色彩、Material 開關，以及頁面轉場的強調緩動。淺色和深色主題跟隨相簿。 |
| 🌐 **支援你的語言** | English、简体中文、繁體中文、Español、Português、Русский、日本語、한국어、Bahasa Indonesia 和 Bahasa Melayu。跟隨手機語言或為 Google 相簿個別設定的應用程式語言。 |
| 🛡 **了解所執行的相簿版本** | 每個掛鉤在安裝前都會針對正在執行的相簿版本進行檢查。某個掛鉤遺失或變更時，只會停用其對應的功能。 |
| 🧠 **以 Brainfuck 實作策略** | 備份和 Video Boost 的判斷由編譯後的 Brainfuck 程式（ARM64）執行，透過固定的小型 ABI 呼叫。 |
| 🎞 **原始影片位元組** | 回收時會保留一份安全副本，只刪除所選的雲端影片及其垃圾桶副本，然後不經重新編碼上傳相同的位元組。 |
| 🔒 **範圍受限** | 僅作用於 `com.google.android.apps.photos`。沒有系統層級的掛鉤，模組本身不需要 root。 |

---

## 功能

<details open>
<summary><b>☁️ 備份</b></summary>
<br>

| 設定 | 作用 |
|---|---|
| **無限原始畫質** | 在 Google 相簿內使用 Pixel XL（2016）身分，讓相簿提供 Pixel XL 的備份條款。手機本身的編輯功能仍可使用。 |
| **無限節省空間** | 改用所選舊款 Pixel 的身分。它與「無限原始畫質」互斥。只有在備份畫質設為「節省空間」時，相簿才會採用。 |

身分變更會在 Google 相簿啟動時生效。變更後，PPE 會提供 **立即重新啟動**，一鍵關閉並重新開啟相簿。回收進行期間不會提供這個選項。

</details>

<details open>
<summary><b>🎬 Video Boost</b></summary>
<br>

| 設定 | 作用 |
|---|---|
| **Video Boost** | 偵測以 Video Boost 錄製的影片，並以手機的真實身分上傳，讓 Google 能處理這些影片，而其他備份則維持備份身分。僅適用於可錄製 Video Boost 的手機：Pixel 8 Pro 以及 Pixel 9–11 Pro 系列（包括 XL 和 Fold 機型）。 |
| **Video Boost 儲存空間回收** | 掃描佔用儲存空間的強化影片，選取後即可回收：PPE 會逐一下載影片、刪除雲端副本（包括垃圾桶中的），然後依你的備份設定重新上傳。重新上傳的影片會遺失 Video Boost 標記和連結。 |

即使開啟了無限備份選項，經 Video Boost 處理的影片仍會計入你的 Google 帳戶儲存空間。上傳如何被辨識和轉送，
請參閱 [Video Boost](docs/VIDEO_BOOST.md)（英文）。

目前版本為 **1.1.8 / 46**。[回收頁面](docs/VIDEO_BOOST_RECLAIM.md)（英文）會先要求確認，然後逐一處理影片：
下載 → 檢查 → 刪除雲端副本 → 從垃圾桶清除 → 重新上傳 → 檢查儲存空間。進度卡片會顯示目前的影片和步驟，記錄清單會保留過去的結果。
每部影片完成前，手機上都會保留一份安全副本，中斷的工作可以繼續。掃描使用相簿的快取，因此無法保證涵蓋整個媒體庫。
詳情請參閱 [回收報告](report/reclaim-7.98-1.3.2.md)（英文）。

</details>

<details open>
<summary><b>🗂 媒體庫工具</b></summary>
<br>

| 工具 | 作用 |
|---|---|
| **智慧篩選** | 依類型、儲存空間、大小、日期和相簿篩選整個媒體庫，並顯示總大小和所選內容佔用的帳戶儲存空間。只讀取手機上相簿的快取，不做任何變更。 |
| **格狀檢視和檢視器** | 與 Google 相簿一致的格狀檢視和檢視器：分享、編輯、新增至相簿、移至垃圾桶和下載，以及包含人物、相簿和地點的資訊面板。 |
| **尋找重複項目** | 並排顯示完全相同的副本、名稱和日期相同的項目以及相似相片，並建議最佳版本。RAW + JPEG 配對保持完整；移至垃圾桶的項目由你選擇。 |
| **匯出** | 將符合篩選條件的項目以原始檔匯出到單一資料夾、依年 / 月或依相簿的資料夾，附上 CSV / JSON 清單、SHA-256 總和檢查碼與失敗報告。可暫停和繼續。 |
| **整理相簿** | 查看所選項目位於哪些相簿，將其從你的相簿移除，一次新增至多個相簿，並找出不在任何相簿或位於兩個以上相簿的項目。 |

請參閱 [Library Tools](docs/LIBRARY_TOOLS.md)（英文）。

</details>

---

## 相容性

| Android | Google 相簿 | 裝置 | 狀態 |
|---|---|---|---|
| 17（API 37） | 8.4.0.1038368332 | Pixel 8 Pro | 1.1.9-dev：DexKit 找到全部類別和成員（184/184）；以測試版本檢查了安全模式、Android 檢查和缺少類別的情況 |
| 17（API 37） | 8.3.0.1035852144 | Pixel 8 Pro | 1.1.8：DexKit 找到全部類別和成員（182/182）；檢查了 Library Manager 搜尋、新增至相簿和回收所需的符號 |
| 17（API 37） | 8.2.1.1030128190 | Pixel 8 Pro, Pixel 11 Pro | 1.1.7：DexKit 找到全部類別和成員；在兩支手機上檢查了備份、Video Boost 路由和 Library Manager |
| 17（API 37） | 8.1.0.1020990585 | Pixel 8 Pro | 1.1.4：DexKit 找到所有類別和成員；已在裝置上檢查 Library Manager（快照、相簿、對 1 個項目恢復儲存空間） |
| 17（API 37） | 8.0.0.1011730683 | Pixel 8 Pro | 1.1.3：所有類別和成員均由 DexKit 找到；備份、Video Boost 路由和媒體庫工具已在裝置上檢查 |
| 17（API 37） | 7.98.0.1007591100 | Pixel 8 Pro | 1.5.0：所有類別皆由 DexKit 找到，備份探測通過，回收已在測試影片上驗證（1.3.2） |
| 17 QPR1（CP3A.261005.005） | 7.97.0.1000520730 | Pixel 8 Pro | DexKit 規則已針對此版本的 DEX 驗證；最後一次實機測試為 1.2.2-dev |

- **啟用條件。** 啟動時模組會檢查是否為 Android 13（API 33）以上版本的 64 位元 ARM 手機（僅測試過 Android 17）。在其他手機上它不掃描也不掛鉤任何內容，診斷頁面會顯示每個功能需要 Android 13 以上版本（64 位元 ARM）。之後每個功能只檢查自己用到的 DexKit 符號，缺少某個符號只會關閉該功能，Google 相簿在那裡維持原有行為。缺少類別的掃描會在接下來兩次啟動時重試，然後才儲存結果。
- **依功能掛鉤。** 備份和 Video Boost 的掛鉤會分別尋找和檢查。如果其中一個遺失，診斷中對應的一列會顯示 *不相容於 Google 相簿 …*，另一個照常運作。
- **相容性與診斷** 會顯示模組版本、Android、裝置、Google 相簿版本、libxposed API 和框架，並將每個功能在這支手機和這個相簿版本上標示為 ✓ 相容或 ✗ 不相容（你關閉的功能仍顯示相容）。
  **診斷記錄** 會在 `adb logcat -s PixelPhotosEvolved` 中加入詳細資訊。記錄維持英文。
- **安全模式。** 如果模組本身的程式碼在一分鐘內讓 Google 相簿當機 3 次，模組會自行關閉，並在下次啟動時顯示可能的原因和當機詳細資訊。相簿本身程式碼造成的當機不列入計算。

<table>
<tr>
<td align="center"><img src="docs/screenshots/diagnostics.png" width="250"><br><sub>模組和系統</sub></td>
<td align="center"><img src="docs/screenshots/diagnostics-features.png" width="250"><br><sub>功能相容性</sub></td>
</tr>
</table>

---

## 需求

- Android 13（API 33）以上版本，64 位元 ARM；已在 Android 17（API 37）上測試。1.1.9 之前掛鉤只會在 Android 17 上啟用
- 支援 **libxposed API 102** 的 Xposed 框架（已使用 Vector 2.2 測試）
- Google 相簿 8.4.0.1038368332（已使用 1.1.9-dev 測試）或 8.3.0.1035852144（已使用 1.1.8 測試）；只要 DexKit 規則能解析出所有必要的類別，其他版本也可使用（相容性與診斷頁面會顯示結果）

## 安裝

1. 從 [最新版本](https://github.com/MrxSiN/PixelPhotosEvolved/releases/latest) 或
   [Xposed 模組儲存庫](https://modules.lsposed.org/module/io.github.mrxsin.pixelphotosevolved) 安裝 APK。
2. 在 Xposed 管理器中啟用 **Pixel Photos Evolved**，範圍設為 **Google 相簿**（`com.google.android.apps.photos`）。
3. 強制停止 Google 相簿並重新開啟。
4. 個人資料相片 → **Pixel Photos Evolved**。

如要關閉，請在 Xposed 管理器中停用模組並重新啟動 Google 相簿。更多內容請參閱
[安裝與疑難排解](docs/INSTALLATION_AND_TROUBLESHOOTING.md)（英文）。

正式版 APK 在此建置，並由 [發布工作流程](.github/workflows/release.yml) 以發布金鑰重新簽署，同時同步到 Xposed 模組儲存庫。
[module/pixel_photos_module-signed.apk](module/pixel_photos_module-signed.apk) 是以 XAX 公開測試金鑰簽署的相同建置，用於重現。

## 運作方式

| 組成部分 | 位置 | 作用 |
|---|---|---|
| 模組 | [module/pixel_photos_module.xax](module/pixel_photos_module.xax) | 標準 XAX 儲存：生命週期、掛鉤、設定介面和診斷，由 XAX android-libxposed 目標編譯為 DEX |
| 策略 | [policy/](policy/) | 由 BBC 編譯為 ARM64 stdio 可執行檔的 Brainfuck 策略，封裝為 `lib/arm64-v8a/libppepolicy.so`（[ABI](policy/ABI.md)）。它不是 JNI 程式庫 |
| DexKit 相依元件 | [module/deps/](module/deps/) 和 `module/libdexkit.so` | 預先編譯的相依 DEX 和 ARM64 JNI，在執行時尋找經混淆的相簿類別；[聲明](docs/THIRD_PARTY.md) |
| 資源 | [module/res/](module/res/) | 名稱、說明、自適應圖示，以及十種語言的介面文字（`values*/`） |

## 翻譯

介面文字使用標準的 Android 字串資源：英文位於 `module/res/values/ui_strings.xml`，每種語言各有一個
`module/res/values-*/strings.xml`。如要修正翻譯，請在該語言的檔案中編輯相同 `name` 的字串。如要新增語言，
請建立 `values-<locale>` 資料夾並包含所有 `ppe_*` 鍵。缺少的鍵會改用英文。

## 建置

本儲存庫中只有 Brainfuck 和標準 XAX 屬於原始碼。建置使用 [toolchain.lock.json](toolchain.lock.json) 中固定版本的
XAX SDK；一般建置工具放在儲存庫之外。[重現建置](docs/REPRODUCE.md)（英文）列出確切步驟：驗證儲存，以 XAX
建置策略可執行檔和模組 APK，以 aapt2 加入資源，然後簽署。[SHA256SUMS](SHA256SUMS) 列出所有保留的檔案。

## 證據

[狀態](report/STATUS.md) 區分了在裝置上檢查過、離線檢查過以及尚未測試的內容。[證據索引](docs/EVIDENCE.md) 連結所有報告（英文）。

## 支持

如果這個模組對你有用，可以[贊助它的開發](https://github.com/sponsors/MrxSiN)。

## 致謝

- [XAX](https://github.com/MrxSiN/XAX) — 語言、語意儲存和 Android 目標
- [BBC](https://github.com/MrxSiN/BBC) — Brainfuck 編譯器
- [DexKit](https://github.com/LuckyPray/DexKit) — 執行時 DEX 搜尋（[相依元件聲明](docs/THIRD_PARTY.md)）
- [libxposed](https://github.com/libxposed/api) 和 Vector

請參閱 [署名](docs/ATTRIBUTION.md)。Pixel Photos Evolved 與 Google 沒有關聯，也未獲得 Google 認可。
Google Photos 和 Pixel 是 Google LLC 的商標。
