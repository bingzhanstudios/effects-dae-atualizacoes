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
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <b>Español</b> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# Bienvenido al repositorio de Safelayer Creatives©

<details>
<summary><b>Índice</b></summary>

- [Qué hay aquí](#qué-hay-aquí)
- [Instalar y ejecutar](#instalar-y-ejecutar)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (en pruebas)](#macos-en-pruebas)
  - [Una versión específica](#una-versión-específica)
  - [Distribuciones](#distribuciones)
- [Cómo funciona](#cómo-funciona)
- [Actualizaciones](#actualizaciones)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Recursos](#recursos)
- [Contribuir](#contribuir)
- [Hablar con el equipo](#hablar-con-el-equipo)
- [Seguridad](#seguridad)
- [Código de conducta](#código-de-conducta)
- [Licencia](#licencia)

</details>

## Qué hay aquí

Este repositorio guarda los **instaladores y las notas de versión** de Safelayer Creatives©, la suite gratuita y de código abierto para creativos.

Hoy está disponible **Safelayer Cut**, el editor de video: una línea de tiempo de verdad, con efectos, looks y transiciones en cada clip, recortes con IA, subtítulos automáticos, traducción y MP4 con sonido.

Los otros tres programas de la suite están en preparación:

- **Safelayer Stroke:** trama de semitonos, threshold, bitmap, neón, glifos y más; exporta PNG y SVG a la medida justa para impresión.
- **Safelayer Motion:** marca el inicio y el final y el efecto se anima solo; curvas y exportación en video.
- **Safelayer Mark:** recursos de marca, como el logo en 3D con bisel, cromo, oro y brillo, girando en bucle; exporta PNG y video.

Sin suscripción y mantenida por donaciones. Por qué existe está en [nuestra visión](https://github.com/sfl-creatives).

La app instalada lee las versiones publicadas aquí y se actualiza. El código fuente es abierto, bajo la licencia GPL-3.0, y está en [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

> [!NOTE]
> La app está en portugués, inglés y español. Las notas de versión y los demás documentos de este repositorio están en portugués.

---

## Instalar y ejecutar

> [!NOTE]
> Safelayer Creatives© funciona en **Windows 10 y 11** (64 bits) y en **Linux** (64 bits). La versión para **macOS** todavía está en pruebas.

### Windows

#### Instalador (recomendado)

Descarga el instalador y ábrelo:

**[⬇ Descargar Safelayer Creatives© para Windows](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

Se instala solo para tu usuario (no pide administrador), crea el acceso directo en el menú Inicio y **se actualiza** con cada versión nueva. Es la forma que preferimos.

#### Portátil

Para usarla sin instalar (memoria USB, una computadora sin permiso para instalar), descarga `sfl-creatives-<versión>-windows-10-e-11-portatil.exe` en la página de la [versión más reciente](https://github.com/sfl-creatives/atualizacoes/releases/latest), en **Assets**, y ábrelo.

> [!IMPORTANT]
> La versión portátil **no se actualiza**: avisa cuando sale una versión nueva y te lleva a la página de descarga.

### Linux

En la página de la [versión más reciente](https://github.com/sfl-creatives/atualizacoes/releases/latest), en **Assets**, elige uno de los dos:

#### AppImage (cualquier distribución, recomendado)

Descarga `sfl-creatives-<versión>-linux.AppImage`, dale permiso de ejecución y ábrelo:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

También puedes marcar **Permitir ejecutar como programa** en las propiedades del archivo y abrirlo con doble clic. El AppImage **se actualiza**.

#### .deb (Ubuntu, Debian y derivados)

Descarga `sfl-creatives-<versión>-linux-ubuntu-e-debian.deb` e instálalo:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

La app aparece en el menú de aplicaciones como **Safelayer Creatives©**. El `.deb` avisa cuando sale una versión nueva, pero se descarga e instala a mano, de la misma forma.

### macOS (en pruebas)

Estamos probando Safelayer Creatives© en Mac y aún no publicamos una versión para todos. Descarga el `.zip` en **Assets**, en la página de la **[prueba para Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)**:

| Archivo | Para qué |
|---|---|
| `sfl-creatives-<versión>-macos-arm64.zip` | Mac con chip Apple (M1 en adelante) |
| `sfl-creatives-<versión>-macos-x64.zip` | Mac con procesador Intel |

> [!TIP]
> ¿No sabes cuál es el tuyo? Haz clic en el menú de la manzana y en **Acerca de este Mac**. **Chip Apple M…** es `arm64`; **Procesador Intel** es `x64`.

Como la app todavía no tiene la notarización de Apple, el Mac necesita permitirla una vez:

1. Descomprime el `.zip` y arrastra **safelayer editor** a la carpeta **Aplicaciones**.
2. Abre **Terminal** y ejecuta:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Abre la app normalmente.

Sin Terminal: intenta abrir la app una vez, ve a **Ajustes del Sistema**, **Privacidad y seguridad**, y haz clic en **Abrir igualmente**.

> [!IMPORTANT]
> En Mac la app **no se actualiza**: avisa cuando sale una versión nueva y te lleva a la página de descarga.

### Una versión específica

Todas las versiones están en [Releases](https://github.com/sfl-creatives/atualizacoes/releases). Abre la versión y descárgala en **Assets**.

### Distribuciones

| Distribución | Sistema | Se actualiza | Enlace |
|---|---|---|---|
| Instalador | Windows 10 y 11, x64 | Sí | [Descargar](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Portátil | Windows 10 y 11, x64 | No (solo avisa) | [Página de la versión](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Sí | [Página de la versión](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian y derivados, x64 | No (solo avisa) | [Página de la versión](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (en pruebas) | macOS, chip Apple o Intel | No (solo avisa) | [Prueba para Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> El enlace del instalador de arriba nunca cambia: siempre descarga la versión más reciente. Puedes enviarlo a quien todavía no tiene la app.

---

## Cómo funciona

Cada efecto toma una imagen, un video o un texto, ofrece controles finos y exporta el resultado, con la vista previa dibujada en la tarjeta gráfica para que la edición no pese. Cada video recibe una versión ligera, hecha en tu computadora, para que la vista previa se reproduzca y salte sin trabarse; la exportación siempre usa el archivo original.

Todo funciona en tu computadora. Los subtítulos automáticos, la traducción, Quitar fondo y el recorte de objetos usan IA **en tu propia computadora**: cada modelo se descarga solo la primera vez que alguien lo usa y cada archivo se verifica antes de ejecutarse.

Tus trabajos quedan en **Proyectos** y se guardan solos con cada cambio. Al cerrar, la app siempre pregunta antes. Cerrar la pantalla de inicio con la X guarda la app en la bandeja del sistema, cerca del reloj; para cerrarla del todo, usa **Salir**.

---

## Actualizaciones

La versión instalada busca actualizaciones **al abrirse, cada 10 minutos y cuando vuelves a la app**. Cuando sale una versión nueva, el botón **Abrir** de la pantalla de inicio se convierte en **Actualizar**: se descarga en segundo plano mientras sigues trabajando, y después solo tienes que pulsar **Reiniciar**. Puedes desactivar la búsqueda en **Configuración**, **Actualizaciones**, **Buscar automáticamente**. La búsqueda habla solo con GitHub, por HTTPS, y no envía nada sobre ti.

Cada versión trae las notas de lo que cambió, en la página de [Releases](https://github.com/sfl-creatives/atualizacoes/releases) y dentro de la app.

---

## Preguntas frecuentes

### Windows mostró "Windows protegió su PC" al abrir el instalador

**Causa:** el instalador todavía no tiene firma digital, y SmartScreen avisa sobre todo programa nuevo sin firma.

**Solución:** haz clic en **Más información** y en **Ejecutar de todas formas**. Descarga siempre desde este repositorio.

### Linux no abre el AppImage

**Causa:** el archivo todavía no tiene permiso de ejecución, o falta la biblioteca FUSE, que usa el AppImage.

**Solución:** ejecuta `chmod +x` en el archivo (mira [Linux](#linux)). Si aún no abre, instala FUSE (en Ubuntu 22.04 en adelante, `sudo apt install libfuse2`) o usa el `.deb`.

### El Mac dice que la app "está dañada" o que "no se puede abrir"

**Causa:** la app todavía no tiene la firma de Apple, y macOS bloquea las apps descargadas sin ella.

**Solución:** ejecuta el comando de Terminal de [macOS (en pruebas)](#macos-en-pruebas) y ábrela de nuevo, o usa **Abrir igualmente** en Ajustes del Sistema, Privacidad y seguridad.

### Los subtítulos automáticos (o el recorte con IA) tardaron la primera vez

**Causa:** la primera vez, la app descarga el modelo de IA y verifica cada archivo.

**Solución:** espera a que termine; las siguientes veces ya está en tu computadora y abre al instante.

### Usé la versión portátil y no recibí la versión nueva

**Causa:** la versión portátil no se actualiza.

**Solución:** descarga la versión nueva en la página de [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) o pasa a usar el [instalador](#instalador-recomendado).

---

## Recursos

- [Notas de versión](https://github.com/sfl-creatives/atualizacoes/releases): lo que cambió en cada versión.
- [Abrir un reporte de error](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Contribuir

Nos alegra cada reporte y sugerencia: de ellos sale cada versión.

**ANTES de abrir un issue**, lee la [guía de contribución](../../CONTRIBUTING.md) para que tu reporte llegue con todo lo que necesitamos.

¿Quieres trabajar en el código? Está en [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives), y es ahí donde entran los pull requests.

## Hablar con el equipo

La forma más fácil de hablar con el equipo es por los [issues](https://github.com/sfl-creatives/atualizacoes/issues).

Abre allí los reportes de error y las sugerencias, pero **busca antes si ya existe un issue igual, abierto o cerrado**.

- Renato Sousa, dueño del producto y diseño: [@myangdae](https://github.com/myangdae)

## Seguridad

No reportes fallas de seguridad en un issue público. Mira cómo reportarlas en [SECURITY.md](../../SECURITY.md).

---

## Código de conducta

Este proyecto adopta el [Código de conducta](../../CODE_OF_CONDUCT.md) basado en el Contributor Covenant.

## Licencia

Safelayer Creatives© es **gratuita** y de **código abierto**, bajo la [GPL-3.0](../../LICENSE): puedes usarla, estudiarla, modificarla y compartirla, siempre que la versión que distribuyas también salga con el código abierto y bajo la misma licencia. El código está en [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

Lo que creas con la app (imágenes, videos, animaciones) es tuyo: no reclamamos ningún derecho sobre ello.

El nombre, los logos y el arte **no** forman parte de la licencia: una versión modificada necesita nombre y aspecto propios. Mira [MARCAS.md](../../MARCAS.md).

<sub>Safelayer Creatives© es la marca propia del proyecto, software de Bingzhan Studio®, hecho por el equipo AUREA Studio.</sub>
