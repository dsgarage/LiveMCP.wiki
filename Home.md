# LiveMCP Wiki

Claude Code から Ableton Live を操作するための MCP サーバーと、Live を介さずに `.als` を組み立てる周辺ツール群です。
このページは入口です。まず **[[セットアップ|Setup]]** を済ませてから、やりたいことに応じてリファレンスへ進んでください。

## はじめに

| ページ | 内容 |
|---|---|
| [[セットアップ\|Setup]] | ビルド → Live へ導入 → Claude Code に登録 → 動作確認 |
| [[構成と設計方針\|Architecture]] | 3 つの経路（M4L / .als 直書き / Remote Script）の住み分けと、Live 側の制約 |
| [[トラブルシューティング\|Troubleshooting]] | 無応答・タイムアウト・古いデバイスがキャッシュされる問題 |

## 機能別リファレンス

| ページ | 対象 |
|---|---|
| [[MCP ツール\|Reference-MCP-Tools]] | 会話から呼ぶ 14 ツール（`live.status` 〜 `live.set.group_tracks`）の引数と挙動 |
| [[.als スクリプト\|Reference-ALS-Scripts]] | セットの読み書き・Group 化・参照修復・生成（`scripts/als*.js`） |
| [[Loopcloud ライブラリの整理\|Reference-Loopcloud]] | 全パックの分類 → ジャンル別プロジェクトへの一括生成。Loopcloud DB の使い方 |
| [[Remote Script\|Reference-Remote-Script]] | 検証用 Remote Script（`LiveMCP_Probe`）と `remote-probe.js` |

## 開発者向け

| ページ | 内容 |
|---|---|
| [[開発\|Development]] | テスト・ビルド・CI・ブランチ運用・ツールの追加手順 |
| [[記録\|Reports]] | 設計判断の記録（M4L ホワイトリストの壁、UX 検証、Loopcloud 整理） |

## この Wiki の運用

Wiki はリポジトリ直下の `wiki/`（`.gitignore` 済み）に clone して編集し、Wiki リポジトリへ直接 push します。

```bash
git clone https://github.com/dsgarage/LiveMCP.wiki.git wiki   # 初回のみ
cd wiki && git pull && $EDITOR *.md && git commit -am "..." && git push
```

コードの変更に伴うドキュメントはリポジトリ側の `docs/`（設計記録・レビュー用の表）に置き、使い方の説明はこの Wiki に置きます。
