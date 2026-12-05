---
version: alpha
name: Sumi / rust-svelte-template
description: SumiとKinariを使うWebツールの共通デザイン原本。
colors:
  primary: "#9a6a00"
  accent: "#9a6a00"
  accent-subtle: "rgba(154, 106, 0, 0.10)"
  surface: "#faf6ef"
  surface-raised: "#fffdf8"
  on-surface: "#3a2f28"
  muted: "#6f6257"
  border: "#e3d9c9"
  scrim: "rgba(58, 47, 40, 0.4)"
  link: "#14506e"
  danger: "#9c2b1d"
  danger-subtle: "#f9e9e4"
  wash-base: "#f6efe0"
  wash-raised: "#faf4ea"
  hover-1: "rgba(154, 106, 0, 0.10)"
  hover-2: "rgba(154, 106, 0, 0.16)"
typography:
  title:
    fontFamily: system-ui
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: system-ui
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
  caption:
    fontFamily: system-ui
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
rounded:
  sm: 6px
  md: 8px
  lg: 12px
  full: 9999px
spacing:
  sp-1: 4px
  sp-2: 8px
  sp-3: 12px
  sp-4: 16px
  sp-5: 24px
components:
  app-header:
    backgroundColor: "{colors.wash-base}"
    textColor: "{colors.on-surface}"
    height: 48px
  sub-header:
    backgroundColor: "{colors.wash-raised}"
    textColor: "{colors.on-surface}"
    height: 40px
  hairline:
    backgroundColor: "{colors.border}"
    height: 1px
  card:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 10px
  button:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 8px
  button-hover:
    backgroundColor: "{colors.hover-1}"
  button-pressed:
    backgroundColor: "{colors.hover-2}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface-raised}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 8px
  button-quiet:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 8px
  button-danger:
    backgroundColor: "{colors.danger-subtle}"
    textColor: "{colors.danger}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 8px
  button-danger-hover:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.surface-raised}"
  icon-button:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.sm}"
    size: 36px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 8px
  modal:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: 16px
  modal-scrim:
    backgroundColor: "{colors.scrim}"
  radio-selected:
    backgroundColor: "{colors.accent-subtle}"
    rounded: "{rounded.sm}"
  link:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.link}"
  error-banner:
    backgroundColor: "{colors.danger-subtle}"
    textColor: "{colors.danger}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 8px
  spinner:
    textColor: "{colors.accent}"
    size: 18px
  badge:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px
---

# rust-svelte-template

## Overview

Sumi familyの共通デザイン原本と、動くRust + Svelteのひな形を提供する。
日常的に使う道具として、内容を主役にし、操作部品は必要な場所に置く。
情報を足す前に、既存の表示で分かるか、操作時だけ示せば足りるかを判断する。

派生製品は本書を取り込み、目的・画面・データに合わせて編集する。
アクセントの明暗の組と `rust-svelte-template:theme` の保存キーは製品固有に変える。
採用後は各製品のroot DESIGN.mdを正とし、原本の更新を自動で上書きしない。
使わない部品や説明例を残さず、外部の文書なしで実装判断ができる規則を残す。
本書は意匠の規則を持ち、画面ごとの文言や情報アーキテクチャの並びを固定しない。

## Visual Atmosphere & Density

Sumi（暗色）とKinari（明色）は、毎日使う実用道具として静かで迷わない視認性を目指す。
装飾のためのグラデーション・強い影・常時アニメーションを排し、対象・状態・主操作の区別を最優先する。

画面の密度は用途に応じて3段階で選ぶ。

- **ゆったり**: 読了・設定・単一項目の詳細（カードやセクション間の余白を広めに取る）。
- **標準**: 日常的な一覧閲覧や検索（1列カード一覧、カード群＋ツールバー）。
- **高密度**: 多数の項目の比較・管理・ログ確認（1px区切り線リスト、密な表）。

余白は階層がひと目で分かる比率を保つ（項目内 4〜8px < 項目間 12px < セクション間 24px）。
複数のグループや階層がある画面では、単一背景へ境界も段差もなくベタ積みしない。
中密度の塊は `surface-raised` の面段差と1px枠（カード）で括り、高密度の行一覧は `border` の1px区切り線（divider）と行間で区切ってカード枠を重ねすぎない。

## Colors

暗色はSumi、通常画面の明色はKinariとする。Sumiから設計し、両方で検証する。
Washiはe-paperを実際に扱う派生製品がKinariと置き換える。2つの明色テーマを重ねない。
色は `client/src/global.sass` のCSS変数を使う。frontmatterはKinariの値を持つ。

| 役割 | Kinari | Sumi |
|---|---|---|
| surface | #faf6ef | #191919 |
| surface-raised | #fffdf8 | #232323 |
| on-surface | #3a2f28 | #e6e6e6 |
| muted | #6f6257 | #9a9a9a |
| border | #e3d9c9 | #333333 |
| accent / primary | #9a6a00 | #e0a800 |
| accent-subtle | rgba(154,106,0,.10) | rgba(224,168,0,.15) |
| link | #14506e | #7fdbff |
| danger | #9c2b1d | #ff6b6b |
| danger-subtle | #f9e9e4 | #3a1a1a |
| scrim | rgba(58,47,40,.4) | rgba(0,0,0,.6) |
| wash-base | #f6efe0 | #232323 |
| wash-raised | #faf4ea | #191919 |
| hover-1 | rgba(154,106,0,.10) | #333333 |
| hover-2 | rgba(154,106,0,.16) | #3d3d3d |

`primary` はlint用に `accent` と同値を持つ。製品の色名はaccentを使う。
背景・補助情報・通常操作は無彩色を基本とする。Kinariでは表の淡い色を許す。
帯にはwash、ホバーにはhoverの変数を使い、accent-subtleを直接流用しない。
アクセントは主操作・フォーカス・小さな選択表示・処理中のスピナーに使う。
塗りつぶす主操作は画面に最大1つとし、領域を分けて増やさない。
大きな選択行は背景の濃淡で示し、強いアクセントの面と縁取りを重ねない。
小さなラジオの選択表示にはaccent-subtleを使える。

副アクセントは、主アクセントと異なる持続的な役割がある場合だけ製品側で定める。
分類などのデータ色は操作の色と分け、製品側で用途を定める。
色の意味は文字・形・アクセシビリティ属性でも示す。
両テーマでWCAG 2.2 AAのコントラスト比を保つ（通常文字は4.5:1以上、大文字・UI部品・境界・フォーカス指標は3:1以上）。主ボタンの文字色はsurface-raisedとする。

### テーマの状態

`:root` をSumiの値と `color-scheme: dark` にする。
`data-theme="light"` でKinari、`data-theme="dark"` でSumiを明示指定する。
自動では属性と保存キーを削除し、OSの `prefers-color-scheme` に従う。
Kinariの明示指定とOS委任は同じSass mixinから出力し、`color-scheme: light` を設定する。
設定はlocalStorageへ保存し、初回描画前に適用する。状態をコンポーネント内だけに保持しない。

## Typography

書体はsystem-uiとし、Webフォントを追加しない。サイズ・太さ・行高はfrontmatterの5役割を使う。
タイトルは1行で省略し、本文は16px以上とする。補助文は14px、ラベルは15px、注記は12pxを使う。
注記はデータ色を持つ場合を除いてmutedとする。
見出し・小見出し・項目名・本文・補足メタはサイズ・太さ・色・区切り線で階層を分け、独自サイズを増やさず、小見出しと項目の補足文を同じサイズ・同じ色に潰さない。

日付・時刻・件数・容量・ポート番号・進捗率など比較や更新が起きる数値には等幅数字（`font-variant-numeric: tabular-nums`、共有クラス `.tabular-nums`）を使う。

## Layout

### 内容と補助情報・空間予算

一覧や本文を最初の画面で見せる。現在地・選択対象・件数が既存の表示で分かるなら、説明帯を追加しない。
検索・主要操作は見出しの近くへまとめ、ヘルプ・確認・詳細説明は必要な操作から開く。
異常時の通知は必要だが、通常時に空の通知領域を予約しない。
同じ状態・数値・警告を固定帯と本文、または同じ行の中で重複表示したり表現を食い違わせたりしない。

固定ヘッダー／固定帯は原則1行（40〜48px）に収める。通常窓で画面高さの15%超、最小窓で25%超を固定帯で占有しない。
常時変化しない情報（「最新です」の常駐など）や初回限りの長文説明を固定帯に常設しない。

性質や利用頻度の異なる関心事（日常操作・大量一覧・更新管理・設定など）が3系統以上ある場合や縦に長大になる場合は、1本の縦スクロールへ詰め込まず、タブ・サイドバー・設定ビュー・開閉で分ける。
部品の配置は空きスペースではなく意味のまとまりで決める。

縦方向はページの通常スクロールを使う。表の列見出しも行と一緒に流す。
固定見出しのための内側縦スクロール、高さ制限、残り高さの計算を標準の一覧へ持ち込まない。
狭幅の表は必要な横スクロールだけを表内へ収める。
一覧の各行は、狭幅でも項目名の長さによって横並びと縦積みが混在しない構造にする。
カード向けの幅を密な表や全画面の画像へ適用しない。製品ごとの用途をroot DESIGN.mdで定める。

### 標準レイアウト型

派生製品は関心事の数と密度に合う型を次から選び、`client/src/global.sass` の共有レシピを必要分だけ取り込む。

1. **1列カード一覧（ひな形既定）**: 単一コレクションの閲覧・検索向け。`.content`（最大720px）に `surface-raised` のカードを縦に積む。
2. **1行固定ヘッダー＋タブ**: 日常操作・一覧・設定など2〜4系統の関心事を切り替えるツール向け。1行のタブ帯（`.tabs` / `.tab`）を置き、選択中タブを `aria-selected="true"` と2pxのaccent下線で示す。
3. **カード群＋ツールバー**: 状態カードやサマリーと絞り込み・操作を併設する画面向け。`.toolbar` に検索・絞り込みと単一の主操作をまとめ、狭幅では素直に折り返す。
4. **区切り線リスト・密な表**: 多数項目の比較・管理向け。高密度一覧は `.divider-list`（1pxの下境界）、複数列の比較は `.content.content-wide` 内の `.table-scroll` と等幅数字を使う。
5. **セクション付き設定**: 複数設定項目を扱う画面向け。`.settings-section` で見出し（太字・`on-surface`・下線）と項目群を24px間隔で区切り、主操作を1つに絞る。

### ひな形の画面構成

- app headerは全幅・高さ48px・stickyとし、wash-baseと1pxの下境界を使う。
  左にホームへ戻るアプリ名、右に36pxのメニューボタンを置く。リンクはアプリ名だけとする。
- 詳細のsub-headerは高さ40pxで、wash-raisedと1pxの下境界を使う。
  現在の項目名だけを1行で示し、ボタンやリンクを置かない。既存のheader下への固定を保つ。
- 本文は通常の文書フローで続く。mainに独立した縦スクロール領域を作らない。

これらの既存headerは、表の列見出しとは別の部品である。
ブレークポイントは768px。カード・本文の列は中央配置で最大720pxとする。
左右の余白は12px、上下は狭幅16px・広幅24pxとする。幅320px以上でページを横にはみ出させない。
余白は4/8/12/16/24pxを使う。カード内10px、通常ボタンの横14pxは部品固有の値とする。

## Elevation & Depth

階層は面の濃淡と1pxの境界で示す。
影はメニューとモーダルの `0 8px 32px rgba(0,0,0,.25)` だけに使う。
フォーカスは共通の `:focus-visible` に2pxのaccent色の輪郭と2pxの間隔を設ける。
ブラウザ既定の輪郭を抑止する場合も、この可視リングを残す。

## Shapes

角丸は小部品6px、カード8px、モーダルとメニュー12pxとする。
9999pxは件数と状態のバッジだけに使う。同じ操作部品で角丸を混ぜず、円形ボタンを作らない。

## Components

### アイコン

`client/src/lib/Icon.svelte` を辞書の正とする。絵文字や文字記号をアイコンの代わりに使わない。
SVGは24×24、currentColorの2px線、丸い端と角、通常は塗りなしとする。
サイズは1.2emで文字の基準線にそろえる。filled版は同じ形状を塗り、状態は属性でも示す。
列挙には `ICON_NAMES` を使い、別の手書き一覧を作らない。未使用だけを理由に辞書項目を削らない。
汎用的な追加は原本の辞書へ採用し、派生製品が明示的に取り込む。実行時依存やsubmoduleは不要。

### メニューとテーマ設定

メニューは右上のボタンに接するドロップダウンとする。
上端をheader下端、右端をボタン右端へそろえる。最小幅180px、1pxの枠と12pxの角丸を使う。
背景はsurface-raised、項目は全幅の行とし、余白は上下8px・左右12pxを使う。
メニューにscrimは付けない。背面の透明な閉じるボタンで外側クリックを受ける。
Escでも閉じ、フォーカスをメニューボタンへ戻す。開閉は `aria-expanded` に反映する。
先頭は「テーマ設定」、以降は製品の画面リンクとする。ホーム項目は重複するため置かない。

テーマ設定は中央のモーダルで開く。
自動・ライト・ダークの3つのラジオにmonitor/sun/moonのアイコンを使う。
ラジオグループはWAI-ARIA APGに従い、選択中項目のみ `tabindex="0"`（他は `-1`）とし、矢印キー（上下左右）とHome/Endで移動・選択できる。
選択は即時反映し、確認できるようモーダルを閉じない。
閉じるボタン・Esc・scrimで閉じ、メニューボタンへフォーカスを戻す。

### 一覧と詳細

ホームは名前と更新日時を示すカードの1列一覧とする。
カードはsurface-raised、1pxの枠、8pxの角丸、10pxの内側余白、8pxの間隔を使う。更新日時は等幅数字（`tabular-nums`）で揃える。
各カードから項目の詳細へ移動できるようにする。
ラベル付きの検索欄「名前で検索」は入力中に、大文字小文字を区別しない部分一致で絞り込む。
Enterや送信は不要。消去で全件へ戻し、タブが再表示された際の再取得でも検索文字を保つ。
検索アイコンは装飾として隠し、フォーカスや操作を持たせない。

一覧の `data-state` はloading/empty/error/successとする。
読込中は控えめな14pxの文字とスピナーを `role="status"` で示す。
空の説明と取得失敗を区別し、失敗時にはdanger色の説明（`role="alert"`）と主操作の再試行ボタン（`.btn-primary`）を示す。
空状態や初回未導入状態は長文ガイドを並べず、短い状態と次の一手で導く。
検索の不一致を「一致する項目がありません」と `role="status"` で示し、データ自体が空の場合と区別する。
詳細はタイトルの下に概要・状態・更新日時（`tabular-nums`）・本文を置き、読込失敗時は一覧と同様に `role="alert"` と再試行ボタンを示す。状態は枠付きの控えめな注記バッジとする。
各画面はURLを持ち、再読込で同じ画面に戻る。

アイコン辞書の詳細は、通常項目の下に非操作の一覧を置く。
`ICON_NAMES` の各アイコンを36px四方・1px枠・6px角丸で示し、下に注記サイズの名前を置く。
8pxの間隔で折り返し、buttonやaにせず、Tab移動へ入れない。

### 入力と操作部品

ボタンは視覚的重みを次の4階層で分け、共有クラス（`client/src/global.sass`）を使う。

- **Primary（`.btn.btn-primary`）**: 画面に**最大1つ**の主操作。accent塗り・surface-raised文字。領域を分けて2つ以上に増やさず、主操作がある画面で0個にもしない。
- **Secondary（`.btn`）**: 通常の副操作。surface-raised背景・1px枠・6px角丸・上下8px/左右14pxの余白（最小高さ36px）。ホバーはhover-1、押下はhover-2。
- **Quiet（`.btn.btn-quiet` / `.icon-btn`）**: 低頻度・補助・アイコン操作。透明背景・枠なし・muted文字（アイコンはon-surface）、ホバーでhover-1。
- **Destructive（`.btn.btn-danger`）**: 削除・停止・初期化など影響の大きい操作。danger-subtle背景・1pxのdanger枠・danger文字とし、ホバーでdanger背景・surface-raised文字へ切り替える。Primaryの塗り面と競合させない。

ライフサイクル上排他な操作は1スロットで切り替える（例: 導入→起動⇄停止、取得⇄中止）。
1行に同格の枠ボタンを4個以上並べず、一覧の各行に常設する操作は原則1〜2個に絞る。
一時的に押せない単発操作は無効化して位置を保つが、不透明度50%だけに頼らず破線枠・`cursor: not-allowed`・ホバー無効化を併用する。
現在の状態で意味を持たない操作を無効ボタンのまま初期画面や一覧の各行へ3個以上並べない。

- 操作部品のターゲットサイズはWeb最小24px・標準36px以上（タッチ向け選択肢は44px以上）を保つ。
- 入力欄はsurface、1px枠、6px角丸、本文サイズとする。
  可視 `<label>` を上にmutedの注記で置き（placeholderをラベル代わりにしない）、フォーカスはaccent色の枠と共通リングを使う。
- モーダルは中央配置、12px角丸、16px余白とscrimを使う。
  閉じるボタン・Esc・scrimで閉じ、フォーカストラップは到達可能な要素（disabledと `tabindex="-1"` を除く）だけを循環し、閉じた後にトリガーへフォーカスを戻す。内容は内部でスクロールできる最大80dvhとする。
- 動きは150ms以下の高さ・透明度の変化とスピナーに限る。
  `prefers-reduced-motion: reduce` では両方を止める。

## Anti-Patterns

- 固定ヘッダー／固定帯を2段以上に増やし、通常窓の高さ15%超・最小窓の25%超を占有すること。
- 主操作がある画面でPrimaryを0個にして全員同格の枠ボタンで並べる、または2個以上に乱立させること。
- 1行に同格の枠ボタンを4個以上並べる、または一覧の各行へ常設ボタンや無効ボタンを3個以上羅列すること。
- 複数グループがある画面を、カード段差・1px区切り線・余白比率のいずれもなく単一背景へベタ積みすること。
- セクション小見出しと項目の補足文を同じサイズ・同じ色で同化させること。
- 固定帯と本文、または同じ行の中で同じ状態・数値・警告を重複・矛盾表示すること。
- 性質や頻度の異なる3系統以上の関心事を1本の縦スクロールへ継ぎ足し続けること、空きスペースに無関係なボタンを置くこと。
- 狭幅の一覧で項目名の長さにより横並びと縦積みが混在する崩れを放置すること。
- 製品トークン外の生hex・任意px・Webフォント・過剰な影やグラデーション・絵文字アイコンを持ち込むこと。

## Verification

実装はSassの字下げ構文を使い、normalize.cssを先に読み込む。
変数の接頭辞は色が `--c-*`、余白が `--sp-1..5`、文字が `--fs-xs..xl`、角丸が `--radius-*` とする。
`designmd lint` は形式を検査する。UIへの適用は実ブラウザで次を確認する。

- 同じデータ・画面サイズで変更前後を比べ、主要情報の面積と見える件数、固定帯の占有率、境界とグルーピング、ボタン階層と密度、重複・矛盾、色の強さを確認する。
  新機能が動いても、重複情報や強い装飾、Anti-Patterns該当で主役が隠れたら修正する。
- 明暗、320px以上の狭幅、長い名前、空、読込、失敗（`role="alert"`と再試行）、検索、キーボード（Tab循環・ラジオの矢印キー・Esc）を変更範囲に応じて確認する。
- 数値・日付・件数に等幅数字（`tabular-nums`）が適用され、両テーマで通常文字4.5:1・UI部品3:1以上のコントラストが保たれていることを確認する。
- Sumiの背景色をrgb(25,25,25)にする。Kinariではrgb(250,246,239)となる。
  明示指定がOSより優先され、自動へ戻すと属性と保存キーが消える。
- 375pxのheaderの操作対象はアプリ名とメニューボタンの2つだけとする。
  メニュー開閉時も横にはみ出さず、パネルの位置は指定する端と±1px以内で一致する。
- カード・アイコン・フォーカスの寸法、各状態、メニューとモーダルの閉じ方を部品規則と照合する。
  辞書の表示件数は `ICON_NAMES` と一致し、操作できない項目はフォーカスを持たない。

通常フローと余白は `App.svelte` と `global.sass` の `.content` が所有する。
密な表は `.content.content-wide` 内の `.table-scroll` にsemantic tableを置く。
表の最小幅640pxは採用例であり、派生製品の列に合わせて変更する。
表の例は画面の試験 (`tests/page.rs`) が同じstyleの下に組むだけで、本番ビルドへ含めない。
派生時は必要なstyleと検証を明示的に取り込み、製品のデータと操作で確認する。

`cargo test --test page` はChromium (Chrome for Testingのheadless shell) でHomeと表を測る。
1440×900・1280×720・375×812・320×640の明暗で、本文の内部縦スクロール余地0px、
ページの横はみ出し0px、wheelで行と列見出しが流れることを確認する。
100件のfixtureでカード先頭160px以内・完全可視7件以上、表先頭65px以内・15行以上を最低基準とする。
カードの160pxは48pxのheader・検索欄・余白を含む実測に基づく。
表の65pxはheaderを含まない試験用の表の余白と列見出しだけの実測に基づく。
派生製品は実際のheader・検索欄などを含めて測り直し、その画面の基準を定める。
通常状態の情報追加でこの領域を削る場合は、説明の重複を先に見直す。
