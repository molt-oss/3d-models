# つなこ　過去の配布ファイル

[現在のつなこと操作ガイド](../../README.md)　／　[利用規約](../../LICENSE.md)　／　[歩行モーションの MIT ライセンス](../../GAIT-MIT.md)

以前のファイルを使って作ったシーンを編集したいときに、同じバージョンをダウンロードできます。

## つなこ 02

[Blender ファイル（234.2 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-unified-02/Tsunako_Unified_02.blend) ・ [SHA-256](../unified-02/SHA256SUMS)

歩きや小走りに合わせてスカート、袖、スカーフが揺れます。疾走中の髪や衣装の動きは現在のモデルと一部異なります。

## つなこ 01

[Blender ファイル（223.6 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-unified-01/Tsunako_Unified_01.blend) ・ [SHA-256](SHA256SUMS)

表情、手指、歩行、小走り、疾走から着地までを収録しています。Blender 5.2.2 LTS で開き、[アクション一覧](../../README.md)に合わせてカメラと再生範囲を選んでください。この版で衣装の揺れを調整できるのは、疾走中のスカーフです。

## 表情・歩行と疾走が別ファイルのモデル

| ファイル | 用途 |
| --- | --- |
| [Smile 03（154.5 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-smile03-flow02/Tsunako_Smile03.blend) | 表情、手指、歩行、小走り |
| [FLOW 02（171.9 MiB）](https://github.com/molt-oss/3d-models/releases/download/tsunako-smile03-flow02/Tsunako_Flow_02_Rig.blend) | 疾走、蹴り、跳躍、着地 |
| [FLOW 02 アクション集（5.9 MiB）](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/flow-02/Tsunako_Flow_02_Actions.blend) | FLOW 02 のモデルに動きを読み込む |

FLOW 02 は着地の428フレーム目で開きます。全編は0〜479フレーム、24 fpsです。カメラは付属しません。アクション集は Blender の「ファイル」→「アペンド」→「Action」から読み込んでください。靴の骨格が異なるため、Smile 03 では同じ動きになりません。

[着地の動画](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/tsunako/blender/flow-02/Landing.mp4) ・ [アクションと割り当て先](../flow-02/tracks.json) ・ [照合用 SHA-256](../SHA256SUMS)
