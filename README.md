# Mega Man X4 3D PLUS

Port nativo no oficial de **Mega Man X4 (PlayStation)** para **New Nintendo 3DS, New 3DS XL y New 2DS XL**. No es un emulador: el juego está recompilado y corre directamente en la consola, con 3D estereoscópico, pantalla ancha, menú táctil y contenido nuevo.

**Versión actual: 1.0.0** · [English](#english)

> Proyecto de fans, gratuito y sin relación con Capcom ni con Nintendo. **Necesitas tu propio disco de Mega Man X4 (USA)**: no se incluye ni se entrega. No pidas el juego en este repositorio.

## Archivos

| Archivo | Instalación |
| --- | --- |
| [mmx4-3dplus-creador-v1.0.0.zip](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/latest) | Para Windows 10 u 11. Extrae todo en C: y arrastra tu disco sobre `Crear mi juego.bat`. |

El creador arma en tu PC, desde tu disco:

| Archivo | Instalación |
| --- | --- |
| `x4-runtime-3d.3dsx` | Ya queda en `3ds/mmx4`. Se abre con Homebrew Launcher. |
| `mmx4.cia` | Se instala con FBI, desde la SD o con el QR. Deja un icono en el menú HOME. |
| Carpeta `3ds` | Se copia a la raíz de la SD. Hace falta en los dos casos. |

## Requisitos

- **New** Nintendo 3DS, New 3DS XL o New 2DS XL, con Luma3DS. En las 3DS y 2DS originales no funciona.
- Tarjeta SD con unos 700 MB libres.
- Tu disco de Mega Man X4 (USA) como imagen `.bin`.
- Para tener sonido: `sdmc:/3ds/dspfirm.cdc`, que se obtiene de tu propia consola con la app **DSP1**.

## Disco compatible

| | |
| --- | --- |
| Juego | Mega Man X4 (USA), SLUS-00561 |
| Formato | Un solo `.bin` de 2352 bytes por sector (no `.iso`, `.chd` ni `.pbp`) |
| Tamaño | Unos 565 MB |
| SHA-256 aceptados | `3ceab06ac99add4035f912188bcbf5b16c02056f46a33d38ff0c8dbce6cb613b`<br>`cc4afafd489d517b6ec28c058d820f4fbbf596cdf6cdfa5a9c5a5b4dd7c53e9e` |

Las versiones europea y japonesa no sirven. Para ver la suma en Windows: `certutil -hashfile tu-disco.bin SHA256`.

## Crear el juego desde tu disco (Windows)

1. Baja `mmx4-3dplus-creador-v1.0.0.zip` desde [Releases](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/latest) y extrae **todo** en una carpeta del disco C:.
2. Arrastra tu `.bin` sobre **`Crear mi juego.bat`**.
3. La primera vez puede pedir activar WSL, el Linux que trae Windows, y reiniciar. Reinicia y repite el paso 2.
4. Espera: con dos núcleos tarda unos 20 minutos, más las descargas.

En la carpeta `MI JUEGO` quedan el `.3dsx`, el `.cia` y la carpeta `3ds` completa para la SD. En Ubuntu 24.04 el mismo creador se usa con `sudo bash creador/crear.sh tu-disco.bin carpeta`.

## Instalación

Cuando tengas tu `x4-runtime-3d.3dsx` o tu `mmx4.cia`:

**1. Prepara la SD.** Copia la carpeta `3ds` a la raíz de la tarjeta. Debe quedar así:

```
sdmc:/3ds/
├── dspfirm.cdc                  sonido, de tu consola
└── mmx4/
    ├── 52-m3g-x-4.bin           tu disco, con este nombre exacto
    ├── openbios.bin             BIOS libre de PCSX-Redux
    ├── carga.bin                pantalla de carga
    ├── x4-runtime-3d.3dsx       el programa (si usas Homebrew Launcher)
    ├── x_cm.png                 X de Command Mission
    ├── fotos/                   fotos de perfil del menú
    └── musica/                  xkai.pcm y via.pcm
```

**2. Abre el juego** de una de estas dos formas:

- **`.3dsx`:** abre Homebrew Launcher y elige `mmx4/x4-runtime-3d.3dsx`.
- **`.cia`:** copia `mmx4.cia` a la SD e instálalo con **FBI** (`SD` > `mmx4.cia` > `Install and delete CIA`). También puedes usar el QR del creador: **FBI > Remote Install > Scan QR Code**, con la consola y el PC en la misma red WiFi. Queda un icono en el menú HOME. La carpeta `3ds/mmx4` sigue haciendo falta.

**3. Primer inicio.** El juego revisa tu disco completo una vez, así que ese arranque tarda más.

**Actualizar:** reemplaza solo el programa (`.3dsx`) o instala el `.cia` nuevo encima. Tus partidas, opciones, fotos y música se conservan.

## Controles

| Consola | Acción |
| --- | --- |
| Cruceta o Circle Pad | Moverse |
| B | Saltar |
| Y | Disparar o atacar |
| A o L | Dash |
| X | Arma especial |
| ZL / R | Cambiar de arma |
| START | Pausa |
| Pantalla táctil | Armas, tanques y menú |
| SELECT + START + L + R | Salir |

Se cambian en **Pausa > Controles**.

## Qué agrega

- **3D estereoscópico** y **pantalla ancha** de 400 píxeles, sin estirar la imagen.
- **Menú en la pantalla inferior:** armas, controles, pantalla, opciones, trucos y extras, en español o inglés, con fotos de perfil.
- **Dos combates nuevos**, con diálogos y música propia:
  - **X contra X Kai**, en la etapa de Magma Dragoon (área 2, repisa del corazón).
  - **Zero contra VIA**, en la etapa de Cyber Peacock (cruza el tercer portal con rango S).
  - Al ganarles, sus revanchas quedan en **Pausa > EXTRAS**.
- **Ocho versiones nuevas de X y Zero:**

| Personaje | Poderes | Cómo se consigue |
| --- | --- | --- |
| X Kai | Carga rápida, absorbe balas al cargar, campo eléctrico, teletransporte | Vence a X Kai |
| Cuarta Kai | Nova Strike con media barra, plasma corrupto, descarga al recibir daño, teletransporte | Vence a X Kai |
| Cuarta Dorada | Una carga dispara plasma y guarda tres más | Vence a X Kai y a VIA |
| Ultima AC (Shadow Armor) | El plasma es un rayo que cruza la pantalla, teletransporte | Cápsula congelada, etapa de Frost Walrus |
| X de Command Mission | Sable, dash con estela | Menú TRUCOS, con `x_cm.png` en la SD |
| VIA | Los cortes infectan, dash sin daño, furia con poca vida, teletransporte | Vence a VIA |
| Nightmare Zero | El dash corta y da 2 segundos sin daño, eco de sombra en cada corte | Cápsula oscura, etapa de Web Spider |
| Golden Zero | Ráfaga dorada al tercer corte, corta balas, mitad de daño | Vence a X Kai y a VIA |

Con los extras apagados, el juego se comporta como el original.

## Cambiar la música o las fotos

- **Música:** `ffmpeg -i tema.mp3 -ar 32000 -ac 2 -f s16le xkai.pcm` (o `via.pcm`). Sin esos archivos suena la música del juego.
- **Fotos:** imágenes PNG o JPG en `fotos/`. Usa los mismos nombres que ya vienen ahí, por ejemplo `x_kai.png` o `zero_gold.png`.

## Límites conocidos

- En escenas cargadas la velocidad puede bajar del 100 %. El sonido se estira para que no se corte.
- Cambiar de armadura dentro de una etapa vuelve al último punto de control y tarda unos segundos en cargar.
- Tras muchos teletransportes seguidos en la jungla puede aparecer un bloque de cielo mal dibujado.

## Si algo falla

| Qué pasa | Qué revisar |
| --- | --- |
| No encuentra el disco o lo rechaza | El nombre exacto `52-m3g-x-4.bin` y su SHA-256 |
| No hay sonido | Falta `sdmc:/3ds/dspfirm.cdc` |
| Se cierra al abrir | Que la consola sea un modelo **New** |
| El creador se detiene | `MI JUEGO/registro.txt` |

Para reportar un error, abre un [issue](https://github.com/jzpgames/MMX4-3D-Plus-Releases/issues) con tu modelo de consola, qué estabas haciendo, una foto o video y el archivo `sdmc:/3ds/mmx4/runtime.log`. No adjuntes tu disco.

## Créditos y licencia

Port, personajes nuevos, carátula, retratos, cápsulas y música por **[jzpgames](https://github.com/jzpgames)**. Se apoya en [PSXRecomp](https://github.com/mstan/psxrecomp) y [MegaManX4Recomp](https://github.com/mstan/MegaManX4Recomp) de Matthew Stanley (mstan). La lista completa, con los autores de los sprites de X de Command Mission, está en **[CREDITOS.md](CREDITOS.md)**.

El port se distribuye compilado y gratis, sin código fuente. No se permite venderlo ni cobrar por el acceso. PSXRecomp se usa bajo **PolyForm Noncommercial 1.0.0** (ver [LICENSE](LICENSE) y [PERMISSIONS.md](PERMISSIONS.md)); las demás licencias están en la carpeta `creador/licencias` del zip. Nada de esto da derechos sobre Mega Man X4: el juego, sus personajes, arte y música © Capcom.

---

# English

Unofficial native port of **Mega Man X4 (PlayStation)** for the **New Nintendo 3DS, New 3DS XL and New 2DS XL**. It is not an emulator: the game is recompiled and runs directly on the console, with stereoscopic 3D, true widescreen, a touch menu and new content. **Current version: 1.0.0.**

> Free fan project, not affiliated with Capcom or Nintendo. **You need your own Mega Man X4 (USA) disc**; it is not included or provided. Do not ask for the game here.

## Files

| File | Installation |
| --- | --- |
| [mmx4-3dplus-creador-v1.0.0.zip](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/latest) | For Windows 10 or 11. Extract it all to C: and drag your disc onto `Crear mi juego.bat`. |

The creator makes these on your PC, from your disc:

| File | Installation |
| --- | --- |
| `x4-runtime-3d.3dsx` | Already in `3ds/mmx4`. Start it from the Homebrew Launcher. |
| `mmx4.cia` | Install it with FBI, from the SD card or with the QR code, for a HOME Menu icon. |
| `3ds` folder | Copy it to the root of the SD card. Needed either way. |

## Requirements

- A **New** Nintendo 3DS, New 3DS XL or New 2DS XL with Luma3DS. Original 3DS and 2DS models do not work.
- About 700 MB free on the SD card.
- Your Mega Man X4 (USA, SLUS-00561) disc as a single `.bin` of about 565 MB. Accepted SHA-256: `3ceab06ac99add4035f912188bcbf5b16c02056f46a33d38ff0c8dbce6cb613b` or `cc4afafd489d517b6ec28c058d820f4fbbf596cdf6cdfa5a9c5a5b4dd7c53e9e`. The European and Japanese versions do not work.
- For sound: `sdmc:/3ds/dspfirm.cdc`, dumped from your own console with the **DSP1** app.

## Making the game from your disc (Windows)

1. Download `mmx4-3dplus-creador-v1.0.0.zip` from [Releases](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/latest) and extract **all of it** to a folder on drive C:.
2. Drag your `.bin` onto **`Crear mi juego.bat`**.
3. The first time it may ask to turn on WSL, the Linux built into Windows, and to restart. Restart and repeat step 2.
4. Wait: about 20 minutes on two cores, plus the downloads.

The `MI JUEGO` folder then holds the `.3dsx`, the `.cia` and the whole `3ds` folder for the SD card. On Ubuntu 24.04, use `sudo bash creador/crear.sh your-disc.bin folder`.

## Installing

Once you have your `x4-runtime-3d.3dsx` or `mmx4.cia`:

1. **Prepare the SD card.** Copy the `3ds` folder to the root of the card. `sdmc:/3ds/mmx4/` must hold `52-m3g-x-4.bin` (your disc, with that exact name), `openbios.bin`, `carga.bin`, `x_cm.png`, `fotos/` and `musica/`.
2. **Start the game**, either way:
   - **`.3dsx`:** open the Homebrew Launcher and choose `mmx4/x4-runtime-3d.3dsx`.
   - **`.cia`:** copy it to the SD card and install it with **FBI**, or scan the creator's QR code with **FBI > Remote Install > Scan QR Code** (console and PC on the same WiFi). The `3ds/mmx4` folder is still needed.
3. **First start.** The game checks your whole disc once, so that start takes longer.

**Updating:** replace only the program. Saves, options, pictures and music are kept.

## Controls

D-Pad or Circle Pad: move · **B** jump · **Y** shoot or slash · **A** or **L** dash · **X** special weapon · **ZL / R** change weapon · **START** pause · **SELECT + START + L + R** quit. Change them in **Pause > Controls**. The menu is in Spanish and English: **Pause > Options**.

## What is new

Stereoscopic 3D, 400-pixel widescreen, a touch menu, two new fights with their own dialogue and music (X vs X Kai in Magma Dragoon's stage; Zero vs VIA in Cyber Peacock's, crossing the third gate with rank S), and eight new versions of X and Zero. With the extras off, the game behaves like the original.

## Problems

Report bugs in [Issues](https://github.com/jzpgames/MMX4-3D-Plus-Releases/issues) with your console model, what you were doing, a photo or video and `sdmc:/3ds/mmx4/runtime.log`. Do not attach your disc.

Full credits in [CREDITOS.md](CREDITOS.md). The port is distributed compiled and free of charge, without source code; selling it is not allowed. PSXRecomp is used under [PolyForm Noncommercial 1.0.0](LICENSE); the other licences are in the zip, in `creador/licencias`. No rights to Mega Man X4 are granted, © Capcom.
