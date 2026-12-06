# 校正（0度の基準位置）を保存・復元する

🇬🇧 English version: [calibration_backup.md](./calibration_backup.md)

複数日・複数台・複数人にまたがる作業で、**校正をやり直さずに済ませる**ための手順です。

## 先に用語の整理 — id と校正は別物です

よく混同されますが、この2つは別の作業です。

| コマンド | 何をするか | どこに書かれるか |
|---|---|---|
| `set-port follower --id X` | シリアルポートを検出し、**このアームを `X` という名前で呼ぶ**と決める。**0度は一切設定しない** | `.so101_arms.json` |
| `calibrate follower` | **0度の基準（`homing_offset`）と可動域を決める** | `~/.cache/.../calibration/robots/so101_follower/`**`X`**`.json` とサーボ本体 |

**「校正」と「0度の設定」は同じもの**です。`id` はそれとは別で、**校正ファイルのファイル名**にすぎません。

```
set-port follower --id food_follower   → 「このアームは food_follower」と記録
calibrate follower                      → food_follower.json に 0度と可動域を書く
（以後の接続）                           → food_follower.json を探して読む
```

つまり id は**校正ファイルへのポインタ**です。id が変わると別のファイルを探しに行き、無ければ
その場で校正が始まります。

> 校正値は**サーボ本体のレジスタにも書かれています**（`Homing_Offset` / `Min_Position_Limit` /
> `Max_Position_Limit`）。JSON はその控えです。lerobot の `is_calibrated` は
> **ファイルとサーボが一致するか**を見ています。

## なぜ再校正してはいけないのか

`homing_offset` がずれると、**同じ物理姿勢が違う角度として読まれます**。

```
校正 A で記録:    ある姿勢 → 「肩 = 30 度」
再校正 B のあと:  同じ姿勢 → 「肩 = 35 度」
```

学習データには「この画像のとき 30 を出力せよ」と書いてあるのに、実機では 30 が別の姿勢を指します。
**全関節がずれたまま動きます。エラーは出ません。**

```
校正 → データ収集 → 学習 → 実機実行
     └────── この間は再校正しない ──────┘
```

---

# A. 初回にやること

```bash
# 1. ポートと id を登録する。id は自分で決めて必ず記録すること
#    （既定の my_awesome_follower_arm のままだと、再クローン時に迷子になりやすい）
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader

# 2. モーター ID が未設定・交換した場合だけ（通常は不要）
pixi run setup-motors follower

# 3. 診断。応答しないモータや範囲外の関節をここで潰す
pixi run check follower
pixi run check leader

# 4. 校正。リーダーとフォロワーの両方に必要
pixi run calibrate follower
pixi run calibrate leader

# 5. バックアップ。ここで 1 回取れば以後は不要
mkdir -p ~/so101_backup
cp -r ~/.cache/huggingface/lerobot/calibration ~/so101_backup/
cp .so101_arms.json ~/so101_backup/
pixi run check follower > ~/so101_backup/check_follower.txt
pixi run check leader   > ~/so101_backup/check_leader.txt
```

- `calibrate` は保存済みの port と id を読むので、**`set-port` より先には実行できません**
- モーター ID の割り当ても校正より先です（バスが通信できないと校正できないため）
- 手順 5 の `check_*.txt` が、あとで照合する**指紋**になります

> **校正を忘れて `teleop` や `record` を実行すると、その場で校正プロンプトが始まります。**
> lerobot の `connect()` が `if not self.is_calibrated: self.calibrate()` となっているためです。
> 記録セッションの途中で姿勢合わせをさせられるので、先に済ませてください。

---

# B. 2 回目以降にやること

**原則として校正は不要です。** `~/.cache` に残っていて、接続時に自動で読み込まれます。
状況別に、やることだけ挙げます。

## B-1. 同じ PC で続きをやる（アームは触っていない）

**何もしなくて構いません。** 念のため指紋を照合するなら:

```bash
pixi run arms                                    # id とポートの確認
pixi run check follower > /tmp/now.txt
diff ~/so101_backup/check_follower.txt /tmp/now.txt
```

`raw_pos` と `true_pos` はアームの今の姿勢で変わるので、差分が出ても問題ありません。
**`homing_off` の列だけ**見たい場合:

```bash
diff <(awk '{print $1, $4}' ~/so101_backup/check_follower.txt) \
     <(awk '{print $1, $4}' /tmp/now.txt)
```

ここに差分が出たら、誰かが再校正したか、物理的に何かが変わっています。

## B-2. リポジトリを再クローンした（同じ PC）

`.so101_arms.json` は `.gitignore` されているので消えますが、**校正ファイルは `~/.cache` にあるので無事です。**
同じ id で登録し直すだけです。

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
pixi run arms
```

**ここで違う id を付けると、前の校正を見失います。** 既定名のまま進めないでください。

## B-3. 別の PC で作業する／`~/.cache` を失った

バックアップから復元します。

```bash
cp -r ~/so101_backup/calibration ~/.cache/huggingface/lerobot/
cp ~/so101_backup/.so101_arms.json .
pixi run arms
```

**ポートはマシンごとに違います。** `.so101_arms.json` のポートが合わない場合は、
**同じ id のまま**登録し直してください。校正は維持されます。

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
```

## B-4. 校正プロンプトが出たとき

接続時やサーボとファイルが食い違ったときに、これが出ます。

```
Press ENTER to use provided calibration file associated with the id food_follower,
or type 'c' and press ENTER to run calibration:
```

| 入力 | 結果 |
|---|---|
| **Enter** | **既存ファイルをサーボに書き戻して終了。** 姿勢を取り直す必要はありません |
| `c` + Enter | 実際の校正が走り、**ファイルもサーボも上書き**されます |

**Enter を押してください。** 意図して取り直す場合以外、`c` は押さないこと。

このプロンプトが出るのは**ファイルが存在する場合だけ**です。ファイルが無いと、いきなり
実際の校正手順（可動域の真ん中 → 端から端まで）が始まります。

---

# 校正を取り直すとき

## 上書きの挙動

同じ id で `calibrate` を実行し、プロンプトで `c` を選ぶと:

- `<id>.json` が新しい値で置き換わります。**元の値は消えます**（バックアップが無ければ復元不可）
- **サーボのレジスタも同時に書き換わります**
- その校正で録った**学習データは無効**になります
- その校正で学習した**ポリシーも無効**になります

## 元を残したまま取り直す（A/B）

**違う id で校正すれば、古いファイルはそのまま残ります。**

```bash
pixi run set-port follower --id food_follower_v2
pixi run calibrate follower        # food_follower_v2.json が新規作成される
```

ただし**サーボ側は新しい値に書き換わります**（これは避けられません）。

元に戻したくなったら、古い id で登録し直して接続します。ファイルが残っているので B-4 の
プロンプトが出ます。**Enter を押せば古い値がサーボに書き戻されて完了**です。

```bash
pixi run set-port follower --id food_follower
pixi run check follower            # プロンプトが出たら Enter
```

> `check` が表示する `homing_off` は**サーボの現在値**です。id を切り替えただけでは変わりません。
> **書き戻しが済むまで**は新しい値のままなので、指紋照合の順序に注意してください。

## 再校正すべきか迷ったら

| 状況 | 再校正 | 学習データ |
|---|---|---|
| 日をまたいだだけ。アームは触っていない | **不要** | そのまま使える |
| `check` の `homing_off` が初日と同じ | **不要** | そのまま使える |
| 別 PC に移った（バックアップあり） | 不要（B-3 で復元） | そのまま使える |
| 再クローンしたが同じ id で登録した | 不要（B-2） | そのまま使える |
| `homing_off` が変わっている | **必要** | **録り直し** |
| ホーンやモーターを触った | **必要** | **録り直し** |

---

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
