<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/vue-tailwind

[![npm version](https://img.shields.io/npm/v/@trapar-waves/vue-tailwind)](https://www.npmjs.com/package/@trapar-waves/vue-tailwind)
[![npm downloads](https://img.shields.io/npm/dm/@trapar-waves/vue-tailwind)](https://www.npmjs.com/package/@trapar-waves/vue-tailwind)
[![License](https://img.shields.io/github/license/Trapar-waves/vue-tailwind)](https://github.com/Trapar-waves/vue-tailwind/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Trapar-waves/vue-tailwind)](https://github.com/Trapar-waves/vue-tailwind/commits/main)
[![CI Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/vue-tailwind/release.yml?label=CI)](https://github.com/Trapar-waves/vue-tailwind/actions/workflows/release.yml)
[![Renovate](https://img.shields.io/badge/renovate-enabled-blue)](https://renovatebot.com/)

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> 最小構成の Vue 3 + Tailwind CSS 4 スターター（Rsbuild ベース）。

![Vue Tailwind](../assets/readme/hero.svg)

![Vue Tailwind プレビュー](../assets/readme/preview.jpeg)

## 🚀 ライブデモ

[trapar-waves.github.io/vue-tailwind](https://trapar-waves.github.io/vue-tailwind/)

![Features](../assets/readme/headers/features.svg)

- **Vue 3**: Vueの最新機能を活用してユーザーインターフェースを構築。
- **Tailwind CSS v4**: ユーティリティファーストのCSSフレームワークによる迅速なUI開発。
- **TypeScript**: 強力な型付けでコード品質と開発者体験を向上。
- **Rsbuild**: 現代的なWeb開発のための高速で効率的なビルドツール。
- **@vueuse/core**: 基本的なVueコンポジションユーティリティのコレクション。
- **Iconify 統合**: Tailwind CSSでIconifyアイコンを簡単に使用。
- **ESLint & Antfu 設定**: コードスタイルとベストプラクティスの強制。
- **PostCSS**: 最適なTailwind統合のための`@tailwindcss/postcss`を使用。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **フレームワーク**: [Vue 3](https://v3.vuejs.org/)
- **スタイリング**: [Tailwind CSS v4](https://tailwindcss.com/)
- **状態管理**: [VueUse](https://vueuse.org/)
- **ビルドツール**: [Rsbuild](https://rsbuild.dev/)
- **言語**: [TypeScript](https://www.typescriptlang.org/)
- **リンティング**: [ESLint](https://eslint.org/) と [Antfu's Config](https://github.com/antfu/eslint-config)
- **アイコン**: [Iconify](https://iconify.design/) と [Tailwind プラグイン](https://docs.iconify.design/)

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前提条件

- Node.js >= 24
- pnpm、npm、bun のいずれか

### インストール

```bash
pnpm create trapar-waves
```

その他のパッケージマネージャー：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

次に `vue-tailwind` テンプレートを選択し、`pnpm install` で依存関係をインストールして `pnpm dev` で起動します。

### GitHub Pages

`v*` に一致するバージョンタグをプッシュすると [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) が実行されます。`BASE_PATH=/<repository-name>/` でビルドし、SPA ルーティング用に `dist/index.html` を `dist/404.html` へ複製して GitHub Pages へデプロイします。リポジトリの **Settings → Pages** で **Source** を **GitHub Actions** に一度設定してください。

```bash
BASE_PATH=/vue-tailwind/ pnpm run build && pnpm preview
```

PowerShell:

```powershell
$env:BASE_PATH="/vue-tailwind/"; pnpm run build; pnpm preview
```

### 開発

```bash
pnpm dev
```

### ビルド

```bash
pnpm build
```

### プレビュー

```bash
pnpm preview
```

### リンティング

```bash
pnpm lint
```

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── src/                # ソースコード
│   ├── App.vue         # ルートコンポーネント
│   ├── index.css       # グローバルスタイル（Tailwind 読み込み）
│   └── index.ts        # エントリーポイント
├── assets/             # README 用アセット
├── rsbuild.config.ts   # Rsbuild 設定
├── tsconfig.json       # TypeScript 設定
├── eslint.config.js    # ESLint 設定
└── package.json        # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| React Tailwind | 最小構成の React + Tailwind ベースが欲しい |
| React Mantine Tailwind | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| React TanStack | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| React Ant Design Pro | エンタープライズ向け管理画面の骨組みが欲しい |
| React Three MapLibre | MapLibre 上で 3D マップを描きたい |
| React VisGL MapLibre | Deck.gl で大規模な地理空間可視化をしたい |
| Vue Tailwind | 最小構成の Vue 3 ベースが欲しい |
| CLI Template | バンドルと色付きログを備えた Node CLI が欲しい |
| LLM Template | テスト付きの型安全な AI アプリが欲しい |

![Contributing](../assets/readme/headers/contributing.svg)

貢献は歓迎です！以下の方法で参加できます：

1. リポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add some amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを開く

コードがプロジェクトのスタイルガイドに従い、すべてのテストに通過することを確認してください。

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/vue-tailwind
- **Issues：** https://github.com/Trapar-waves/vue-tailwind/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。
