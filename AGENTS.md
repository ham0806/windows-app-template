# windows-app-template

Tauri 2 + React / TypeScript / Vite + shadcn/ui（Tailwind）+ pnpm による Windows デスクトップアプリひな形。

- 構成制約: 製品版に localhost HTTP サーバーを持ち込まない（明示依頼なく Electron / Next.js / Express 等を導入しない）。軽量設定は Tauri Store、構造化データは SQLite（スキーマ初期化・移行は専用モジュール分離、ユーザーデータを黙って削除しない）。閉じるボタンは既定でトレイ格納。
- 安全性: `src-tauri/capabilities/default.json` の権限は最小限（シェル実行・クリップボード読み取りは既定無効、外部 URL は Opener 使用、任意のシェル文字列実行禁止）。秘密情報をフロントエンド・Vite 環境変数・localStorage に置かない。
- 検証コマンド: `pnpm typecheck` / `pnpm test`、画面変更は `pnpm build:web`、Tauri/Rust/権限変更は可能なら `pnpm build`。
- 派生アプリ作成: `pnpm install --frozen-lockfile` → `pnpm rename-app -- --name "名前" --identifier "dev.example.id"` → `pnpm desktop`。
