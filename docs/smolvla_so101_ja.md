# SmolVLA（SO-101 用）を実機で動かす手順

🇬🇧 English version: [smolvla_so101.md](./smolvla_so101.md)

VLA「SmolVLA」を SO-101 で動かす手順です。使うベースモデルは
[`lerobot/smolvla_base`](https://huggingface.co/lerobot/smolvla_base) です。

> **検証状況（2026-12-06）**: 環境定義とコマンドの組み立ては確認済みです。
> **実機での動作とモデルの学習は未確認**です。最初の1回は運営に立ち会ってもらってください。

## MolmoAct2 との一番の違い：ゼロショットでは動きません

[MolmoAct2 の手順](./molmoact2_so101_ja.md)は「学習済みモデルをそのまま実機で動かす」でしたが、
**SmolVLA はそれができません。** モデルカードにこう明記されています。

> **Intended use: Base model to fine tune on your specific use case**

`lerobot/smolvla_base` は**ファインチューニングの出発点**であって、完成品ではありません。
そのまま実機に出すとデタラメに動きます。

したがって手順はこうなります:

```
テレオペでデータを集める  →  smolvla_base から学習  →  実機で動かす
```

データ収集と学習は [README_ja.md の §6](../README_ja.md) と同じ流れです。この文書は
**SmolVLA 固有の部分**（環境、カメラ名、学習、実行）だけを扱います。

## なぜ SmolVLA を使うのか

| | SmolVLA | MolmoAct2 |
|---|---|---|
| モデルサイズ | **0.9 GB**（約4.5億パラメータ） | 21.8 GB（約55億パラメータ） |
| ゼロショット | **不可**。要ファインチューニング | 可 |
| 全パラメータの学習 | **16GB の GPU で可能** | 55GiB 以上必要 |
| 言語条件付け | あり | あり |
| カメラ | 最大3台 | ちょうど2台 |

MolmoAct2 は「そのまま動くが、自分の環境に合わせ込めない」。SmolVLA は「学習は必要だが、
手元の GPU で自分のタスク専用に仕上げられる」。狙った作業の成功率を上げたいなら SmolVLA です。

## 0. 必要なもの

| 項目 | 条件 | 根拠 |
|---|---|---|
| PC（学習） | GPU 16GB 程度 | 0.9GB のモデルなので全パラメータ学習が載る |
| PC（実行） | ロボットを繋いだ PC | 制御ループが 33ms ごとにカメラと関節を読む |
| ディスク | 空き 5GB 程度 | ベースモデル 0.9GB + データセット + チェックポイント |
| カメラ | 2台（視点が違うもの。例: 俯瞰と手首） | 最大3台まで使える |
| アーム | leader + follower（データ収集に必要） | テレオペで教示データを作る |
| デモ本数 | **50本以上**（できれば100本） | 1タスクあたりの目安 |

学習と実行は別の PC で構いません。データセットとチェックポイントを持ち運べば済みます。

## 1. アームを準備する

README の §5 のとおり、ポート登録・モーター確認・校正まで済ませます。

```bash
pixi run set-port leader
pixi run set-port follower
pixi run check follower
pixi run calibrate follower
pixi run calibrate leader
```

MolmoAct2 と違い、SmolVLA は**自分で集めたデータで学習します**。学習時と実行時で同じ校正が
使われるので、MolmoAct2 ほど校正の絶対精度には神経質にならなくて構いません。
ただし**データ収集後に校正をやり直すと学習結果がずれる**ので、一連の作業中は校正を変えないでください。
日をまたぐ作業で校正を失わないための保存・復元手順は
[calibration_backup_ja.md](./calibration_backup_ja.md) にまとめてあります。

## 2. SmolVLA 用の環境を入れる

通常のハンズオン環境とは別の環境 `smolvla` を用意してあります。既定の環境は変わりません。

```bash
pixi install -e smolvla
pixi run -e smolvla python -c "from lerobot.policies.smolvla.modeling_smolvla import SmolVLAPolicy; import torch; print('env OK |', 'cuda:', torch.cuda.is_available())"
```

`env OK | cuda: True` が出れば準備完了です。以降、SmolVLA を使うコマンドは
`pixi run -e smolvla ...` の形で実行します。

> `pixi.toml` に依存を追加しているので、初回の `pixi install -e smolvla` は lock を更新します。
> 追加されるのは `transformers` / `num2words` / `accelerate` です。

## 3. ベースモデルを先にダウンロードする（約 0.9GB）

MolmoAct2 の 44GB と違い、すぐ終わります。

```bash
pixi run -e smolvla hf download lerobot/smolvla_base
```

## 4. カメラを2台登録する（名前が重要）

`lerobot/smolvla_base` の設定は、入力を `observation.images.camera1` / `camera2` / `camera3`
と宣言しています。**データセット側のカメラ名を最初からこれに合わせておけば、学習時も実行時も
名前の読み替えが一切不要になります。**

```bash
pixi run find-cameras opencv          # 番号を調べる

pixi run set-camera camera1 --index 0   # 俯瞰
pixi run set-camera camera2 --index 1   # 手首
pixi run arms                           # 登録内容を確認
```

3台目を使う場合は `camera3` です。2台でも動きます（SmolVLA は欠けているカメラを許容します）。

すでに `front` などの名前で録ってしまったデータセットを使う場合は、**学習時**に読み替えます:

```bash
--rename_map='{"observation.images.front": "observation.images.camera1", "observation.images.wrist": "observation.images.camera2"}'
```

`--rename_map` は事前学習チェックポイントがある場合のみ有効です（スクラッチ学習では
データセット側の名前がそのまま使われるため）。

## 5. データを集める

README §6.1 と同じです。**タスク文は全エピソードで統一してください。**

```bash
pixi run record --task "pick up the carrot and put it on the cutting board" \
  --repo-id food-to-board --episodes 50 --episode-time 30 --reset-time 15
```

成功率を左右するのはここです:

- **毎回、対象物の位置と向きを変える。** 同じ位置ばかりだと1本の軌道を暗記するだけになります
- 置き先（まな板など）の位置も少し動かす
- 失敗したエピソードは右矢印ではなく**左矢印（やり直し）**で捨てる
- あとから消す場合は `pixi run drop --repo-id food-to-board --episodes 3,7`

録れたら中身を確認します:

```bash
pixi run viz --repo-id food-to-board --episode 0
```

## 6. 学習する

**`--pretrained` を必ず付けてください。** 付けないとスクラッチ学習になり、事前学習の利点が
まるごと失われます。

```bash
pixi run -e smolvla train --repo-id food-to-board --pretrained lerobot/smolvla_base --steps 20000 --batch-size 8 --job-name smolvla_food_v1
```

- `--pretrained`: 継続学習の出発点。`--policy` とは**同時に指定できません**（チェックポイントが
  ポリシー種別を持っているため、lerobot 側が `Cannot specify both --policy.path and --policy.type`
  で弾きます）
- `--job-name`: **毎回つけてください。**（理由は下記）
- `--steps 20000`: SmolVLA のドキュメントが挙げている目安です
- `--batch-size`: GPU メモリに合わせて調整します。足りなければ下げてください
- 学習は数時間かかります。GPU のある別マシンでも構いません（ロボットは不要です）

> **複数行で打つときの注意。** 行末の `\` は**その行の最後の文字**でないと継続になりません。
> 後ろに空白が1つでもあると行がそこで切れ、次の行が別コマンドとして実行されて
> `--job-name: command not found` になります。迷ったら上のように1行で打ってください。

### `--job-name` をつける理由

出力先は `outputs/train/<job-name>/` になります。省略すると
`<--pretrained の末尾>_<データセット名>`、この例なら `smolvla_base_food-to-board` が使われます。
**毎回同じ名前になるので、2 回目の学習でこうなります:**

```
FileExistsError: Output directory outputs/train/smolvla_base_food-to-board already exists
and resume is False. Please change your output directory
```

lerobot が既存の学習結果を**勝手に上書きしない**ための保護です。学習前に止まるので、
モデルが壊れることはありません。`--job-name` を変えて実行し直してください。

名前は自分で決められるので、`smolvla_food_v1` → `v2` → `v3` のように版を切っておくと、
あとで実機で比較するときにどれがどれか分かります。

```bash
ls outputs/train/                                   # これまでの学習結果
ls outputs/train/smolvla_food_v1/checkpoints/       # チェックポイント（last が最新）
du -sh outputs/train/*                              # 容量が気になったら
```

比較対象として ACT も同じデータで学習できます。事前学習の効果を測りたいときに使ってください:

```bash
pixi run train --repo-id food-to-board --policy act --steps 20000 --job-name act_food_v1
```

## 6-b. データを足したあとに学習し直す

追加のデータを録ったあと、どう学習するかは**どこに録ったか**で変わります。

### 同じ `--repo-id` に `--resume` で追記した場合

データセットは1つのままなので、**ジョブ名を変えてもう一度学習するだけ**です。

```bash
pixi run -e smolvla train --repo-id food-to-board \
  --pretrained lerobot/smolvla_base \
  --steps 20000 --batch-size 8 \
  --job-name smolvla_food_v2        # ← 版ごとに変える（§6 参照）
```

### 別の `--repo-id` に録った場合（例: `food-to-board-2`）

**`lerobot-train` は1つのデータセットしか受け取りません。** リストを渡すと
`NotImplementedError: LeRobotMultiDataset is not currently implemented` で止まります。
方法は2つです。

#### 方法A: 統合してから学習する（同じタスクを増やしたなら、こちら）

```bash
pixi run merge --repo-ids food-to-board,food-to-board-2 --into food-merged
pixi run viz --repo-id food-merged --episode 0        # 中身を確認

pixi run -e smolvla train --repo-id food-merged \
  --pretrained lerobot/smolvla_base \
  --steps 30000 --batch-size 8 \
  --job-name smolvla_food_merged
```

統合には条件があります。**`fps` / `robot_type` / 特徴量（カメラ構成）が一致していること。**
一致しないと `Same fps is expected` のようなエラーで弾かれます。
**タスク文は違っていて構いません** — 統合後も各エピソードが自分の指示文を保持します。

#### 方法B: 前のチェックポイントから、新しいデータだけで続ける

```bash
pixi run -e smolvla train --repo-id food-to-board-2 \
  --pretrained outputs/train/smolvla_food_v1/checkpoints/last \
  --steps 10000 --batch-size 8 \
  --job-name smolvla_food_v2
```

統合の手間が無く、ステップ数も少なくて済みます。ただし**この学習中、モデルは
`food-to-board-2` しか見ません。** データが少ないと、最初のデータセットで覚えたことを
忘れていきます（破滅的忘却）。

### どちらを選ぶか

| `food-to-board-2` の中身 | 推奨 |
|---|---|
| **同じタスクのデータを増やしただけ** | **方法A（統合）。** Bだと1本目のデータが無駄になります |
| 条件を変えた別の状況（照明・配置など）で、両方できてほしい | **方法A（統合）** |
| 条件を変えて、**新しい条件だけ**できればいい | 方法B、または `food-to-board-2` だけでゼロから学習 |
| 1本目が失敗作（途中で中断した等） | `food-to-board-2` だけで学習。統合しない |

迷ったら**方法A**です。全データが毎バッチに混ざるので挙動が読みやすく、忘却も起きません。

### 前のモデルは消さないでください

`--job-name` を分けておけば、実機で新旧を比較できます。

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last \
  --task "..." --repo-id rollout_v1 --episodes 10 --max-rel 5
pixi run -e smolvla eval --policy outputs/train/smolvla_food_merged/checkpoints/last \
  --task "..." --repo-id rollout_v2 --episodes 10 --max-rel 5
```

「データを何本に増やしたら成功率がどれだけ上がったか」がそのまま実験結果になります。

## 7. 実機で動かす

使うのは §6 でつけた `--job-name` のディレクトリです。まず中身を確認します。

```bash
ls outputs/train/smolvla_food_v1/checkpoints/      # last があればそれを使う
```

**初回は 1 本だけ、遅く流してください。**

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last --task "pick up the carrot and put it on the cutting board" --repo-id rollout_food_v1 --episodes 1 --max-rel 3 --no-display
```

動きの方向が妥当だと確認できたら、本番の本数で回します。

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last --task "pick up the carrot and put it on the cutting board" --repo-id rollout_food_v1 --episodes 10 --max-rel 5 --no-display
```

- `--policy`: **§6 の `--job-name` と同じ名前**のディレクトリ。`checkpoints/last` でOKで、
  `pretrained_model` は自動補完されます
- `--task`: **学習時と一字一句同じ指示文**にしてください。SmolVLA は指示文を入力に使うので、
  違うと別タスク扱いになります
- `--repo-id`: 実行を記録するデータセット名で、`rollout_` 始まりが必須です。
  **学習のたびに名前を変えてください**（`rollout_food_v1` → `v2`）。あとで比較できます
- `--max-rel`: 1ステップで動ける角度の上限。**ここでは必ず付けます。**
  データ収集時とは逆で、自律動作なので安全装置が要ります（§5 の注記を参照）
- `--no-display`: Rerun ビューアを出しません。`batcher_output: Sender has been blocked ...` が
  出る環境ではこれが必須です
- 推論デバイスは自動で選ばれます。明示するなら `--device cuda` です

学習時と同じカメラ名を使っていれば `--rename_map` は不要です。

結果はあとから見返せます:

```bash
pixi run viz --repo-id rollout_food_v1 --episode 0
```

### 版を比較する

`--job-name` と `--repo-id` を版ごとに分けておけば、実機で並べて比べられます。

| 学習 | 実行 |
|---|---|
| `--job-name smolvla_food_v1` | `--policy outputs/train/smolvla_food_v1/checkpoints/last --repo-id rollout_food_v1` |
| `--job-name smolvla_food_v2` | `--policy outputs/train/smolvla_food_v2/checkpoints/last --repo-id rollout_food_v2` |

**「データを何本に増やしたら成功率が何回/10 変わったか」**がそのまま実験結果になります。
何を成功とするか（例:「30 秒以内にまな板の上に乗る」）は、**実行する前に**決めておいてください。

## 8. 安全のために

- 最初の実行は、アームの周りに物を置かず、片手を電源か Esc キーに置いて始めます
- `--max-rel 5` を外すのは、動きが妥当だと確かめてからにします。不安なら `--max-rel 3` から
- 学習が足りないモデルは**デタラメに動きます**。ステップ数が少ないチェックポイントを試すときほど
  `--max-rel` を小さくしてください
- 毎回同じ初期姿勢から始めます。想定外の動きをしたら、まず止めてから議論します

## 9. うまく動かないとき

| 症状 | 見るところ |
|---|---|
| `transformers` / `num2words` が無いというエラー | `-e smolvla` を付け忘れている。`pixi install -e smolvla` も確認 |
| `Cannot specify both --policy.path and --policy.type` | `--pretrained` と `--policy` を同時に指定している。片方にする |
| `All image features are missing from the batch` | カメラ名が `camera1` / `camera2` になっていない。`pixi run arms` で確認するか `--rename_map` を付ける |
| `Visual feature mismatch ...` | 同上。実行時のカメラ名が学習時と違う |
| CUDA のメモリ不足 | `--batch-size` を下げる。他のプロセスが GPU を使っていないか確認 |
| 動きがとても遅い・固まる | ログの `device=` が `cpu` になっていないか（`--device cuda` を明示）、`--no-display` を付ける |
| 的外れな動きをする | 学習ステップ数とデータ本数が足りているか。指示文が学習時と一致しているか |
| 1本の軌道しか再現しない | データ収集時に対象物の位置を変えていない。録り直しが必要です |

## 参考

- [SmolVLA のモデルカード](https://huggingface.co/lerobot/smolvla_base)（用途、入出力、学習目的）
- [SmolVLA 論文](https://arxiv.org/abs/2506.01844)
- [`lerobot/svla_so101_pickplace`](https://huggingface.co/datasets/lerobot/svla_so101_pickplace)（SO-101 の公式デモデータセット。50エピソード、カメラ `up` / `side`）
- [MolmoAct2 を実機で動かす手順](./molmoact2_so101_ja.md)（ゼロショットで動かしたい場合）
