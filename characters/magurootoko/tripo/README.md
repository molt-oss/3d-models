# まぐろおとこ　Tripo版

[まぐろおとこの全モデル](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko)　／　[利用規約](../LICENSE.md)

| 原版 v1 | 金色の目 v1.1 |
| :---: | :---: |
| ![原版の全身](original.png) | ![金色の目の全身](amber.png) |
| ![原版の顔](original-face.png) | ![金色の虹彩と青い縁を持つ目の拡大](amber-face.png) |
| [GLBをダウンロード（16.3 MiB）](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-v1.glb) | [GLBをダウンロード（20.6 MiB）](https://github.com/molt-oss/3d-models/raw/refs/heads/main/characters/magurootoko/tripo/magurootoko-tripo-amber-v1.1.glb) |

両モデルを同じカメラ位置と照明で撮影しました。原版はTripo Studioの出力です。金色の目の版は原版をもとにBlenderで顔を整え、両手を5本指にしたものです。

## 金色の目を動かす

1. Blenderで「ファイル」→「インポート」→「glTF 2.0」から金色の目のGLBを開きます。
2. オブジェクトモードで、左目の `Gaze.L` または右目の `Gaze.R` を選びます。左右は本人から見た向きです。
3. 横を向かせるには `R` → `Z` → `12` → `Enter` で12度回転します。`Alt` + `R` で元の向きに戻ります。目の縁の `Socket.L` と `Socket.R` は固定したままで使います。

どちらのGLBにも必要なテクスチャが入っています。全身を動かす場合は[格闘アクション付きのBlender版](https://github.com/molt-oss/3d-models/tree/main/characters/magurootoko#blender版)をお使いください。
