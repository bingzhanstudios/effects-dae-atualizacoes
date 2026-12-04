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
  <a href="README.en.md">English</a> | <b>日本語</b> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# Safelayer Creatives© のリポジトリへようこそ

<details>
<summary><b>目次</b></summary>

- [ここにあるもの](#ここにあるもの)
- [インストールと起動](#インストールと起動)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS(テスト中)](#macosテスト中)
  - [特定のバージョン](#特定のバージョン)
  - [配布形式](#配布形式)
- [しくみ](#しくみ)
- [アップデート](#アップデート)
- [よくある質問](#よくある質問)
- [リソース](#リソース)
- [コントリビュート](#コントリビュート)
- [チームへの連絡](#チームへの連絡)
- [セキュリティ](#セキュリティ)
- [行動規範](#行動規範)
- [ライセンス](#ライセンス)

</details>

## ここにあるもの

このリポジトリには、クリエイターのための無料でオープンソースのスイート Safelayer Creatives© の**インストーラーとリリースノート**があります。

現在公開中なのは動画エディター **Safelayer Cut** です。本格的なタイムラインで、クリップごとにエフェクト、ルック、トランジションを使え、AI による切り抜き、自動字幕、翻訳、音声付き MP4 書き出しに対応しています。

スイートのほかの 3 つのソフトウェアは準備中です。

- **Safelayer Stroke:** 網点、threshold、bitmap、ネオン、グリフなど。印刷にちょうどよいサイズで PNG と SVG を書き出します。
- **Safelayer Motion:** 始点と終点を決めるだけでエフェクトが自動でアニメーションします。カーブと動画書き出しに対応。
- **Safelayer Mark:** ベベル、クローム、ゴールド、光沢のある 3D ロゴがループで回転するなど、ブランド素材を作れます。PNG と動画を書き出します。

サブスクリプションはなく、寄付で運営しています。存在する理由は[私たちのビジョン](https://github.com/sfl-creatives)にあります。

インストールしたアプリは、ここで公開されたバージョンを読み取って更新されます。ソースコードは GPL-3.0 ライセンスで公開しており、[sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) にあります。

> [!NOTE]
> アプリはポルトガル語、英語、スペイン語に対応しています。このリポジトリのリリースノートやほかのドキュメントはポルトガル語で書かれています。

---

## インストールと起動

> [!NOTE]
> Safelayer Creatives© は **Windows 10 と 11**(64 ビット)および **Linux**(64 ビット)で動作します。**macOS** 版はまだテスト中です。

### Windows

#### インストーラー(推奨)

インストーラーをダウンロードして開きます。

**[⬇ Windows 版 Safelayer Creatives© をダウンロード](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

お使いのユーザーだけにインストールされ(管理者権限は不要)、スタートメニューにショートカットを作成し、新しいバージョンが出るたびに**自動で更新**されます。私たちが推奨する方法です。

#### ポータブル版

インストールせずに使う場合(USB メモリ、インストールが許可されていないパソコンなど)は、[最新バージョン](https://github.com/sfl-creatives/atualizacoes/releases/latest)のページの **Assets** から `sfl-creatives-<バージョン>-windows-10-e-11-portatil.exe` をダウンロードして開きます。

> [!IMPORTANT]
> ポータブル版は**自動で更新されません**。新しいバージョンが出るとお知らせし、ダウンロードページへ案内します。

### Linux

[最新バージョン](https://github.com/sfl-creatives/atualizacoes/releases/latest)のページの **Assets** から、どちらかを選びます。

#### AppImage(どのディストリビューションでも可、推奨)

`sfl-creatives-<バージョン>-linux.AppImage` をダウンロードし、実行権限を付けて開きます。

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

ファイルのプロパティで**プログラムとして実行可能**にチェックを入れ、ダブルクリックで開くこともできます。AppImage は**自動で更新**されます。

#### .deb(Ubuntu、Debian とその派生)

`sfl-creatives-<バージョン>-linux-ubuntu-e-debian.deb` をダウンロードしてインストールします。

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

アプリはアプリケーションメニューに **Safelayer Creatives©** として表示されます。`.deb` は新しいバージョンが出るとお知らせしますが、同じ手順で手動でダウンロードしてインストールします。

### macOS(テスト中)

Mac 版の Safelayer Creatives© はテスト中で、まだ一般向けには公開していません。**[Mac 版テスト](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**のページの **Assets** から `.zip` をダウンロードします。

| ファイル | 対象 |
|---|---|
| `sfl-creatives-<バージョン>-macos-arm64.zip` | Apple チップ搭載の Mac(M1 以降) |
| `sfl-creatives-<バージョン>-macos-x64.zip` | Intel プロセッサ搭載の Mac |

> [!TIP]
> どちらかわからない場合は、Apple メニューから**この Mac について**をクリックします。**チップ Apple M…** なら `arm64`、**プロセッサ Intel** なら `x64` です。

アプリはまだ Apple の公証を受けていないため、Mac で一度だけ許可する必要があります。

1. `.zip` を展開し、**safelayer editor** を**アプリケーション**フォルダにドラッグします。
2. **ターミナル**を開いて次を実行します。

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. いつもどおりアプリを開きます。

ターミナルを使わない場合: 一度アプリを開こうとしてから、**システム設定**の**プライバシーとセキュリティ**で**このまま開く**をクリックします。

> [!IMPORTANT]
> Mac ではアプリは**自動で更新されません**。新しいバージョンが出るとお知らせし、ダウンロードページへ案内します。

### 特定のバージョン

すべてのバージョンは [Releases](https://github.com/sfl-creatives/atualizacoes/releases) にあります。バージョンを開き、**Assets** からダウンロードしてください。

### 配布形式

| 配布形式 | システム | 自動更新 | リンク |
|---|---|---|---|
| インストーラー | Windows 10 と 11、x64 | あり | [ダウンロード](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| ポータブル版 | Windows 10 と 11、x64 | なし(お知らせのみ) | [バージョンページ](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux、x64 | あり | [バージョンページ](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu、Debian とその派生、x64 | なし(お知らせのみ) | [バージョンページ](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip(テスト中) | macOS、Apple チップまたは Intel | なし(お知らせのみ) | [Mac 版テスト](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> 上のインストーラーのリンクは変わりません。いつでも最新バージョンをダウンロードします。まだアプリを持っていない人に送ってください。

---

## しくみ

各エフェクトは画像、動画、テキストを受け取り、細かな調整を用意して結果を書き出します。プレビューはグラフィックカードで描画するので、編集が重くなりません。どの動画にもお使いのパソコン上で軽量版が作られ、プレビューはカクつかずに再生やジャンプができます。書き出しには常に元のファイルを使います。

すべてお使いのパソコン上で動きます。自動字幕、翻訳、背景を削除、オブジェクトの切り抜きは、AI を**お使いのパソコン上で**動かします。各モデルは最初に使ったときにだけダウンロードされ、実行前にすべてのファイルを検証します。

作品は**プロジェクト**に保存され、変更のたびに自動で保存されます。閉じるときは、アプリが必ず先に確認します。スタート画面を × で閉じると、アプリは時計の近くのシステムトレイに残ります。完全に終了するには**終了**を使ってください。

---

## アップデート

インストール版は、**起動時、10 分ごと、アプリに戻ったとき**にアップデートを確認します。新しいバージョンが出ると、スタート画面の**開く**ボタンが**アップデート**に変わります。作業を続けている間にバックグラウンドでダウンロードされ、あとは**再起動**を押すだけです。確認は**設定**の**アップデート**にある**自動で確認**でオフにできます。確認は HTTPS で GitHub とだけ通信し、あなたに関する情報は何も送りません。

各バージョンには変更点のノートがあり、[Releases](https://github.com/sfl-creatives/atualizacoes/releases) のページとアプリ内で読めます。

---

## よくある質問

### インストーラーを開いたら「Windows によって PC が保護されました」と表示された

**原因:** インストーラーにはまだデジタル署名がなく、SmartScreen は署名のない新しいプログラムすべてに警告を出します。

**解決方法:** **詳細情報**をクリックしてから**実行**をクリックします。ダウンロードは必ずこのリポジトリから行ってください。

### Linux で AppImage が開かない

**原因:** ファイルにまだ実行権限がないか、AppImage が使う FUSE ライブラリがありません。

**解決方法:** ファイルに `chmod +x` を実行します([Linux](#linux) を参照)。それでも開かない場合は FUSE をインストールするか(Ubuntu 22.04 以降では `sudo apt install libfuse2`)、`.deb` を使ってください。

### Mac でアプリが「壊れている」または「開けません」と表示される

**原因:** アプリにはまだ Apple の署名がなく、macOS は署名のないダウンロードアプリをブロックします。

**解決方法:** [macOS(テスト中)](#macosテスト中)のターミナルのコマンドを実行してから開き直すか、システム設定のプライバシーとセキュリティで**このまま開く**を使ってください。

### 自動字幕(または AI の切り抜き)が初回に時間がかかった

**原因:** 初回は、アプリが AI モデルをダウンロードし、すべてのファイルを検証します。

**解決方法:** 終わるまでお待ちください。次回からはパソコンにあるので、すぐに開きます。

### ポータブル版を使っていて、新しいバージョンが届かない

**原因:** ポータブル版は自動で更新されません。

**解決方法:** [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) のページから新しいバージョンをダウンロードするか、[インストーラー](#インストーラー推奨)に切り替えてください。

---

## リソース

- [リリースノート](https://github.com/sfl-creatives/atualizacoes/releases): 各バージョンの変更点。
- [バグを報告する](https://github.com/sfl-creatives/atualizacoes/issues/new/choose)。

---

## コントリビュート

報告や提案はどれもうれしく思います。どのバージョンもそこから生まれています。

**issue を開く前に**、必要な情報がそろった報告になるよう、[コントリビューションガイド](../../CONTRIBUTING.md)を読んでください。

コードに関わりたい方へ: コードは [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) にあり、プルリクエストはそちらで受け付けています。

## チームへの連絡

チームに連絡するいちばん簡単な方法は [issues](https://github.com/sfl-creatives/atualizacoes/issues) です。

バグの報告や提案はそこに書いてください。ただし、**先に同じ issue が(オープンかクローズかを問わず)ないか検索してください**。

- Renato Sousa(プロダクトオーナー、デザイン): [@myangdae](https://github.com/myangdae)

## セキュリティ

セキュリティ上の問題は公開の issue で報告しないでください。報告方法は [SECURITY.md](../../SECURITY.md) をご覧ください。

---

## 行動規範

このプロジェクトは Contributor Covenant に基づく[行動規範](../../CODE_OF_CONDUCT.md)を採用しています。

## ライセンス

Safelayer Creatives© は**無料**かつ**オープンソース**で、[GPL-3.0](../../LICENSE) ライセンスです。配布するバージョンもオープンソースで同じライセンスにする限り、使用、研究、改変、共有ができます。コードは [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) にあります。

アプリで作ったもの(画像、動画、アニメーション)はあなたのものです。私たちはそれに対していかなる権利も主張しません。

名前、ロゴ、アートワークはライセンスに**含まれません**。改変版には独自の名前と見た目が必要です。[MARCAS.md](../../MARCAS.md) をご覧ください。

<sub>Safelayer Creatives© はプロジェクト独自のブランドで、Bingzhan Studio® のソフトウェアです。AUREA Studio チームが制作しています。</sub>
