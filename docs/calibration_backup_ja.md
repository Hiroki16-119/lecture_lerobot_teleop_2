# 校正（0度の基準位置）を保存・復元する

🇬🇧 English version: [calibration_backup.md](./calibration_backup.md)

複数日・複数台・複数人にまたがる作業で、**校正をやり直さずに済ませる**ための手順です。

## なぜ気をつけるのか

`pixi run calibrate` が決めているのは、各モーターの **`homing_offset`（どこを 0 度とみなすか）** と
**可動域（`range_min` / `range_max`）** です。

これがずれると、**同じ物理姿勢が違う角度として読まれます**。

```
校正 A で記録:    ある姿勢 → 「肩 = 30 度」
再校正 B のあと:  同じ姿勢 → 「肩 = 35 度」
```

学習データには「この画像のとき 30 を出力せよ」と書いてあるのに、実機では 30 が別の姿勢を指します。
**全関節がずれたまま動きます。** しかもエラーは出ません。

だから **データ収集 → 学習 → 実機実行 の一連の作業中は、再校正してはいけません。**

## 校正はどこに保存されるか

リポジトリの中ではなく、ホームのキャッシュです。

```
~/.cache/huggingface/lerobot/calibration/robots/so101_follower/<id>.json
~/.cache/huggingface/lerobot/calibration/teleoperators/so101_leader/<id>.json
```

中身は 1 モーターにつき 5 個の数値だけです。

```json
{ "shoulder_pan": { "id": 1, "drive_mode": 0, "homing_offset": -312,
                    "range_min": 764, "range_max": 3284 }, ... }
```

lerobot は接続時にこのファイルがあれば**自動で読み込みます**。
つまり**日をまたいでも再校正は不要**です。アームを繋いで `pixi run teleop` すればそのまま動きます。

`<id>` は `pixi run set-port` で登録した id です。**この id が校正ファイルを指す鍵**になります。

## 失われる4つの原因

| 原因 | 何が起きるか |
|---|---|
| **リポジトリを再クローン** | `.so101_arms.json` は `.gitignore` 済みなので消えます。`set-port` をやり直すとき**違う id を付けると別の校正ファイルが新規作成**され、前の校正は孤児になります |
| **別の PC で作業** | `~/.cache` が違うので校正が無い状態から始まります |
| **共用 PC で他の人が再校正** | 同じ id なら上書きされます |
| **物理的に変わった**（ホーンがずれた、モーター交換） | ファイルは残るので**エラーも出ずに読み込まれます**。でも現実と合っていません |

4 番目が一番やっかいです。黙って通るので、動かしてみるまで気づけません。

## 1. id を自分で決めて記録する（最重要）

既定の `my_awesome_follower_arm` のままにせず、作業ごとに明示します。

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
```

こうしておけば、再クローンしても **`--id food_follower` で登録し直すだけで同じ校正ファイルを拾います**。
id さえ分かっていれば校正のやり直しは不要です。

id は `.so101_arms.json` に入っています。`pixi run arms` でいつでも確認できます。

## 2. 保存する

バックアップ対象は 2 つです。校正本体と、id を記録した registry です。

```bash
mkdir -p ~/so101_backup
cp -r ~/.cache/huggingface/lerobot/calibration ~/so101_backup/
cp .so101_arms.json ~/so101_backup/

# 指紋（後述）も一緒に残しておく
pixi run check follower > ~/so101_backup/check_follower.txt
pixi run check leader   > ~/so101_backup/check_leader.txt
```

データ収集が終わった直後にこれを取っておくのが一番効きます。

> `.so101_arms.json` には**その PC のシリアルポート**が入っています。別の PC で復元したときは
> ポートが違う可能性があるので、`pixi run set-port` をやり直してください。**id さえ同じなら
> 校正は維持されます。**

## 3. 復元する

```bash
cp -r ~/so101_backup/calibration ~/.cache/huggingface/lerobot/
cp ~/so101_backup/.so101_arms.json .
pixi run arms            # id とポートを確認
```

ポートが変わっている場合（USB を挿し直した、別の PC）は、**同じ id で**登録し直します。

```bash
pixi run set-port follower --id food_follower
```

## 4. 作業再開時に指紋を照合する

`pixi run check follower` が各モーターの `homing_offset` を表示します。**これが校正の指紋です。**

```
motor          id  raw_pos  homing_off  true_pos  calib_off
shoulder_pan    1     2041        -312      1729       -318
shoulder_lift   2     1987         145      2132         85
...
```

初日に保存した `check_follower.txt` と `homing_off` の列を見比べてください。30 秒で終わります。

```bash
pixi run check follower > /tmp/now.txt
diff <(awk '{print $1, $4}' ~/so101_backup/check_follower.txt) <(awk '{print $1, $4}' /tmp/now.txt)
```

`raw_pos` と `true_pos` はアームの今の姿勢で変わるので無視してかまいません。
**`homing_off` が変わっていたら、誰かが再校正したか、物理的に何かが変わっています。**

## 5. 再校正すべきか迷ったら

| 状況 | 再校正 | 学習データ |
|---|---|---|
| 日をまたいだだけ。アームは触っていない | **不要** | そのまま使える |
| `check` の `homing_off` が初日と同じ | **不要** | そのまま使える |
| 別 PC に移った（バックアップあり） | 不要（復元する） | そのまま使える |
| `homing_off` が変わっている | **必要** | **録り直し** |
| ホーンやモーターを触った | **必要** | **録り直し** |

**再校正したら学習データも無効になります。** 上の「同じ物理姿勢が違う角度として読まれる」状態に
なるためです。すでに学習済みのポリシーも、その校正では正しく動きません。

## 補足: MolmoAct2 の場合は事情が違う

[MolmoAct2 の手順](./molmoact2_so101_ja.md)はゼロショット、つまり**他人のデータで学習済みの
モデル**を使います。この場合は「自分の中で一貫していればいい」では足りず、**他人の校正基準に
自分を合わせる**必要があります。だからあちらでは校正の絶対精度（可動域の真ん中をどれだけ正確に
取れるか）が成功率に直結します。

自分でデータを録って学習する [SmolVLA](./smolvla_so101_ja.md) や ACT では、
**一貫していることのほうが絶対精度より重要**です。

## 関連

- [README §5.3](../README_ja.md) — 校正の実行手順そのもの
- [モーター ID の設定手順](./motor_setup_ja.md) — モーター交換時
- [SmolVLA を実機で動かす手順](./smolvla_so101_ja.md)
- [MolmoAct2 を実機で動かす手順](./molmoact2_so101_ja.md)
