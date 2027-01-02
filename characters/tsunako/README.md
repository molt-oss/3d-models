# つなこ

青い髪の先に水色のグラデーション。前髪と胸元に、おそろいの魚を付けています。

**[つなこ 統合版 01 をダウンロード（Blender・223.6 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-unified-01/Tsunako_Unified_01.blend)** ・ [再生手順と検証結果](blender/unified-01/README.md) ・ [SHA-256](blender/unified-01/SHA256SUMS)

| 照れ笑い | 小走り | 疾走 | 着地 |
| :---: | :---: | :---: | :---: |
| ![照れ笑い](blender/unified-01/shy.png) | ![小走り](blender/unified-01/jog.png) | ![疾走](blender/unified-01/flow150.png) | ![着地](blender/unified-01/flow428.png) |

## 統合版 01 を開く

Smile 03 と FLOW 02 をひとつにまとめた、テクスチャ内蔵の Blender 5.2.2 LTS ファイルです。開いた直後は笑顔を手動で編集できます。下の表情・歩行の操作は統合版でも使えます。

疾走から着地までを見るには、`Tsunako | Rig` のアクションを `Tsunako | 05 FLOW 02` に変更し、**0〜479 フレーム、24 fps** に設定します。シーンのカメラは `Camera | FLOW 02` を選びます。スカーフの揺れと重なり補正は `NeDO | Scarf` で調整できます。

別の動作に移る前に `Tsunako | 00 Reset` を選んで1フレーム目に戻してください。表情と歩行の再生は **30 fps** です。

**商用利用・改変・再配布・販売OK。** つなこのクレジット表記は任意です。[利用規約](LICENSE.md) ・ [歩行モーションの MIT ライセンス](GAIT-MIT.md)

## 旧版の個別ファイル

| 用途 | ダウンロード | 容量 |
| --- | --- | ---: |
| 表情や指を動かす、歩く、小走りする | [Smile 03 ・ 全身モデル](https://github.com/molt-oss/3d-models/releases/download/tsunako-smile03-flow02/Tsunako_Smile03.blend) | 154.5 MiB |
| 疾走、蹴り、跳躍、着地をそのまま再生する | [FLOW 02 ・ モデルと動作](https://github.com/molt-oss/3d-models/releases/download/tsunako-smile03-flow02/Tsunako_Flow_02_Rig.blend) | 171.9 MiB |
| 手元の FLOW 02 リグに動きを取り込む | [FLOW 02 ・ アクション9本](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/flow-02/Tsunako_Flow_02_Actions.blend) | 5.9 MiB |

## Smile 03　表情を作る

[4つの笑顔を再生する](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/smile-03/Smiles.mp4) ・ [一周動画](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/smile-03/Orbit.mp4) ・ [まばたきと視線の作例](blender/smile-03/Controls.png)

1. ファイルを開き、F12 で最初の笑顔を確認します。作業中のソリッド表示では、瞳の光や頬の色が簡略化されています。
2. `Tsunako | Rig` のオブジェクトプロパティで「カスタムプロパティ」を開きます。`Smile.Warm` を 0 に戻し、試したい表情を 1 にします。2種類を 0.5 ずつにすると中間の表情になります。
3. 動画と同じ順で見るには、アクションエディターで `Tsunako | 04 Smiles` を選び、1〜240 フレームを 30 fps で再生します。手動操作に戻すときは 1 フレーム目でアクションを外します。

| 表情 | スライダー | 見本のフレーム |
| --- | --- | ---: |
| 口を閉じた微笑み | `Smile.Soft` | 34 |
| 口を少し開けた笑顔 | `Smile.Warm` | 72 |
| 眉を下げた照れ笑い | `Smile.Shy` | 134 |
| 目を閉じて笑う顔 | `Smile.Laugh` | 183 |

口の開きは `Open`、視線は `Look.X` と `Look.Z`、まばたきは `Blink.L` と `Blink.R` で調整します。Laugh を単独で 0.25 以上にすると両目が閉じます。ウインクには Warm と片方の Blink を組み合わせてください。

全身の動作を見るときは、4つの笑顔を 0 に戻し、カメラを `Camera | Main`、アクションを `Tsunako | 01 Presentation` に切り替えます。再生範囲は 1〜305 フレーム。33 でピース、113 でグー、180 で OK の形になります。

## Smile 03　歩きと小走りを再生する

4つの笑顔をいったん 0 に戻し、カメラを `Camera | Main` にします。`Tsunako | Rig` のアクションを選び、タイムラインの終了を表に合わせてください。初期設定の 240 のままでは、歩きに戻るところまで再生されません。

| アクション | 範囲（30 fps） | 見どころ |
| --- | --- | --- |
| `Hands \| 01 Walk - Jog - Walk` | 1〜396 | 手と髪の動きを含む13.2秒のその場歩き。歩きから小走りに移り、再び歩きに戻ります |
| `Gait \| 01 Walk - Jog - Walk` | 1〜396 | 同じ歩行周期で手の演技を比較できます |
| `Gait \| 02 Walk` | 1〜32 | 歩行を1周期ずつ繰り返します |
| `Gait \| 03 Jog` | 1〜20 | 両足が浮く小走りのループです |
| `Hair \| 01 Look and settle` | 1〜144 | 振り向きでボブの揺れを確認できます |
| `GazeRT01 \| 8 Directions + Expression` | 1〜630 | 8方向の視線、寄り目、ウインク、笑い目を順に確認できます |

ループ用の終端キーは歩行の再生範囲の1コマ先にあります。髪の揺れは収録動作に合わせたキーフレームで、強さは `06 Hair motion` で調整できます。手動ポーズへ戻すときは `Tsunako | 00 Reset` を1フレーム目で適用してから外してください。

## 旧版の FLOW 02 単体ファイルで着地を調整する

[![着地で腰が一番低くなる428フレーム目](blender/flow-02/Landing.png)](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/flow-02/Landing.mp4)

[旧版と靴の曲がり方を比べる](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/flow-02/Landing.mp4) ・ [アクションと割り当て先の一覧](blender/flow-02/tracks.json)

モデル付きのファイルは **428 フレーム目** で開きます。424 で左足が着き、426 で右足が追いつきます。矢印キーで 437 まで進めると、腰が沈んだあとに踵が返る様子を追えます。全編は 0〜479 フレーム、24 fps で20秒です。撮影用の背景とカメラは含みません。

- 別のシーンに取り込むときは「ファイル → アペンド」でモデル付きファイルの Collection から `Tsunako | FLOW 02` を選びます。ボーンを表示するには、ビューポートのオーバーレイをオンにします。
- 本体のアクションは `Gale / Flow | Landing support`、髪は `Gale / Flow | Acceleration and yaw`。残り7本は衣装と髪のシェイプキー用です。アクション集だけを開くと空のシーンになります。アペンドで Action から読み込んでください。
- FLOW 02 は左右の靴に踵・甲・つま先の計6本を追加し、靴と膝の変形も調整しています。Smile 03 にアクションだけを移しても、同じ着地にはなりません。深くしゃがんだ場面では、膝裏の布や靴の折れ目が一部重なります。
- 通常歩行・小走りのループと4種類の笑顔は Smile 03 に収録しています。FLOW 02 はアクション専用の別モデルです。

着地のタイミングの参考に [Quaternius / KinemIQ](https://github.com/Kinemiq/free-game-animations) の Jump Landing（CC0）と [ACCAD / The Ohio State University](https://accad.osu.edu/research/motion-lab/mocap-system-and-data) の Open Motion Project（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)）を使用しました。

[旧版3点の SHA-256](blender/SHA256SUMS) ・ [リポジトリ内の作例とデータの SHA-256](SHA256SUMS) ・ [3Dモデル集に戻る](../../README.md)
