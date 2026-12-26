# Mega Man X4 3D PLUS

[English](README.md) · **Español**

Juega **Mega Man X4** en tu **New Nintendo 3DS** con 3D real, pantalla ancha, menú táctil, dos combates nuevos y ocho versiones nuevas de X y Zero.

Proyecto de fans gratuito de **jzpgames**. Sin relación con Capcom ni con Nintendo.

![Cuatro pasos: descarga y extrae, doble clic al archivo 1 y elige tu disco, copia la carpeta 3ds a tu tarjeta SD, escanea el QR con FBI y juega](img/steps-es.png)

## Antes de empezar

Necesitas **las cinco cosas**:

| ✔ | Qué | Cómo saberlo |
| --- | --- | --- |
| 1 | Una **New** 3DS, **New** 3DS XL o **New** 2DS XL | Tiene botones **ZL y ZR** y una palanquita **C** arriba del botón X. Si no tiene ZL/ZR, no funciona. |
| 2 | Homebrew en la consola (Luma3DS) | Puedes abrir **FBI** o **Homebrew Launcher**. Si no, sigue antes [3ds.hacks.guide](https://3ds.hacks.guide/es_ES/). |
| 3 | Tu propio disco de **Mega Man X4 (USA)**, como archivo **.bin** | Pesa unos 565 MB. Los discos de Europa y Japón no sirven. |
| 4 | Un PC con **Windows 10 u 11** | De 64 bits, Intel o AMD, con internet y 15 GB libres. |
| 5 | **700 MB libres** en la tarjeta SD | |

**El juego no viene incluido y no te lo podemos dar.** Por favor, no lo pidas.

## Paso 1. Descarga

### ➡️ [Descargar MMX4-3D-PLUS-1.0.9.zip](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/download/v1.0.9/MMX4-3D-PLUS-1.0.9.zip)

Clic derecho sobre el zip > **Extraer todo** > escribe `C:\X4` > **Extraer**.

⚠️ No lo abras desde dentro del zip.

## Paso 2. Crea tu juego

1. Abre `C:\X4` y luego la carpeta `MMX4-3D-PLUS`.
2. Haz doble clic en **`1 CREATE GAME - CREAR JUEGO`**.
3. Elige tu archivo `.bin`.
4. Espera **entre 20 y 60 minutos**. No cierres la ventana negra.

Puede aparecer una de estas dos cosas. Es normal:

| Aparece | Haz esto |
| --- | --- |
| Una ventana azul: *Windows protegió su PC* | **Más información** y después **Ejecutar de todas formas** |
| Te pide activar **WSL** | Escribe **S**, pulsa Enter, acepta, **reinicia el PC** ("Apagar" no basta) y vuelve a hacer doble clic en el archivo 1 |

Al terminar aparece una carpeta nueva: **`MY GAME - MI JUEGO`**. Ahí está tu juego.

## Paso 3. Cópialo a la tarjeta SD

1. Apaga la consola y pon su tarjeta SD en el PC.
2. Abre `MY GAME - MI JUEGO` y copia la carpeta **`3ds`** a la tarjeta SD. Si Windows pregunta, combina las carpetas.
3. Expulsa la SD, devuélvela a la consola y enciéndela.

Debe quedar así:

```
SD:/3ds/mmx4/
   52-m3g-x-4.bin        tu disco
   openbios.bin
   carga.bin
   x_cm.png
   x4-runtime-3d.3dsx    el juego
   fotos/
   musica/
```

Si la SD ya está puesta en el PC cuando termina el paso 2, el programa ofrece copiarlo por ti.

## Paso 4. Juega

Elige **una** opción:

### Opción A: con icono en el menú HOME (recomendada)

1. En el PC, haz doble clic en **`2 SHOW QR - VER QR`**. Se abre un código QR en el navegador.
2. Si Windows pregunta por el firewall, pulsa **Permitir**.
3. En la consola, abre **FBI** > **Remote Install** > **Scan QR Code**.
4. Apunta la cámara al código y acepta.

El PC y la consola tienen que estar en la **misma red WiFi**. ¿Sin WiFi? Copia `mmx4.cia` de `MY GAME - MI JUEGO` a la SD e instálalo con FBI.

### Opción B: sin instalar nada

Abre **Homebrew Launcher** > `mmx4` > **`x4-runtime-3d.3dsx`**.

⏳ **Una barra muestra la carga.** Si en el primer arranque tiene que revisar tu disco completo, te dice cuánto falta. Tarda unos minutos y pasa una sola vez.

## Algo salió mal

| Problema | Solución |
| --- | --- |
| **No hay sonido** | Abre una vez la app [DSP1](https://github.com/zoogie/DSP1/releases) en tu consola. |
| *Este archivo no es el disco que usa el port* | Tu `.bin` es de otra versión o es una mala copia. Tiene que ser el disco USA en un solo archivo. |
| *Windows no pudo iniciar WSL* | Reinicia el PC. ¿Sigue igual? Activa la **virtualización** (Intel VT-x o AMD SVM) en la BIOS. |
| La consola no abre el enlace del QR | Los dos en la misma WiFi, deja abierta la ventana negra y permite el firewall. |
| Pantalla negra de error al cerrarlo desde HOME | Era un fallo: **actualiza a la 1.0.9**. Tus partidas están a salvo. |
| Se cierra al abrir | ¿Usas la 1.0.1? Su icono del menú HOME se cierra al abrir: **actualiza a la última versión**. Si no, revisa que tu consola sea un modelo **New** y que estén todos los archivos de arriba en la SD. |
| Parece colgado la primera vez | Mira la barra de la pantalla de abajo: está revisando tu disco, solo una vez. En la 1.0.1 y la 1.0.2 no hay barra: espera unos 5 minutos. |
| Va lento todo el tiempo | Hace falta una **New** 3DS / New 2DS XL real. Los emuladores y los modelos antiguos no son compatibles. El juego ya activa por sí solo la velocidad alta del procesador. |
| El juego no encuentra el disco | El archivo debe llamarse exactamente `52-m3g-x-4.bin`. |

¿Sigue sin funcionar? [Abre un issue](https://github.com/jzpgames/MMX4-3D-Plus-Releases/issues) y adjunta una foto y uno de estos archivos: `registro.txt` (en `MY GAME - MI JUEGO`) si falló en el PC, o `3ds/mmx4/runtime.log` (en la SD) si falló en la consola. **Nunca adjuntes tu disco.**

## Preguntas

**¿Por qué no hay un .3dsx o un .cia para descargar?** Porque llevaría adentro el juego de Capcom. El programa hace el tuyo desde tu propio disco.

**¿Cómo actualizo?** Descarga la versión nueva y repite los pasos. Si no usaste `3 FREE SPACE`, el paso 2 tarda ahora solo unos minutos. Tus partidas, opciones, fotos y música se conservan.

**Ocupó mucho espacio en mi PC.** Cuando termines, haz doble clic en `3 FREE SPACE - LIBERAR ESPACIO`. Tu juego no se borra.

**¿Se puede jugar en español?** El menú nuevo y los diálogos nuevos sí. Salen en español si tu consola está en español, y en inglés en los demás casos. Para cambiarlo: **Pausa > OPCIONES**, primera línea (**OPTIONS** en inglés).

## Controles

| Botón | Acción |
| --- | --- |
| Cruceta o Circle Pad | Moverse |
| **B** | Saltar |
| **Y** | Disparar o atacar |
| **A** o **L** | Dash |
| **X** | Arma especial |
| **ZL** / **R** | Cambiar de arma |
| **START** | Pausa |
| **ZR** | Sable (solo X de Command Mission): púlsalo 3 veces |
| **SELECT + START + L + R** | Salir |

Se cambian en **Pausa > Controles**.

## Qué hay de nuevo y cómo se consigue

<details>
<summary><b>Mostrar (contiene spoilers)</b></summary>

**Combates nuevos**
- **X contra X Kai:** etapa de Magma Dragoon, área 2, en la repisa del corazón.
- **Zero contra VIA:** etapa de Cyber Peacock. Cruza el tercer portal con **rango S**.
- Véncelos una vez y podrás repetirlos en **Pausa > EXTRAS**.

**Versiones nuevas**

| Personaje | Cómo se consigue |
| --- | --- |
| X Kai y Cuarta Kai | Vence a X Kai |
| VIA | Vence a VIA |
| Cuarta Dorada y Golden Zero | Vence a X Kai y a VIA |
| Ultima AC (Shadow Armor) | Cápsula congelada en la etapa de Frost Walrus |
| Nightmare Zero | Cápsula oscura en la etapa de Web Spider |
| X de Command Mission | Menú **TRUCOS** |

**Tu propia música y tus fotos:** reemplaza los archivos de `musica` y `fotos` en la SD, con los mismos nombres. Música: `ffmpeg -i tema.mp3 -ar 32000 -ac 2 -f s16le xkai.pcm`.

**Límites conocidos:** la velocidad puede bajar del 100 % en escenas cargadas. Tras muchos teletransportes seguidos en la jungla puede verse mal un bloque de cielo.
</details>

<details>
<summary><b>Discos aceptados (SHA-256) y Linux</b></summary>

Mega Man X4 (USA), SLUS-00561, un solo `.bin` de 2352 bytes por sector:

- `3ceab06ac99add4035f912188bcbf5b16c02056f46a33d38ff0c8dbce6cb613b`
- `cc4afafd489d517b6ec28c058d820f4fbbf596cdf6cdfa5a9c5a5b4dd7c53e9e`

Ubuntu 24.04: `sudo bash creador/crear.sh tu-disco.bin carpeta-de-salida`
</details>

## Créditos

Personajes nuevos, carátula, retratos, cápsulas y música de **jzpgames**. Basado en [PSXRecomp](https://github.com/mstan/psxrecomp) y [MegaManX4Recomp](https://github.com/mstan/MegaManX4Recomp) de Matthew Stanley (mstan). La lista completa, con los autores de los sprites de X de Command Mission, está en [CREDITOS.md](CREDITOS.md).

Siempre gratis: no se permite venderlo. PSXRecomp se usa bajo [PolyForm Noncommercial 1.0.0](LICENSE) ([permisos](PERMISSIONS.md)); las demás licencias están en el zip. Mega Man X4, sus personajes, arte y música © Capcom.
