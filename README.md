# 世界一人旅図鑑

世界中の一人旅・バックパッカー向け情報を、都市ごとに比較しやすく整理した Next.js アプリです。

本番公開 URL:
- https://sekai-hitoritabi-zukan.vercel.app

## 技術構成

- Next.js App Router
- TypeScript
- Tailwind CSS v4
- shadcn/ui
- ダミーデータベース層
- Google Maps / Search Console / GA4 / AdSense / Supabase 拡張前提

## ローカル起動

```bash
pnpm install
pnpm dev
```

本番ビルド確認:

```bash
pnpm build
pnpm start
```

## 環境変数

`.env.example` をもとに設定します。

- `NEXT_PUBLIC_SITE_URL`
- `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION`
- `NEXT_PUBLIC_GA_ID`
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

## 主要ページ

- `/` トップページ
- `/cities` 都市一覧
- `/cities/[slug]` 都市詳細
- `/ranking` ランキング
- `/ai-travel` AI旅相談
- `/articles` 記事一覧
- `/articles/[slug]` 記事詳細

## データ構造

- `lib/data.ts`
  初期ダミーデータ本体
- `lib/content-source.ts`
  将来 Google Sheets API / CSV / Supabase に差し替えるための入口
- `lib/supabase.ts`
  Supabase 接続設定の受け皿

## 今後の拡張ポイント

- Supabase Auth による Google ログイン
- ユーザー投稿レビュー
- 旅ログ
- お気に入り都市
- 写真投稿
- Google Sheets からの都市データ同期
- GA4 / AdSense の本番設定

## SEO 実装

- `app/sitemap.ts`
- `app/robots.ts`
- `app/layout.tsx` の metadata
- JSON-LD 構造化データ
