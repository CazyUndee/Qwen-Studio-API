# Qwen2API

[English](README.md) | [中文](README_ZH.md) | 日本語 | [한국어](README_KO.md) | [Español](README_ES.md) | [Français](README_FR.md) | [Deutsch](README_DE.md) | [Русский](README_RU.md) | [Português](README_PT.md)

Qwen Chat を OpenAI 互換 API に変換するプロキシサービスです。

## 特徴

- 🔄 OpenAI API 互換フォーマット
- 🚀 ストリーミングレスポンス対応 (SSE)
- 🔐 任意の API トークン認証
- 🌐 マルチプラットフォームデプロイ対応
- 🖼️ 画像生成対応
- 🎬📄 動画解析、画像・ドキュメント解析対応
- 💬 内蔵の Web チャット UI

## デプロイ

### Docker

```bash
# イメージをビルド
docker build -t qwen2api .

# コンテナを起動
docker run -d -p 8765:8765 -e API_TOKENS=your_token qwen2api
```

### Hugging Face Spaces (Docker)

1. Hugging Face で新しい **Docker** Space を作成します。
2. このリポジトリを Space にプッシュします。
3. 任意: Space の Variables/Secrets に `API_TOKENS` を設定します。
4. コンテナモードではアプリはポート `7860` で待ち受けます（`Dockerfile` で設定済み）。

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/smanx/qwen2api)

1. このリポジトリを Fork します
2. Vercel でプロジェクトをインポートします
3. 任意: 環境変数 `API_TOKENS` を設定します

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/smanx/qwen2api)

1. このリポジトリを Fork します
2. Netlify でプロジェクトをインポートします
3. 任意: 環境変数 `API_TOKENS` を設定します

### Cloudflare Workers

```bash
# wrangler をインストール
npm install -g wrangler

# ログイン
wrangler login

# デプロイ
wrangler deploy
```

Cloudflare Dashboard で環境変数 `API_TOKENS` を設定してください。

## 公開サービス

テスト用に 2 つの公開サービスを利用できます：

| サービス URL | プラットフォーム |
|-------------|------------------|
| `https://qwen2api-n.smanx.xx.kg` | Netlify |
| ~~`https://qwen2api-v.smanx.xx.kg`~~ | ~~Vercel~~ （使用上限超過のため停止） |

- API トークン不要（キーは空のままで OK）
- より安定した利用のためセルフデプロイを推奨します

## 注意事項

- ✅ `/v1/chat/completions` エンドポイントは添付ファイルとマルチモーダルメッセージ（画像/ファイル/音声入力）に対応しています。
- ✅ チャットリクエスト内での画像理解とドキュメント解析のワークフローに対応しています。
- ⚠️ 添付ファイルは Qwen Web と同じワークフローで Qwen OSS にアップロードされるため、大きなファイルを送るとリクエストの遅延が増加します。
- ❌ **ツール呼び出しは非対応** - 本プロジェクトは OpenAI 形式のツール/関数呼び出し機能を実装していません。

### 制限事項（動画 URL / 大きなファイル）

- 動画 URL の解析および大きなファイルの解析は、**サーバーレス関数のデプロイでは非対応**です（例: Vercel / Netlify Functions / Cloudflare Workers）。
  これらの環境は通常、実行時間、リクエストボディサイズ、ファイルシステム/プロセスアクセスに厳しい制限があります。
- 動画 URL 解析にはホストマシンに `yt-dlp` のインストールが必要です。
  この機能が必要な場合は Docker / ローカルの Express デプロイを使用してください。

### 添付ファイルの互換性（OpenAI 形式）

`messages[].content` 配列では以下のメッセージコンテンツパート形式を使用できます：

- `{"type":"text","text":"..."}` / `{"type":"input_text","input_text":"..."}`
- `{"type":"image_url","image_url":{"url":"https://..."}}`
- `{"type":"input_image","image_url":"https://..."}`
- `{"type":"file","file_data":"data:...base64,...","filename":"a.pdf"}`
- `{"type":"input_file","file_data":"<base64>","filename":"a.txt"}`
- `{"type":"audio","file_data":"https://..."}` / `{"type":"input_audio", ...}`

互換性のため、メッセージレベルの `files` / `attachments` 配列も受け付けます。

## 環境変数

| 変数名 | 説明 | 必須 |
|--------|------|------|
| `API_TOKENS` | API キー。複数指定する場合はカンマ区切り | いいえ |
| `CHAT_DETAIL_LOG` | 詳細なチャット/アップロードログを有効化（`true/1/on/yes` で有効、既定は無効） | いいえ |
| `JSON_BODY_LIMIT` | Express の JSON ボディサイズ上限（既定 `20mb`、ローカル/Docker の Express ランタイムのみ） | いいえ |

> **注意:** すべてのモデルでウェブ検索が既定で有効になりました。`ENABLE_SEARCH` 変数は非推奨です。
>
> **セキュリティに関する注意（API_TOKENS）:** `API_TOKENS` を設定しない場合、すべてのエンドポイント（`/v1/models`、`/v1/chat/completions` など）に認証なしでアクセスできてしまいます。公開デプロイでは少なくとも 1 つのトークンを設定し、`Authorization: Bearer <token>` でアクセスすることを強く推奨します。

## 使い方

### API エンドポイント

| エンドポイント | メソッド | 説明 |
|----------------|----------|------|
| `/v1/models` | GET | モデル一覧の取得 |
| `/v1/chat/completions` | POST | チャット補完 |
| `/v1/images/generations` | POST | 画像生成 |
| `/chat` | GET | 内蔵の Web チャット UI |
| `/` | GET | ヘルスチェック |

### Web チャット UI

ブラウザで `https://your-domain/chat` を開くと内蔵チャットページを利用できます。

- ストリーミング出力、添付ファイル、任意の動画 URL に対応（URL を入力すると自動的に動画解析に切り替わります）
- ログパネルの表示/非表示を切り替え可能。有効時はリクエストが `/v1/chat/completions/log` を使用します
- トップバーで言語（ZH/EN）の切り替えが可能です

### リクエスト例

```bash
# モデル一覧の取得
curl https://your-domain/v1/models \
  -H "Authorization: Bearer your_token"

# チャット補完
curl https://your-domain/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'

# 画像生成（比率文字列形式）
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "庭にいるかわいい子猫",
    "n": 1,
    "size": "1:1",
    "response_format": "url"
  }'

# 画像生成（OpenAI サイズ形式）
curl https://your-domain/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your_token" \
  -d '{
    "model": "qwen3.5-plus",
    "prompt": "美しい風景",
    "n": 1,
    "size": "1024x1024",
    "response_format": "b64_json"
  }'
```

### 画像生成パラメータ一覧

#### リクエストパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `model` | string | いいえ | モデル名。既定: `qwen3.5-plus` |
| `prompt` | string | はい | 画像の説明テキスト |
| `n` | number | いいえ | 生成する画像数。既定: 1、最大: 10 |
| `size` | string | いいえ | 画像サイズ/比率。既定: `1:1` |
| `response_format` | string | いいえ | レスポンス形式: `url`（既定）または `b64_json` |

#### size パラメータで対応する形式

**形式 1: 比率文字列（推奨）**
- `1:1` - 正方形
- `16:9` - ワイド（横向き）
- `9:16` - 縦長（縦向き）
- `4:3` - 従来比率（横向き）
- `3:4` - 従来比率（縦向き）

**形式 2: OpenAI 互換のサイズ形式**
- `1024x1024` - 最も近い比率（1:1）に自動マッピング
- `1920x1080` - 最も近い比率（16:9）に自動マッピング
- その他の幅/高さの組み合わせも対応する比率に自動マッピングされます

#### レスポンス形式

**url 形式（既定）:**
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

**b64_json 形式:**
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

### OpenAI SDK の例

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

## 対応モデル

- `qwen3.5-plus`
- `qwen3.5-flash`
- `qwen3.5-turbo`
- その他 Qwen Chat が対応するモデル

## プロジェクト構成

```
qwen2api/
├── core.js              # コアのビジネスロジック
├── index.js             # Docker / ローカルのエントリポイント
├── api/
│   └── index.js         # Vercel のエントリポイント
├── netlify/
│   └── functions/
│       └── api.js       # Netlify のエントリポイント
├── worker.js            # Cloudflare Workers のエントリポイント
├── Dockerfile
├── vercel.json
├── netlify.toml
└── wrangler.toml
```

## ローカル開発

```bash
# 依存関係をインストール
npm install

# 開発サーバーを起動
npm run dev

# サーバーは http://localhost:8765 で動作します
```

## 免責事項

本プロジェクトは学習およびテストのみを目的としています。本番環境や商用環境では使用しないでください。本プロジェクトの利用によって生じたいかなる結果についても、利用者が単独で責任を負い、プロジェクト作者は一切の責任を負いません。

## ライセンス

MIT
