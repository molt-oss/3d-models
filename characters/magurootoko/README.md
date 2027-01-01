# まぐろおとこ

[モデル一覧に戻る](https://github.com/molt-oss/3d-models)　／　[まぐろおとこ利用規約](LICENSE.md)　／　[ファイルの照合用 SHA-256](SHA256SUMS)

**商用利用、改変、再配布、販売ができます。** 個人・法人ともに利用料、事前の申請、利用報告は不要です。クレジット表記は任意です。各モデルに[利用規約 v1.0](LICENSE.md)が適用されます。

## [Blender版 v4　相撲必殺技セット](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko/blender/sumo-v4)

[![まぐろおとこの張り手、スーパー頭突き、尻落とし](blender/sumo-v4/preview.png)](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.mp4)

[モデルと撮影セットをダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.blend)　／　[アクションだけをダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-actions-v4.blend)　／　[操作ガイド](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko/blender/sumo-v4)

Blender 5.2 で本体を開き、スペースキーを押すと3技を続けて再生できます。v4の動きはアクション10～13に収録し、従来の01～09も残しました。

| 動画 | 通し版のフレーム（30 fps） | 見どころ |
| --- | ---: | --- |
| [連続張り手](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/10-riptide-palms.mp4) | 1～84 | 初撃まで0.40秒。左右交互に打ち、12発目の前に大きくためて、右手で押し込みます。 |
| [スーパー頭突き](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/11-bluefin-missile.mp4) | 85～164 | 踏み切りから0.70秒で腰が3.30 m前進。尾びれをしならせて元の構えに戻ります。 |
| [尻落とし](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/12-tidal-drop.mp4) | 165～242 | お尻が床に着くのは205。両脚と尾びれが遅れて跳ねます。 |
| [3技の通し再生](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/magurootoko-sumo-v4.mp4) | 1～242 | 約8.07秒、1440×1080、60 fps、無音。 |

[v3.3とv4を見比べる](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/sumo-v4/clips/v3.3-vs-v4.mp4)　／　[飛距離・接地などの計測結果](blender/sumo-v4/MEASUREMENTS.md)　／　[旧版 v3.3](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko/blender/sumo-v3.3)

## Tripo版

| 原版 v1 | 金色の目 v1.1 |
| :---: | :---: |
| ![原版の丸く黒い目と開いた口](tripo/original-face.png) | ![金色の虹彩と光沢のある黒い瞳](tripo/amber-face.png) |
| [原版のGLBをダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-v1.glb) | [金色の目のGLBをダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-amber-v1.1.glb) |

**金色の目 v1.1** は、Tripo原版の短い魚体と上向きの尾を残し、Blenderで眼球、顔の質感、手指を整えたモデルです。指は左右5本ずつ。眼球は `Gaze.L` と `Gaze.R` に分かれ、片方ずつ回転できます。全身の骨格とアニメーションは含みません。

**原版 v1** は、正面・左側面・背面の画像からTripo Studioで生成した初期モデルです。左右とも指は4本で、リグとアニメーションはありません。4Kテクスチャ3枚を収録しています。

[同じ角度から全身を見比べる・視線の動かし方](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko/tripo)

![Tripo原版。腕を水平に広げた姿を正面、左側面、背面から撮影](tripo/views.png)

## Blender版

![Blender版。両腕を下ろした姿を正面、左側面、背面から撮影](blender/views.png)

[編集用 v2 .blend をダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.blend)　／　[アニメーション付き GLB v2.1 をダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.1.glb)

魚体から尾びれまでを細長く整え、左右の目と両手の指を独立して動かせるようにした格闘モデルです。ボーンは56本、指は左右5本ずつ。テクスチャ5枚をそれぞれのファイルに収録しています。

### Blenderで動かす

Blender 5.2.2 LTSで制作。編集用の v2 を開き、スペースキーで格闘を再生します。テンキーの 0 で撮影用カメラに切り替わります。

別の動きを試すには、`MaguroRig` を選択してドープシートの「アクションエディター」を開きます。手動でポーズを付けるときはポーズモードに切り替えてください。

| 部位 | 操作するボーン |
| --- | --- |
| 視線 | `Eye.L` と `Eye.R` をそれぞれローカルX軸で上下、Z軸で左右に回転 |
| 手指 | `Fingers.L` と `Fingers.R` 内の各指。根元から指先まで3関節 |
| 体幹と尾 | 全身は `Root`、腰は `Hips`、魚体は `Body`、尾の根元は `Tail`、先端は `Fork` |

### 収録アクション

| アクション名 | Blenderの再生範囲（30 fps） | 動き |
| --- | --- | --- |
| `01 Fight` | 1～216 | 左ジャブ、右ストレート、かわし、左フック、右の蹴りから構えに戻る |
| `02 Eye darts` | 1～72 | 左右と上下に目を走らせる |
| `03 Five-finger grip` | 1～72 | 手を開き、拳を握ってからもう一度開く |
| `04 Model pose` | 静止 | 腕を下ろした立ち姿 |
| `05 Bind pose` | 静止 | 腕を左右に広げた基準姿勢 |

書き出し版の GLB v2.1 には、関節を曲げたときの手足の厚みを保つ補正が入っています。再生時はボーンとモーフの両方を有効にしてください。
