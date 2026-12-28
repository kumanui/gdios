# GDIの取扱説明書

注意: 画面が激しく動き、色が変わります。光や動きに敏感な人は使わないでください。気分が悪くなったら、すぐに停止してください。

## 使い方
1. メモ帳などでコマンドを書き、`名前.gdi` として保存します（文字コードはUTF-8）。
2. デスクトップを右クリックして「新規作成(パソコンから参照する)」で追加します。
3. 追加したアイコンをクリックすると実行されます。
4. 「停止」ボタンかEscキーで止まります。

ファイルを書き直したときは、もう一度追加してください（古いアイコンは右クリックで削除できます）。
エフェクトはデスクトップの見た目をコピーした画面で動くだけで、ファイルは壊れません。

## 書き方
1行に1コマンドです。`#` で始まる行はメモになります。
エフェクトは書いた時点で有効になり、`wait` の間ずっと動きます。複数を重ねられます。
`wait` がないと、止めるまで動き続けます。

## 制御コマンド
| コマンド | 意味 |
|---|---|
| `wait 秒` | 指定した秒数だけ待つ |
| `off 名前` | そのエフェクトを止める |
| `off all` | 全部止める |
| `reset` | 画面を元に戻す |
| `clear 色` | 画面を塗りつぶす（例: `clear blue`） |
| `speed 数` | 1秒あたりのコマ数（1〜60、初期値30） |
| `repeat` | 最初から繰り返す |

## エフェクト
数値は省略できます。

| コマンド | 効果 |
|---|---|
| `melt 8` | 画面が溶ける |
| `shake 10` | 揺れる |
| `tunnel 20` | トンネル |
| `zoom 10` | 拡大し続ける |
| `wave 15` / `vwave 15` | 横 / 縦に波打つ |
| `slice 8` | 横にずれる |
| `blocks 6` | 画面の一部が飛び散る |
| `scrollx 6` / `scrolly 6` | 横 / 縦に流れる（負の数で逆向き） |
| `rotate 3` | 回転 |
| `spiral 4` | 渦巻き |
| `skew 3` | 斜めに歪む |
| `mirror` / `flip` | 左右 / 上下反転 |
| `invert` | 色の反転 |
| `xor` | ランダムな色で反転 |
| `tint 色` | 色をかぶせる（例: `tint red`） |
| `hue 15` | 色相が変わる |
| `gray` | 白黒 |
| `blur 2` | ぼかし |
| `pixel 8` | モザイク |
| `noise 100` | カラーノイズ |
| `rect 3` / `circle 3` / `triangle 3` | 四角 / 丸 / 三角をばらまく |
| `line 5` | 線をばらまく |
| `ring` | 虹色の輪が広がる |
| `text 3 文字` | 文字をばらまく |
| `icon 3 ⚠️` | 絵文字をばらまく |
| `bounce 1 ⚽` | 絵文字が跳ね回る |

`mirror`、`flip`、`invert`、`xor`、`tint`、`reset`、`clear` は、目への負担を減らすため、まとめて1秒に2回までです。

## 画像を使う
先に画像ファイル（png、jpg、gif、webp、svgなど）をデスクトップに追加します。GDIにはファイル名をそのまま書きます。空白を含む名前は `"my pudding.jpg"` のように囲みます。GIFはアニメーションしないことがあります。

| コマンド | 効果 |
|---|---|
| `pudding.jpg` | 中央に表示 |
| `show 1 pudding.jpg` | 中央に表示（数は大きさ） |
| `fill pudding.jpg` | 画面いっぱいに表示 |
| `tile 120 pudding.jpg` | 敷き詰める（数は1枚の大きさ） |
| `spin 6 pudding.jpg` | 回転する |
| `image 3 pudding.jpg` | ばらまく |
| `wallpaper pudding.jpg` | 壁紙にする（`wallpaper off` で解除） |
| `seticon test.gdi pudding.jpg` | test.gdiのアイコンを画像にする（`seticon test.gdi off` で解除） |

`icon`、`bounce`、`orbit`、`pulse`、`fall` は、絵文字の代わりに画像名も使えます（例: `bounce 5 pudding.jpg`）。
`wallpaper` と `seticon` の設定は、再読み込みしても残ります。この2つだけのGDIは、停止ボタンを出さずにすぐ反映されます。

## 追加エフェクト
| コマンド | 効果 |
|---|---|
| `rain 80` / `snow 60` | 雨 / 雪 |
| `fall 15 🍮` | 絵文字や画像が降る |
| `matrix 60` | 文字の雨 |
| `stars 80` | 星が飛んでくる |
| `firework 2` | 花火 |
| `orbit 6 🌙` | 円を描いて回る |
| `pulse 1 ❤️` | 脈打つ |
| `center 1 文字` | 中央に白い文字を出す（数は大きさ） |
| `quad` | 4分割 |
| `kaleido` | 万華鏡 |
| `lens 120` | 動く虫めがね |
| `glitch 6` | 映像の乱れ |
| `gravity 6` | 画面が垂れ落ちる |
| `sepia` | セピア色 |
| `bright 105` / `contrast 110` | 明るさ / コントラストが変わる |

## さらに追加したエフェクト
| コマンド | 効果 |
|---|---|
| `popup 1 文字` | エラー風の小窓が増える |
| `cursor 5` | 偽のカーソルが飛び回る |
| `marquee 6 文字` | 流れる帯 |
| `type 1 文字` | 文字を1文字ずつ打つ（数は速さ） |
| `percent 1` | 進行バー（数は速さ） |
| `bubble 20` | 泡 |
| `confetti 60` | 紙吹雪 |
| `tornado 60` | 竜巻 |
| `sine 80` | 波の線 |
| `dna 80` | 二重らせん |
| `laser 3` | レーザー |
| `grid 40` | 流れる格子 |
| `orb 80` | 色を反転する玉 |
| `spotlight 120` | 周りが暗くなる光の輪 |
| `fade 5` | だんだん暗くなる |
| `shatter 6` | 画面が割れて散る |
| `swap` | 左右を入れ替える（1秒に2回まで） |
| `shrink 2` | 画面が縮む |
| `roll 6` | 段ごとに左右へ流れる |

## 削除
アイコンを右クリック（スマホは長押し）して「削除」を選びます。

## サンプル
```
# sample.gdi
text 2 こんにちは
circle 2
wait 3
off all
melt 8
wait 4
off melt
tunnel 20
hue 20
wait 4
off all
reset
wait 1
repeat
```

画像のサンプル（pudding.jpgを追加しておく）:
```
wallpaper pudding.jpg
bounce 4 pudding.jpg
snow 40
wait 8
off all
```
