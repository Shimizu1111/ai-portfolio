# Portfolio — AIと一緒に、未来をつくる。

「ひとり社長の右腕としてのAI活用（Claude Code）」をテーマにした、モダン・ミニマルなシングルページ・ポートフォリオ。静的 HTML / CSS / JavaScript のみで構築しており、ビルド不要・どこでもホスティング可能です。

## 特徴

- 🎨 オレンジ基調のモダンデザイン（ダーク / ライト両対応・自動保存）
- 🖼️ ヒーローバナー・侍アバター・AIマスコットチーム画像を配置
- 📱 完全レスポンシブ（モバイルメニュー対応）
- ✨ スクロール連動のフェードインアニメーション
- ⚡ フレームワーク不要・依存ゼロ・軽量
- ♿ アクセシビリティ配慮（`prefers-reduced-motion` / `sr-only` 見出し対応）

## ディレクトリ構成

```
.
├── index.html            # ページ本体（Hero / About / AI Team / Skills / Works / Contact）
├── css/style.css         # スタイル（:root のデザイントークンで配色を一元管理）
├── js/main.js            # テーマ切替・ナビ・スクロールアニメ
└── assets/
    ├── hero-banner.png       # ヒーローのメインビジュアル（横長）
    ├── mascots-team.png      # AI Team セクションのマスコット集合画像
    ├── avatar-shogun.png     # About の侍アバター
    ├── favicon-32x32.png     # ファビコン
    ├── apple-touch-icon.png  # iOSホーム画面アイコン
    └── icon-512.png          # 大サイズアイコン
```

## ローカルで開く

```bash
npx serve .
# → 表示された http://localhost:xxxx を開く
```

## カスタマイズ箇所

差し替えるべきプレースホルダー：

| 箇所 | 内容 |
| --- | --- |
| `Your Name` / `YourName` | あなたの名前（title・ヘッダー・フッター） |
| About セクション | 自己紹介文・Role / Stack / Base / Theme |
| AI Team セクション | リード文・役割タグ（秘書・エンジニア等） |
| Skills セクション | 提供スキル3カテゴリ |
| Works セクション | 制作実績（タイトル・概要・タグ・リンク） |
| Contact セクション | メールアドレス・SNSリンク（X / GitHub / YouTube） |
| `assets/*.png` | 各画像を自分のものに差し替え |
| `css/style.css` の `:root` | `--accent` などの配色 |

## デプロイ

GitHub Pages / Netlify / Vercel / Cloudflare Pages などに、そのまま配置するだけで公開できます。
```
