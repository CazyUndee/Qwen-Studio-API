# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md) | [Français](README_FR.md) | [Deutsch](README_DE.md) | [Русский](README_RU.md) | Português

Um serviço de proxy que converte o Qwen Chat em uma API compatível com a OpenAI.

## Funcionalidades

- 🔄 Formato compatível com a API da OpenAI
- 🚀 Suporte a respostas em streaming (SSE)
- 🔐 Autenticação opcional por token de API
- 🌐 Suporte a implantação multiplataforma
- 🖼️ Suporte à geração de imagens
- 🎬📄 Suporte à análise de vídeo, imagens e documentos
- 💬 Interface de chat web integrada

## Implantação

### Docker

```bash
# Construir a imagem
docker build -t qwen2api .

# Executar o contêiner
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Crie um novo Space do tipo **Docker** no Hugging Face.
2. Envie (push) este repositório para o Space.
3. Opcional: defina `API_TOKENS` nas Variables/Secrets do Space.
4. No modo contêiner, o app escuta na porta `7860` (já configurado no `Dockerfile`).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. Faça um fork deste repositório
2. Importe o projeto no Vercel
3. Opcional: defina a variável de ambiente `API_TOKENS`

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. Faça um fork deste repositório
2. Importe o projeto no Netlify
3. Opcional: defina a variável de ambiente `API_TOKENS`

### Cloudflare Workers

```bash
# Instalar o wrangler
npm install -g wrangler

# Fazer login
wrangler login

# Implantar
wrangler deploy
```

Defina a variável de ambiente `API_TOKENS` no Dashboard do Cloudflare.

## Serviços públicos

Dois serviços públicos estão disponíveis para testes:

| URL do serviço | Plataforma |
|----------------|------------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (Limite de uso excedido, serviço interrompido) |

- Não requer token de API (deixe a chave vazia)
- Recomenda-se a auto-implantação para um serviço mais estável

## Observações importantes

- ✅ O endpoint `/v1/chat/completions` agora suporta anexos e partes de mensagem multimodais, incluindo entradas de imagem/arquivo/áudio.
- ✅ Suporta fluxos de compreensão de imagens e análise de documentos nas requisições de chat.
- ⚠️ Os anexos são enviados para o Qwen OSS pelo mesmo fluxo usado pelo Qwen Web, portanto a latência da requisição aumenta ao enviar arquivos grandes.
- ❌ **A chamada de ferramentas não é suportada** - O projeto não implementa recursos de chamada de ferramentas/funções no estilo OpenAI.

### Limitações (URL de vídeo / arquivos grandes)

- A análise de URL de vídeo e de arquivos grandes **não é suportada em implantações de funções serverless** (por exemplo, Vercel / Netlify Functions / Cloudflare Workers).
  Esses ambientes normalmente têm limites rígidos de tempo de execução, tamanho do corpo da requisição e acesso ao sistema de arquivos/processos.
- A análise de URL de vídeo exige que o `yt-dlp` esteja instalado na máquina host.
  Use a implantação com Docker/Express local se precisar deste recurso.

### Compatibilidade de anexos (estilo OpenAI)

Você pode usar estes formatos de partes de conteúdo de mensagem nos arrays `messages[].content`:

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

Por compatibilidade, o proxy também aceita os arrays `files` / `attachments` no nível da mensagem.

## Variáveis de ambiente

| Variável | Descrição | Obrigatória |
|----------|-----------|-------------|
| `API_TOKENS` | Chaves de API, várias separadas por vírgulas | Não |
| `CHAT_DETAIL_LOG` | Habilita logs detalhados de chat/upload (`true/1/on/yes` para ativar, desativado por padrão) | Não |
| `JSON_BODY_LIMIT` | Limite de tamanho do corpo JSON do Express (padrão `20mb`, apenas para o runtime Express local/Docker) | Não |

> **Nota:** A busca na web agora está habilitada por padrão para todos os modelos. A variável `ENABLE_SEARCH` foi descontinuada.
>
> **Nota de segurança (API_TOKENS):** Se `API_TOKENS` não for configurada, o serviço permitirá acesso sem autenticação a todos os endpoints (`/v1/models`, `/v1/chat/completions`, etc.). Em implantações públicas, é altamente recomendável definir pelo menos um token e acessar via `Authorization: Bearer <token>`.

## Uso

### Endpoints da API

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/v1/models` | GET | Obter a lista de modelos |
| `/v1/chat/completions` | POST | Conclusão de chat |
| `/v1/images/generations` | POST | Geração de imagens |
| `/chat` | GET | Interface de chat web integrada |
| `/` | GET | Verificação de saúde |

### Interface de chat web

Abra `https://your-domain/chat` em um navegador para usar a página de chat integrada.

- Suporta saída em streaming, anexos e uma URL de vídeo opcional (alterna automaticamente para a análise de vídeo quando uma URL é fornecida)
- O painel de logs pode ser ativado/desativado; quando ativado, a requisição usa `/v1/chat/completions/log`
- A alternância de idioma (ZH/EN) está disponível na barra superior

### Exemplos de requisição

```bash
# Obter a lista de modelos
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# Conclusão de chat
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# Geração de imagens (formato de string de proporção)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Um gatinho fofo em um jardim",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# Geração de imagens (formato de tamanho da OpenAI)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "Uma bela paisagem",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### Referência de parâmetros de geração de imagens

#### Parâmetros da requisição

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `model` | string | Não | Nome do modelo, padrão: `qwen3.5-plus` |
| `prompt` | string | Sim | Texto de descrição da imagem |
| `n` | number | Não | Número de imagens a gerar, padrão: 1, máx.: 10 |
| `size` | string | Não | Tamanho/proporção da imagem, padrão: `1:1` |
| `response_format` | string | Não | Formato da resposta: `url` (padrão) ou `b64_json` |

#### Formatos suportados pelo parâmetro size

**Formato 1: String de proporção (recomendado)**
- `1:1` - Quadrado
- `16:9` - Widescreen (paisagem)
- `9:16` - Retrato (vertical)
- `4:3` - Proporção tradicional (paisagem)
- `3:4` - Proporção tradicional (retrato)

**Formato 2: Formato de tamanho compatível com a OpenAI**
- `1024x1024` - Mapeado automaticamente para a proporção mais próxima (1:1)
- `1920x1080` - Mapeado automaticamente para a proporção mais próxima (16:9)
- Qualquer outra combinação de largura/altura será mapeada automaticamente para uma proporção suportada

#### Formatos de resposta

**Formato url (padrão):**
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

### Exemplos com o SDK da OpenAI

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

## Modelos suportados

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- E outros modelos suportados pelo Qwen Chat

## Estrutura do projeto

```
qwen2api/
├── core.js              # Lógica de negócio principal
├── index.js             # Ponto de entrada Docker / local
├── api/
│   └── index.js         # Ponto de entrada do Vercel
├── netlify/
│   └── functions/
│       └── api.js       # Ponto de entrada do Netlify
├── worker.js            # Ponto de entrada do Cloudflare Workers
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## Desenvolvimento local

```bash
# Instalar dependências
npm install

# Iniciar o servidor de desenvolvimento
npm run dev

# O servidor é executado em http://localhost:8765
```

## Isenção de responsabilidade

Este projeto destina-se apenas a fins de aprendizado e teste. Não o utilize em ambientes de produção ou comerciais. Os usuários são os únicos responsáveis por quaisquer consequências decorrentes do uso deste projeto, e o autor do projeto não assume qualquer responsabilidade.

## Licença

MIT
