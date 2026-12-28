---
name: setup-repository
description: 個人開発リポジトリのセットアップ
disable-model-invocation: true
---

## 環境定義・タスク定義

- mise

## UI/UX

- shadcn/ui が第一選択肢
- エージェント向けに @ui-sdk (vercel-labs/ui) を補完的に使う
- Storybook
- impeccable

## セキュリティ

- secretlint
- lefthook
- renovate

## CI/CD

- GitHub Actions
- arbitre (actionlint, zizmor, act)

## ドキュメント

- 必ず作成する:
  - docs/PRODUCT.md - プロダクト原則
  - docs/DESIGN.md - デザイン原則
  - docs/SECURITY.md - 脅威モデル (THREAT.md でも可)
- ユーザーガイドを作る場合は Diátaxis のドキュメント分類に従うこと

## デプロイ先の選択肢

- VPS + docker compose でセルフホスト
- Cloudflare Workers
