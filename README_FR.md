# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md) | Français | [Deutsch](README_DE.md) | [Русский](README_RU.md) | [Português](README_PT.md)

Un service proxy qui convertit Qwen Chat en une API compatible OpenAI.

## Fonctionnalités

- 🔄 Format compatible avec l'API OpenAI
- 🚀 Prise en charge des réponses en streaming (SSE)
- 🔐 Authentification facultative par jeton d'API
- 🌐 Prise en charge du déploiement multiplateforme
- 🖼️ Prise en charge de la génération d'images
- 🎬📄 Prise en charge de l'analyse vidéo, d'images et de documents
- 💬 Interface de chat web intégrée

## Déploiement

### Docker

```bash
# Construire l'image
docker build -t qwen2api .

# Lancer le conteneur
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Créez un nouveau Space de type **Docker** sur Hugging Face.
2. Poussez ce dépôt vers le Space.
3. Facultatif : définissez `API_TOKENS` dans les Variables/Secrets du Space.
4. En mode conteneur, l'application écoute sur le port `7860` (déjà configuré dans le `Dockerfile`).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. Forkez ce dépôt
2. Importez le projet dans Vercel
3. Facultatif : définissez la variable d'environnement `API_TOKENS`

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. Forkez ce dépôt
2. Importez le projet dans Netlify
3. Facultatif : définissez la variable d'environnement `API_TOKENS`

### Cloudflare Workers

```bash
# Installer wrangler
npm install -g wrangler

# Se connecter
wrangler login

# Déployer
wrangler deploy
```

Définissez la variable d'environnement `API_TOKENS` dans le Dashboard Cloudflare.

## Services publics

Deux services publics sont disponibles pour les tests :

| URL du service | Plateforme |
|----------------|------------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (Limite d'utilisation dépassée, service arrêté) |

- Aucun jeton d'API requis (laissez la clé vide)
- L'auto-hébergement est recommandé pour un service plus stable

## Remarques importantes

- ✅ Le point de terminaison `/v1/chat/completions` prend désormais en charge les pièces jointes et les parties de message multimodales, y compris les entrées image/fichier/audio.
- ✅ Prend en charge les flux de compréhension d'images et d'analyse de documents dans les requêtes de chat.
- ⚠️ Les pièces jointes sont téléversées vers Qwen OSS via le même flux que celui utilisé par Qwen Web, ce qui augmente la latence des requêtes lors de l'envoi de fichiers volumineux.
- ❌ **L'appel d'outils n'est pas pris en charge** - Le projet n'implémente pas les capacités d'appel d'outils/de fonctions au style OpenAI.

### Limitations (URL de vidéo / fichiers volumineux)

- L'analyse d'URL de vidéo et l'analyse de fichiers volumineux **ne sont pas prises en charge sur les déploiements de fonctions serverless** (p. ex. Vercel / Netlify Functions / Cloudflare Workers).
  Ces environnements imposent généralement des limites strictes sur la durée d'exécution, la taille du corps de requête et l'accès au système de fichiers/aux processus.
- L'analyse d'URL de vidéo nécessite l'installation de `yt-dlp` sur la machine hôte.
  Utilisez le déploiement Docker/Express local si vous avez besoin de cette fonctionnalité.

### Compatibilité des pièces jointes (style OpenAI)

Vous pouvez utiliser ces formats de parties de contenu de message dans les tableaux `messages[].content` :

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

Pour des raisons de compatibilité, le proxy accepte aussi les tableaux `files` / `attachments` au niveau du message.

## Variables d'environnement

| Variable | Description | Obligatoire |
|----------|-------------|-------------|
| `API_TOKENS` | Clés d'API, plusieurs séparées par des virgules | Non |
| `CHAT_DETAIL_LOG` | Active les journaux détaillés de chat/téléversement (`true/1/on/yes` pour activer, désactivé par défaut) | Non |
| `JSON_BODY_LIMIT` | Limite de taille du corps JSON d'Express (par défaut `20mb`, uniquement pour le runtime Express local/Docker) | Non |

> **Remarque :** La recherche web est désormais activée par défaut pour tous les modèles. La variable `ENABLE_SEARCH` est obsolète.
>
> **Remarque de sécurité (API_TOKENS) :** Si `API_TOKENS` n'est pas configuré, le service autorisera l'accès sans authentification à tous les points de terminaison (`/v1/models`, `/v1/chat/completions`, etc.). Pour les déploiements publics, il est fortement recommandé de définir au moins un jeton et d'accéder via `Authorization: Bearer <token>`.

## Utilisation

### Points de terminaison de l'API

| Point de terminaison | Méthode | Description |
|----------------------|---------|-------------|
| `/v1/models` | GET | Obtenir la liste des modèles |
| `/v1/chat/completions` | POST | Complétion de chat |
| `/v1/images/generations` | POST | Génération d'images |
| `/chat` | GET | Interface de chat web intégrée |
| `/` | GET | Vérification de l'état |

### Interface de chat web

Ouvrez `https://your-domain/chat` dans un navigateur pour utiliser la page de chat intégrée.

- Prend en charge la sortie en streaming, les pièces jointes et une URL de vidéo facultative (passe automatiquement à l'analyse vidéo lorsqu'une URL est fournie)
- Le panneau de journaux peut être activé/désactivé ; lorsqu'il est activé, la requête utilise `/v1/chat/completions/log`
- Le changement de langue (ZH/EN) est disponible dans la barre supérieure

### Exemples de requêtes

```bash
# Obtenir la liste des modèles
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# Complétion de chat
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# Génération d'images (format de chaîne de ratio)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Un adorable chaton dans un jardin",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# Génération d'images (format de taille OpenAI)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Un magnifique paysage",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### Référence des paramètres de génération d'images

#### Paramètres de la requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|-------------|-------------|
| `model` | string | Non | Nom du modèle, par défaut : `qwen3.5-plus` |
| `prompt` | string | Oui | Texte de description de l'image |
| `n` | number | Non | Nombre d'images à générer, par défaut : 1, max : 10 |
| `size` | string | Non | Taille/ratio de l'image, par défaut : `1:1` |
| `response_format` | string | Non | Format de réponse : `url` (par défaut) ou `b64_json` |

#### Formats pris en charge par le paramètre size

**Format 1 : Chaîne de ratio (recommandé)**
- `1:1` - Carré
- `16:9` - Grand écran (paysage)
- `9:16` - Portrait (vertical)
- `4:3` - Ratio traditionnel (paysage)
- `3:4` - Ratio traditionnel (portrait)

**Format 2 : Format de taille compatible OpenAI**
- `1024x1024` - Mappé automatiquement vers le ratio le plus proche (1:1)
- `1920x1080` - Mappé automatiquement vers le ratio le plus proche (16:9)
- Toute autre combinaison largeur/hauteur sera automatiquement mappée vers un ratio pris en charge

#### Formats de réponse

**Format url (par défaut) :**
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

**Format b64_json :**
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

### Exemples avec le SDK OpenAI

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

## Modèles pris en charge

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- Et d'autres modèles pris en charge par Qwen Chat

## Structure du projet

```
qwen2api/
├── core.js              # Logique métier principale
├── index.js             # Point d'entrée Docker / local
├── api/
│   └── index.js         # Point d'entrée Vercel
├── netlify/
│   └── functions/
│       └── api.js       # Point d'entrée Netlify
├── worker.js            # Point d'entrée Cloudflare Workers
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## Développement local

```bash
# Installer les dépendances
npm install

# Démarrer le serveur de développement
npm run dev

# Le serveur s'exécute sur http://localhost:8765
```

## Avertissement

Ce projet est destiné uniquement à des fins d'apprentissage et de test. Ne l'utilisez pas dans des environnements de production ou commerciaux. Les utilisateurs sont seuls responsables des conséquences découlant de l'utilisation de ce projet, et l'auteur du projet décline toute responsabilité.

## Licence

MIT
