# 記録

設計判断の経緯はリポジトリの `docs/reports/` に日付つきで残しています。使い方の説明はこの Wiki、判断の記録はリポジトリ側という分担です。

| 日付 | 記録 | 要点 |
|---|---|---|
| 2026-09-02 | [M4L ホワイトリストの壁](https://github.com/dsgarage/LiveMCP/blob/develop/docs/reports/2026-09-02-m4l-whitelist-wall.md) | M4L の LiveAPI 経由では保存も Group 化もできない。Remote Script（Python）を検証し、経路の住み分けを決めた |
| 2026-09-02 | [ミュージシャン目線の UX 検証](https://github.com/dsgarage/LiveMCP/blob/develop/docs/reports/2026-09-02-musician-ux-review.md) | UI は会話である。CLI を音楽家に打たせない。101 パッド半音並びは網羅であって演奏性ではない |
| 2026-09-04 | [Loopcloud ライブラリの整理](https://github.com/dsgarage/LiveMCP/blob/develop/docs/reports/2026-09-04-loopcloud-library.md) | 145 パックを Live を使わずジャンル別プロジェクトへ。Loopcloud DB、ファイル単位の判定、セット名、テンポの決め方 |

そのほかの資料:

- [Ableton Live のプロジェクト / ファイル構成](https://github.com/dsgarage/LiveMCP/blob/develop/docs/ableton-file-structure.md) — `.als` は gzip された XML、サンプルはコピーされない、`.asd` の正体
- [Loopcloud パック分類表](https://github.com/dsgarage/LiveMCP/blob/develop/docs/loopcloud-packs.md) — `data/loopcloud-packs.json` のレビュー用の写し
- [ループ / ワンショット判定の見直し候補](https://github.com/dsgarage/LiveMCP/blob/develop/docs/loopcloud-kind-review.md) — フォルダの分類と逆になったファイル、判定に迷ったファイル
