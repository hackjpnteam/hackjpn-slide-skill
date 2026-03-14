---
name: slide
description: >
  HACKJPNデザインフォーマットでプロ仕様のReveal.jsスライドを自動生成。
  ユーザーが内容を伝えるだけで、統一されたブランドデザインのHTML営業資料を作成し、
  Vercelにデプロイする。「/slide」「スライド作成」「プレゼン作成」で起動。
---

# HACKJPN スライド生成スキル

## 概要
ユーザーから提供された内容（テキスト、URL、PDF等）をHACKJPNブランドのReveal.jsプレゼンテーションに変換する。

## ワークフロー

1. **内容の取得**: ユーザーが提供するテキスト、URL（Google Slides等）、またはPDFからスライド内容を読み取る
2. **構成設計**: 内容を最適なスライド構成に整理（10-16枚程度）
3. **HTML生成**: HACKJPNデザインシステムに準拠したReveal.js HTMLファイルを生成
4. **保存先**: `/Users/hikarutomura/Desktop/cxo-slides/` にHTMLファイルとして保存
5. **デプロイ**: `npx vercel --prod` でVercelにデプロイ
6. **URL共有**: `https://cxo-slides.vercel.app/{filename}.html` を返す

## デザインシステム仕様

### Reveal.js 設定
```javascript
Reveal.initialize({
  hash: true,
  slideNumber: 'c/t',
  transition: 'fade',
  transitionSpeed: 'fast',
  width: 1280,
  height: 720,
  margin: 0.04,
  center: true,
  controls: true,
  progress: true,
  keyboard: true,
  touch: true,
});
```

### 必須CDN
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@4.6.1/dist/reveal.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@4.6.1/dist/theme/white.min.css">
<script src="https://cdn.jsdelivr.net/npm/reveal.js@4.6.1/dist/reveal.min.js"></script>
```

### モバイル対応（必須）

#### viewport設定
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
```

#### 横向き推奨メッセージ（body直後に追加）
```html
<div id="rotate-message" style="display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: #1a1a1a; color: white; z-index: 9999; justify-content: center; align-items: center; flex-direction: column; text-align: center; font-family: 'Noto Sans JP', sans-serif;">
  <div style="font-size: 48px; margin-bottom: 20px;">📱↔️</div>
  <div style="font-size: 18px; font-weight: 700;">横向きでご覧ください</div>
  <div style="font-size: 14px; color: rgba(255,255,255,0.5); margin-top: 8px;">Please rotate your device</div>
</div>
<script>
function checkOrientation() {
  var msg = document.getElementById('rotate-message');
  if (window.innerWidth < 768 && window.innerHeight > window.innerWidth) {
    msg.style.display = 'flex';
  } else {
    msg.style.display = 'none';
  }
}
window.addEventListener('resize', checkOrientation);
window.addEventListener('orientationchange', checkOrientation);
checkOrientation();
</script>
```

#### モバイル向けCSS（style内に追加）
```css
@media (max-width: 768px) {
  .reveal { font-size: 18px; }
  .reveal h1 { font-size: 2em; }
  .reveal h2 { font-size: 1.3em; }
  .reveal .slides section { padding: 30px 40px; }
  .grid-3, .grid-4 { grid-template-columns: 1fr 1fr; }
  .grid-5 { grid-template-columns: 1fr 1fr 1fr; }
  .screenshot { max-height: 250px; }
}
```

### フォント
```css
@import url('https://fonts.googleapis.com/css2?family=Assistant:wght@300;400;600;700;800&family=Noto+Sans+JP:wght@300;400;500;700;900&display=swap');
```

### カラーパレット（CSS変数）
```css
:root {
  --black: #1a1a1a;
  --white: #ffffff;
  --gray-50: #fafafa;
  --gray-100: #f5f5f5;
  --gray-200: #e8e8e8;
  --gray-300: #d4d4d4;
  --gray-400: #999999;
  --gray-600: #666666;
  --gray-800: #333333;
  --cxo-blue: #4285F4;
  --cxo-green: #34A853;
  --cxo-yellow: #F4B400;
  --cxo-coral: #EA6B5D;
  --cxo-purple: #9B72CB;
  --cxo-orange: #F09937;
  --danger: #E53935;
}
```

### 完全CSS定義（すべてのスライドに含めること）
```css
/* ========== Base ========== */
.reveal {
  font-family: 'Noto Sans JP', 'Assistant', -apple-system, sans-serif;
  font-size: 22px;
  color: var(--black);
  font-weight: 400;
}
.reveal .slides { text-align: center; }
.reveal .slides section {
  padding: 52px 72px;
  height: 100%;
  box-sizing: border-box;
  display: flex !important;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow: hidden;
  background: var(--white);
}
.reveal .slides section.dark {
  background: var(--black);
  color: var(--white);
}
.reveal .slides section.soft {
  background: var(--gray-100);
}

/* ========== Typography ========== */
.reveal h1, .reveal h2, .reveal h3 {
  font-family: 'Noto Sans JP', sans-serif;
  font-weight: 900;
  text-transform: none;
  letter-spacing: -0.02em;
  color: var(--black);
  margin: 0 0 12px;
  width: 100%;
}
.dark h1, .dark h2, .dark h3 { color: var(--white) !important; }
.reveal h1 { font-size: 2.6em; line-height: 1.15; }
.reveal h2 { font-size: 1.55em; line-height: 1.3; }
.reveal h3 { font-size: 1.0em; color: var(--gray-600); font-weight: 700; }
.reveal p { line-height: 1.7; margin: 0; }

.bold { font-weight: 900 !important; }
.medium { font-weight: 700 !important; }
.small { font-size: 0.72em; color: var(--gray-600); }
.dark .small { color: rgba(255,255,255,0.4); }
.muted { color: var(--gray-400); }
.text-left { text-align: left !important; }

.c-blue { color: var(--cxo-blue) !important; }
.c-green { color: var(--cxo-green) !important; }
.c-yellow { color: var(--cxo-yellow) !important; }
.c-coral { color: var(--cxo-coral) !important; }
.c-purple { color: var(--cxo-purple) !important; }
.c-orange { color: var(--cxo-orange) !important; }
.c-danger { color: var(--danger) !important; }

/* ========== Brand Elements ========== */
.dot-divider {
  display: flex;
  gap: 8px;
  justify-content: center;
  margin: 16px 0;
}
.dot-divider span { width: 8px; height: 8px; border-radius: 50%; }
.dot-divider .d1 { background: var(--cxo-green); }
.dot-divider .d2 { background: var(--cxo-blue); }
.dot-divider .d3 { background: var(--cxo-yellow); }
.dot-divider .d4 { background: var(--cxo-coral); }
.dot-divider .d5 { background: var(--cxo-purple); }
.dot-divider .d6 { background: var(--cxo-orange); }

.label-tag {
  display: inline-block;
  font-family: 'Assistant', sans-serif;
  font-weight: 800;
  font-size: 0.5em;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 4px 14px;
  margin-bottom: 14px;
  background: var(--black);
  color: var(--white);
}
.dark .label-tag { background: var(--white); color: var(--black); }
.label-tag.blue { background: var(--cxo-blue); color: var(--white); }
.label-tag.green { background: var(--cxo-green); color: var(--white); }
.label-tag.coral { background: var(--cxo-coral); color: var(--white); }
.label-tag.purple { background: var(--cxo-purple); color: var(--white); }
.label-tag.yellow { background: var(--cxo-yellow); color: var(--black); }
.label-tag.orange { background: var(--cxo-orange); color: var(--white); }

.accent-bar-top { position: relative; }
.accent-bar-top::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--cxo-green), var(--cxo-blue), var(--cxo-purple), var(--cxo-coral), var(--cxo-yellow), var(--cxo-orange));
}

/* ========== Layout ========== */
.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
  margin: 16px 0;
  width: 100%;
  max-width: 880px;
}
.grid-3 {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 14px;
  margin: 16px 0;
  width: 100%;
  max-width: 900px;
}
.grid-4 {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  gap: 14px;
  margin: 16px 0;
  width: 100%;
  max-width: 880px;
}
.grid-5 {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10px;
  margin: 16px 0;
  width: 100%;
  max-width: 900px;
}

/* ========== Cards ========== */
.card-dark {
  background: var(--black);
  color: var(--white);
  padding: 22px;
  text-align: center;
  box-sizing: border-box;
}
.card-brand {
  background: var(--black);
  color: var(--white);
  padding: 22px;
  text-align: center;
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
}
.card-brand::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 3px;
}
.card-brand.cb-blue::after { background: var(--cxo-blue); }
.card-brand.cb-green::after { background: var(--cxo-green); }
.card-brand.cb-coral::after { background: var(--cxo-coral); }
.card-brand.cb-yellow::after { background: var(--cxo-yellow); }
.card-brand.cb-purple::after { background: var(--cxo-purple); }
.card-brand.cb-orange::after { background: var(--cxo-orange); }

.card-number {
  font-size: 2em;
  font-weight: 900;
  line-height: 1;
  margin-bottom: 6px;
}
.card-label {
  font-size: 0.65em;
  color: rgba(255,255,255,0.45);
  margin-top: 6px;
  line-height: 1.3;
}

/* ========== Boxes ========== */
.box-border {
  border: 2px solid var(--black);
  padding: 20px 24px;
  width: 100%;
  max-width: 780px;
  box-sizing: border-box;
  margin: 14px 0;
}
.dark .box-border { border-color: rgba(255,255,255,0.2); }

.box-fill {
  background: var(--gray-100);
  padding: 20px 24px;
  width: 100%;
  max-width: 780px;
  box-sizing: border-box;
  margin: 14px 0;
}
.dark .box-fill { background: rgba(255,255,255,0.06); }

/* ========== Steps ========== */
.step-row {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  margin: 14px 0;
  text-align: left;
  width: 100%;
  max-width: 720px;
}
.step-dot {
  width: 36px;
  height: 36px;
  min-width: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 900;
  font-size: 0.8em;
  flex-shrink: 0;
  color: var(--white);
  background: var(--black);
  margin-top: 2px;
}
.step-dot.blue { background: var(--cxo-blue); }
.step-dot.green { background: var(--cxo-green); }
.step-dot.coral { background: var(--cxo-coral); }
.step-dot.purple { background: var(--cxo-purple); }
.step-dot.yellow { background: var(--cxo-yellow); color: var(--black); }
.step-dot.orange { background: var(--cxo-orange); }

.step-dot-sm {
  width: 22px; height: 22px; min-width: 22px;
  display: flex; align-items: center; justify-content: center;
  font-weight: 900; font-size: 0.6em; flex-shrink: 0;
  color: var(--white);
}

/* ========== Table ========== */
.cmp-table {
  width: 100%;
  max-width: 840px;
  border-collapse: collapse;
  margin: 14px auto;
  font-size: 0.75em;
}
.cmp-table th {
  background: var(--black);
  color: var(--white);
  padding: 10px 14px;
  font-weight: 700;
  text-align: left;
  white-space: nowrap;
}
.cmp-table td {
  padding: 9px 14px;
  border-bottom: 1px solid var(--gray-200);
  text-align: left;
  white-space: nowrap;
}
.cmp-table .winner {
  background: rgba(66, 133, 244, 0.06);
  font-weight: 700;
}
.dark .cmp-table td { border-bottom-color: rgba(255,255,255,0.08); }

/* ========== Lists ========== */
ul.lst {
  list-style: none;
  padding: 0;
  margin: 0;
  text-align: left;
}
ul.lst li {
  padding: 5px 0 5px 22px;
  position: relative;
  line-height: 1.6;
  font-size: 0.82em;
}
ul.lst li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 12px;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--gray-400);
}
ul.lst-yes li::before { background: var(--cxo-green); }
ul.lst-blue li::before { background: var(--cxo-blue); }
ul.lst-coral li::before { background: var(--cxo-coral); }

/* ========== Compare ========== */
.compare-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
  width: 100%;
  max-width: 840px;
  margin: 14px 0;
}
.compare-a {
  border: 1px solid var(--gray-200);
  padding: 22px;
  text-align: left;
  box-sizing: border-box;
}
.compare-b {
  border: 2px solid var(--black);
  padding: 22px;
  text-align: left;
  box-sizing: border-box;
  position: relative;
}
.compare-b::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 3px;
  background: var(--cxo-blue);
}

/* ========== Badge ========== */
.badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75em;
  font-weight: 800;
  border-radius: 2px;
  white-space: nowrap;
}
.badge-green { background: var(--cxo-green); color: #fff; }
.badge-blue { background: var(--cxo-blue); color: #fff; }
.badge-coral { background: var(--cxo-coral); color: #fff; }
.badge-yellow { background: var(--cxo-yellow); color: var(--black); }
.badge-orange { background: var(--cxo-orange); color: #fff; }
.badge-gray { background: var(--gray-200); color: var(--gray-800); }

/* ========== Logo ========== */
.cxo-logo {
  display: block;
  margin: 0 auto;
  object-fit: contain;
}
.cxo-logo.logo-sm { height: 26px; }
.cxo-logo.logo-md { height: 38px; }
.cxo-logo.logo-lg { height: 52px; }

/* ========== Controls ========== */
.reveal .slide-number {
  font-family: 'Assistant', sans-serif;
  font-size: 11px;
  color: var(--gray-400);
  right: 16px;
  bottom: 12px;
}
.reveal .progress span { background: var(--cxo-blue); }
.reveal .controls { color: var(--gray-400); }

/* ========== Helpers ========== */
.sub { font-size: 0.75em; color: var(--gray-600); margin-top: 4px; }
.dark .sub { color: rgba(255,255,255,0.45); }
.spacer-8 { height: 8px; }
.spacer-12 { height: 12px; }
.spacer-16 { height: 16px; }

/* KPI row for dark slides */
.kpi-row {
  display: flex;
  gap: 20px;
  justify-content: center;
  align-items: baseline;
  margin: 8px 0;
}
.kpi-item { text-align: center; }
.kpi-val { font-size: 1.4em; font-weight: 900; }
.kpi-lbl { font-size: 0.6em; color: rgba(255,255,255,0.4); margin-top: 4px; }
```

### スライド背景の交互パターン（必須ルール）
スライドは必ず以下の順序で背景を交互にする:
1. **dark** (タイトル) - `class="dark accent-bar-top"`
2. **white** (通常) - クラスなし
3. **dark** - `class="dark"`
4. **white** or **soft** - `class="soft"`
5. 以降、dark / white / soft を交互に繰り返す

**絶対に同じ背景が2枚連続しないこと。**

### 必須ブランド要素

#### タイトルスライド（最初のスライド）
```html
<section class="dark accent-bar-top">
  <div style="font-family: 'Assistant', sans-serif; font-weight: 800; font-size: 1.8em; letter-spacing: 0.1em; margin-bottom: 32px;"><span style="color: var(--cxo-blue);">HACK</span><span style="color: var(--white);">JPN</span></div>
  <h1 style="font-size: 2.1em; margin-bottom: 6px;">タイトル <span style="color: var(--cxo-yellow);">強調部分</span></h1>
  <div class="dot-divider">
    <span class="d1"></span><span class="d2"></span><span class="d3"></span>
    <span class="d4"></span><span class="d5"></span><span class="d6"></span>
  </div>
  <p style="font-size: 0.9em; color: rgba(255,255,255,0.55); margin-top: 4px;">クライアント名 様</p>
  <p style="font-size: 0.65em; color: rgba(255,255,255,0.3); margin-top: 16px;">2026.03.13</p>
</section>
```

#### 最終スライド（まとめ or Contact）
```html
<section class="dark accent-bar-top">
  <div style="font-family: 'Assistant', sans-serif; font-weight: 800; font-size: 1.5em; letter-spacing: 0.1em; margin-bottom: 28px;"><span style="color: var(--cxo-blue);">HACK</span><span style="color: var(--white);">JPN</span></div>
  <h2>まとめ / Thank You</h2>
  <div class="dot-divider" style="margin: 12px 0 20px;">
    <span class="d1"></span><span class="d2"></span><span class="d3"></span>
    <span class="d4"></span><span class="d5"></span><span class="d6"></span>
  </div>
  <!-- 内容 -->
</section>
```

#### フッターロゴ（body閉じタグ前に必須）
```html
<div id="footer-logo" style="position: fixed; bottom: 14px; right: 20px; z-index: 30; pointer-events: none; font-family: 'Assistant', sans-serif; font-weight: 800; font-size: 12px; letter-spacing: 0.08em; opacity: 0.2;">
  <span id="footer-logo-text"><span style="color: var(--cxo-blue);">HACK</span>JPN</span>
</div>
```

#### ダークスライド切替スクリプト（必須）
```javascript
function updateFooterLogo() {
  var slide = Reveal.getCurrentSlide();
  var logo = document.getElementById('footer-logo');
  if (slide && slide.classList.contains('dark')) {
    logo.style.color = 'rgba(255,255,255,0.2)';
  } else {
    logo.style.color = 'rgba(0,0,0,0.15)';
  }
}
Reveal.on('slidechanged', updateFooterLogo);
Reveal.on('ready', updateFooterLogo);
```

### 各スライドの基本パターン（label-tag + h2 + sub + コンテンツ）
```html
<section>
  <div class="label-tag blue">SECTION NAME</div>
  <h2 style="font-size: 1.3em; margin-bottom: 4px;">見出し</h2>
  <p class="sub" style="margin-bottom: 16px;">サブテキスト</p>
  <!-- コンテンツ -->
</section>
```

### コンポーネント使い分けガイド

| 内容タイプ | 使うコンポーネント |
|---|---|
| KPI・数値ハイライト | `card-brand` + `card-number` + `card-label` (grid-3 or grid-4) |
| Before/After比較 | `compare-grid` + `compare-a` / `compare-b` |
| 手順・ステップ | `step-row` + `step-dot` (色を変える) |
| データ表 | `cmp-table` + `winner` クラス + `badge` |
| 箇条書き | `ul.lst` + `lst-yes` / `lst-blue` / `lst-coral` |
| 強調ボックス | `box-border` or `box-fill` + `text-left` |
| カード並び | `card-brand` + `cb-{color}` (grid-2〜grid-5) |
| 提案の概要5つ | `grid-5` + `card-brand` + 番号 |

### label-tagの色ルール
- 黒タグ（デフォルト）: AGENDA, SCHEDULE, LANDING PAGES など汎用
- `blue`: 提案系 (PROPOSAL, SUPPORT)
- `green`: ポジティブ (STRENGTHS, POSITIONING, SOLUTION)
- `coral`: 問題系 (PROBLEM, FAILURE)
- `purple`: 運用系 (OPERATIONS, PILLAR)
- `yellow`: 実績・成果系 (PERFORMANCE, EXPECTED RESULTS, GROWTH) ※darkスライドで使用
- `orange`: アクション系 (ACTION, CREATIVE)

### 6色の使い分け
- **Blue (#4285F4)**: メイン提案色、信頼、データ
- **Green (#34A853)**: ポジティブ結果、改善、成功
- **Yellow (#F4B400)**: 注目・強調、darkスライドのアクセント
- **Coral (#EA6B5D)**: 問題提起、課題、注意
- **Purple (#9B72CB)**: 運用・プロセス、差別化
- **Orange (#F09937)**: アクション、CTA、クリエイティブ

## デプロイ手順

1. HTMLファイルを `/Users/hikarutomura/Desktop/cxo-slides/{filename}.html` に保存
2. `cd /Users/hikarutomura/Desktop/cxo-slides && npx vercel --prod --yes` でデプロイ
3. 完成URL: `https://call-analytics-slides.vercel.app/{filename}.html`

## エラー防止策（重要）

### 404/401エラーの原因と対策

1. **Vercel Deployment Protection問題**
   - 既存プロジェクトにパスワード保護がかかっていると外部から404/401になる
   - 対策: 新規プロジェクトを作成する場合は `.vercel` フォルダを削除してからデプロイ
   ```bash
   rm -rf .vercel && npx vercel --prod --yes --name {新しいプロジェクト名}
   ```

2. **画像が表示されない問題**
   - 外部URL参照の画像は認証やキャッシュで表示されないことがある
   - **対策: 画像はBase64エンコードしてHTMLに直接埋め込む**
   ```javascript
   // embed-images.js を使用
   const fs = require('fs');
   const imgData = fs.readFileSync('image.png');
   const base64 = imgData.toString('base64');
   const dataUrl = `data:image/png;base64,${base64}`;
   // HTMLの img src にこのdataUrlを使用
   ```

3. **ロゴファイルがない問題**
   - `logo_white.png` などの画像ファイルは404になりやすい
   - **対策: ロゴはテキストで表示**
   ```html
   <div style="font-family: 'Assistant', sans-serif; font-weight: 800; font-size: 1.8em; letter-spacing: 0.1em;">
     <span style="color: var(--cxo-blue);">HACK</span><span style="color: var(--white);">JPN</span>
   </div>
   ```

4. **デプロイ後の確認（必須）**
   ```bash
   curl -sI {デプロイURL} | head -3
   # HTTP/2 200 が返ることを確認
   # 401や404の場合は新規プロジェクト作成が必要
   ```

5. **vercel.json設定**
   - cleanURLsを無効にして.html拡張子を維持
   ```json
   {
     "cleanUrls": false
   }
   ```

### 顧客向けURL提供前のチェックリスト
- [ ] `curl -sI {URL}` で 200 OK を確認
- [ ] ブラウザで実際にアクセスして表示確認
- [ ] 画像がすべて表示されているか確認
- [ ] スライドの矢印キーで全ページ遷移できるか確認
- [ ] 全スライドでテキストが読めるか確認（背景と文字色のコントラスト）

### テキスト色と背景色のルール（絶対厳守）

**絶対にやってはいけないこと:**
- 黒背景（dark）で黒文字 → 見えない
- 白背景で白文字 → 見えない

**正しいルール:**

| 背景 | クラス | テキスト色 | 注意点 |
|------|--------|------------|--------|
| 黒背景 | `class="dark"` | 白文字（自動適用） | `.dark` クラスで自動的に白文字になる |
| 白背景 | クラスなし | 黒文字（デフォルト） | 何も指定しなければ黒文字 |
| グレー背景 | `class="soft"` | 黒文字（デフォルト） | 白文字は使わない |

**CSSで自動制御されるもの:**
```css
/* darkクラスがあれば自動で白文字 */
.dark h1, .dark h2, .dark h3 { color: var(--white) !important; }
.dark .sub { color: rgba(255,255,255,0.45); }
.dark .small { color: rgba(255,255,255,0.4); }
```

**手動で色指定する場合の注意:**
- `style="color: white"` は darkスライドでのみ使用
- `style="color: black"` や `style="color: var(--black)"` は白/グレー背景でのみ使用
- `c-yellow`, `c-blue` などのアクセント色はどちらでも可

**カード内のテキスト:**
- `card-brand` は黒背景なので中のテキストは自動で白
- `card-label` は `rgba(255,255,255,0.45)` で薄い白文字

**生成後の必須確認:**
全スライドを目視で確認し、テキストが背景に溶け込んでいないことをチェック

### テキストはみ出し防止ルール（絶対厳守）

**スライドサイズ:** 1280 x 720px（padding: 52px 72px）
**実質コンテンツ領域:** 約1136 x 616px

**テキスト量の制限:**
| 要素 | 最大文字数目安 |
|------|----------------|
| h1（タイトル） | 20文字以内 |
| h2（見出し） | 30文字以内 |
| p（本文1行） | 50文字以内 |
| 箇条書き1項目 | 40文字以内 |
| カード内テキスト | 15文字以内 |

**はみ出し防止CSS（必須）:**
```css
.reveal .slides section {
  overflow: hidden;  /* はみ出し部分は非表示 */
}
```

**長いテキストの対処法:**
1. 文章を短く要約する（最優先）
2. フォントサイズを小さくする（`font-size: 0.8em`）
3. 複数スライドに分割する
4. 箇条書きにして簡潔にする

**やってはいけないこと:**
- 1スライドに5項目以上の箇条書き
- 長文の段落をそのまま配置
- 小さすぎるフォント（0.6em以下）

### 画像表示ルール（絶対厳守）

**画像は必ずBase64埋め込み:**
```html
<!-- NG: 外部URLは404/401リスクあり -->
<img src="https://example.com/image.png">

<!-- OK: Base64埋め込み -->
<img src="data:image/png;base64,{base64データ}">
```

**画像埋め込み手順:**
```javascript
const fs = require('fs');
const imgData = fs.readFileSync('screenshot.png');
const base64 = imgData.toString('base64');
// HTMLに埋め込む: src="data:image/png;base64," + base64
```

**画像サイズ制限:**
```css
.screenshot {
  max-width: 95%;
  max-height: 340px;  /* スライド高さの半分程度 */
  object-fit: contain;
}
```

**画像配置のルール:**
- 1スライドに画像は1枚まで
- 画像+テキストの場合は `grid-template-columns: 55% 45%` で分割
- 画像がメインの場合はテキストを最小限に

**生成後の必須確認:**
- [ ] 全スライドでテキストがはみ出していないか
- [ ] 全画像が正しく表示されているか
- [ ] 画像が切れていないか

## 参考: 既存スライド
- デザイン参考: `https://public-liart-omega.vercel.app/` (Meta広告提案書)
- Sopital営業資料: `/Users/hikarutomura/Desktop/cxo-slides/sopital.html`
