# 双腕 SO-101 で SmolVLA を動かすまで（公式コマンド版）

🇬🇧 English version: [bimanual_smolvla.md](./bimanual_smolvla.md)

リーダー2本・フォロワー2本・カメラ3台（俯瞰 + 各腕の手首）で、
**ポート特定 → モーターID → 校正 → テレオペ → データ収集 → SmolVLA の学習 → 実機実行**まで通す手順です。

> **検証状況（2026-12-06）**: lerobot v0.7.0 のソースと公式のコマンド例に基づいて構成しました。
> **実機では未検証**です。最初の1回は運営に立ち会ってもらってください。

## この文書だけ `pixi run <タスク>` を使いません

README の単腕手順は `pixi run record` のような短縮タスクを使いますが、**双腕には用意していません**。
代わりに**lerobot の公式コマンドをそのまま**叩きます。

```bash
pixi run lerobot-record --robot.type=bi_so_follower ...
```

`pixi run` は定義済みタスクだけでなく**任意のコマンドを環境内で実行できます**。
pixi は環境（lerobot 0.7.0 / ffmpeg 7 / Python 3.12 のピン留め）を用意する役だけです。

> ラボのステーション PC が conda の `lerobot` 環境なら、`pixi run ` の部分を外せば同じコマンドが通ります。

**コマンド中の `/dev/ttyACM*` とカメラ番号は、必ず自分の環境の値に書き換えてください。**

## 0. 必要なもの

| 項目 | 条件 |
|---|---|
| アーム | リーダー 2本、フォロワー 2本 |
| カメラ | **3台**（俯瞰 1台、左手首 1台、右手首 1台） |
| PC（収集・実行） | ロボットを繋いだ PC |
| PC（学習） | GPU 16GB 程度。別マシンで構いません |
| デモ本数 | 50本以上（できれば100本） |

## 1. 環境を用意する

```bash
pixi install                 # 既定環境
pixi install -e smolvla      # SmolVLA 用（transformers / num2words / accelerate）
pixi run -e smolvla python -c "import torch; print(torch.cuda.is_available())"   # True
```

## 2. ポートを特定する

4本それぞれについて、**1本だけ USB を抜いて**どのポートが消えるかで特定します。

```bash
pixi run lerobot-find-port
```

結果をメモしてください。以降すべてのコマンドで使います。

| 役割 | ポート（例） |
|---|---|
| follower 左 | `/dev/ttyACM0` |
| follower 右 | `/dev/ttyACM1` |
| leader 左 | `/dev/ttyACM2` |
| leader 右 | `/dev/ttyACM3` |

## 3. モーターIDを割り当てる

**組み立て直後は必ずこの段階が要ります。** 出荷時のサーボは**全部 ID=1** なので、IDを振らないと
ID 2〜6 を呼んでも誰も応答せず、次の校正が
`Failed to enable torque ... on 'wrist_flex' (motor ID 4)` のような形で止まります。

4本それぞれに対して実行します。**リーダーは `--robot.*` ではなく `--teleop.*`** です。

```bash
# follower 左
pixi run lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
# follower 右
pixi run lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM1
# leader 左
pixi run lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM2
# leader 右
pixi run lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM3
```

### 1個ずつバスに繋ぎ替えます

```
Connect the controller board to the 'gripper' motor only and press enter.
'gripper' motor id set to 6
Connect the controller board to the 'wrist_roll' motor only and press enter.
'wrist_roll' motor id set to 5
...
```

- **そのモーター1個だけ**を制御基板に繋いだ状態で Enter を押します。他は外してください
- 順番は**グリッパー側から根元へ**（内部で `reversed` されています）
- 6個終わったら、配線を元の数珠つなぎに戻します

繋いだまま進めると全部同じIDになるので、ここは面倒でも1個ずつやってください。

### 確認

全モーターの応答を一覧できる診断があります（この診断だけは短縮タスクを使います）。

```bash
pixi run set-port follower --id bimanual_follower_left    # 一時的に登録
pixi run check follower
```

```
motor          id  raw_pos  homing_off  true_pos  calib_off
shoulder_pan    1     2041        -312      1729       -318
shoulder_lift   2     1987         145      2132         85
...
```

6個とも数値が出れば成功です。`NO RESPONSE` が残っていたら、そのIDが振れていないか配線です。

> すでにIDが振られたアームなら、この節は飛ばして構いません。交換した1個だけ振り直す場合は
> [モーター ID の設定手順](./motor_setup_ja.md)を参照してください。

## 4. 校正する

**双腕型で一度に両腕を校正できます。** 左腕 → 右腕の順にプロンプトが出ます。

```bash
pixi run lerobot-calibrate \
  --robot.type=bi_so_follower \
  --robot.id=bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM0 \
  --robot.right_arm_config.port=/dev/ttyACM1
```

```bash
pixi run lerobot-calibrate \
  --teleop.type=bi_so_leader \
  --teleop.id=bimanual_leader \
  --teleop.left_arm_config.port=/dev/ttyACM2 \
  --teleop.right_arm_config.port=/dev/ttyACM3
```

各段階は「全関節を**可動域の真ん中**に置いて Enter」→「全関節を端から端まで動かして Enter」です。
真ん中の姿勢は[公式の校正動画](https://huggingface.co/docs/lerobot/main/en/so101#calibration-video)で確認してください。

### `--id` が校正ファイル名になります

`bi_so_*` は各腕の校正 id を **`<--id の値>_left` / `_right`** として扱います。上のコマンドなら:

```
~/.cache/huggingface/lerobot/calibration/robots/so101_follower/bimanual_follower_left.json
                                                              /bimanual_follower_right.json
~/.cache/huggingface/lerobot/calibration/teleoperators/so101_leader/bimanual_leader_left.json
                                                                   /bimanual_leader_right.json
```

**以降のコマンドでも同じ `--robot.id=bimanual_follower` を使ってください。** 変えると別の校正を探しに行きます。

**データ収集 → 学習 → 実機実行の間に再校正してはいけません。** 関節角の基準がずれて、学習データが無効になります。
保存と復元は [calibration_backup_ja.md](./calibration_backup_ja.md) を参照してください。

## 5. カメラを確認する

```bash
pixi run lerobot-find-cameras opencv
```

`outputs/captured_images/` に各カメラの画像が保存されるので、**どの番号がどのカメラか**を確認します。

| カメラ | 番号（例） | 名前 |
|---|---|---|
| 俯瞰 | 0 | `camera1` |
| 左手首 | 1 | `camera2` |
| 右手首 | 2 | `camera3` |

### 名前を `camera1/2/3` にする理由

`lerobot/smolvla_base` は入力を `observation.images.camera1` / `camera2` / `camera3` と宣言しています。
**この名前で録れば、学習時も実行時も `--rename_map` が一切不要**になります。

### 3台とも `--robot.cameras`（トップレベル）に置く理由

`bi_so_follower` には 2 種類のカメラ指定があります。

| 指定先 | データセットのキー |
|---|---|
| **`--robot.cameras`（トップレベル）** | **`camera1` のまま** |
| `--robot.left_arm_config.cameras` | `left_camera2` のように**接頭辞が付く** |

手首カメラも物理的にどちらの腕に付いていようが、**トップレベルに置けばキーがそのまま残ります**。
SmolVLA と名前を合わせるため、3台ともトップレベルに置きます。

以降、この 3台ぶんの指定を `CAMERAS` と呼びます。長いので毎回コピーしてください。

```
--robot.cameras='{ camera1: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, camera2: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}, camera3: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}'
```

> `failed to set fps` が出たら `fourcc: MJPG` を足すか、解像度を 320x240 に下げてください。

## 6. テレオペで動かす

```bash
pixi run lerobot-teleoperate \
  --robot.type=bi_so_follower \
  --robot.id=bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM0 \
  --robot.right_arm_config.port=/dev/ttyACM1 \
  --robot.cameras='{ camera1: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, camera2: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}, camera3: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}' \
  --teleop.type=bi_so_leader \
  --teleop.id=bimanual_leader \
  --teleop.left_arm_config.port=/dev/ttyACM2 \
  --teleop.right_arm_config.port=/dev/ttyACM3 \
  --display_data=true
```

初回は**物を置かずに**動かして、左右のリーダーが対応するフォロワーを動かすか確認してください。

### 動かなくなったら

`batcher_output: Sender has been blocked for over 5 seconds waiting for space in channel` が出る場合、
Rerun の描画が追いつかず制御ループごと止まっています。**`--display_data=true` を外してください。**

### 初回のゆっくり確認

フォロワーの動きを抑えたい場合は、**腕ごと**に上限を指定します（双腕型にはトップレベルの指定がありません）。

```bash
  --robot.left_arm_config.max_relative_target=5 \
  --robot.right_arm_config.max_relative_target=5 \
```

## 7. 学習データを集める

テレオペのコマンドに、`lerobot-record` とデータセット指定を足すだけです。

```bash
HF_USER=$(pixi run python -c "from huggingface_hub import whoami; print(whoami()['name'])" 2>/dev/null || echo local)

pixi run lerobot-record \
  --robot.type=bi_so_follower \
  --robot.id=bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM0 \
  --robot.right_arm_config.port=/dev/ttyACM1 \
  --robot.cameras='{ camera1: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, camera2: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}, camera3: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}' \
  --teleop.type=bi_so_leader \
  --teleop.id=bimanual_leader \
  --teleop.left_arm_config.port=/dev/ttyACM2 \
  --teleop.right_arm_config.port=/dev/ttyACM3 \
  --dataset.repo_id=$HF_USER/bimanual-pickplace \
  --dataset.num_episodes=50 \
  --dataset.single_task="pick up the carrot and put it on the cutting board" \
  --dataset.fps=30 \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=15 \
  --dataset.push_to_hub=false \
  --dataset.no_stamp=true
```

| 指定 | 理由 |
|---|---|
| `--dataset.no_stamp=true` | **必須。** 付けないと repo_id に日時が付き、後の学習コマンドで名前が一致しなくなります |
| `--dataset.episode_time_s=30` | 既定 60 秒。キーを押さなくても自動で次へ進みます |
| `--dataset.reset_time_s=15` | エピソード間に物を置き直す時間 |
| `--dataset.single_task` | **全エピソードで同じ文字列**にしてください |
| `--max_relative_target` を**付けない** | 下記 |

### 記録時に `max_relative_target` を付けてはいけません

lerobot 0.7.0 の `record_loop` は、**キャップ前**の指令をデータセットに保存します。

```python
# Action can eventually be clipped using `max_relative_target`,
# TODO(...): we should use a pipeline step to clip the action, ...
_sent_action = robot.send_action(robot_action_to_send)   # ← 戻り値は使われていない
...
action_frame = build_dataset_frame(dataset.features, action_values, prefix=ACTION)
```

キャップを付けると、**観測（実際の動き）と教師信号（キャップ前の指令）が食い違った**データセットになります。
安全装置が要るのは §9 の自律実行のときだけです。

### 録画中の操作（ターミナルをフォーカス）

| キー | 動作 |
|---|---|
| `→` / `n` | このエピソードを終えて次へ |
| `←` / `r` | **やり直し**（失敗したらこれ） |
| `Esc` / `q` | **セッション全体を終了** |

`q` は全体終了なので誤爆に注意してください。

### 成功率を左右するのは録り方です

- **毎回、対象物の位置と向きを変える。** 同じ位置ばかりだと1本の軌道を暗記するだけになります
- 置き先（まな板など）も少し動かす
- 失敗したら `r` でやり直す

録れたら確認します。

```bash
pixi run lerobot-dataset-viz --repo-id $HF_USER/bimanual-pickplace --episode-index 0
```

### 追記する場合

```bash
  --resume=true \
  --dataset.root=$HOME/.cache/huggingface/lerobot/$HF_USER/bimanual-pickplace \
  --dataset.num_episodes=5     # ← 「追加で5本」の意味になります
```

**`--dataset.root` は必須です。** 無いと `resume() requires an explicit 'root' directory` で止まります。

## 8. SmolVLA を学習する

**双腕（12関節）でそのまま学習できます。** SmolVLA は内部で状態と行動を 32 次元にパディングし、
出力はデータセット由来の次元（12）に切り戻すので、関節数に依存しません。

```bash
pixi run -e smolvla lerobot-train \
  --dataset.repo_id=$HF_USER/bimanual-pickplace \
  --policy.path=lerobot/smolvla_base \
  --policy.device=cuda \
  --steps=20000 \
  --batch_size=8 \
  --job_name=smolvla_bimanual_v1 \
  --output_dir=outputs/train/smolvla_bimanual_v1 \
  --policy.push_to_hub=false
```

| 指定 | 理由 |
|---|---|
| `--policy.path=lerobot/smolvla_base` | **`--policy.type` と同時に指定できません**（`Cannot specify both --policy.path and --policy.type`）。SmolVLA はゼロショットで動かないので、必ずベースから継続学習します |
| `--output_dir` | **実行ごとに変えてください。** 既存だと `FileExistsError` で止まります（上書き防止） |
| `--batch_size` | GPU メモリに合わせて下げる |

学習は数時間かかります。**ロボットは不要**なので、GPU のある別マシンで構いません。
チェックポイントは `outputs/train/smolvla_bimanual_v1/checkpoints/last/pretrained_model/` に出ます。

比較対象として ACT も同じデータで学習できます（`--policy.type=act`、`--policy.path` は付けない）。

## 9. 学習したポリシーで動かす

```bash
pixi run -e smolvla lerobot-rollout \
  --strategy.type=episodic \
  --policy.path=outputs/train/smolvla_bimanual_v1/checkpoints/last/pretrained_model \
  --device=cuda \
  --policy.device=cuda \
  --robot.type=bi_so_follower \
  --robot.id=bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM0 \
  --robot.right_arm_config.port=/dev/ttyACM1 \
  --robot.left_arm_config.max_relative_target=5 \
  --robot.right_arm_config.max_relative_target=5 \
  --robot.cameras='{ camera1: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, camera2: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}, camera3: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}' \
  --task="pick up the carrot and put it on the cutting board" \
  --dataset.repo_id=$HF_USER/rollout_bimanual_v1 \
  --dataset.num_episodes=10 \
  --fps=30 \
  --dataset.fps=30 \
  --dataset.push_to_hub=false \
  --dataset.no_stamp=true
```

| 指定 | 理由 |
|---|---|
| `--task` | **学習時と一字一句同じ文字列。** SmolVLA は指示文を入力に使います |
| `--dataset.repo_id` | **`rollout_` 始まりが必須**です |
| `--max_relative_target` | **ここでは必ず付けます。** 自律動作なので安全装置が要ります。腕ごとの指定であることに注意 |
| `--device` と `--policy.device` | チェックポイントの保存値が使われてしまうので、両方明示します |
| カメラ | **学習時と同じ名前・同じ台数**にしてください |

### 初回の進め方

1. 机の上を空にする
2. 1本だけ、遅く流す（`--dataset.num_episodes=1`、`max_relative_target=3`）
3. 動きの方向が妥当だと確認できたら本番

**肩や肘が逆方向に動いたら即停止。** カメラ名か校正のずれが疑われます。

## 10. 安全のために

- 最初の実行は物を置かず、**1本のアームにつき1人**が見る役につく
- `Ctrl+C` で止まります。終了時にトルクが切れて**アームが脱力して落ちる**ので、支える準備を
- 毎回同じ初期姿勢から始める
- `max_relative_target` を外すのは、動きが妥当だと確かめてから

## 11. うまく動かないとき

| 症状 | 見るところ |
|---|---|
| `batcher_output: Sender has been blocked ...` | `--display_data=true` を外す。カメラの解像度・fps を下げる |
| `resume() requires an explicit 'root'` | `--resume=true` に `--dataset.root=...` を添える |
| `Cannot specify both --policy.path and --policy.type` | どちらか一方にする |
| `FileExistsError: Output directory ... already exists` | `--output_dir` と `--job_name` を変える（上書き防止です） |
| `All image features are missing from the batch` | カメラ名が `camera1/2/3` になっていない。`--robot.cameras` に置いたか（`left_arm_config` だと接頭辞が付きます） |
| `Visual feature mismatch ...` | 同上。実行時のカメラ名・台数が学習時と違う |
| CUDA のメモリ不足 | `--batch_size` を下げる |
| 動きがとても遅い・固まる | `--device=cuda` を明示。`--display_data` を外す |
| 的外れな動き | `--task` が学習時と一致しているか。データ本数・ステップ数が足りているか |
| 1本の軌道しか再現しない | 収集時に対象物の位置を変えていない。録り直しです |
| `Failed to enable torque ... (motor ID N)` | そのIDが未設定（§3 をやる）、デイジーチェーンのケーブル、12V電源の順に疑う |
| 片腕だけおかしい | その腕の校正を確認。`--robot.id` が校正時と同じか |

## 関連

- [校正の保存・復元](./calibration_backup_ja.md)
- [モーター ID の設定手順](./motor_setup_ja.md)
- [単腕で SmolVLA を動かす手順](./smolvla_so101_ja.md) — 短縮タスク（`pixi run record` 等）を使う版
- [MolmoAct2 を実機で動かす手順](./molmoact2_so101_ja.md) — 単腕のみ。双腕では使えません
