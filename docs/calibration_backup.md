# Saving and restoring the calibration (the zero reference)

🇯🇵 日本語版: [calibration_backup_ja.md](./calibration_backup_ja.md)

How to carry a calibration across days, machines and people **without recalibrating**.

## Why it matters

What `pixi run calibrate` decides is each motor's **`homing_offset` (which position counts as
zero)** and its **range of motion** (`range_min` / `range_max`).

Change it and **the same physical pose reads as a different angle**.

```
recorded under calibration A:  some pose -> "shoulder = 30 deg"
after recalibration B:         same pose -> "shoulder = 35 deg"
```

The dataset says "given this image, output 30", but on the robot 30 now means a different pose.
**Every joint is off, and nothing raises an error.**

So: **do not recalibrate between collecting data, training, and running on the arm.**

## Where the calibration lives

Not in the repository — in the home cache.

```
~/.cache/huggingface/lerobot/calibration/robots/so101_follower/<id>.json
~/.cache/huggingface/lerobot/calibration/teleoperators/so101_leader/<id>.json
```

It holds five numbers per motor:

```json
{ "shoulder_pan": { "id": 1, "drive_mode": 0, "homing_offset": -312,
                    "range_min": 764, "range_max": 3284 }, ... }
```

lerobot loads this file automatically when it exists, so **a new day needs no recalibration**:
plug the arm in, run `pixi run teleop`, and it works.

`<id>` is the id you registered with `pixi run set-port`. **That id is the key that points at
the calibration file.**

## Four ways it gets lost

| Cause | What happens |
|---|---|
| **Re-cloning the repository** | `.so101_arms.json` is gitignored, so it is gone. Registering again **under a different id creates a fresh calibration file** and orphans the old one |
| **Working on another PC** | a different `~/.cache`, so no calibration at all |
| **A shared lab PC** | someone recalibrating the same id overwrites it |
| **Something moved physically** (horn slipped, motor swapped) | the file still loads **without any error** — it just no longer matches reality |

The last one is the nasty one: it passes silently until you watch the arm misbehave.

## 1. Choose your own id and write it down (most important)

Do not leave it at the default `my_awesome_follower_arm`.

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
```

After a re-clone, **registering again with `--id food_follower` picks the same calibration file
back up**. As long as you know the id, there is nothing to redo.

The id is stored in `.so101_arms.json`; `pixi run arms` prints it.

## 2. Back it up

Two things: the calibration itself, and the registry that records the id.

```bash
mkdir -p ~/so101_backup
cp -r ~/.cache/huggingface/lerobot/calibration ~/so101_backup/
cp .so101_arms.json ~/so101_backup/

# keep the fingerprint too (see below)
pixi run check follower > ~/so101_backup/check_follower.txt
pixi run check leader   > ~/so101_backup/check_leader.txt
```

The moment right after finishing a recording session is the one worth capturing.

> `.so101_arms.json` holds **that machine's serial ports**. Restored on another PC the ports are
> probably different, so run `pixi run set-port` again there. **The calibration survives as long
> as the id is the same.**

## 3. Restore it

```bash
cp -r ~/so101_backup/calibration ~/.cache/huggingface/lerobot/
cp ~/so101_backup/.so101_arms.json .
pixi run arms            # check the ids and ports
```

If the ports changed (cable re-plugged, different PC), register again **with the same id**:

```bash
pixi run set-port follower --id food_follower
```

## 4. Check the fingerprint when you resume

`pixi run check follower` prints each motor's `homing_offset`. **That is the fingerprint.**

```
motor          id  raw_pos  homing_off  true_pos  calib_off
shoulder_pan    1     2041        -312      1729       -318
shoulder_lift   2     1987         145      2132         85
...
```

Compare the `homing_off` column against the `check_follower.txt` you saved. It takes 30 seconds.

```bash
pixi run check follower > /tmp/now.txt
diff <(awk '{print $1, $4}' ~/so101_backup/check_follower.txt) <(awk '{print $1, $4}' /tmp/now.txt)
```

`raw_pos` and `true_pos` change with the arm's current pose — ignore them.
**A changed `homing_off` means someone recalibrated, or something moved physically.**

## 5. Deciding whether to recalibrate

| Situation | Recalibrate | Training data |
|---|---|---|
| Just a new day, arm untouched | **no** | still valid |
| `homing_off` matches the saved fingerprint | **no** | still valid |
| Moved to another PC (backup available) | no — restore it | still valid |
| `homing_off` changed | **yes** | **record again** |
| Horn or motor was touched | **yes** | **record again** |

**Recalibrating invalidates the training data**, for the reason at the top: the same pose now
reads as a different angle. A policy already trained under the old calibration will not behave
correctly under the new one either.

## Note: MolmoAct2 is a different case

The [MolmoAct2 guide](./molmoact2_so101.md) runs zero-shot — a model trained on **someone
else's** data. There, being self-consistent is not enough: you have to match *their* calibration
convention, which is why the absolute accuracy of the mid-range pose drives the success rate.

When you record and train on your own data, as with [SmolVLA](./smolvla_so101.md) or ACT,
**consistency matters more than absolute accuracy.**

## Related

- [README §5.3](../README.md) — how to run the calibration itself
- [Motor ID setup](./motor_setup.md) — when a motor is replaced
- [Running SmolVLA on a real SO-101](./smolvla_so101.md)
- [Running MolmoAct2 on a real arm](./molmoact2_so101.md)
