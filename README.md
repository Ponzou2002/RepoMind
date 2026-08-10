<<<<<<< HEAD
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
=======
# RepoMind

RepoMindは、AI前提で肥大化しやすいリポジトリを、人間が把握・設計しやすくするための可視化ツールです。

## 背景

AIとの会話やAIによる実装では、多数のファイルや情報が短時間で生成されます。一方で、人間側が「どこに何があるか」「各ファイルやフォルダが何のために存在するか」「どの情報同士が関係しているか」を把握しづらくなります。

RepoMindでは、リポジトリをネットワーク構成図のように捉え、物理構成と論理構成を分けて可視化することを目指します。

## 主な機能構想

### Human View

人間がリポジトリ全体を把握・設計するためのビューです。

- ファイル・フォルダと親子関係を物理構成として表示する
- 各アイテムに概要などのメタデータを付与する
- 物理構成とは別に論理構成を作成する
- 任意のファイル・フォルダ群を論理的なAreaとしてまとめ、名前や説明を付ける
- 将来的にはMarkdownリンクやコード上の依存関係なども可視化する

### Markdown Editor

Human Viewから離れずにMarkdownを閲覧・編集するための機能です。

Markdownエディターそのものを主目的とはせず、構造を確認しながら必要な文書を修正できることを目的とします。

### AI View

AIにどのファイルを、どの順序・条件で読ませるかを設計・可視化するためのビューです。

ツール自身は可能な限りAIによる意味推論へ依存せず、明示的に定義された情報を基にAIへ渡すコンテキストを管理します。

## 初期スコープ

まずはMarkdown中心のGitHubリポジトリを対象にします。

最初の実装では、GitHub上のリポジトリからファイル・フォルダ名とその親子関係を取得し、GUI上にMindmap / 構成図のように表示するところから始めます。

その後、段階的に以下を追加する予定です。

1. ファイル・フォルダのメタデータ
2. 論理Areaの作成・可視化
3. Markdown内部のリンク解析
4. Markdown編集
5. AI Contextの設計・出力
6. Markdown以外のファイル形式への対応

## 方針

- GitHub上のリポジトリを正本として扱う
- まずはWebアプリとして開発する
- AIによる推測ではなく、ファイル構造や明示的な関係を優先する
- 将来的にはファイル形式ごとのParserを追加できる構造を目指す
>>>>>>> 1396ec7e8ab38900d36a6b47dcaa1e5be7b5b20d
