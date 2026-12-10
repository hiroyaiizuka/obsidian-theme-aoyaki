# テーマ仕様書（SPEC）— 注文書

AI はこのファイルを読んでから `theme.css` を書く。人間は **右側の列だけ** を書き換えれば開発を始められる。

## 1. 基本

| 項目 | 値（ここを書く） |
|---|---|
| テーマ名 | Aoyaki <!-- "Obsidian" / "Theme" を含めない。公式一覧と重複不可。manifest.json の name と同じにする --> |
| 用途・世界観 | 設計図の青焼き（サイアノタイプ）の方眼に、黄色い鉛筆のアクセント（ライトは製図用紙に青インク）。毎日長く見ても目が疲れずぼやけない、思考を研ぎ澄ます図面のような画面。 |
| 対応モード | dark and light <!-- 原則 dark and light。片方のみにする時は理由を添える --> |
| 作者 | Hiroya Iizuka <!-- manifest.json の author と同じにする --> |

## 2. 主要カラー（HEX）

| 役割 | 変数 | ダーク | ライト |
|---|---|---|---|
| 背景（ノート本文） | `--background-primary` | `#0e2742` | `#f7f9fc` |
| 背景（サイドバー・設定） | `--background-secondary` | `#0a1f36` | `#edf1f7` |
| 本文テキスト | `--text-normal` | `#dce4ef` | `#1e2e44` |
| 補助テキスト | `--text-muted` | `#9bb0c8` | `#546784` |
| アクセント | `--interactive-accent` / `--text-accent` | `#ffd166` | `#1557b8` |
| テキスト選択範囲 | `--text-selection` | `#ffd16640` | `#1557b833` |
| 検索ハイライト | `--text-highlight-bg` | `#ffd16633` | `#ffd16680` |

本文のコントラスト比（本文テキスト × 背景）は WCAG 4.5:1 以上を保つ（ダーク `#dce4ef` × `#0e2742`、ライト `#1e2e44` × `#f7f9fc` とも十分な視認性を確保）。

### 拡張カラー・セマンティック変数（HEX）

| 役割 | 変数 | ダーク（`.theme-dark`） | ライト（`.theme-light`） |
|---|---|---|---|
| 背景（代替・本文） | `--background-primary-alt` | `#0a1f36` | `#edf1f7` |
| 背景（代替・サイドバー） | `--background-secondary-alt` | `#0a1f36` | `#edf1f7` |
| 枠線・区切り線 | `--background-modifier-border` | `#1f4166` | `#cdd8e6` |
| 見出し 1 | `--h1-color` | `#ffffff` | `#0b1a2e` |
| 見出し 2 | `--h2-color` | `#7fd3ff` | `#0d6e8a` |
| 内部リンク | `--link-color` | `#ffd166` | `#1557b8` |
| 外部リンク | `--link-external-color` | `#ffd166` | `#1557b8` |
| タグ文字色 | `--tag-color` | `#ffd166` | `#1557b8` |
| タグ背景色 | `--tag-background` | `#0e2742` | `#e3ecf8` |
| 引用の左枠線 | `--blockquote-border-color` | `#7fd3ff` | `#1557b8` |
| チェックボックス | `--checkbox-color` | `#ffd166` | `#1557b8` |
| コード背景 | `--code-background` | `#0a1f36` | `#edf1f7` |
| コード：キーワード | `--code-keyword` | `#ffd166` | `#8a4b00` |
| コード：文字列 | `--code-string` | `#9be3b0` | `#2e6b1f` |
| コード：関数 | `--code-function` | `#7fd3ff` | `#1557b8` |
| コード：コメント | `--code-comment` | `#8298b4` | `#647690` |

### コールアウト種別カラー（`.callout[data-callout="..."]`）

| 種別（`data-callout`） | ダーク（`.theme-dark`） | ライト（`.theme-light`） |
|---|---|---|
| `note` | `--callout-color: #ffd166` | `--callout-color: #1557b8` |
| `tip` | `--callout-color: #9be3b0` | `--callout-color: #2e6b1f` |
| `warning` | `--callout-color: #ff9e7a` | `--callout-color: #b04a12` / `--callout-title-color: #9e4310` |
| `question` | `--callout-color: #ffd166` | `--callout-color: #8a4b00` |

## 3. 部位ごとの特徴

| 部位 | 特徴（ここを書く） |
|---|---|
| 見出し | H1・H2 は等幅＋ゴシック系（`"JetBrains Mono", "Zen Kaku Gothic New", monospace`、末尾に `var(--font-interface-theme), var(--default-font), system-ui, sans-serif` 等のフォールバックを補い日本語環境を保護）、太さは `700`。H1 は白／濃紺、H2 はシアン／青緑で下線（`1px solid var(--background-modifier-border)`, `padding-bottom: 4px`）を閲覧（`.markdown-rendered h2`）と編集（`.HyperMD-header-2`）の両方に付ける |
| コールアウト | 角丸なし（`--callout-radius: 0px`）、枠線幅 `1px`（`--callout-border-width: 1px`）、枠線不透明度 `0.6`（`--callout-border-opacity: 0.6`）。設計図の注記枠のように直線的にし、`note` / `tip` / `warning` / `question` ごとに上記の色を割り当てる |
| タグ | 四角い枠線付きラベル（`--tag-radius: 2px`, `--tag-border-width: 1px`）。閲覧（`a.tag`）と編集（`.cm-hashtag`）の両方に `border: 1px solid var(--tag-color)` を適用し、ダークは青地×黄文字、ライトは淡青地×青文字にする |
| 背景（ノート本文領域のみ） | 24px × 24px の青焼き方眼 SVG グリッド（`--sekkeizu-grid`）を `background-size: 24px 24px`・`background-attachment: local` で敷く。適用は `.markdown-source-view.mod-cm6 .cm-scroller` と `.markdown-reading-view .markdown-preview-view` のみに限定し、設定モーダル・サイドバー・コマンドパレット・Bases 表には透けさせない |
| 引用・チェックボックス・コード | 引用は左枠線をシアン（ダーク）／青インク（ライト）で引き締める。チェックボックスはアクセント色で統一。コードブロックは `--background-secondary` と同系色（`#0a1f36` / `#edf1f7`）に敷き、キーワード・文字列・関数・コメントを図面用ハイライト配色で塗り分ける |

### フォント・形状変数（`body` スコープ）

| 変数 | 値 | 備考 |
|---|---|---|
| `--h1-font` | `"JetBrains Mono", "Zen Kaku Gothic New", monospace` | 実装時は `AGENTS.md` に従い末尾へシステムフォントフォールバックを追加 |
| `--h2-font` | `"JetBrains Mono", "Zen Kaku Gothic New", monospace` | 同上 |
| `--h1-weight` | `700` | H1 太字ウェイト |
| `--h2-weight` | `700` | H2 太字ウェイト |
| `--callout-radius` | `0px` | 角丸なしの直線的な注記枠 |
| `--callout-border-width` | `1px` | コールアウト外枠の線幅 |
| `--callout-border-opacity` | `0.6` | コールアウト外枠の不透明度 |
| `--tag-radius` | `2px` | 四角いタグ枠のわずかな角丸 |
| `--tag-border-width` | `1px` | タグ枠の線幅 |

### 24px 青焼き方眼 SVG グリッド仕様（`--sekkeizu-grid`）

- セル寸法: `24px × 24px`（`width="24" height="24"`、`path d="M0 .5H24M.5 0V24"`、`fill="none"`、`stroke-opacity="0.5"`）
- ダーク（`.theme-dark`、線色 `#1f4166`）:
  `--sekkeizu-grid: url("data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 width=%2224%22 height=%2224%22%3E%3Cpath d=%22M0 .5H24M.5 0V24%22 stroke=%22%231f4166%22 stroke-opacity=%220.5%22 fill=%22none%22/%3E%3C/svg%3E");`
- ライト（`.theme-light`、線色 `#cdd8e6`）:
  `--sekkeizu-grid: url("data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 width=%2224%22 height=%2224%22%3E%3Cpath d=%22M0 .5H24M.5 0V24%22 stroke=%22%23cdd8e6%22 stroke-opacity=%220.5%22 fill=%22none%22/%3E%3C/svg%3E");`
- 適用セレクタとプロパティ（ノート本文領域のみ）:
  - セレクタ: `.markdown-source-view.mod-cm6 .cm-scroller`, `.markdown-reading-view .markdown-preview-view`
  - プロパティ: `background-image: var(--sekkeizu-grid); background-size: 24px 24px; background-attachment: local;`

### 部位補助セレクタ仕様

- 見出し 2 の下線（閲覧・編集両対応）:
  - セレクタ: `.markdown-rendered h2`, `.HyperMD-header-2`
  - プロパティ: `border-bottom: 1px solid var(--background-modifier-border); padding-bottom: 4px;`
- タグの四角い枠（閲覧・編集両対応）:
  - セレクタ: `a.tag`, `.cm-hashtag`
  - プロパティ: `border: 1px solid var(--tag-color);`

## 4. 規約（再掲・変更不可）

- 深い DOM セレクタ・`.svelte-*`、`!important`、`:has()`、色名直書きは禁止（`npm run lint` で止まる）。
- 日本語フォントの Base64 埋め込み禁止。`font-family` の末尾はシステムフォント（`var(--default-font)` 等）に戻す。
- 詳しい約束は `AGENTS.md`、検証ノートは `test/KitchenSink.md`。
