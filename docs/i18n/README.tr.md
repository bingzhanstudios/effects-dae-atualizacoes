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
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <b>Türkçe</b>
</p>

# Safelayer Creatives© deposuna hoş geldiniz

<details>
<summary><b>İçindekiler</b></summary>

- [Burada neler var](#burada-neler-var)
- [Kurulum ve çalıştırma](#kurulum-ve-çalıştırma)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (test aşamasında)](#macos-test-aşamasında)
  - [Belirli bir sürüm](#belirli-bir-sürüm)
  - [Dağıtımlar](#dağıtımlar)
- [Nasıl çalışır](#nasıl-çalışır)
- [Güncellemeler](#güncellemeler)
- [Sık sorulan sorular](#sık-sorulan-sorular)
- [Kaynaklar](#kaynaklar)
- [Katkıda bulunma](#katkıda-bulunma)
- [Ekiple iletişim](#ekiple-iletişim)
- [Güvenlik](#güvenlik)
- [Davranış kuralları](#davranış-kuralları)
- [Lisans](#lisans)

</details>

## Burada neler var

Bu depo, yaratıcılar için ücretsiz ve açık kaynaklı paket Safelayer Creatives©'in **yükleyicilerini ve sürüm notlarını** barındırır.

Bugün **Safelayer Cut** kullanıma hazır, yani video düzenleyici: her klipte efektler, görünümler ve geçişler içeren gerçek bir zaman çizelgesi, yapay zekâ ile dekupaj, otomatik altyazı, çeviri ve sesli MP4 dışa aktarma.

Paketteki diğer üç yazılım hazırlanıyor:

- **Safelayer Stroke:** yarım ton tram, threshold, bitmap, neon, glifler ve daha fazlası; baskı için doğru ölçüde PNG ve SVG dışa aktarır.
- **Safelayer Motion:** başlangıcı ve bitişi işaretleyin, efekt kendi kendine canlansın; eğriler ve video dışa aktarma.
- **Safelayer Mark:** pahlı, kromlu, altın ve parlak 3D logo gibi döngüde dönen marka varlıkları; PNG ve video dışa aktarır.

Abonelik yok, bağışlarla sürdürülüyor. Neden var olduğunu [vizyonumuzda](https://github.com/sfl-creatives) anlatıyoruz.

Yüklenen uygulama burada yayımlanan sürümleri okur ve kendini günceller. Kaynak kodu GPL-3.0 lisansıyla açıktır ve [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) adresindedir.

> [!NOTE]
> Uygulama Portekizce, İngilizce ve İspanyolca dillerindedir. Bu depodaki sürüm notları ve diğer belgeler Portekizce yazılmıştır.

---

## Kurulum ve çalıştırma

> [!NOTE]
> Safelayer Creatives© **Windows 10 ve 11** (64 bit) ile **Linux** (64 bit) üzerinde çalışır. **macOS** sürümü hâlâ test aşamasındadır.

### Windows

#### Yükleyici (önerilen)

Yükleyiciyi indirip açın:

**[⬇ Windows için Safelayer Creatives©'i indirin](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

Yalnızca sizin kullanıcınız için kurulur (yönetici izni istemez), Başlat menüsüne kısayol ekler ve her yeni sürümde **kendini günceller**. Tercih ettiğimiz yol budur.

#### Taşınabilir

Kurmadan çalıştırmak için (USB bellek, kurulum izni olmayan bilgisayar), [en yeni sürüm](https://github.com/sfl-creatives/atualizacoes/releases/latest) sayfasında **Assets** altından `sfl-creatives-<sürüm>-windows-10-e-11-portatil.exe` dosyasını indirip açın.

> [!IMPORTANT]
> Taşınabilir sürüm **kendini güncellemez**: yeni bir sürüm çıktığında haber verir ve sizi indirme sayfasına götürür.

### Linux

[En yeni sürüm](https://github.com/sfl-creatives/atualizacoes/releases/latest) sayfasında, **Assets** altında ikisinden birini seçin:

#### AppImage (her dağıtım, önerilen)

`sfl-creatives-<sürüm>-linux.AppImage` dosyasını indirin, çalıştırma izni verin ve açın:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

Dosya özelliklerinde **Dosyanın program olarak çalıştırılmasına izin ver** seçeneğini işaretleyip çift tıklayarak da açabilirsiniz. AppImage **kendini günceller**.

#### .deb (Ubuntu, Debian ve türevleri)

`sfl-creatives-<sürüm>-linux-ubuntu-e-debian.deb` dosyasını indirip kurun:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

Uygulama, uygulamalar menüsünde **Safelayer Creatives©** adıyla görünür. `.deb` yeni bir sürüm çıktığında haber verir, ama sürüm aynı şekilde elle indirilip kurulur.

### macOS (test aşamasında)

Safelayer Creatives©'i Mac üzerinde test ediyoruz ve henüz herkes için bir sürüm yayımlamadık. **[Mac testi](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)** sayfasında **Assets** altından `.zip` dosyasını indirin:

| Dosya | Ne için |
|---|---|
| `sfl-creatives-<sürüm>-macos-arm64.zip` | Apple çipli Mac'ler (M1 ve sonrası) |
| `sfl-creatives-<sürüm>-macos-x64.zip` | Intel işlemcili Mac'ler |

> [!TIP]
> Sizinkinin hangisi olduğunu bilmiyor musunuz? Apple menüsüne ve **Bu Mac Hakkında**'ya tıklayın. **Çip Apple M…** `arm64`, **İşlemci Intel** `x64` demektir.

Uygulama henüz Apple tarafından onaylanmadığı için Mac'in ona bir kez izin vermesi gerekir:

1. `.zip` dosyasını açın ve **safelayer editor**'ı **Uygulamalar** klasörüne sürükleyin.
2. **Terminal**'i açıp şunu çalıştırın:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Uygulamayı normal şekilde açın.

Terminal olmadan: uygulamayı bir kez açmayı deneyin, **Sistem Ayarları**, **Gizlilik ve Güvenlik** bölümüne gidin ve **Yine de Aç**'a tıklayın.

> [!IMPORTANT]
> Mac'te uygulama **kendini güncellemez**: yeni bir sürüm çıktığında haber verir ve sizi indirme sayfasına götürür.

### Belirli bir sürüm

Tüm sürümler [Releases](https://github.com/sfl-creatives/atualizacoes/releases) sayfasındadır. Sürümü açın ve **Assets** altından indirin.

### Dağıtımlar

| Dağıtım | Sistem | Kendini günceller | Bağlantı |
|---|---|---|---|
| Yükleyici | Windows 10 ve 11, x64 | Evet | [İndir](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Taşınabilir | Windows 10 ve 11, x64 | Hayır (yalnızca haber verir) | [Sürüm sayfası](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Evet | [Sürüm sayfası](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian ve türevleri, x64 | Hayır (yalnızca haber verir) | [Sürüm sayfası](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (test aşamasında) | macOS, Apple çip veya Intel | Hayır (yalnızca haber verir) | [Mac testi](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> Yukarıdaki yükleyici bağlantısı hiç değişmez: her zaman en yeni sürümü indirir. Uygulaması henüz olmayan herkese gönderebilirsiniz.

---

## Nasıl çalışır

Her efekt bir görsel, video ya da metin alır, ince ayarlar sunar ve sonucu dışa aktarır; düzenleme hafif kalsın diye önizleme ekran kartında çizilir. Her videonun bilgisayarınızda hazırlanan hafif bir kopyası olur, böylece önizleme takılmadan oynar ve atlar; dışa aktarma her zaman orijinal dosyayı kullanır.

Her şey bilgisayarınızda çalışır. Otomatik altyazı, çeviri, Arka planı kaldır ve nesne dekupajı yapay zekâyı **kendi bilgisayarınızda** kullanır: her model yalnızca biri onu ilk kez kullandığında indirilir ve her dosya çalışmadan önce doğrulanır.

Çalışmalarınız **Projeler** içinde durur ve her değişiklikte kendiliğinden kaydedilir. Kapatırken uygulama her zaman önce sorar. Başlangıç ekranını X ile kapatmak uygulamayı saatin yanındaki sistem tepsisinde tutar; tamamen kapatmak için **Çıkış**'ı kullanın.

---

## Güncellemeler

Yüklü sürüm güncellemeleri **açılışta, her 10 dakikada bir ve uygulamaya geri döndüğünüzde** denetler. Yeni bir sürüm çıktığında başlangıç ekranındaki **Aç** düğmesi **Güncelle**'ye dönüşür: siz çalışmaya devam ederken arka planda iner, ardından yalnızca **Yeniden başlat**'a basarsınız. Denetimi **Ayarlar**, **Güncellemeler**, **Otomatik denetle** bölümünden kapatabilirsiniz. Denetim yalnızca GitHub ile HTTPS üzerinden konuşur ve sizinle ilgili hiçbir şey göndermez.

Her sürüm, nelerin değiştiğini anlatan notlarla gelir; bu notlar [Releases](https://github.com/sfl-creatives/atualizacoes/releases) sayfasında ve uygulamanın içindedir.

---

## Sık sorulan sorular

### Windows, yükleyiciyi açarken "Windows bilgisayarınızı korudu" uyarısı gösterdi

**Neden:** yükleyicinin henüz dijital imzası yok ve SmartScreen imzasız her yeni program için uyarır.

**Çözüm:** **Ek bilgi**'ye, ardından **Yine de çalıştır**'a tıklayın. Her zaman bu depodan indirin.

### Linux AppImage'i açmıyor

**Neden:** dosyanın henüz çalıştırma izni yok ya da AppImage'in kullandığı FUSE kitaplığı eksik.

**Çözüm:** dosyada `chmod +x` çalıştırın ([Linux](#linux) bölümüne bakın). Hâlâ açılmıyorsa FUSE'u kurun (Ubuntu 22.04 ve sonrasında `sudo apt install libfuse2`) ya da `.deb`'i kullanın.

### Mac, uygulamanın "hasarlı" olduğunu ya da "açılamadığını" söylüyor

**Neden:** uygulamanın henüz Apple imzası yok ve macOS bu imza olmadan indirilen uygulamaları engeller.

**Çözüm:** [macOS (test aşamasında)](#macos-test-aşamasında) bölümündeki Terminal komutunu çalıştırıp yeniden açın ya da Sistem Ayarları, Gizlilik ve Güvenlik bölümünde **Yine de Aç**'ı kullanın.

### Otomatik altyazı (ya da yapay zekâ ile dekupaj) ilk seferde uzun sürdü

**Neden:** ilk seferde uygulama yapay zekâ modelini indirir ve her dosyayı doğrular.

**Çözüm:** bitmesini bekleyin; sonraki seferlerde model zaten bilgisayarınızdadır ve hemen açılır.

### Taşınabilir sürümü kullandım ve yeni sürüm gelmedi

**Neden:** taşınabilir sürüm kendini güncellemez.

**Çözüm:** yeni sürümü [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) sayfasından indirin ya da [yükleyiciye](#yükleyici-önerilen) geçin.

---

## Kaynaklar

- [Sürüm notları](https://github.com/sfl-creatives/atualizacoes/releases): her sürümde neler değişti.
- [Hata bildirimi açın](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Katkıda bulunma

Her bildirim ve öneri bizi mutlu ediyor: her sürüm onlardan doğuyor.

**Bir issue açmadan ÖNCE**, bildiriminiz ihtiyacımız olan her şeyle gelsin diye [katkı rehberini](../../CONTRIBUTING.md) okuyun.

Kod üzerinde çalışmak mı istiyorsunuz? Kod [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) adresinde ve pull request'ler oraya gelir.

## Ekiple iletişim

Ekiple konuşmanın en kolay yolu [issues](https://github.com/sfl-creatives/atualizacoes/issues) bölümüdür.

Hata bildirimlerini ve önerileri orada açın, ama **önce aynı issue'nun açık ya da kapalı olarak zaten var olup olmadığını arayın**.

- Renato Sousa, ürün sahibi ve tasarım: [@myangdae](https://github.com/myangdae)

## Güvenlik

Güvenlik açıklarını herkese açık bir issue'da bildirmeyin. Nasıl bildireceğinizi [SECURITY.md](../../SECURITY.md) dosyasında bulabilirsiniz.

---

## Davranış kuralları

Bu proje, Contributor Covenant'a dayanan [Davranış kurallarını](../../CODE_OF_CONDUCT.md) benimser.

## Lisans

Safelayer Creatives© **ücretsiz** ve **açık kaynaklıdır**, [GPL-3.0](../../LICENSE) lisansıyla: dağıttığınız sürüm de açık kaynaklı ve aynı lisansla olduğu sürece kullanabilir, inceleyebilir, değiştirebilir ve paylaşabilirsiniz. Kod [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives) adresindedir.

Uygulamayla oluşturduğunuz şeyler (görseller, videolar, animasyonlar) sizindir: üzerlerinde hiçbir hak talep etmiyoruz.

Ad, logolar ve görseller lisansın parçası **değildir**: değiştirilmiş bir sürümün kendi adı ve görünümü olmalıdır. [MARCAS.md](../../MARCAS.md) dosyasına bakın.

<sub>Safelayer Creatives©, projenin kendi markasıdır; Bingzhan Studio® yazılımıdır ve AUREA Studio ekibi tarafından geliştirilmiştir.</sub>
