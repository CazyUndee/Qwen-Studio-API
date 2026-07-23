# Qwen2API

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JA.md) | 한국어 | [Español](README_ES.md) | [Français](README_FR.md) | [Deutsch](README_DE.md) | [Русский](README_RU.md) | [Português](README_PT.md)

Qwen Chat을 OpenAI 호환 API로 변환하는 프록시 서비스입니다.

## 기능

- 🔄 OpenAI API 호환 형식
- 🚀 스트리밍 응답 지원 (SSE)
- 🔐 선택적 API 토큰 인증
- 🌐 멀티 플랫폼 배포 지원
- 🖼️ 이미지 생성 지원
- 🎬📄 동영상 분석, 이미지 및 문서 파싱 지원
- 💬 내장 웹 채팅 인터페이스

## 배포

### Docker

```bash
# 이미지 빌드
docker build -t qwen2api .

# 컨테이너 실행
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Hugging Face에서 새 **Docker** Space를 생성합니다.
2. 이 저장소를 Space에 푸시합니다.
3. 선택 사항: Space의 Variables/Secrets에 `API_TOKENS`를 설정합니다.
4. 컨테이너 모드에서 앱은 `7860` 포트에서 수신합니다(`Dockerfile`에 이미 구성됨).

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. 이 저장소를 Fork 합니다
2. Vercel에서 프로젝트를 가져옵니다
3. 선택 사항: 환경 변수 `API_TOKENS`를 설정합니다

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. 이 저장소를 Fork 합니다
2. Netlify에서 프로젝트를 가져옵니다
3. 선택 사항: 환경 변수 `API_TOKENS`를 설정합니다

### Cloudflare Workers

```bash
# wrangler 설치
npm install -g wrangler

# 로그인
wrangler login

# 배포
wrangler deploy
```

Cloudflare Dashboard에서 환경 변수 `API_TOKENS`를 설정하세요.

## 공개 서비스

테스트용으로 두 개의 공개 서비스를 사용할 수 있습니다:

| 서비스 URL | 플랫폼 |
|-----------|--------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ (사용량 초과로 서비스 중단) |

- API 토큰 불필요 (키를 비워 두세요)
- 더 안정적인 서비스를 위해 자체 배포를 권장합니다

## 중요 사항

- ✅ `/v1/chat/completions` 엔드포인트는 첨부 파일 및 멀티모달 메시지 파트(이미지/파일/오디오 입력)를 지원합니다.
- ✅ 채팅 요청에서 이미지 이해 및 문서 파싱 워크플로우를 지원합니다.
- ⚠️ 첨부 파일은 Qwen Web과 동일한 워크플로우로 Qwen OSS에 업로드되므로, 큰 파일을 보낼 때 요청 지연이 증가합니다.
- ❌ **도구 호출은 지원되지 않음** - 본 프로젝트는 OpenAI 스타일의 도구/함수 호출 기능을 구현하지 않습니다.

### 제한 사항 (동영상 URL / 대용량 파일)

- 동영상 URL 분석 및 대용량 파일 분석은 **서버리스 함수 배포에서는 지원되지 않습니다**(예: Vercel / Netlify Functions / Cloudflare Workers).
  이러한 환경은 일반적으로 런타임, 요청 본문 크기, 파일 시스템/프로세스 접근에 엄격한 제한이 있습니다.
- 동영상 URL 분석에는 호스트 머신에 `yt-dlp`가 설치되어 있어야 합니다.
  이 기능이 필요하면 Docker / 로컬 Express 배포를 사용하세요.

### 첨부 파일 호환성 (OpenAI 스타일)

`messages[].content` 배열에서 다음 메시지 콘텐츠 파트 형식을 사용할 수 있습니다:

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

호환성을 위해 메시지 레벨의 `files` / `attachments` 배열도 허용합니다.

## 환경 변수

| 변수 | 설명 | 필수 |
|------|------|------|
| `API_TOKENS` | API 키, 여러 개는 쉼표로 구분 | 아니오 |
| `CHAT_DETAIL_LOG` | 상세 채팅/업로드 로그 활성화(`true/1/on/yes`로 활성화, 기본값 비활성화) | 아니오 |
| `JSON_BODY_LIMIT` | Express JSON 본문 크기 제한(기본값 `20mb`, 로컬/Docker Express 런타임에서만 적용) | 아니오 |

> **참고:** 이제 모든 모델에서 웹 검색이 기본으로 활성화됩니다. `ENABLE_SEARCH` 변수는 더 이상 사용되지 않습니다.
>
> **보안 참고 (API_TOKENS):** `API_TOKENS`를 설정하지 않으면 모든 엔드포인트(`/v1/models`, `/v1/chat/completions` 등)에 인증 없이 접근할 수 있습니다. 공개 배포 시 최소 하나의 토큰을 설정하고 `Authorization: Bearer <token>`으로 접근하는 것을 강력히 권장합니다.

## 사용법

### API 엔드포인트

| 엔드포인트 | 메서드 | 설명 |
|-----------|--------|------|
| `/v1/models` | GET | 모델 목록 가져오기 |
| `/v1/chat/completions` | POST | 채팅 완성 |
| `/v1/images/generations` | POST | 이미지 생성 |
| `/chat` | GET | 내장 웹 채팅 UI |
| `/` | GET | 헬스 체크 |

### 웹 채팅 UI

브라우저에서 `https://your-domain/chat`을 열면 내장 채팅 페이지를 사용할 수 있습니다.

- 스트리밍 출력, 첨부 파일, 선택적 동영상 URL 지원(URL을 입력하면 자동으로 동영상 분석으로 전환)
- 로그 패널을 켜고 끌 수 있으며, 켜면 요청이 `/v1/chat/completions/log`를 사용합니다
- 상단 바에서 언어(ZH/EN) 전환이 가능합니다

### 요청 예시

```bash
# 모델 목록 가져오기
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# 채팅 완성
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# 이미지 생성 (비율 문자열 형식)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "정원에 있는 귀여운 새끼 고양이",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# 이미지 생성 (OpenAI 크기 형식)
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "아름다운 풍경",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### 이미지 생성 파라미터 참조

#### 요청 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `model` | string | 아니오 | 모델 이름, 기본값: `qwen3.5-plus` |
| `prompt` | string | 예 | 이미지 설명 텍스트 |
| `n` | number | 아니오 | 생성할 이미지 수, 기본값: 1, 최대: 10 |
| `size` | string | 아니오 | 이미지 크기/비율, 기본값: `1:1` |
| `response_format` | string | 아니오 | 응답 형식: `url`(기본값) 또는 `b64_json` |

#### size 파라미터가 지원하는 형식

**형식 1: 비율 문자열 (권장)**
- `1:1` - 정사각형
- `16:9` - 와이드스크린(가로)
- `9:16` - 세로형(세로)
- `4:3` - 전통 비율(가로)
- `3:4` - 전통 비율(세로)

**형식 2: OpenAI 호환 크기 형식**
- `1024x1024` - 가장 가까운 비율(1:1)로 자동 매핑
- `1920x1080` - 가장 가까운 비율(16:9)로 자동 매핑
- 그 외 너비/높이 조합도 지원되는 비율로 자동 매핑됩니다

#### 응답 형식

**url 형식 (기본값):**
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

**b64_json 형식:**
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

### OpenAI SDK 예시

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

## 지원 모델

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- 그 외 Qwen Chat이 지원하는 모델

## 프로젝트 구조

```
qwen2api/
├── core.js              # 핵심 비즈니스 로직
├── index.js             # Docker / 로컬 진입점
├── api/
│   └── index.js         # Vercel 진입점
├── netlify/
│   └── functions/
│       └── api.js       # Netlify 진입점
├── worker.js            # Cloudflare Workers 진입점
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## 로컬 개발

```bash
# 의존성 설치
npm install

# 개발 서버 시작
npm run dev

# 서버는 http://localhost:8765 에서 실행됩니다
```

## 면책 조항

본 프로젝트는 학습 및 테스트 목적으로만 제공됩니다. 프로덕션 또는 상업적 환경에서 사용하지 마세요. 본 프로젝트 사용으로 발생하는 모든 결과는 사용자 본인이 전적으로 책임지며, 프로젝트 작성자는 어떠한 책임도 지지 않습니다.

## 라이선스

MIT
