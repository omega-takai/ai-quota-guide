# AI Quota Guide

Gemini（チャット／タスク／音声）と Anthropic（Claude）のトークン消費枠ルールとおすすめ使い分けガイドの静的サイトです。

## 構成

- `public/index.html` — ガイド本体
- `cloudflare.config.ts` — Cloudflare Workers (Static Assets) の設定

## デプロイ方法

Cloudflare CLI (`cf`) を使って静的アセットとしてデプロイします。

```bash
cf deploy ./public
```
