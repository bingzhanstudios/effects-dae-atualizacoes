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
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <b>简体中文</b> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# 欢迎来到 Safelayer Creatives© 的仓库

<details>
<summary><b>目录</b></summary>

- [这里有什么](#这里有什么)
- [安装与运行](#安装与运行)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS(测试中)](#macos测试中)
  - [指定版本](#指定版本)
  - [发行形式](#发行形式)
- [工作原理](#工作原理)
- [更新](#更新)
- [常见问题](#常见问题)
- [资源](#资源)
- [参与贡献](#参与贡献)
- [联系团队](#联系团队)
- [安全](#安全)
- [行为准则](#行为准则)
- [许可证](#许可证)

</details>

## 这里有什么

本仓库存放 Safelayer Creatives© 的**安装包和版本说明**。Safelayer Creatives© 是一套面向创作者的免费开源软件。

目前已上线的是视频编辑器 **Safelayer Cut**:真正的时间线,每个片段都能加效果、调色风格和转场,支持 AI 抠像、自动字幕、翻译和带声音的 MP4 导出。

套件中的另外三款软件正在准备中:

- **Safelayer Stroke:** 网点、threshold、bitmap、霓虹、字形等;按印刷所需的尺寸导出 PNG 和 SVG。
- **Safelayer Motion:** 标记开始和结束,效果就会自动动起来;支持曲线和视频导出。
- **Safelayer Mark:** 品牌素材,例如带倒角、铬、金和光泽的 3D 标志循环旋转;导出 PNG 和视频。

无需订阅,依靠捐赠维持。它为什么存在,请看[我们的愿景](https://github.com/sfl-creatives)。

安装后的应用会读取这里发布的版本并自动更新。源代码以 GPL-3.0 许可证开源,位于 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives)。

> [!NOTE]
> 应用支持葡萄牙语、英语和西班牙语。本仓库的版本说明和其他文档以葡萄牙语撰写。

---

## 安装与运行

> [!NOTE]
> Safelayer Creatives© 可在 **Windows 10 和 11**(64 位)以及 **Linux**(64 位)上运行。**macOS** 版本仍在测试中。

### Windows

#### 安装程序(推荐)

下载安装程序并打开:

**[⬇ 下载 Windows 版 Safelayer Creatives©](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

它只为当前用户安装(无需管理员权限),会在开始菜单创建快捷方式,并在每次有新版本时**自动更新**。这是我们推荐的方式。

#### 便携版

如果想免安装运行(U 盘、不允许安装软件的电脑),请在[最新版本](https://github.com/sfl-creatives/atualizacoes/releases/latest)页面的 **Assets** 中下载 `sfl-creatives-<版本>-windows-10-e-11-portatil.exe` 并打开。

> [!IMPORTANT]
> 便携版**不会自动更新**:有新版本时它会提醒你,并带你去下载页面。

### Linux

在[最新版本](https://github.com/sfl-creatives/atualizacoes/releases/latest)页面的 **Assets** 中,二选一:

#### AppImage(任意发行版,推荐)

下载 `sfl-creatives-<版本>-linux.AppImage`,赋予执行权限后打开:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

也可以在文件属性中勾选**允许作为程序执行文件**,然后双击打开。AppImage 会**自动更新**。

#### .deb(Ubuntu、Debian 及其衍生版)

下载 `sfl-creatives-<版本>-linux-ubuntu-e-debian.deb` 并安装:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

应用会以 **Safelayer Creatives©** 的名字出现在应用菜单中。`.deb` 会在有新版本时提醒你,但需要用同样的方式手动下载和安装。

### macOS(测试中)

我们正在 Mac 上测试 Safelayer Creatives©,还没有向所有人发布。请在 **[Mac 测试版](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**页面的 **Assets** 中下载 `.zip`:

| 文件 | 适用于 |
|---|---|
| `sfl-creatives-<版本>-macos-arm64.zip` | 搭载 Apple 芯片的 Mac(M1 及以后) |
| `sfl-creatives-<版本>-macos-x64.zip` | 搭载 Intel 处理器的 Mac |

> [!TIP]
> 不知道自己的是哪种?点击苹果菜单中的**关于本机**。**芯片 Apple M…** 对应 `arm64`;**处理器 Intel** 对应 `x64`。

由于应用还没有经过 Apple 公证,需要在 Mac 上允许它一次:

1. 解压 `.zip`,把 **safelayer editor** 拖到**应用程序**文件夹。
2. 打开**终端**并运行:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. 像平常一样打开应用。

不用终端的话:先尝试打开一次应用,然后前往**系统设置**中的**隐私与安全性**,点击**仍要打开**。

> [!IMPORTANT]
> 在 Mac 上应用**不会自动更新**:有新版本时它会提醒你,并带你去下载页面。

### 指定版本

所有版本都在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases) 中。打开对应版本,在 **Assets** 中下载。

### 发行形式

| 发行形式 | 系统 | 自动更新 | 链接 |
|---|---|---|---|
| 安装程序 | Windows 10 和 11,x64 | 是 | [下载](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| 便携版 | Windows 10 和 11,x64 | 否(仅提醒) | [版本页面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux,x64 | 是 | [版本页面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu、Debian 及其衍生版,x64 | 否(仅提醒) | [版本页面](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip(测试中) | macOS,Apple 芯片或 Intel | 否(仅提醒) | [Mac 测试版](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> 上面的安装程序链接永远不变:它总是下载最新版本。可以发给还没有这个应用的人。

---

## 工作原理

每个效果接收一张图片、一段视频或一段文字,提供精细的调节,并导出结果;预览由显卡绘制,编辑不会卡顿。每段视频都会在你的电脑上生成一个轻量副本,让预览播放和跳转都不卡;导出始终使用原始文件。

一切都在你的电脑上运行。自动字幕、翻译、移除背景和对象抠像都**在你自己的电脑上**运行 AI:每个模型只在第一次有人使用时下载,每个文件在运行前都会经过校验。

你的作品保存在**项目**中,每次修改都会自动保存。关闭时,应用总会先询问。用 X 关闭开始界面时,应用会留在时钟旁边的系统托盘中;要彻底关闭,请使用**退出**。

---

## 更新

安装版会在**打开时、每 10 分钟一次以及你回到应用时**检查更新。有新版本时,开始界面的**打开**按钮会变成**更新**:新版本在后台下载,你可以继续工作,之后只需按**重启**。可以在**设置**、**更新**、**自动检查**中关闭检查。检查只通过 HTTPS 与 GitHub 通信,不会发送任何关于你的信息。

每个版本都附有更新说明,可在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases) 页面和应用内查看。

---

## 常见问题

### 打开安装程序时,Windows 显示"Windows 已保护你的电脑"

**原因:** 安装程序还没有数字签名,而 SmartScreen 会对所有未签名的新程序发出警告。

**解决方法:** 点击**更多信息**,再点击**仍要运行**。请始终从本仓库下载。

### Linux 打不开 AppImage

**原因:** 文件还没有执行权限,或者缺少 AppImage 所用的 FUSE 库。

**解决方法:** 对文件运行 `chmod +x`(见 [Linux](#linux))。如果仍然打不开,请安装 FUSE(Ubuntu 22.04 及以后:`sudo apt install libfuse2`)或改用 `.deb`。

### Mac 提示应用"已损坏"或"无法打开"

**原因:** 应用还没有 Apple 的签名,macOS 会阻止没有签名的下载应用。

**解决方法:** 运行 [macOS(测试中)](#macos测试中)中的终端命令后重新打开,或在系统设置的隐私与安全性中使用**仍要打开**。

### 自动字幕(或 AI 抠像)第一次很慢

**原因:** 第一次使用时,应用会下载 AI 模型并校验每个文件。

**解决方法:** 等它完成即可;之后模型已经在你的电脑上,会立即打开。

### 我用的是便携版,没有收到新版本

**原因:** 便携版不会自动更新。

**解决方法:** 在 [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) 页面下载新版本,或改用[安装程序](#安装程序推荐)。

---

## 资源

- [版本说明](https://github.com/sfl-creatives/atualizacoes/releases):每个版本的变化。
- [提交错误报告](https://github.com/sfl-creatives/atualizacoes/issues/new/choose)。

---

## 参与贡献

我们珍视每一份反馈和建议:每个版本都源自它们。

**在提交 issue 之前**,请先阅读[贡献指南](../../CONTRIBUTING.md),让你的报告包含我们需要的一切。

想参与代码?代码位于 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives),pull request 也提交到那里。

## 联系团队

联系团队最简单的方式是 [issues](https://github.com/sfl-creatives/atualizacoes/issues)。

请在那里提交错误报告和建议,但**请先搜索是否已经有相同的 issue,无论是开启还是已关闭**。

- Renato Sousa,产品负责人与设计:[@myangdae](https://github.com/myangdae)

## 安全

请不要在公开的 issue 中报告安全漏洞。报告方式见 [SECURITY.md](../../SECURITY.md)。

---

## 行为准则

本项目采用基于 Contributor Covenant 的[行为准则](../../CODE_OF_CONDUCT.md)。

## 许可证

Safelayer Creatives© **免费**且**开源**,采用 [GPL-3.0](../../LICENSE) 许可证:你可以使用、研究、修改和分享它,前提是你分发的版本同样开源并采用相同的许可证。代码位于 [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives)。

你用这个应用创作的内容(图片、视频、动画)归你所有:我们不主张任何权利。

名称、标志和美术**不**在许可证范围内:修改后的版本需要使用自己的名称和外观。见 [MARCAS.md](../../MARCAS.md)。

<sub>Safelayer Creatives© 是本项目的自有品牌,是 Bingzhan Studio® 的软件,由 AUREA Studio 团队制作。</sub>
