# Live2D パーツ分けメモ

## PSD v0（lily_live2d_v0.psd / 1530x2720）
今ある素材で組める分をレイヤー化したもの。全レイヤー同一座標系、重ねれば元絵と一致する。

| レイヤー | 内容 |
|---|---|
| base_eyeless | 目なしbase（顔・髪・胴体・腕・脚・ヴェール一体） |
| eye_left_open / eye_right_open | 開眼（眉成分は除去済み） |
| eye_left_half / eye_right_half | 半閉じ |
| eye_left_closed / eye_right_closed | 閉眼 |
| hair_front | 前髪（内側の白い縁は黒塗り済み） |

重ね順: base → 目のパーツ → hair_front。

## 次に分けるもの（Cubism Editor投入前）
- baseから: 後ろ髪、ヴェール、横髪（左右）、顔、眉（左右）、口、首、胴体、腕（上腕/前腕/手 左右）、脚（左右）、スカート、十字架・ロザリオ
- 目の分離: 白目 / 瞳 / まつ毛（視線移動に必要）
- 補完が要るもの: 口の中（開口時）、前髪下の額、腕の関節、髪の裏側

## FREE枠の配分（想定）
- パラメータ 24/30（顔向きXYZ、体向き、両目開閉、視線XY、眉、口、呼吸、髪揺れ、ヴェール、腕左右など）
- アートメッシュ 約70/100、デフォーマ 約38/50
- テクスチャ 2048px x1。配分は顔・上半身優先を推奨（胸上表示の画質を守るため）。最終決定は未確定。

## PSD v1（lily_live2d_v1.psd）
baseを11レイヤーに分割済み: back_hair_veil / leg_left / leg_right / shoes / skirt /
torso / arm_left / arm_right / hand_left / hand_right / face。
目6枚・hair_frontと合わせて計18レイヤー。肌部分は色検出で輪郭通りに分離。
残課題: 胴体脇の横髪の帯、後ろ髪側のカフス輪郭・スカート裾の端（黒同士で色分離不可、Editorで仕上げ）。
次工程: Cubism Editorでメッシュ・デフォーマ・パラメータ・物理演算を設定し .moc3 書き出し。
