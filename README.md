# Short Video Maker Wrapper

Wrapper sencillo para usar la imagen oficial de `short-video-maker` en Linux con Docker Compose.
Genera Shorts, Reels y TikToks desde texto usando MCP.

## Requisitos

- Linux (Ubuntu, Debian, etc.)
- Docker y Docker Compose instalados
- Clave gratis de Pexels: https://www.pexels.com/api/
- Al menos 3 GB de RAM libre (recomendado 4 GB)
- 2 vCPU
- 5 GB de disco libre

## Instalación (copia y pega, línea por línea)

```bash
git clone https://github.com/luisitoys12/short-video-maker-wrapper.git
cd short-video-maker-wrapper
cp .env.example .env
nano .env
```

En `nano`, cambia `TU_CLAVE_DE_PEXELS_AQUI` por tu clave real.
Guarda con `Ctrl+O`, luego `Ctrl+X`.

```bash
docker compose up -d
```

Verifica que está vivo:

```bash
curl http://localhost:3123/health
```

Si responde `{"status":"ok"}`, ¡ya quedó! 🎉

## URLs disponibles

| URL | Para qué sirve |
|-----|----------------|
| http://localhost:3123 | Interfaz web |
| http://localhost:3123/health | Ver si está encendido |
| http://localhost:3123/mcp/sse | MCP para OpenCode/Claude |
| http://localhost:3123/mcp/messages | MCP mensajes |

## Conectar a OpenCode

Edita `~/.config/opencode/opencode.json` y agrega dentro de `"mcp"`:

```json
"short-video-maker": {
  "type": "sse",
  "url": "http://localhost:3123/mcp/sse",
  "enabled": true
}
```

## Comandos útiles

```bash
# Apagar el servidor
docker compose down

# Ver logs en vivo
docker compose logs -f

# Reiniciar
docker compose down && docker compose up -d
```

## Créditos

Basado en el proyecto original: https://github.com/gyoridavid/short-video-maker
