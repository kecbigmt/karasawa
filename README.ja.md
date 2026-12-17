![Karasawa の左手24キーを等高線で描いた鳥瞰図](karasawa.png)

[English](README.md) · [3Dプレビュー](https://kecbigmt.github.io/karasawa/preview.html) · [STL一覧](stl/) · [CC BY-NC 4.0](LICENSE)

# Karasawa

**[v0.1.0](https://github.com/kecbigmt/karasawa/releases/tag/v0.1.0)** · Pre-release · [ZIPをダウンロード](https://github.com/kecbigmt/karasawa/releases/download/v0.1.0/karasawa-v0.1.0.zip)

Karasawa は、カラムスタッガード配列のために設計したロープロファイルキーキャップです。

指の動きにもっとも自然にフィットする形を追求しました。指を伸ばしたり曲げたりした先では天面を高くし、隣の列へ指を滑らせるところではキーの縁を低くしています。

**Cornix LP との互換性を想定した試作版です。**

## プロファイル｜前後の形

ホーム段から指を動かす方向に合わせて、天面の傾きといちばん高い位置を変えています。

![4種類の側面と前後の断面。天面中央の高さは Normal 5.00 mm、Tilted 5.68 mm、Thumb 5.93 mm、Crest 7.13 mm。](shapes.png)

| 形 | 使う場所 | 天面の特徴 |
|---|---|---|
| Normal | ホーム段 | 中央を前後にたどるとほぼ水平。F・J にはバー付きの Normal Homing を使います。 |
| Tilted | 上段・下段 | ホーム段から離れるほど傾きが急になります。下段では180°回して使います。 |
| Thumb | 親指 | Tilted より手前が低く、中央から奥までほぼ一定の傾きで上がります。 |
| Crest | 最下段の修飾キー・矢印キー | 奥の縁の少し手前に山を設け、ホームポジションを保ったまま指先を使わずに押せるようにしました。 |

## バリエーション｜左右の形

1本の指で隣り合う2列を担当するところでは、指が越える内側の縁だけを低くしました。

![Normal の3種類。Spread は両側、Verso は左側、Recto は右側の縁が高い。Verso と Recto を並べると、平らな側が向かい合う。](variants.png)

**Spread** は両側に縁があり、1個でひとつのくぼみになります。**Verso** は左に、**Recto** は右に縁が残ります。本の見開きのように左に Verso、右に Recto を置くと、平らな側が向かい合います。

## レイアウト例

![左手の配置図。上段と下段は Tilted、ホーム段は F のみ Normal Homing で残りは Normal。最下段は Crest、親指は Thumb。](left-half.png)

**キーの色はプロファイルを、キー名の下の文字はバリエーションを表しています。** 例えば、黄色の F は [NormalHomingVerso.stl](stl/NormalHomingVerso.stl)、その右の G は [NormalRecto.stl](stl/NormalRecto.stl) です。図の文字と色は配置の目印で、モデルは無刻印です。

[3Dプレビュー](https://kecbigmt.github.io/karasawa/preview.html)では、ドラッグで左手の配列を回転できます。「等高線」をオンにすると、段ごとの高さや稜線のつながりを確認できます。

## ファイルと印刷

普段使いには **Fast** がおすすめです。手触りはどちらもほとんど変わりません。細かな積層痕をできるだけ目立たなくして、見た目にもこだわりたい方は **Fine** を選んでください。

| プロジェクト | Fast（0.08 mm） | Fine（0.06 mm） |
|---|---|---|
| FirstPair（F・G） | [54分・2.49 g](FirstPair-fast.3mf) | [1時間20分・2.51 g](FirstPair-fine.3mf) |
| Karasawa（48個の合計） | [24時間18分・73.74 g](Karasawa-fast.3mf) | [35時間27分・74.33 g](Karasawa-fine.3mf) |

Karasawa は **6個ずつ8枚** に分けています。必要なプレートを1枚ずつ印刷してください。1枚あたりの目安は Fast で約2時間55分〜3時間19分、Fine で約4時間16分〜4時間49分です。

| 左手 | 右手 | 使う指・位置 |
|---|---|---|
| 01 | 05 | 人差し指（Index） |
| 02 | 06 | 中指・薬指（Middle and Ring） |
| 03 | 07 | 小指（Pinky） |
| 04 | 08 | 最下段・親指（Crest and Thumb） |

キー数が少ない配列では、Bambu Studio のオブジェクト一覧で不要なキーを削除してからスライスしてください。各キーに位置と部品名を付けています。FirstPair を印刷済みなら、01 の `F - NormalHomingVerso` と `G - NormalRecto` を削除すると、残りの4個だけを印刷できます。

時間と材料は Bambu Studio 02.09.02.65 での見積もりです。通常のタイムラプス撮影には対応していません。

Karasawa は現在試作段階です。印刷環境や材料、設定によって、仕上がりやスイッチへのはまり具合は異なります。全数を印刷する前に、FirstPair での確認をおすすめします。

### 印刷環境の例

以下は作者が試作で使った環境と設定です。別のプリンターや材料を使う場合は、お手元の環境に合わせて調整してください。

| 項目 | 試作に使用したもの |
|---|---|
| プリンター | Bambu Lab A1 |
| ノズル径 | 0.2 mm |
| フィラメント | Bambu Lab PLA Matte |
| ビルドプレート | Bambu Cool Plate SuperTack |

### 印刷設定の例

| 項目 | Fast | Fine |
|---|---:|---:|
| 積層ピッチ | 0.08 mm | 0.06 mm |
| 外壁速度 | 30 mm/s | 20 mm/s |
| 外側ブリム幅 | 5 mm | 8 mm |
| サポート | ツリー（自動） | ツリー（自動） |

別のプリンターで印刷する場合は、[STL](stl/) を mm 単位で読み込み、**45°倒した向きのまま**ツリーサポートを有効にしてください。FirstPair 内の `_rot90` はプレート上の回転を表します。

底面は18 mm角、十字穴の幅は全種類1.28 mmです。印刷の向きによってはまり具合が変わります。きついときは無理に押し込まないでください。

### 両手分の部品と取り付け向き

**文字キーの下段だけ180°回し、高い縁を手前に**します。表は回転前の部品名です。例えば V は T と同じ TiltedRecto を使うので、装着後は左側に縁が来ます。F・J のバーは手前に、Thumb・Crest の高い側は奥に向けます。

| 部品 | 左手 | 右手 | 合計 |
|---|---|---|---:|
| [NormalSpread](stl/NormalSpread.stl) | S・D | K・L | 4 |
| [NormalVerso](stl/NormalVerso.stl) | Caps | H・Pipe | 3 |
| [NormalRecto](stl/NormalRecto.stl) | A・G | Enter | 3 |
| [NormalHomingVerso](stl/NormalHomingVerso.stl) | F | — | 1 |
| [NormalHomingRecto](stl/NormalHomingRecto.stl) | — | J | 1 |
| [TiltedSpread](stl/TiltedSpread.stl) | W・E・X・C | I・O・Comma・Dot | 8 |
| [TiltedVerso](stl/TiltedVerso.stl) | Tab・R・Z・B | Y・P・M・Slash | 8 |
| [TiltedRecto](stl/TiltedRecto.stl) | Q・T・Shift・V | U・Back・N・↑ | 8 |
| [ThumbSpread](stl/ThumbSpread.stl) | 親指3個 | 親指3個 | 6 |
| [CrestSpread](stl/CrestSpread.stl) | Alt | ← | 2 |
| [CrestVerso](stl/CrestVerso.stl) | Ctrl | ↓ | 2 |
| [CrestRecto](stl/CrestRecto.stl) | Win | → | 2 |

## 利用条件とフィードバック

© 2026 kecy（[@kecbigmt](https://github.com/kecbigmt)）。モデルとプレビューは [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja) で公開します。共有・改変の際は作者、作品名、配布元、ライセンスと変更の有無を記載してください。[利用条件](LICENSE) もご確認ください。

個人で使うために JLC3DP や DMM.make などのプリントサービスへ発注して構いません。

試用のご報告は GitHub Issues へお願いします。プリンター、材料、ノズル径、はまり具合、指を動かしやすかった位置などを教えていただけると助かります。
