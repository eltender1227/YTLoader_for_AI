# YTLoader for AI

**Un servidor MCP para que las IAs puedan «ver» videos de cualquier plataforma.**

## El problema

Pegas un enlace de TikTok, Instagram o X en un chat con una IA y te responde que no puede abrirlo. La mayoría de los
asistentes no pueden ver videos: ni leen la página del enlace ni acceden al contenido del video.

- Claude y ChatGPT no pueden reproducir ni analizar un enlace de video.
- Gemini sí puede leer videos de YouTube, pero no los de TikTok, Instagram, Facebook, X, Reddit, Twitch, Vimeo y
  otras plataformas.

El resultado es que la IA inventa, se disculpa o te pide que le pegues la transcripción a mano.

## La solución

YTLoader for AI es un servidor [MCP](https://modelcontextprotocol.io) (Model Context Protocol) que la IA llama cuando
recibe un enlace de video que no puede abrir. En su máquina descarga el video y le entrega lo necesario para opinar sobre él:

- **Metadatos**: título, autor, descripción, duración y plataforma.
- **Transcripción con marcas de tiempo**, con los subtítulos del autor si existen o con Whisper local si no.
- **Frames clave** del video (hasta 12 imágenes JPEG ligeras), para que un modelo multimodal vea el contenido
  visual y el texto en pantalla.
- **El MP4** descargado en 720p (u otra resolución) en una carpeta de caché local.

Así cualquier cliente MCP puede analizar un video de TikTok o de cualquier otra plataforma como si lo hubiera visto.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `watch_video(url, max_height=720, include_frames=True, max_frames=6)` | Devuelve metadatos, transcripción con marcas de tiempo, frames clave como imágenes y la ruta del MP4. Si el video combinado falla (a veces pasa con TikTok), usa solo el audio y la transcripción. |
| `summarize_video_local(url)` | Hace lo mismo sin imágenes y resume la transcripción con un modelo local (Gemma 3 4B). Devuelve solo texto corto para ahorrar tokens. |

## Cómo funciona

Está construido sobre [YTLoader](https://github.com/eltender1227/YTLoader) y reutiliza sus piezas, sin duplicarlas:

`yt-dlp` para descargar, `ffmpeg` para extraer los frames, `whisper.cpp` para transcribir y `llama.cpp` con Gemma 3
para los resúmenes. Todo se ejecuta en tu ordenador y el audio, el video y las transcripciones no se envían a ningún
servicio externo. El transporte es `stdio`: `stdout` queda reservado al protocolo y los logs van a `stderr`.

## Instalación

```bash
pip install mcp yt-dlp
```

Necesitas también `ffmpeg` en el PATH. Para transcribir videos sin subtítulos, `whisper-cli` y un modelo
`ggml-base.bin`; para `summarize_video_local`, la IA local de YTLoader. YouTube necesita `deno` o `node`.

Funciona con `mcp` 1.x (FastMCP) y 2.x (MCPServer).

## Registrar el servidor

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "ytloader": {
      "command": "python",
      "args": ["/ruta/a/ytloader_mcp.py"]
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
      "args": ["/ruta/a/ytloader_mcp.py"],
      "timeout": 600000
    }
  }
}
```

**Claude Code**:

```bash
claude mcp add ytloader -- python /ruta/a/ytloader_mcp.py
```

Después, pega un enlace y pide a la IA que lo mire: «mira este video y dime qué opinas: https://…».

## Estado

El servidor se probó de punta a punta con un video local, con las dos versiones de `mcp`, y se verificó que `stdout`
solo lleva protocolo. Todavía no se ha probado con enlaces reales de TikTok o YouTube; si algo falla en tu
plataforma, abre un issue con el log (`YTLOADER_MCP_LOG=log.txt`).

El código vive por ahora en la rama `claude/determined-cerf-lckotu` de
[eltender1227/YTLoader](https://github.com/eltender1227/YTLoader), en `ytloader_mcp.py` y `README_MCP.md`.

## Aviso

Úsalo solo con contenido que tengas derecho a descargar y analizar, y respeta los términos de cada plataforma.
