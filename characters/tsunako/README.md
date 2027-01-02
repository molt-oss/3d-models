# つなこ

白いセーラー服に水色のスカーフ。髪留めと胸元のブローチには、おそろいの魚がいます。指でピースを作ったり、片目を閉じて笑わせたり、歩き出すところからジャンプの着地までをアニメーションにしたりできます。

| 微笑みから満面の笑顔まで | ピース | 小走り |
| :---: | :---: | :---: |
| [![つなこの4種類の笑顔](blender/smile-03/Smiles.png)](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/smile-03/Smiles.mp4) | ![目を閉じてピース](blender/smile-03/V-sign.png) | [![小走りするつなこ](blender/unified-02/Jog.png)](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/unified-02/Walk-Jog.mp4) |

**[つなこをダウンロード（.blend・244.8 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-unified-03/Tsunako_Unified_03.blend)**　／　[笑顔の動画](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/smile-03/Smiles.mp4)　／　[歩きと小走りの動画](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/unified-02/Walk-Jog.mp4)　／　[全身を一周して見る](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/smile-03/Orbit.mp4)

Blender 5.2.2 LTS で保存しています。モデル、テクスチャ、表情、動き、カメラをひとつのファイルに収録しました。追加のアドオンは不要です。

商用利用・改変・再配布・販売ができます。キャラクターのクレジットは任意で、X の [@moltikuji](https://x.com/moltikuji) だけでも構いません。[つなこの利用規約](LICENSE.md)

## まずは照れ笑いを作ってみる

1. ファイルを開き、アウトライナーで本体の `Tsunako | Rig` を選びます。
2. オブジェクトプロパティの「カスタムプロパティ」で、`Smile.Warm` を 0 にしてから `Smile.Shy` を 1 にします。
3. F12 でレンダリングすると、眉が少し下がり、頬に赤みのさした笑顔が見られます。

`Smile.Soft` は口を閉じた微笑み、`Smile.Laugh` は目を閉じて笑う表情です。2つを 0.5 ずつにして中間の表情も作れます。ウインクは `Smile.Warm` に `Blink.L` か `Blink.R` を重ねてください。[まばたきと視線の作例](blender/smile-03/Controls.png)

## アニメーションを再生する

1. 本体を選び、ドープシートの左上で「アクションエディター」に切り替えます。
2. 下表からアクションを選び、タイムラインの開始・終了、出力プロパティのフレームレート、シーンのカメラを同じ行に合わせます。
3. テンキーの 0 でカメラ表示にして、スペースキーで再生します。

| 見たい動き | アクション | 範囲 | fps | カメラ |
| --- | --- | ---: | ---: | --- |
| 笑顔を4種類見る | `Tsunako \| 04 Smiles` | 1〜240 | 30 | `Camera \| Face` |
| ピース、グー、OK | `Tsunako \| 01 Presentation` | 1〜305 | 30 | `Camera \| Main` |
| 歩き → 小走り → 歩き | `Hands \| 01 Walk - Jog - Walk` | 1〜396 | 30 | `Camera \| Main` |
| 歩行を繰り返す | `Gait \| 02 Walk` | 1〜32 | 30 | `Camera \| Main` |
| 小走りを繰り返す | `Gait \| 03 Jog` | 1〜20 | 30 | `Camera \| Main` |
| 振り向きと髪の揺れ | `Hair \| 01 Look and settle` | 1〜144 | 30 | `Camera \| Main` |
| 視線とまばたき | `GazeRT01 \| 8 Directions + Expression` | 1〜630 | 30 | `Camera \| Face` |
| 疾走、蹴り、ジャンプ、着地 | `Tsunako \| 05 FLOW 02` | 0〜479 | 24 | `Camera \| FLOW 02` |

**別の動きに切り替えるとき**は、いったん `Tsunako | 00 Reset` を選んで1フレーム目に戻します。手でポーズを付けるときは、そのままアクションを外してください。

疾走ではキャラクターが遠くまで移動します。画面から消えたときは追従カメラの `Camera | FLOW 02` を選び、再生範囲を **0〜479、24 fps** にしてください。

| 歩き | 疾走 | 着地 |
| :---: | :---: | :---: |
| ![歩行中のつなこ](blender/unified-02/Walk.png) | ![空中で脚を伸ばすつなこ](blender/unified-02/Run.png) | ![腰を落として着地するつなこ](blender/unified-02/Landing.png) |

## 衣装の揺れを変える

本体のカスタムプロパティで、動きを再生しながら強さを調整できます。スカートは `NeDO | Skirt`、袖は `NeDO | Sleeves`、スカーフは `NeDO | Scarf` です。0 にすると、その部分の追加の揺れを止められます。

揺れは歩行、小走り、疾走のアニメーションに合わせて記録済みです。新しく作ったポーズや動きに合わせて自動で計算する機能はありません。

## 疾走と着地を近くで見る

| 腕を振り上げる瞬間 | 腰を落として着地する瞬間 |
| :---: | :---: |
| ![腕に沿って毛先が浮く様子](blender/unified-03/Hair.png) | ![着地でスカートの裾が広がる様子](blender/unified-03/Crouch.png) |

疾走のアクションを選び、228フレーム目と428フレーム目で一時停止すると、腕の動きに合わせて毛先が持ち上がり、着地でスカートのひだが広がる様子を確認できます。

## 素材の出典と配布ファイル

- 歩行には [Gait Motion](https://github.com/na-bey/gait-motion) を使用しています。対象部分を複製・再配布する際は[著作権表示と MIT ライセンスの文面](GAIT-MIT.md)を残してください。ファイル内の `01 | Gait Motion MIT License` にも収録しています。
- 着地の参考に [Quaternius / KinemIQ](https://github.com/Kinemiq/free-game-animations) の Jump Landing（CC0）と [ACCAD / The Ohio State University](https://accad.osu.edu/research/motion-lab/mocap-system-and-data) の Open Motion Project（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)）を使用しています。
- 衣装の揺れの計算には [NeDO](https://github.com/zhojyu/nedo) の学習済み最適化器を使用しています。

[ダウンロードの照合用 SHA-256](blender/unified-03/SHA256SUMS)　／　[旧版のつなこ](blender/unified-01/README.md)　／　[モデル一覧](../../README.md)
