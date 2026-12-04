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
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <b>Italiano</b> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# Benvenuto nel repository di Safelayer Creatives©

<details>
<summary><b>Indice</b></summary>

- [Cosa c'è qui](#cosa-cè-qui)
- [Installare e avviare](#installare-e-avviare)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (in prova)](#macos-in-prova)
  - [Una versione specifica](#una-versione-specifica)
  - [Distribuzioni](#distribuzioni)
- [Come funziona](#come-funziona)
- [Aggiornamenti](#aggiornamenti)
- [Domande frequenti](#domande-frequenti)
- [Risorse](#risorse)
- [Contribuire](#contribuire)
- [Parlare con il team](#parlare-con-il-team)
- [Sicurezza](#sicurezza)
- [Codice di condotta](#codice-di-condotta)
- [Licenza](#licenza)

</details>

## Cosa c'è qui

Questo repository contiene gli **installer e le note di versione** di Safelayer Creatives©, la suite gratuita e open source per creativi.

Oggi è disponibile **Safelayer Cut**, l'editor video: una vera timeline, con effetti, look e transizioni su ogni clip, scontorni con IA, sottotitoli automatici, traduzione ed esportazione MP4 con audio.

Gli altri tre programmi della suite sono in preparazione:

- **Safelayer Stroke:** retino, threshold, bitmap, neon, glifi e altro; esporta PNG e SVG nella misura giusta per la stampa.
- **Safelayer Motion:** segna l'inizio e la fine e l'effetto si anima da solo; curve ed esportazione video.
- **Safelayer Mark:** risorse di brand, come il logo in 3D con smusso, cromo, oro e brillantezza, che gira in loop; esporta PNG e video.

Senza abbonamento e sostenuta dalle donazioni. Perché esiste è spiegato nella [nostra visione](https://github.com/sfl-creatives).

L'app installata legge le versioni pubblicate qui e si aggiorna. Il codice sorgente è aperto, con licenza GPL-3.0, e si trova in [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

> [!NOTE]
> L'app è disponibile in portoghese, inglese e spagnolo. Le note di versione e gli altri documenti di questo repository sono in portoghese.

---

## Installare e avviare

> [!NOTE]
> Safelayer Creatives© funziona su **Windows 10 e 11** (64 bit) e su **Linux** (64 bit). La versione per **macOS** è ancora in prova.

### Windows

#### Installer (consigliato)

Scarica l'installer e aprilo:

**[⬇ Scarica Safelayer Creatives© per Windows](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

Si installa solo per il tuo utente (non chiede i permessi di amministratore), crea il collegamento nel menu Start e **si aggiorna** a ogni nuova versione. È il metodo che preferiamo.

#### Portatile

Per usarla senza installare (chiavetta USB, computer senza permesso di installazione), scarica `sfl-creatives-<versione>-windows-10-e-11-portatil.exe` dalla pagina della [versione più recente](https://github.com/sfl-creatives/atualizacoes/releases/latest), in **Assets**, e aprilo.

> [!IMPORTANT]
> La versione portatile **non si aggiorna**: avvisa quando esce una nuova versione e ti porta alla pagina di download.

### Linux

Nella pagina della [versione più recente](https://github.com/sfl-creatives/atualizacoes/releases/latest), in **Assets**, scegli uno dei due:

#### AppImage (qualsiasi distribuzione, consigliato)

Scarica `sfl-creatives-<versione>-linux.AppImage`, rendilo eseguibile e aprilo:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

Puoi anche spuntare **Consenti l'esecuzione come programma** nelle proprietà del file e aprirlo con un doppio clic. L'AppImage **si aggiorna**.

#### .deb (Ubuntu, Debian e derivate)

Scarica `sfl-creatives-<versione>-linux-ubuntu-e-debian.deb` e installalo:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

L'app compare nel menu delle applicazioni come **Safelayer Creatives©**. Il `.deb` avvisa quando esce una nuova versione, ma va scaricata e installata a mano, allo stesso modo.

### macOS (in prova)

Stiamo provando Safelayer Creatives© su Mac e non abbiamo ancora pubblicato una versione per tutti. Scarica lo `.zip` in **Assets**, nella pagina della **[prova per Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**:

| File | A cosa serve |
|---|---|
| `sfl-creatives-<versione>-macos-arm64.zip` | Mac con chip Apple (M1 e successivi) |
| `sfl-creatives-<versione>-macos-x64.zip` | Mac con processore Intel |

> [!TIP]
> Non sai qual è il tuo? Fai clic sul menu Apple e su **Informazioni su questo Mac**. **Chip Apple M…** è `arm64`; **Processore Intel** è `x64`.

Dato che l'app non ha ancora la notarizzazione di Apple, il Mac deve consentirla una volta:

1. Decomprimi lo `.zip` e trascina **safelayer editor** nella cartella **Applicazioni**.
2. Apri il **Terminale** ed esegui:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Apri l'app normalmente.

Senza il Terminale: prova ad aprire l'app una volta, vai in **Impostazioni di Sistema**, **Privacy e sicurezza**, e fai clic su **Apri comunque**.

> [!IMPORTANT]
> Su Mac l'app **non si aggiorna**: avvisa quando esce una nuova versione e ti porta alla pagina di download.

### Una versione specifica

Tutte le versioni sono in [Releases](https://github.com/sfl-creatives/atualizacoes/releases). Apri la versione e scaricala in **Assets**.

### Distribuzioni

| Distribuzione | Sistema | Si aggiorna | Link |
|---|---|---|---|
| Installer | Windows 10 e 11, x64 | Sì | [Scarica](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Portatile | Windows 10 e 11, x64 | No (solo avvisa) | [Pagina della versione](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Sì | [Pagina della versione](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian e derivate, x64 | No (solo avvisa) | [Pagina della versione](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (in prova) | macOS, chip Apple o Intel | No (solo avvisa) | [Prova per Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> Il link dell'installer qui sopra non cambia mai: scarica sempre la versione più recente. Puoi mandarlo a chi non ha ancora l'app.

---

## Come funziona

Ogni effetto prende un'immagine, un video o un testo, offre controlli precisi ed esporta il risultato, con l'anteprima disegnata dalla scheda video perché il montaggio resti leggero. Ogni video riceve una versione leggera, creata sul tuo computer, perché l'anteprima scorra e salti senza scatti; l'esportazione usa sempre il file originale.

Tutto funziona sul tuo computer. I sottotitoli automatici, la traduzione, Rimuovi sfondo e lo scontorno degli oggetti usano l'IA **sul tuo stesso computer**: ogni modello viene scaricato solo la prima volta che qualcuno lo usa e ogni file viene controllato prima di essere eseguito.

I tuoi lavori stanno in **Progetti** e si salvano da soli a ogni modifica. Alla chiusura, l'app chiede sempre prima. Chiudere la schermata iniziale con la X lascia l'app nell'area di notifica, vicino all'orologio; per chiuderla del tutto, usa **Esci**.

---

## Aggiornamenti

La versione installata cerca aggiornamenti **all'avvio, ogni 10 minuti e quando torni all'app**. Quando esce una nuova versione, il pulsante **Apri** della schermata iniziale diventa **Aggiorna**: si scarica in background mentre continui a lavorare, e poi basta premere **Riavvia**. Puoi disattivare la ricerca in **Impostazioni**, **Aggiornamenti**, **Cerca automaticamente**. La ricerca comunica solo con GitHub, via HTTPS, e non invia nulla su di te.

Ogni versione porta le note su cosa è cambiato, nella pagina [Releases](https://github.com/sfl-creatives/atualizacoes/releases) e dentro l'app.

---

## Domande frequenti

### Windows ha mostrato "PC protetto da Windows" all'apertura dell'installer

**Causa:** l'installer non ha ancora una firma digitale, e SmartScreen avvisa per ogni nuovo programma senza firma.

**Soluzione:** fai clic su **Ulteriori informazioni** e poi su **Esegui comunque**. Scarica sempre da questo repository.

### Linux non apre l'AppImage

**Causa:** il file non è ancora eseguibile, oppure manca la libreria FUSE, che l'AppImage usa.

**Soluzione:** esegui `chmod +x` sul file (vedi [Linux](#linux)). Se ancora non si apre, installa FUSE (su Ubuntu 22.04 e successivi, `sudo apt install libfuse2`) oppure usa il `.deb`.

### Il Mac dice che l'app "è danneggiata" o che "non può essere aperta"

**Causa:** l'app non ha ancora la firma di Apple, e macOS blocca le app scaricate senza di essa.

**Soluzione:** esegui il comando del Terminale di [macOS (in prova)](#macos-in-prova) e riaprila, oppure usa **Apri comunque** in Impostazioni di Sistema, Privacy e sicurezza.

### I sottotitoli automatici (o lo scontorno con IA) ci hanno messo un po' la prima volta

**Causa:** la prima volta, l'app scarica il modello di IA e controlla ogni file.

**Soluzione:** aspetta che finisca; le volte successive è già sul tuo computer e si apre subito.

### Uso la versione portatile e non ho ricevuto la nuova versione

**Causa:** la versione portatile non si aggiorna.

**Soluzione:** scarica la nuova versione dalla pagina [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) oppure passa all'[installer](#installer-consigliato).

---

## Risorse

- [Note di versione](https://github.com/sfl-creatives/atualizacoes/releases): cosa è cambiato in ogni versione.
- [Apri una segnalazione di bug](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Contribuire

Ogni segnalazione e ogni suggerimento ci fa piacere: è da lì che nasce ogni versione.

**PRIMA di aprire una issue**, leggi la [guida per contribuire](../../CONTRIBUTING.md) perché la tua segnalazione arrivi con tutto ciò che ci serve.

Vuoi mettere mano al codice? Si trova in [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives), ed è lì che arrivano le pull request.

## Parlare con il team

Il modo più semplice per parlare con il team sono le [issue](https://github.com/sfl-creatives/atualizacoes/issues).

Apri lì le segnalazioni di bug e i suggerimenti, ma **cerca prima se esiste già una issue uguale, aperta o chiusa**.

- Renato Sousa, responsabile del prodotto e del design: [@myangdae](https://github.com/myangdae)

## Sicurezza

Non segnalare falle di sicurezza in una issue pubblica. Vedi come segnalarle in [SECURITY.md](../../SECURITY.md).

---

## Codice di condotta

Questo progetto adotta il [Codice di condotta](../../CODE_OF_CONDUCT.md) basato sul Contributor Covenant.

## Licenza

Safelayer Creatives© è **gratuita** e **open source**, con licenza [GPL-3.0](../../LICENSE): puoi usarla, studiarla, modificarla e condividerla, a patto che la versione che distribuisci sia anch'essa open source e con la stessa licenza. Il codice si trova in [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

Ciò che crei con l'app (immagini, video, animazioni) è tuo: non rivendichiamo alcun diritto su di esso.

Il nome, i loghi e la grafica **non** fanno parte della licenza: una versione modificata deve avere nome e aspetto propri. Vedi [MARCAS.md](../../MARCAS.md).

<sub>Safelayer Creatives© è il marchio proprio del progetto, software di Bingzhan Studio®, realizzato dal team AUREA Studio.</sub>
