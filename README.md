# YTLoader for AI

**Un servidor MCP para que las IAs puedan «ver» videos de cualquier plataforma.**

## El problema

Pegas un enlace de TikTok, Instagram o X en un chat con una IA y te responde que no puede abrirlo. La mayoría de los
asistentes no pueden ver videos: ni leen la página del enlace ni acceden al contenido del video.

- Claude y ChatGPT, como mucho, leen el texto de la página; no ven ni oyen el video.
- Gemini sí puede leer videos de YouTube, pero no los de TikTok, Instagram, Facebook, X, Reddit, Twitch, Vimeo y
  otras plataformas.

El resultado es que la IA inventa, se disculpa o te pide que le pegues la transcripción a mano.

## La solución

YTLoader for AI es un servidor [MCP](https://modelcontextprotocol.io) (Model Context Protocol) que la IA llama cuando
recibe un enlace de video que no puede abrir. En tu ordenador descarga el video y le entrega lo necesario para opinar sobre él:

- **Metadatos**: título, autor, descripción, duración y plataforma.
- **Transcripción con marcas de tiempo**, con los subtítulos del autor si existen o con Whisper local si no.
- **Frames clave** del video (hasta 12 imágenes JPEG ligeras), para que un modelo multimodal vea el contenido
  visual y el texto en pantalla.
- **El MP4** descargado en 720p (u otra resolución) en una carpeta de caché local.

Así cualquier cliente MCP puede analizar un video de TikTok o de cualquier otra plataforma como si lo hubiera visto.

## Herramienta

| Herramienta | Qué hace |
|---|---|
| `watch_video(url, max_height=720, include_frames=True, max_frames=6)` | Devuelve metadatos, transcripción con marcas de tiempo, frames clave como imágenes y la ruta del MP4. Si el video combinado falla (a veces pasa con TikTok), usa solo el audio y la transcripción. |

## Cómo funciona

Está construido sobre [YTLoader](https://github.com/eltender1227/YTLoader) y reutiliza sus piezas, sin duplicarlas:

`yt-dlp` para descargar, `ffmpeg` para extraer los frames y `whisper.cpp` para transcribir. Este repositorio incluye
una copia de lo que necesita de YTLoader (`YTLoader.pyw` y `ytl_mds/`), así que no hay que instalar la aplicación.

**Privacidad:** la descarga y la transcripción se hacen en tu ordenador. El resultado (metadatos, transcripción y
frames) se entrega al cliente de IA que uses; si es un servicio en la nube, ese contenido le llega.

El transporte por defecto es `stdio`: `stdout` queda reservado al protocolo y los logs van a `stderr`.

## Instalación

```bash
git clone https://github.com/eltender1227/YTLoader_for_AI
cd YTLoader_for_AI
pip install -r requirements.txt
```

Además:

- **`ffmpeg` y `ffprobe`** en el PATH o junto a `ytloader_mcp.py`.
- **`deno` o `node`** para YouTube.
- **Whisper** (opcional, para videos sin subtítulos): `whisper-cli` de
  [whisper.cpp](https://github.com/ggml-org/whisper.cpp) y un modelo como `ggml-base.bin`, los dos en una carpeta
  `whisper/` junto a `ytloader_mcp.py`. Sin Whisper se intentan los subtítulos automáticos de la plataforma.

Funciona con `mcp` 1.x (FastMCP) y 2.x (MCPServer).

## Registrar el servidor

En modo local no hay URL: el cliente arranca el servidor con un comando. Cambia `/ruta/a/YTLoader_for_AI` por la
ruta de tu copia; en Windows, dentro del JSON, usa barras dobles: `C:\\ruta\\YTLoader_for_AI\\ytloader_mcp.py`.

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "ytloader": {
      "command": "python",
      "args": ["/ruta/a/YTLoader_for_AI/ytloader_mcp.py"]
    }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`):

```json
{
  "mcpServers": {
    "ytloader": {
      "command": "python",
      "args": ["/ruta/a/YTLoader_for_AI/ytloader_mcp.py"],
      "timeout": 600000
    }
  }
}
```

**Claude Code**:

```bash
claude mcp add ytloader -- python /ruta/a/YTLoader_for_AI/ytloader_mcp.py
```

Después, pega un enlace y pide a la IA que lo mire: «mira este video y dime qué opinas: https://…».

## URL pública (ChatGPT y Claude en la web)

Los clientes web necesitan una URL. El servidor sigue corriendo en tu ordenador y un túnel le da la dirección:

1. Crea una cuenta gratuita en [ngrok](https://ngrok.com), instálalo y configura tu authtoken.
2. Arranca el servidor y déjalo abierto. Te muestra la parte secreta de la URL:

   ```bash
   python ytloader_mcp.py --http
   ```

3. En otra terminal, abre el túnel. Te muestra tu dominio:

   ```bash
   ngrok http 8000
   ```

4. Junta las dos partes: `https://TU-DOMINIO/CLAVE-SECRETA/mcp`. Añádela como conector personalizado, sin
   autenticación OAuth, en los ajustes de tu cliente.

La URL solo funciona mientras el ordenador, el servidor y el túnel estén encendidos.

**Trátala como una contraseña:** quien la tenga puede descargar videos con tu ordenador y tu conexión. No la publiques.
Para cambiarla, borra `.mcp_token` y reinicia. En este modo solo se aceptan las plataformas conocidas (YouTube,
TikTok, Instagram, X, etc.), se procesa un video a la vez y no se muestran rutas de tu equipo.

## Estado

El servidor se probó de punta a punta con un video local, con las dos versiones de `mcp`, y se verificó que `stdout`
solo lleva protocolo. Todavía no se ha probado con enlaces reales de TikTok o YouTube; si algo falla en tu
plataforma, abre un issue con el log (`YTLOADER_MCP_LOG=log.txt`).

## Opciones

| Variable de entorno | Para qué |
|---|---|
| `YTLOADER_MCP_LOG` | Escribir los logs en un archivo en vez de `stderr` |
| `YTLOADER_MCP_CACHE` | Carpeta de la caché (por defecto, `ytloader_mcp` en la carpeta temporal) |
| `YTLOADER_MCP_TOKEN` | Clave de la URL pública, si no quieres la de `.mcp_token` |
| `YTLOADER_MCP_MAX_TRANSCRIPT` | Máximo de caracteres de transcripción (60000) |

## Aviso

Úsalo solo con contenido que tengas derecho a descargar y analizar, y respeta los términos de cada plataforma.

## Licencia

[MIT](LICENSE)
