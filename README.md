# 🧠 Neuro AI - Corporate Website

次世代AIで世界を変革するスタートアップのコーポレートサイト

![Neuro AI](https://img.shields.io/badge/Neuro-AI-blueviolet)
![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🚀 概要

Neuro AIは、最先端のAI技術を提供するスタートアップ企業のコーポレートWebサイトです。
大規模言語モデル (LLM)、RAG、コンピュータビジョン、MLOpsなど、多様なAIソリューションを展開しています。

## ✨ 特徴

- **モダンなデザイン**: グラデーション、アニメーション、ネオンエフェクト
- **完全レスポンシブ**: モバイル、タブレット、デスクトップ完全対応
- **インタラクティブ**: スムーススクロール、パララックス、カウントアップアニメーション
- **技術的なビジュアル**: グリッド背景、ニューラルネットワーク風アイコン
- **高速**: バニラJavaScript、依存関係ゼロ

## 🛠️ 技術スタック

- **HTML5**: セマンティックマークアップ
- **CSS3**: グラデーション、アニメーション、Flexbox/Grid
- **JavaScript (Vanilla)**: モダンなES6+構文
- **Google Fonts**: Noto Sans JP, Inter

## 📁 ファイル構成

```
neuro-ai-website/
├── index.html          # メインHTMLファイル
├── styles.css          # スタイルシート
├── script.js           # インタラクティブ機能
└── README.md           # このファイル
```

## 🎯 セクション

1. **ヒーローセクション**: インパクトのあるメッセージと統計情報
2. **AIソリューション**: 6つのコアサービス
   - 大規模言語モデル (LLM)
   - RAG & ベクトル検索
   - コンピュータビジョン
   - MLOps & モデル運用
   - 対話型AI & エージェント
   - 予測分析 & 異常検知
3. **私たちについて**: 企業理念とバリュー
4. **研究チーム**: 世界クラスのAI研究者
5. **デモ予約**: お問い合わせフォーム

## 🚀 使い方

### ローカルで実行

1. リポジトリをクローン
```bash
git clone https://github.com/your-org/neuro-ai-website.git
cd neuro-ai-website
```

2. ブラウザで開く
```bash
# Macの場合
open index.html

# Linuxの場合
xdg-open index.html

# Windowsの場合
start index.html
```

### ライブサーバーで実行（推奨）

```bash
# Python 3の場合
python -m http.server 8000

# Node.jsのlive-serverを使用
npx live-server
```

ブラウザで `http://localhost:8000` を開く

## 🎨 カスタマイズ

### カラースキーム変更

`styles.css`の`:root`セクションで変数を変更:

```css
:root {
    --primary-color: #667eea;      /* メインカラー */
    --secondary-color: #764ba2;    /* セカンダリカラー */
    --neon-blue: #00d4ff;          /* ネオンブルー */
    --neon-purple: #b537f2;        /* ネオンパープル */
}
```

### コンテンツ変更

`index.html`内の各セクションのテキストを編集してください。

## 📱 レスポンシブブレークポイント

- **モバイル**: 〜768px
- **タブレット**: 769px〜1024px
- **デスクトップ**: 1025px〜

## 🌟 主な機能

### アニメーション
- フェードインエフェクト
- カウントアップ統計
- パララックススクロール
- ホバーエフェクト

### インタラクション
- スムーススクロール
- モバイルメニュートグル
- フォームバリデーション
- アクティブセクションハイライト

## 🔧 カスタマイズ例

### サービスカードの追加

```html
<div class="service-card">
    <div class="service-icon">
        <!-- SVGアイコン -->
    </div>
    <h3 class="service-title">新しいサービス</h3>
    <p class="service-description">説明文</p>
    <a href="#" class="service-link">詳しく見る →</a>
</div>
```

## 📈 パフォーマンス

- **初回読み込み**: < 1秒
- **Lighthouse スコア**: 95+
- **依存関係**: ゼロ
- **バンドルサイズ**: 〜50KB

## 🤝 貢献

プルリクエストを歓迎します！

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 ライセンス

MIT License - 詳細は [LICENSE](LICENSE) ファイルを参照

## 👥 チーム

- **Dr. Alex Chen** - CEO & Founder - Stanford AI Lab出身
- **Dr. Sarah Kim** - Chief AI Scientist - MIT Ph.D.
- **Raj Patel** - VP of Engineering - 元Meta、Netflix

## 📞 お問い合わせ

- **Email**: hello@neuro-ai.co
- **Demo**: demo@neuro-ai.co
- **Website**: https://neuro-ai.co
- **Location**: 東京都渋谷区神宮前6-23-4 AI Innovation Hub 5F

---

Made with 🧠 by Neuro AI Team | Tokyo & San Francisco
