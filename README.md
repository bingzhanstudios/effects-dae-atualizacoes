<p align="center">
  <img src="docs/capa.webp" alt="Safelayer Creatives©: a arte de abertura" width="100%">
</p>

<p align="center">
  <a href="https://github.com/sfl-creatives/atualizacoes/releases/latest"><img alt="Versão" src="https://img.shields.io/github/v/release/sfl-creatives/atualizacoes?label=vers%C3%A3o&style=flat-square&color=c6ff00&labelColor=0b0b0c"></a>
  <a href="https://github.com/sfl-creatives/atualizacoes/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/sfl-creatives/atualizacoes/total?label=downloads&style=flat-square&labelColor=0b0b0c"></a>
  <img alt="Windows 10 e 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage%20%7C%20.deb-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="macOS em teste" src="https://img.shields.io/badge/macOS-em%20teste-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Gratuito" src="https://img.shields.io/badge/pre%C3%A7o-gratuito-8b5cf6?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <a href="docs/i18n/README.en.md">English</a> | <a href="docs/i18n/README.ja.md">日本語</a> | <a href="docs/i18n/README.zh-CN.md">简体中文</a> | <a href="docs/i18n/README.zh-TW.md">繁體中文</a> | <a href="docs/i18n/README.ko.md">한국어</a> | <a href="docs/i18n/README.es.md">Español</a> | <a href="docs/i18n/README.fr.md">Français</a> | <a href="docs/i18n/README.it.md">Italiano</a> | <a href="docs/i18n/README.vi.md">Tiếng Việt</a> | <b>Português</b> | <a href="docs/i18n/README.th.md">ไทย</a> | <a href="docs/i18n/README.tr.md">Türkçe</a>
</p>

# Boas-vindas ao repositório da Safelayer Creatives©

<details>
<summary><b>Índice</b></summary>

- [O que tem aqui](#o-que-tem-aqui)
- [Instalar e rodar](#instalar-e-rodar)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (em teste)](#macos-em-teste)
  - [Uma versão específica](#uma-versão-específica)
  - [Distribuições](#distribuições)
- [Como funciona](#como-funciona)
- [Atualizações](#atualizações)
- [Perguntas frequentes](#perguntas-frequentes)
- [Recursos](#recursos)
- [Contribuir](#contribuir)
- [Falar com a equipe](#falar-com-a-equipe)
- [Segurança](#segurança)
- [Código de conduta](#código-de-conduta)
- [Licença](#licença)

</details>

## O que tem aqui

Este repositório guarda os **instaladores e as notas de versão** da Safelayer Creatives©, a suíte gratuita e de código aberto para criativos.

Hoje está no ar o **Safelayer Cut**, o editor de vídeo: linha do tempo de verdade, com efeitos, looks e transições em cada clipe, recorte com IA, legenda automática, tradução e MP4 com som.

Os outros três softwares da suíte estão em preparação:

- **Safelayer Stroke:** retícula, threshold, bitmap, neon, glifos e mais; exporta PNG e SVG na medida certa para impressão.
- **Safelayer Motion:** marque o início e o fim e o efeito anima sozinho; curvas e exportação em vídeo.
- **Safelayer Mark:** assets de marca, como o logo em 3D com chanfro, cromo, ouro e brilho, girando em laço; exporta PNG e vídeo.

Sem assinatura e mantida por doações. Por que ela existe está na [nossa visão](https://github.com/sfl-creatives).

O app instalado lê as versões publicadas aqui e se atualiza. O código-fonte é aberto, sob a licença GPL-3.0, e fica em [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

---

## Instalar e rodar

> [!NOTE]
> A Safelayer Creatives© roda no **Windows 10 e 11** (64 bits) e no **Linux** (64 bits). A versão para **macOS** ainda está em teste.

### Windows

#### Instalador (recomendado)

Baixe o instalador e abra:

**[⬇ Baixar a Safelayer Creatives© para Windows](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

Ele instala só para o seu usuário (não pede administrador), cria o atalho no menu Iniciar e **se atualiza** a cada versão nova. É o jeito que preferimos.

#### Portátil

Para rodar sem instalar (pendrive, computador sem permissão para instalar), baixe o `sfl-creatives-<versão>-windows-10-e-11-portatil.exe` na página da [versão mais nova](https://github.com/sfl-creatives/atualizacoes/releases/latest), em **Assets**, e abra.

> [!IMPORTANT]
> O portátil **não se atualiza**: ele avisa quando sai uma versão nova e leva você à página de download.

### Linux

Na página da [versão mais nova](https://github.com/sfl-creatives/atualizacoes/releases/latest), em **Assets**, escolha um dos dois:

#### AppImage (qualquer distribuição, recomendado)

Baixe o `sfl-creatives-<versão>-linux.AppImage`, dê permissão de execução e abra:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

Também dá para marcar **Permitir executar como programa** nas propriedades do arquivo e abrir com dois cliques. O AppImage **se atualiza**.

#### .deb (Ubuntu, Debian e derivados)

Baixe o `sfl-creatives-<versão>-linux-ubuntu-e-debian.deb` e instale:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

O app aparece no menu de aplicativos como **Safelayer Creatives©**. O `.deb` avisa quando sai uma versão nova, mas ela é baixada e instalada à mão, do mesmo jeito.

### macOS (em teste)

Estamos testando a Safelayer Creatives© no Mac e ainda não publicamos uma versão para todo mundo. Baixe o `.zip` em **Assets**, na página do **[teste para Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**:

| Arquivo | Para quê |
|---|---|
| `sfl-creatives-<versão>-macos-arm64.zip` | Macs com chip Apple (M1 em diante) |
| `sfl-creatives-<versão>-macos-x64.zip` | Macs com processador Intel |

> [!TIP]
> Não sabe qual é o seu? Clique no menu da maçã e em **Sobre Este Mac**. **Chip Apple M…** é o `arm64`; **Processador Intel** é o `x64`.

Como o app ainda não tem a autenticação da Apple, o Mac precisa liberá-lo uma vez:

1. Descompacte o `.zip` e arraste o **safelayer editor** para a pasta **Aplicativos**.
2. Abra o **Terminal** e rode:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Abra o app normalmente.

Sem o Terminal: tente abrir o app uma vez, vá em **Ajustes do Sistema**, **Privacidade e Segurança**, e clique em **Abrir Mesmo Assim**.

> [!IMPORTANT]
> No Mac o app **não se atualiza**: ele avisa quando sai uma versão nova e leva você à página de download.

### Uma versão específica

Todas as versões ficam em [Releases](https://github.com/sfl-creatives/atualizacoes/releases). Abra a versão e baixe em **Assets**.

### Distribuições

| Distribuição | Sistema | Se atualiza | Link |
|---|---|---|---|
| Instalador | Windows 10 e 11, x64 | Sim | [Baixar](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Portátil | Windows 10 e 11, x64 | Não (só avisa) | [Página da versão](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Sim | [Página da versão](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian e derivados, x64 | Não (só avisa) | [Página da versão](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (em teste) | macOS, chip Apple ou Intel | Não (só avisa) | [Teste para Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> O link do instalador acima nunca muda: ele sempre baixa a versão mais nova. Pode mandar para quem ainda não tem o app.

---

## Como funciona

Cada efeito pega uma imagem, um vídeo ou um texto, oferece controles finos e exporta o resultado, com a prévia desenhada na placa de vídeo para a edição não pesar. Cada vídeo ganha uma versão leve, feita no seu computador, para a prévia tocar e pular sem travar; a exportação usa sempre o arquivo original.

Tudo roda no seu computador. A legenda automática, a tradução, o Remover fundo e o recorte de objetos usam IA **no próprio computador**: cada modelo é baixado só na primeira vez que alguém usa e cada arquivo é conferido antes de rodar.

Os seus trabalhos ficam em **Projetos** e se salvam sozinhos a cada mudança. Ao fechar, o app sempre pergunta antes. Fechar a tela de início no X guarda o app na bandeja do sistema, perto do relógio; para fechar de vez, use **Sair**.

O app está em português, inglês e espanhol.

---

## Atualizações

A versão instalada procura atualização **ao abrir, a cada 10 minutos e quando você volta para o app**. Quando sai uma versão nova, o botão **Abrir** da tela de início vira **Atualizar**: ela baixa em segundo plano enquanto você segue usando, e depois é só apertar **Reiniciar**. Dá para desligar a busca em **Configurações**, **Atualizações**, **Procurar sozinho**. A busca fala só com o GitHub, por HTTPS, e não envia nada sobre você.

Cada versão traz as notas do que mudou, na página de [Releases](https://github.com/sfl-creatives/atualizacoes/releases) e dentro do app.

---

## Perguntas frequentes

### O Windows mostrou "O Windows protegeu o computador" ao abrir o instalador

**Causa:** o instalador ainda não tem assinatura digital, e o SmartScreen avisa sobre todo programa novo sem assinatura.

**Solução:** clique em **Mais informações** e em **Executar assim mesmo**. Baixe sempre por este repositório.

### O Linux não abre o AppImage

**Causa:** o arquivo ainda não tem permissão de execução, ou falta a biblioteca FUSE, que o AppImage usa.

**Solução:** rode `chmod +x` no arquivo (veja [Linux](#linux)). Se ainda não abrir, instale o FUSE (no Ubuntu 22.04 em diante, `sudo apt install libfuse2`) ou use o `.deb`.

### O Mac diz que o app "está danificado" ou que "não pode ser aberto"

**Causa:** o app ainda não tem a assinatura da Apple, e o macOS bloqueia apps baixados sem ela.

**Solução:** rode o comando do Terminal de [macOS (em teste)](#macos-em-teste) e abra de novo, ou use **Abrir Mesmo Assim** em Ajustes do Sistema, Privacidade e Segurança.

### A legenda automática (ou o recorte com IA) demorou na primeira vez

**Causa:** na primeira vez, o app baixa o modelo de IA e confere cada arquivo.

**Solução:** espere terminar; das próximas vezes ele já está no computador e abre na hora.

### Usei o portátil e não recebi a versão nova

**Causa:** o portátil não se atualiza.

**Solução:** baixe a versão nova na página de [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) ou passe a usar o [instalador](#instalador-recomendado).

---

## Recursos

- [Notas de versão](https://github.com/sfl-creatives/atualizacoes/releases): o que mudou em cada versão.
- [Abrir um relato de bug](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Contribuir

Ficamos felizes com cada relato e sugestão: é deles que sai cada versão.

**ANTES de abrir uma issue**, leia o [guia de contribuição](CONTRIBUTING.md) para o seu relato chegar com tudo o que precisamos.

Quer mexer no código? Ele fica em [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives), e é lá que os pull requests entram.

## Falar com a equipe

O jeito mais fácil de falar com a equipe é pelas [issues](https://github.com/sfl-creatives/atualizacoes/issues).

Abra relatos de bug e sugestões por lá, mas **procure antes se já existe uma issue igual, aberta ou fechada**.

- Renato Sousa, dono do produto e design: [@myangdae](https://github.com/myangdae)

## Segurança

Não reporte falha de segurança em issue pública. Veja como reportar em [SECURITY.md](SECURITY.md).

---

## Código de conduta

Este projeto adota o [Código de conduta](CODE_OF_CONDUCT.md) baseado no Contributor Covenant.

## Licença

A Safelayer Creatives© é **gratuita** e de **código aberto**, sob a [GPL-3.0](LICENSE): você pode usar, estudar, mudar e compartilhar, desde que a versão que você distribuir também saia com o código aberto e sob a mesma licença. O código fica em [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

O que você cria com o app (imagens, vídeos, animações) é seu: não reivindicamos nenhum direito sobre isso.

O nome, os logos e a arte **não** fazem parte da licença: uma versão modificada precisa de nome e visual próprios. Veja [MARCAS.md](MARCAS.md).

<sub>Safelayer Creatives© é a marca própria do projeto, software da Bingzhan Studio®, feito pela equipe AUREA Studio.</sub>
