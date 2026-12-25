Yaku Han JP v4.1.1 by Qrac — https://github.com/qrac/yakuhanjp
License: SIL Open Font License 1.1 (fonts) / MIT (CSS)  ※ "OFL-1.1 AND MIT"（package.json / CSSヘッダー記載）
Based on Noto Sans JP.

使用ファイル（約物のみのサブセット。build.py で base64 埋め込み）:
  YakuHanJP-Regular/Medium/Bold.woff2   … 見出し用（句読点・括弧・中黒などを半角幅に）
  YakuHanJPs-Regular/Medium/Bold.woff2  … 本文用（括弧類のみ半角幅。句読点は全角のまま）
本番実装で CDN を使う場合:
  https://cdn.jsdelivr.net/npm/yakuhanjp@4.1.1/dist/css/yakuhanjp.css
  https://cdn.jsdelivr.net/npm/yakuhanjp@4.1.1/dist/css/yakuhanjp_s.css
font-family の順序:
  見出し "DM Sans","YakuHanJP","Zen Kaku Gothic New",…
  本文   "DM Sans","YakuHanJPs","Zen Kaku Gothic New",…
