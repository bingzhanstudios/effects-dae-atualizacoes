<p align="center">
  <img src="../../docs/capa.webp" alt="Safelayer Creatives©" width="100%">
</p>

<p align="center">
  <a href="https://github.com/sfl-creatives/atualizacoes/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/sfl-creatives/atualizacoes?label=version&style=flat-square&color=c6ff00&labelColor=0b0b0c"></a>
  <a href="https://github.com/sfl-creatives/atualizacoes/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/sfl-creatives/atualizacoes/total?label=downloads&style=flat-square&labelColor=0b0b0c"></a>
  <img alt="Windows 10 | 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage%20%7C%20.deb-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="macOS beta" src="https://img.shields.io/badge/macOS-beta-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Free" src="https://img.shields.io/badge/price-free-8b5cf6?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <b>繁體中文</b> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# 歡迎來到 Safelayer Creatives© 的儲存庫

<details>
<summary><b>目錄</b></summary>

- [這裡有什麼](#這裡有什麼)
- [安裝與執行](#安裝與執行)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS(測試中)](#macos測試中)
  - [指定版本](#指定版本)
  - [發行形式](#發行形式)
- [運作方式](#運作方式)
- [更新](#更新)
- [常見問題](#常見問題)
- [資源](#資源)
- [參與貢獻](#參與貢獻)
- [聯絡團隊](#聯絡團隊)
- [安全性](#安全性)
- [行為準則](#行為準則)
- [授權](#授權)

</details>

## 這裡有什麼

本儲存庫存放 Safelayer Creatives© 的**安裝檔與版本說明**。Safelayer Creatives© 是一套為創作者打造的免費開源軟體。

目前已上線的是影片剪輯器 **Safelayer Cut**:真正的時間軸,每個片段都能加上效果、風格與轉場,支援 AI 去背、自動字幕、翻譯,以及含聲音的 MP4 匯出。

套件中的另外三款軟體正在準備中:

- **Safelayer Stroke:** 網點、threshold、bitmap、霓虹、字形等;以印刷所需的尺寸匯出 PNG 與 SVG。
- **Safelayer Motion:** 標記開始與結束,效果就會自動動起來;支援曲線與影片匯出。
- **Safelayer Mark:** 品牌素材,例如帶有倒角、鉻、金與光澤的 3D 標誌循環旋轉;匯出 PNG 與影片。

不需訂閱,靠捐款維持。它為什麼存在,請看[我們的願景](https://github.com/sfl-creatives)。

安裝後的應用程式會讀取這裡發布的版本並自動更新。原始碼以 GPL-3.0 授權開放,位於 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives)。

> [!NOTE]
> 應用程式提供葡萄牙文、英文與西班牙文介面。本儲存庫的版本說明與其他文件以葡萄牙文撰寫。

---

## 安裝與執行

> [!NOTE]
> Safelayer Creatives© 可在 **Windows 10 與 11**(64 位元)及 **Linux**(64 位元)上執行。**macOS** 版本仍在測試中。

### Windows

#### 安裝程式(建議)

下載安裝程式並開啟:

**[⬇ 下載 Windows 版 Safelayer Creatives©](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

它只會安裝給你的使用者帳戶(不需要系統管理員權限),會在開始功能表建立捷徑,並在每次有新版本時**自動更新**。這是我們建議的方式。

#### 可攜版

若想免安裝執行(隨身碟、不允許安裝軟體的電腦),請在[最新版本](https://github.com/sfl-creatives/atualizacoes/releases/latest)頁面的 **Assets** 中下載 `sfl-creatives-<版本>-windows-10-e-11-portatil.exe` 並開啟。

> [!IMPORTANT]
> 可攜版**不會自動更新**:有新版本時會提醒你,並帶你前往下載頁面。

### Linux

在[最新版本](https://github.com/sfl-creatives/atualizacoes/releases/latest)頁面的 **Assets** 中,二擇一:

#### AppImage(任何發行版,建議)

下載 `sfl-creatives-<版本>-linux.AppImage`,給予執行權限後開啟:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

也可以在檔案內容中勾選**允許以程式執行檔案**,再按兩下開啟。AppImage 會**自動更新**。

#### .deb(Ubuntu、Debian 及其衍生版)

下載 `sfl-creatives-<版本>-linux-ubuntu-e-debian.deb` 並安裝:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

應用程式會以 **Safelayer Creatives©** 的名稱出現在應用程式選單中。`.deb` 會在有新版本時提醒你,但需要用同樣的方式手動下載與安裝。

### macOS(測試中)

我們正在 Mac 上測試 Safelayer Creatives©,尚未對所有人發布。請在 **[Mac 測試版](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**頁面的 **Assets** 中下載 `.zip`:

| 檔案 | 適用於 |
|---|---|
| `sfl-creatives-<版本>-macos-arm64.zip` | 搭載 Apple 晶片的 Mac(M1 以後) |
| `sfl-creatives-<版本>-macos-x64.zip` | 搭載 Intel 處理器的 Mac |

> [!TIP]
> 不知道自己的是哪一種?點選蘋果選單中的**關於這台 Mac**。**晶片 Apple M…** 是 `arm64`;**處理器 Intel** 是 `x64`。

由於應用程式尚未經過 Apple 公證,需要在 Mac 上允許它一次:

1. 解壓縮 `.zip`,把 **safelayer editor** 拖到**應用程式**資料夾。
2. 開啟**終端機**並執行:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. 像平常一樣開啟應用程式。

不用終端機的話:先試著開啟一次應用程式,然後前往**系統設定**中的**隱私權與安全性**,點選**強制打開**。

> [!IMPORTANT]
> 在 Mac 上應用程式**不會自動更新**:有新版本時會提醒你,並帶你前往下載頁面。

### 指定版本

所有版本都在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases) 中。開啟該版本,在 **Assets** 中下載。

### 發行形式

| 發行形式 | 系統 | 自動更新 | 連結 |
|---|---|---|---|
| 安裝程式 | Windows 10 與 11,x64 | 是 | [下載](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| 可攜版 | Windows 10 與 11,x64 | 否(僅提醒) | [版本頁面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux,x64 | 是 | [版本頁面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu、Debian 及其衍生版,x64 | 否(僅提醒) | [版本頁面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip(測試中) | macOS,Apple 晶片或 Intel | 否(僅提醒) | [Mac 測試版](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> 上方的安裝程式連結永遠不變:它一律下載最新版本。可以傳給還沒有這個應用程式的人。

---

## 運作方式

每個效果接收一張圖片、一段影片或一段文字,提供精細的調整,並匯出結果;預覽由顯示卡繪製,剪輯不會卡頓。每段影片都會在你的電腦上產生一份輕量副本,讓預覽播放與跳轉都不卡;匯出一律使用原始檔案。

一切都在你的電腦上執行。自動字幕、翻譯、移除背景與物件去背都**在你自己的電腦上**執行 AI:每個模型只會在第一次有人使用時下載,每個檔案在執行前都會經過驗證。

你的作品保存在**專案**中,每次修改都會自動儲存。關閉時,應用程式一律會先詢問。用 X 關閉開始畫面時,應用程式會留在時鐘旁的系統匣中;要完全關閉,請使用**結束**。

---

## 更新

安裝版會在**開啟時、每 10 分鐘一次,以及你回到應用程式時**檢查更新。有新版本時,開始畫面的**開啟**按鈕會變成**更新**:新版本在背景下載,你可以繼續工作,之後只要按**重新啟動**。可以在**設定**、**更新**、**自動檢查**中關閉檢查。檢查只透過 HTTPS 與 GitHub 通訊,不會傳送任何關於你的資訊。

每個版本都附有更新說明,可在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases) 頁面與應用程式內查看。

---

## 常見問題

### 開啟安裝程式時,Windows 顯示「Windows 已保護您的電腦」

**原因:** 安裝程式還沒有數位簽章,而 SmartScreen 會對所有未簽章的新程式發出警告。

**解決方法:** 點選**其他資訊**,再點選**仍要執行**。請一律從本儲存庫下載。

### Linux 無法開啟 AppImage

**原因:** 檔案還沒有執行權限,或缺少 AppImage 所使用的 FUSE 函式庫。

**解決方法:** 對檔案執行 `chmod +x`(見 [Linux](#linux))。若仍無法開啟,請安裝 FUSE(Ubuntu 22.04 以後:`sudo apt install libfuse2`)或改用 `.deb`。

### Mac 顯示應用程式「已損毀」或「無法打開」

**原因:** 應用程式還沒有 Apple 的簽章,macOS 會封鎖沒有簽章的下載應用程式。

**解決方法:** 執行 [macOS(測試中)](#macos測試中)中的終端機指令後重新開啟,或在系統設定的隱私權與安全性中使用**強制打開**。

### 自動字幕(或 AI 去背)第一次很慢

**原因:** 第一次使用時,應用程式會下載 AI 模型並驗證每個檔案。

**解決方法:** 等它完成即可;之後模型已經在你的電腦上,會立即開啟。

### 我用的是可攜版,沒有收到新版本

**原因:** 可攜版不會自動更新。

**解決方法:** 在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) 頁面下載新版本,或改用[安裝程式](#安裝程式建議)。

---

## 資源

- [版本說明](https://github.com/sfl-creatives/atualizacoes/releases):每個版本的變更。
- [提交錯誤回報](https://github.com/sfl-creatives/atualizacoes/issues/new/choose)。

---

## 參與貢獻

我們珍惜每一份回報與建議:每個版本都源自它們。

**在開 issue 之前**,請先閱讀[貢獻指南](../../CONTRIBUTING.md),讓你的回報包含我們需要的一切。

想參與程式碼?程式碼位於 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives),pull request 也提交到那裡。

## 聯絡團隊

聯絡團隊最簡單的方式是 [issues](https://github.com/sfl-creatives/atualizacoes/issues)。

請在那裡提交錯誤回報與建議,但**請先搜尋是否已有相同的 issue,不論是開啟或已關閉**。

- Renato Sousa,產品負責人與設計:[@myangdae](https://github.com/myangdae)

## 安全性

請不要在公開的 issue 中回報安全漏洞。回報方式見 [SECURITY.md](../../SECURITY.md)。

---

## 行為準則

本專案採用以 Contributor Covenant 為基礎的[行為準則](../../CODE_OF_CONDUCT.md)。

## 授權

Safelayer Creatives© **免費**且**開源**,採用 [GPL-3.0](../../LICENSE) 授權:你可以使用、研究、修改與分享,前提是你散布的版本同樣開源並採用相同授權。程式碼位於 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives)。

你用這個應用程式創作的內容(圖片、影片、動畫)屬於你:我們不主張任何權利。

名稱、標誌與美術**不**在授權範圍內:修改後的版本需要使用自己的名稱與外觀。見 [MARCAS.md](../../MARCAS.md)。

<sub>Safelayer Creatives© 是本專案的自有品牌,為 Bingzhan Studio® 的軟體,由 AUREA Studio 團隊製作。</sub>
