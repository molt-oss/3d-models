# まぐろおとこ

[モデル一覧に戻る](../../)　／　[ファイルの照合用 SHA-256](SHA256SUMS)

## Blender版

![Blender版。両腕を下ろした姿を正面、左側面、背面から撮影](blender/views.png)

[編集用 .blend をダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.blend)　／　[アニメーション付き GLB をダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/blender/magurootoko-fighter-v2.1.glb)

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

## Tripo原版

![Tripo原版。腕を水平に広げた姿を正面、左側面、背面から撮影](tripo/views.png)

[Tripo原版の GLB をダウンロード](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-v1.glb)

正面・左側面・背面の画像からTripo Studioで生成した初期モデルです。大きく開いた口、短い魚体、真上に伸びる尾が特徴です。左右とも指は4本で、リグとアニメーションはありません。4Kテクスチャ3枚を収録しています。
