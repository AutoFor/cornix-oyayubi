# Excel レイヤー早見表

Excel 専用のショートカット（Fキー・Ctrl/Alt 組み合わせ・リボンのキーヒント）を左右両手に
1つのレイヤー（L6 = Excel）にまとめたもの。定義は `config/cornix.keymap` の `excel_layer`。

見やすい図: [docs/excel-layer.html](../excel-layer.html)（GitHub Pages: https://autofor.github.io/cornix-oyayubi/excel-layer.html ）

## 入り方・戻り方

- **入る**: Base の右手最下段・左端（以前の L2 の位置）
  - タップ → Excel レイヤーに固定
  - 押している間 → その間だけ Excel レイヤー
- **戻る**: Excel レイヤーで同じキー（右手最下段・左端の「Base / 文字」）をタップ
- **一時的に文字を打つ**: Excel レイヤーのまま同じキーを押している間だけ、普通の文字入力
  （L7 = ExcelABC）になる。離すと Excel に戻る
- 記号レイヤー（L2）は Base の右手最下段・**左から4番目**へ移動した

## 配置

```
左手                                                右手（H J K L = ← ↓ ↑ →）
(空き)  F2編集  F4($)  (空き)  前シート  次シート      A1へ   PgDn   PgUp   最後へ   Del   BSpc
(空き)  A+Ent   (空き) (空き)  (空き)    列幅         ←      ↓      ↑      →        Tab   Enter
Shift*  日付    枠固定 フィルタ 下へコピー Σ合計       行選択 列選択 元に戻す やり直し 検索  置換
Esc/Win 書式    Alt*   Ctrl*  挿入      削除          Base*  =      (      )        ,     :
```

`Base*` = タップで Base に戻る / 押している間だけ普通の文字入力

## 数式の入れ方（例: `=VLOOKUP(A2,B:D,2,0)`）

- 右親指の同じキーを押しながら、もう一方を打つ
  - Base のまま打つ（おすすめ）: 文字はそのまま、数字は NumNav、`= ( ) , :` だけ右親指キーを押しながら
  - Excel に固定して打つ: `= ( ) , :` はそのまま、文字だけ右親指キーを押しながら。
    数字は Excel レイヤーに無いので、数字が入る数式は Base で打つ
- `=VLO` まで打って **Tab**（右手2段目、→ の右）で、Excel が `VLOOKUP(` まで補完する
- 数式の編集中に矢印キー（右手の H J K L）でセル参照を選べる。**F4** で `$` の付け外し
- 検索の型は `FALSE` の代わりに `0`（完全一致）でよい

## 一覧

| 表示 | 送るキー | 内容 |
|---|---|---|
| F2編集 | F2 | セルを編集モードにする |
| F4($) | F4 | 数式の参照を絶対/相対に切り替え（編集中以外は直前の操作の繰り返し） |
| 前シート / 次シート | Ctrl+PgUp / Ctrl+PgDn | シートの切り替え |
| A+Ent | Alt+Enter | セル内で改行 |
| 列幅 | Alt → H → O → I | 列の幅の自動調整（マクロ） |
| 日付 | Ctrl+; | 今日の日付を入力 |
| 枠固定 | Alt → W → F → F | ウィンドウ枠の固定 / 解除（マクロ） |
| フィルタ | Ctrl+Shift+L | フィルターのオン / オフ |
| 下へコピー | Ctrl+D | 上のセルを下へコピー |
| Σ合計 | Alt+Shift+-（= Alt+=） | オート SUM |
| 書式 | Ctrl+1 | セルの書式設定 |
| 挿入 / 削除 | Ctrl+Shift+;（= Ctrl++） / Ctrl+- | 行・列・セルの挿入 / 削除 |
| A1へ / 最後へ | Ctrl+Home / Ctrl+End | A1 / データの最後のセルへ |
| PgDn / PgUp | PgDn / PgUp | 1画面下 / 上へ |
| Del | Delete | セルの内容を消す |
| 行選択 / 列選択 | Shift+Space / Ctrl+Space | 行全体 / 列全体を選択（行選択は日本語入力オンだと効かないことがある） |
| 元に戻す / やり直し | Ctrl+Z / Ctrl+Y | |
| 検索 / 置換 | Ctrl+F / Ctrl+H | |
| = | Shift+-（JIS） | 数式の開始 |
| ( ) | Shift+8 / Shift+9（JIS） | かっこ |
| , : | , / :（JIS） | 引数の区切り / 範囲の指定 |

- **Ctrl\***（左親指）: 押している間は左手が文字になる。Ctrl を押したまま C でコピー、V で貼り付け。
  右手の H J K L は矢印のまま（Ctrl+矢印 が使える）
- **Alt\***: タップすると Alt を送って文字入力モード（L9 = ExcelAlt）。`H O I` などキーヒントをそのまま打てる。
  終わったら Alt\* をもう一度タップ、右親指、または Esc で Excel に戻る。押しっぱなしなら Alt + 文字
- Esc は左下の Esc/Win をタップ。ドロップダウンを開く（Alt+↓）は Alt\* を押しながら ↓
- 矢印（右手 H J K L）は Ctrl\*（左親指）や Shift（左小指）と同時押しで、端への移動（Ctrl+矢印）や
  範囲選択（Shift+矢印 / Ctrl+Shift+矢印）になる
- 記号は **Windows の JIS 配列**前提
- マクロ（列幅・枠固定）はリボンのキーヒントを順に押すだけなので、
  日本語版 Excel でもそのまま動く。IME がオンでも動作する

## 注意

- ZMK Studio で Base の同じ位置を変更していると、Studio 側の設定が優先されて
  このキーマップの変更が反映されない。書き込み後は Studio で **Export keymap** してから
  **Restore Stock Settings** を実行すると、キーマップファイルの内容に揃う
- このキーマップには ZMK Studio 用の空きレイヤー枠（`extra1` / `extra2`）を2つ用意してある。
  Studio の「レイヤー追加」でここに自分用のレイヤーを作れる
