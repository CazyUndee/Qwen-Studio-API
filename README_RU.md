# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md) | [Français](README_FR.md) | [Deutsch](README_DE.md) | Русский | [Português](README_PT.md)

Прокси-сервис, преобразующий Qwen Chat в API, совместимый с OpenAI.

## Возможности

- 🔄 Формат, совместимый с API OpenAI
- 🚀 Поддержка потоковых ответов (SSE)
- 🔐 Необязательная аутентификация по API-токену
- 🌐 Поддержка развёртывания на разных платформах
- 🖼️ Поддержка генерации изображений
- 🎬📄 Поддержка анализа видео, изображений и документов
- 💬 Встроенный веб-интерфейс чата

## Развёртывание

### Docker

```bash
# Собрать образ
docker build -t qwen2api .

# Запустить контейнер
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Создайте новый **Docker**-Space на Hugging Face.
2. Отправьте (push) этот репозиторий в Space.
3. Необязательно: задайте `API_TOKENS` в Variables/Secrets вашего Space.
4. В режиме контейнера приложение слушает порт `7860` (уже настроено в `Dockerfile`).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. Сделайте форк этого репозитория
2. Импортируйте проект в Vercel
3. Необязательно: задайте переменную окружения `API_TOKENS`

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. Сделайте форк этого репозитория
2. Импортируйте проект в Netlify
3. Необязательно: задайте переменную окружения `API_TOKENS`

### Cloudflare Workers

```bash
# Установить wrangler
npm install -g wrangler

# Войти
wrangler login

# Развернуть
wrangler deploy
```

Задайте переменную окружения `API_TOKENS` в Cloudflare Dashboard.

## Публичные сервисы

Для тестирования доступны два публичных сервиса:

| URL сервиса | Платформа |
|-------------|-----------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (Превышен лимит использования, сервис остановлен) |

- API-токен не требуется (оставьте ключ пустым)
- Для более стабильной работы рекомендуется самостоятельное развёртывание

## Важные замечания

- ✅ Эндпоинт `/v1/chat/completions` теперь поддерживает вложения и мультимодальные части сообщений, включая ввод изображений/файлов/аудио.
- ✅ Поддерживает сценарии распознавания изображений и разбора документов в запросах чата.
- ⚠️ Вложения загружаются в Qwen OSS через тот же механизм, что использует Qwen Web, поэтому при отправке больших файлов задержка запроса возрастает.
- ❌ **Вызов инструментов не поддерживается** - Проект не реализует возможности вызова инструментов/функций в стиле OpenAI.

### Ограничения (URL видео / большие файлы)

- Анализ по URL видео и анализ больших файлов **не поддерживаются в развёртываниях serverless-функций** (например, Vercel / Netlify Functions / Cloudflare Workers).
  В таких средах обычно действуют строгие ограничения на время выполнения, размер тела запроса и доступ к файловой системе/процессам.
- Для анализа по URL видео требуется, чтобы на хост-машине был установлен `yt-dlp`.
  Если вам нужна эта функция, используйте развёртывание через Docker/локальный Express.

### Совместимость вложений (стиль OpenAI)

В массивах `messages[].content` можно использовать следующие форматы частей содержимого сообщения:

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

Для совместимости прокси также принимает массивы `files` / `attachments` на уровне сообщения.

## Переменные окружения

| Переменная | Описание | Обязательна |
|------------|----------|-------------|
| `API_TOKENS` | API-ключи, несколько разделяются запятыми | Нет |
| `CHAT_DETAIL_LOG` | Включает подробное логирование чата/загрузок (`true/1/on/yes` для включения, по умолчанию выключено) | Нет |
| `JSON_BODY_LIMIT` | Лимит размера JSON-тела в Express (по умолчанию `20mb`, только для локальной/Docker-среды Express) | Нет |

> **Примечание:** Веб-поиск теперь включён по умолчанию для всех моделей. Переменная `ENABLE_SEARCH` объявлена устаревшей.
>
> **Замечание по безопасности (API_TOKENS):** Если `API_TOKENS` не задан, сервис разрешит доступ ко всем эндпоинтам (`/v1/models`, `/v1/chat/completions` и т. д.) без аутентификации. При публичном развёртывании настоятельно рекомендуется задать хотя бы один токен и обращаться через `Authorization: Bearer <token>`.

## Использование

### Эндпоинты API

| Эндпоинт | Метод | Описание |
|----------|-------|----------|
| `/v1/models` | GET | Получить список моделей |
| `/v1/chat/completions` | POST | Завершение чата |
| `/v1/images/generations` | POST | Генерация изображений |
| `/chat` | GET | Встроенный веб-интерфейс чата |
| `/` | GET | Проверка работоспособности |

### Веб-интерфейс чата

Откройте `https://your-domain/chat` в браузере, чтобы использовать встроенную страницу чата.

- Поддерживает потоковый вывод, вложения и необязательный URL видео (при указании URL автоматически переключается на анализ видео)
- Панель логов можно включать/выключать; при включении запрос использует `/v1/chat/completions/log`
- Переключение языка (ZH/EN) доступно в верхней панели

### Примеры запросов

```bash
# Получить список моделей
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# Завершение чата
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# Генерация изображений (формат строки соотношения сторон)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Милый котёнок в саду",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# Генерация изображений (формат размера OpenAI)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Прекрасный пейзаж",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### Справочник параметров генерации изображений

#### Параметры запроса

| Параметр | Тип | Обязателен | Описание |
|----------|-----|------------|----------|
| `model` | string | Нет | Имя модели, по умолчанию: `qwen3.5-plus` |
| `prompt` | string | Да | Текстовое описание изображения |
| `n` | number | Нет | Количество изображений, по умолчанию: 1, макс.: 10 |
| `size` | string | Нет | Размер/соотношение сторон изображения, по умолчанию: `1:1` |
| `response_format` | string | Нет | Формат ответа: `url` (по умолчанию) или `b64_json` |

#### Форматы, поддерживаемые параметром size

**Формат 1: Строка соотношения сторон (рекомендуется)**
- `1:1` - Квадрат
- `16:9` - Широкоэкранный (альбомный)
- `9:16` - Портретный (вертикальный)
- `4:3` - Традиционное соотношение (альбомное)
- `3:4` - Традиционное соотношение (портретное)

**Формат 2: Формат размера, совместимый с OpenAI**
- `1024x1024` - Автоматически сопоставляется с ближайшим соотношением (1:1)
- `1920x1080` - Автоматически сопоставляется с ближайшим соотношением (16:9)
- Любая другая комбинация ширины/высоты автоматически сопоставляется с поддерживаемым соотношением

#### Форматы ответа

**Формат url (по умолчанию):**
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

**Формат b64_json:**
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

### Примеры с OpenAI SDK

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

## Поддерживаемые модели

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- И другие модели, поддерживаемые Qwen Chat

## Структура проекта

```
qwen2api/
├── core.js              # Основная бизнес-логика
├── index.js             # Точка входа Docker / локально
├── api/
│   └── index.js         # Точка входа Vercel
├── netlify/
│   └── functions/
│       └── api.js       # Точка входа Netlify
├── worker.js            # Точка входа Cloudflare Workers
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## Локальная разработка

```bash
# Установить зависимости
npm install

# Запустить сервер разработки
npm run dev

# Сервер работает по адресу http://localhost:8765
```

## Отказ от ответственности

Этот проект предназначен только для обучения и тестирования. Не используйте его в производственных или коммерческих средах. Пользователи несут единоличную ответственность за любые последствия, возникающие в результате использования этого проекта, а автор проекта не несёт никакой ответственности.

## Лицензия

MIT
