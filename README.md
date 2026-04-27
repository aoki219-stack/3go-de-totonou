# 3語で整える

ふと選んだ3語から、今日の気づきと「感謝・改善・目標」の3行日記を作る小さなWebアプリです。

## ファイル構成

```text
3go-de-totonou/
├─ index.html
├─ api/
│  └─ generate.js
├─ package.json
├─ .env.local.example
└─ .gitignore
```

## 使い方

### 1. OpenAI APIキーを用意する

OpenAIのAPIキーを用意します。

### 2. ローカルで動かす場合

`.env.local.example` をコピーして `.env.local` を作ります。

```bash
cp .env.local.example .env.local
```

`.env.local` の中にAPIキーを入れます。

```bash
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4.1-mini
```

Vercel CLIを使う場合：

```bash
npm i -g vercel
vercel dev
```

ブラウザで表示されたローカルURLを開きます。

### 3. Vercelに公開する場合

1. このフォルダをGitHubにアップロードします。
2. VercelでNew Projectを作り、GitHubリポジトリを選びます。
3. Project Settings > Environment Variables に以下を追加します。

```text
OPENAI_API_KEY = あなたのOpenAI APIキー
OPENAI_MODEL = gpt-4.1-mini
```

4. Deployします。

## 大事な注意

APIキーは `index.html` に直接書かないでください。  
必ず Vercel の Environment Variables か `.env.local` に入れてください。

## アプリ内の出力

AIは次の項目をJSONで返します。

```json
{
  "theme": "",
  "insight": "",
  "thanks": "",
  "improve": "",
  "goal": "",
  "phrase": ""
}
```

## 今後追加しやすい機能

- 1日1回の記録
- カレンダー表示
- note投稿用の本文生成
- SNSカードのデザイン切り替え
- ログイン機能
- Supabaseなどへの保存
