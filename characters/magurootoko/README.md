# まぐろおとこ

マグロの体に、たくましい腕と銀色の脚。黒い革靴で踏み込んで、左右交互に12発の張り手を繰り出します。頭からまっすぐ飛び出すスーパー頭突きと、尾びれまで跳ねる尻落としも得意技です。

[![まぐろおとこの張り手、スーパー頭突き、尻落とし](blender/sumo-v4/preview.png)](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.mp4)

**[相撲の3技つきモデルをダウンロード（Blender・30.6 MiB）](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.blend)**　／　[3技を動画で見る](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.mp4)

Blender 5.2.2 で開き、スペースキーを押すと、約8秒で3つの技を続けて再生できます。モデル、カメラ、照明が入っているので、そのまま撮影できます。

商用利用・改変・再配布・販売ができます。クレジットは任意で、X の [@moltikuji](https://x.com/moltikuji) だけでも構いません。[まぐろおとこの利用規約](LICENSE.md)

## 用途に合わせて選ぶ

| やりたいこと | ダウンロード | 収録内容 |
| --- | --- | --- |
| 相撲の技を再生・編集する | [Blender・30.6 MiB](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.blend) | 連続張り手、スーパー頭突き、尻落とし、撮影用のシーン |
| ゲームや3Dビューアで格闘モーションを再生する | [GLB・49.3 MiB](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.1.glb) | パンチや蹴り、視線、指の動き |
| 自分でポーズを付ける | [Blender・26.1 MiB](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.blend) | 全身の骨格、左右の眼球、5本ずつの指、尾びれ |
| 丸い体の静止モデルを使う | [金色の目・GLB・20.6 MiB](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-amber-v1.1.glb) ・ [黒い目・GLB・16.3 MiB](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-v1.glb) | どちらも全身の骨格とアニメーションはありません |

## 相撲の技をひとつずつ見る

| 動画 | 通し再生の範囲（30 fps） | 見どころ |
| --- | ---: | --- |
| [連続張り手](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/10-riptide-palms.mp4) | 1〜84 | 最後の一発の前に大きくため、右手で押し込みます。 |
| [スーパー頭突き](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/11-bluefin-missile.mp4) | 85〜164 | 両腕を後ろに流して飛び込み、尾びれをしならせて構えに戻ります。 |
| [尻落とし](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/12-tidal-drop.mp4) | 165〜242 | 着地の反動で両脚が跳ね上がります。 |

同じ骨格のまぐろおとこをお持ちの方は、[アクションだけのファイル（2.7 MiB）](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-actions-v4.blend) も使えます。[技とカメラの切り替え方](blender/sumo-v4/README.md)

## 格闘モデルを動かす

![格闘モデルの正面、左側面、背面](blender/views.png)

[編集用の Blender ファイル](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.blend) を開き、スペースキーを押すと、ジャブ、ストレート、かわし、左フック、右の蹴りを続けて再生できます。

別の動きに切り替えるには、`MaguroRig` を選び、ドープシートの「アクションエディター」を開きます。自分でポーズを付けるときは、`04 Model pose` を選んでポーズモードに切り替えてください。

| 動かす部分 | 操作するボーン |
| --- | --- |
| 視線 | `Eye.L` と `Eye.R` をローカルX軸で上下、Z軸で左右に回転 |
| 手指 | `Fingers.L` と `Fingers.R` の各指。指の根元から3関節 |
| 体と尾びれ | 全身は `Root`、腰は `Hips`、魚体は `Body`、尾の根元は `Tail`、先端は `Fork` |

GLB で関節を曲げるときは、ボーンとモーフの両方を有効にすると、手足の厚みを保ったまま再生できます。

## 丸い体のモデル

| 黒い目 | 金色の目 |
| :---: | :---: |
| ![黒い目と4本指のモデル](tripo/original.png) | ![金色の目と5本指のモデル](tripo/amber.png) |

短い魚体と上向きの尾が特徴です。黒い目のモデルは Tripo Studio で生成した4本指のタイプ。金色の目のモデルは左右5本指で、眼球を片方ずつ回転できます。[顔の比較と視線の動かし方](tripo/README.md)

[利用規約](LICENSE.md)　／　[ダウンロードの照合用 SHA-256](SHA256SUMS)　／　[旧版の相撲モデル](blender/sumo-v3.3/README.md)　／　[モデル一覧](../../README.md)
