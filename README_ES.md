# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | Español | [Français](README_FR.md) | [Deutsch](README_DE.md) | [Русский](README_RU.md) | [Português](README_PT.md)

Un servicio de proxy que convierte Qwen Chat en una API compatible con OpenAI.

## Características

- 🔄 Formato compatible con la API de OpenAI
- 🚀 Soporte de respuestas en streaming (SSE)
- 🔐 Autenticación opcional con token de API
- 🌐 Soporte de despliegue multiplataforma
- 🖼️ Soporte de generación de imágenes
- 🎬📄 Soporte de análisis de vídeo, imágenes y documentos
- 💬 Interfaz de chat web integrada

## Despliegue

### Docker

```bash
# Construir la imagen
docker build -t qwen2api .

# Ejecutar el contenedor
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Crea un nuevo Space de tipo **Docker** en Hugging Face.
2. Sube este repositorio al Space.
3. Opcional: define `API_TOKENS` en las Variables/Secrets del Space.
4. En modo contenedor, la app escucha en el puerto `7860` (ya configurado en el `Dockerfile`).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. Haz un fork de este repositorio
2. Importa el proyecto en Vercel
3. Opcional: define la variable de entorno `API_TOKENS`

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. Haz un fork de este repositorio
2. Importa el proyecto en Netlify
3. Opcional: define la variable de entorno `API_TOKENS`

### Cloudflare Workers

```bash
# Instalar wrangler
npm install -g wrangler

# Iniciar sesión
wrangler login

# Desplegar
wrangler deploy
```

Define la variable de entorno `API_TOKENS` en el Dashboard de Cloudflare.

## Servicios públicos

Hay dos servicios públicos disponibles para pruebas:

| URL del servicio | Plataforma |
|------------------|------------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (Límite de uso superado, servicio detenido) |

- No requiere token de API (deja la clave vacía)
- Se recomienda el autodespliegue para un servicio más estable

## Notas importantes

- ✅ El endpoint `/v1/chat/completions` ahora admite adjuntos y partes de mensaje multimodales, incluyendo entradas de imagen/archivo/audio.
- ✅ Admite flujos de comprensión de imágenes y análisis de documentos en las solicitudes de chat.
- ⚠️ Los adjuntos se suben a Qwen OSS mediante el mismo flujo que usa Qwen Web, por lo que la latencia de la solicitud aumenta al enviar archivos grandes.
- ❌ **No se admite la llamada a herramientas** - El proyecto no implementa las capacidades de llamada a herramientas/funciones al estilo de OpenAI.

### Limitaciones (URL de vídeo / archivos grandes)

- El análisis de URL de vídeo y de archivos grandes **no es compatible con los despliegues de funciones serverless** (p. ej. Vercel / Netlify Functions / Cloudflare Workers).
  Estos entornos suelen tener límites estrictos de tiempo de ejecución, tamaño del cuerpo de la solicitud y acceso al sistema de archivos/procesos.
- El análisis de URL de vídeo requiere que `yt-dlp` esté instalado en la máquina anfitriona.
  Usa el despliegue con Docker/Express local si necesitas esta función.

### Compatibilidad de adjuntos (estilo OpenAI)

Puedes usar estos formatos de partes de contenido de mensaje en los arrays `messages[].content`:

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

Por compatibilidad, el proxy también acepta los arrays `files` / `attachments` a nivel de mensaje.

## Variables de entorno

| Variable | Descripción | Obligatoria |
|----------|-------------|-------------|
| `API_TOKENS` | Claves de API, varias separadas por comas | No |
| `CHAT_DETAIL_LOG` | Habilita registros detallados de chat/subida (`true/1/on/yes` para activar, desactivado por defecto) | No |
| `JSON_BODY_LIMIT` | Límite de tamaño del cuerpo JSON de Express (por defecto `20mb`, solo para el runtime Express local/Docker) | No |

> **Nota:** La búsqueda web ahora está habilitada por defecto para todos los modelos. La variable `ENABLE_SEARCH` ha quedado obsoleta.
>
> **Nota de seguridad (API_TOKENS):** Si no se configura `API_TOKENS`, el servicio permitirá el acceso sin autenticación a todos los endpoints (`/v1/models`, `/v1/chat/completions`, etc.). En despliegues públicos se recomienda encarecidamente configurar al menos un token y acceder mediante `Authorization: Bearer <token>`.

## Uso

### Endpoints de la API

| Endpoint | Método | Descripción |
|----------|--------|-------------|
| `/v1/models` | GET | Obtener la lista de modelos |
| `/v1/chat/completions` | POST | Completado de chat |
| `/v1/images/generations` | POST | Generación de imágenes |
| `/chat` | GET | Interfaz de chat web integrada |
| `/` | GET | Comprobación de estado |

### Interfaz de chat web

Abre `https://your-domain/chat` en un navegador para usar la página de chat integrada.

- Admite salida en streaming, adjuntos y una URL de vídeo opcional (cambia automáticamente al análisis de vídeo cuando se proporciona una URL)
- El panel de registros se puede activar/desactivar; cuando está activado, la solicitud usa `/v1/chat/completions/log`
- El cambio de idioma (ZH/EN) está disponible en la barra superior

### Ejemplos de solicitud

```bash
# Obtener la lista de modelos
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# Completado de chat
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# Generación de imágenes (formato de cadena de proporción)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Un gatito adorable en un jardín",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# Generación de imágenes (formato de tamaño de OpenAI)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Un hermoso paisaje",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### Referencia de parámetros de generación de imágenes

#### Parámetros de la solicitud

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|-------------|-------------|
| `model` | string | No | Nombre del modelo, por defecto: `qwen3.5-plus` |
| `prompt` | string | Sí | Texto de descripción de la imagen |
| `n` | number | No | Número de imágenes a generar, por defecto: 1, máx.: 10 |
| `size` | string | No | Tamaño/proporción de la imagen, por defecto: `1:1` |
| `response_format` | string | No | Formato de respuesta: `url` (por defecto) o `b64_json` |

#### Formatos admitidos por el parámetro size

**Formato 1: Cadena de proporción (recomendado)**
- `1:1` - Cuadrado
- `16:9` - Panorámico (horizontal)
- `9:16` - Vertical
- `4:3` - Proporción tradicional (horizontal)
- `3:4` - Proporción tradicional (vertical)

**Formato 2: Formato de tamaño compatible con OpenAI**
- `1024x1024` - Se asigna automáticamente a la proporción más cercana (1:1)
- `1920x1080` - Se asigna automáticamente a la proporción más cercana (16:9)
- Cualquier otra combinación de ancho/alto se asignará automáticamente a una proporción admitida

#### Formatos de respuesta

**Formato url (por defecto):**
```json
{
  "created": 1234567890,
  "data": [
    {
      "url": "https://example.com/image.png"
    }
  ]
}
```

**Formato b64_json:**
```json
{
  "created": 1234567890,
  "data": [
    {
      "b64_json": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJ..."
    }
  ]
}
```

### Ejemplos con el SDK de OpenAI

```python
from openai import OpenAI

client = OpenAI(
    api_key="your_token",
    base_url="https://your-domain/v1"
)

response = client.chat.completions.create(
    model="qwen3.5-plus",
    messages=[{"role": "user", "content": "Hello!"}],
    stream=True
)

for chunk in response:
    print(chunk.choices[0].delta.content, end="")
```

```javascript
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: 'your_token',
  baseURL: 'https://your-domain/v1'
});

const stream = await client.chat.completions.create({
  model: 'qwen3.5-plus',
  messages: [{ role: 'user', content: 'Hello!' }],
  stream: true
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

## Modelos compatibles

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- Y otros modelos compatibles con Qwen Chat

## Estructura del proyecto

```
qwen2api/
├── core.js              # Lógica de negocio principal
├── index.js             # Punto de entrada de Docker / local
├── api/
│   └── index.js         # Punto de entrada de Vercel
├── netlify/
│   └── functions/
│       └── api.js       # Punto de entrada de Netlify
├── worker.js            # Punto de entrada de Cloudflare Workers
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## Desarrollo local

```bash
# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm run dev

# El servidor se ejecuta en http://localhost:8765
```

## Descargo de responsabilidad

Este proyecto es solo para fines de aprendizaje y prueba. No lo uses en entornos de producción o comerciales. Los usuarios son los únicos responsables de las consecuencias derivadas del uso de este proyecto, y el autor del proyecto no asume ninguna responsabilidad.

## Licencia

MIT
