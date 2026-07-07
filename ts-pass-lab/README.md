# TS PASS LAB

TypeScript基礎からWebフルスタック開発まで学ぶ学習サイトです。

このディレクトリ（`ts-pass-lab/`）が編集対象の正本です。

プロジェクト全体の修正方針とデプロイ方法は
[`PROJECT_GUIDE.md`](../PROJECT_GUIDE.md) を参照してください。

## 必要環境

- Node.js 20.9 以降（`package.json` の `engines` を参照）

## ローカル起動

```bash
npm install
cp .env.example .env.local   # Gemini APIキーを使う場合のみ。未設定でもデモ応答で動作します
npm run dev
```

`.env.local` に `GEMINI_API_KEY` を設定しなくても、AIチューターなどの機能はデモ応答で動作します。
実際のAI応答を試したい場合は [Google AI Studio](https://aistudio.google.com/apikey) でキーを発行し、
アプリ内の「設定」画面からブラウザに保存するか、`.env.local` に設定してください。

## 検証

```bash
npm run typecheck
npm run lint
npm run build
```

## 本番デプロイ

```bash
npx vercel --prod --yes
```

本番URL: https://ts-pass-lab.vercel.app
