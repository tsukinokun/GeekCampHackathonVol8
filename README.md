# GeekCampHackathonVol8

React + TypeScript + Vite のWebアプリです。

## 必要な環境

- Node.js 24（`.node-version` で指定）

## 起動手順

```bash
npm ci
npm run dev
```

起動後、ターミナルに表示されるURL（標準では http://localhost:5173/ ）を開きます。

## コマンド

| コマンド | 内容 |
| --- | --- |
| `npm run dev` | 開発サーバーを起動 |
| `npm run lint` | Oxlintで静的解析 |
| `npm run build` | 型チェックと本番ビルド（出力先: `dist/`） |
| `npm run preview` | ビルド結果をローカルで確認 |

ライブラリを追加するときは `npm install <パッケージ名>` を使い、`package.json` と `package-lock.json` を両方コミットしてください。
