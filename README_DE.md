# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md) | [Français](README_FR.md) | Deutsch | [Русский](README_RU.md) | [Português](README_PT.md)

Ein Proxy-Dienst, der Qwen Chat in eine OpenAI-kompatible API umwandelt.

## Funktionen

- 🔄 OpenAI-API-kompatibles Format
- 🚀 Unterstützung für Streaming-Antworten (SSE)
- 🔐 Optionale Authentifizierung per API-Token
- 🌐 Unterstützung für plattformübergreifende Bereitstellung
- 🖼️ Unterstützung für Bildgenerierung
- 🎬📄 Unterstützung für Video-, Bild- und Dokumentenanalyse
- 💬 Integrierte Web-Chat-Oberfläche

## Bereitstellung

### Docker

```bash
# Image erstellen
docker build -t qwen2api .

# Container ausführen
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Erstelle einen neuen **Docker**-Space auf Hugging Face.
2. Pushe dieses Repository in den Space.
3. Optional: Setze `API_TOKENS` in den Variables/Secrets des Space.
4. Im Container-Modus lauscht die App auf Port `7860` (im `Dockerfile` bereits konfiguriert).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. Forke dieses Repository
2. Importiere das Projekt in Vercel
3. Optional: Setze die Umgebungsvariable `API_TOKENS`

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. Forke dieses Repository
2. Importiere das Projekt in Netlify
3. Optional: Setze die Umgebungsvariable `API_TOKENS`

### Cloudflare Workers

```bash
# wrangler installieren
npm install -g wrangler

# Anmelden
wrangler login

# Bereitstellen
wrangler deploy
```

Setze die Umgebungsvariable `API_TOKENS` im Cloudflare Dashboard.

## Öffentliche Dienste

Zum Testen stehen zwei öffentliche Dienste zur Verfügung:

| Dienst-URL | Plattform |
|------------|-----------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (Nutzungslimit überschritten, Dienst eingestellt) |

- Kein API-Token erforderlich (Schlüssel leer lassen)
- Für einen stabileren Dienst wird die Selbstbereitstellung empfohlen

## Wichtige Hinweise

- ✅ Der Endpunkt `/v1/chat/completions` unterstützt jetzt Anhänge und multimodale Nachrichtenteile, einschließlich Bild-/Datei-/Audioeingaben.
- ✅ Unterstützt Workflows zur Bildverständnis- und Dokumentenanalyse in Chat-Anfragen.
- ⚠️ Anhänge werden über denselben Workflow wie Qwen Web in Qwen OSS hochgeladen, wodurch die Anfragelatenz beim Senden großer Dateien steigt.
- ❌ **Tool-Aufrufe werden nicht unterstützt** - Das Projekt implementiert keine Tool-/Funktionsaufruf-Funktionen im OpenAI-Stil.

### Einschränkungen (Video-URL / große Dateien)

- Die Analyse von Video-URLs und großen Dateien wird **bei Serverless-Function-Bereitstellungen nicht unterstützt** (z. B. Vercel / Netlify Functions / Cloudflare Workers).
  Diese Umgebungen haben in der Regel strenge Beschränkungen bei Laufzeit, Anfragekörpergröße und Dateisystem-/Prozesszugriff.
- Die Analyse von Video-URLs erfordert, dass `yt-dlp` auf dem Host-Rechner installiert ist.
  Verwende die Docker-/lokale Express-Bereitstellung, wenn du diese Funktion benötigst.

### Anhang-Kompatibilität (OpenAI-Stil)

Du kannst diese Nachrichteninhalts-Teilformate in den `messages[].content`-Arrays verwenden:

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

Aus Kompatibilitätsgründen akzeptiert der Proxy auch `files`-/`attachments`-Arrays auf Nachrichtenebene.

## Umgebungsvariablen

| Variable | Beschreibung | Erforderlich |
|----------|--------------|--------------|
| `API_TOKENS` | API-Schlüssel, mehrere durch Kommas getrennt | Nein |
| `CHAT_DETAIL_LOG` | Aktiviert detaillierte Chat-/Upload-Protokolle (`true/1/on/yes` zum Aktivieren, standardmäßig aus) | Nein |
| `JSON_BODY_LIMIT` | Größenlimit für den JSON-Body von Express (Standard `20mb`, nur für die lokale/Docker-Express-Laufzeit) | Nein |

> **Hinweis:** Die Websuche ist jetzt für alle Modelle standardmäßig aktiviert. Die Variable `ENABLE_SEARCH` ist veraltet.
>
> **Sicherheitshinweis (API_TOKENS):** Wenn `API_TOKENS` nicht konfiguriert ist, erlaubt der Dienst den Zugriff auf alle Endpunkte (`/v1/models`, `/v1/chat/completions` usw.) ohne Authentifizierung. Bei öffentlichen Bereitstellungen wird dringend empfohlen, mindestens ein Token festzulegen und über `Authorization: Bearer <token>` zuzugreifen.

## Verwendung

### API-Endpunkte

| Endpunkt | Methode | Beschreibung |
|----------|---------|--------------|
| `/v1/models` | GET | Modell-Liste abrufen |
| `/v1/chat/completions` | POST | Chat-Vervollständigung |
| `/v1/images/generations` | POST | Bildgenerierung |
| `/chat` | GET | Integrierte Web-Chat-Oberfläche |
| `/` | GET | Health-Check |

### Web-Chat-Oberfläche

Öffne `https://your-domain/chat` in einem Browser, um die integrierte Chat-Seite zu nutzen.

- Unterstützt Streaming-Ausgabe, Anhänge und eine optionale Video-URL (wechselt automatisch zur Videoanalyse, wenn eine URL angegeben wird)
- Das Protokoll-Panel kann ein-/ausgeschaltet werden; bei Aktivierung verwendet die Anfrage `/v1/chat/completions/log`
- Der Sprachwechsel (ZH/EN) ist in der oberen Leiste verfügbar

### Anfragebeispiele

```bash
# Modell-Liste abrufen
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# Chat-Vervollständigung
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# Bildgenerierung (Verhältnis-String-Format)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Ein niedliches Kätzchen in einem Garten",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# Bildgenerierung (OpenAI-Größenformat)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Eine wunderschöne Landschaft",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### Referenz der Bildgenerierungs-Parameter

#### Anfrageparameter

| Parameter | Typ | Erforderlich | Beschreibung |
|-----------|-----|--------------|--------------|
| `model` | string | Nein | Modellname, Standard: `qwen3.5-plus` |
| `prompt` | string | Ja | Beschreibungstext des Bildes |
| `n` | number | Nein | Anzahl der zu generierenden Bilder, Standard: 1, max.: 10 |
| `size` | string | Nein | Bildgröße/-verhältnis, Standard: `1:1` |
| `response_format` | string | Nein | Antwortformat: `url` (Standard) oder `b64_json` |

#### Vom Parameter size unterstützte Formate

**Format 1: Verhältnis-String (empfohlen)**
- `1:1` - Quadratisch
- `16:9` - Breitbild (Querformat)
- `9:16` - Hochformat (vertikal)
- `4:3` - Traditionelles Verhältnis (Querformat)
- `3:4` - Traditionelles Verhältnis (Hochformat)

**Format 2: OpenAI-kompatibles Größenformat**
- `1024x1024` - Wird automatisch dem nächsten Verhältnis (1:1) zugeordnet
- `1920x1080` - Wird automatisch dem nächsten Verhältnis (16:9) zugeordnet
- Jede andere Breiten-/Höhenkombination wird automatisch einem unterstützten Verhältnis zugeordnet

#### Antwortformate

**url-Format (Standard):**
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

**b64_json-Format:**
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

### OpenAI-SDK-Beispiele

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

## Unterstützte Modelle

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- Und weitere von Qwen Chat unterstützte Modelle

## Projektstruktur

```
qwen2api/
├── core.js              # Kern-Geschäftslogik
├── index.js             # Docker-/lokaler Einstiegspunkt
├── api/
│   └── index.js         # Vercel-Einstiegspunkt
├── netlify/
│   └── functions/
│       └── api.js       # Netlify-Einstiegspunkt
├── worker.js            # Cloudflare-Workers-Einstiegspunkt
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## Lokale Entwicklung

```bash
# Abhängigkeiten installieren
npm install

# Entwicklungsserver starten
npm run dev

# Der Server läuft unter http://localhost:8765
```

## Haftungsausschluss

Dieses Projekt dient ausschließlich zu Lern- und Testzwecken. Verwende es nicht in Produktions- oder kommerziellen Umgebungen. Die Nutzer tragen die alleinige Verantwortung für alle Folgen, die sich aus der Nutzung dieses Projekts ergeben, und der Projektautor übernimmt keinerlei Haftung.

## Lizenz

MIT
