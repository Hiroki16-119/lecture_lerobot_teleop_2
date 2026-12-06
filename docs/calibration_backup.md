# Saving and restoring the calibration (the zero reference)

🇯🇵 日本語版: [calibration_backup_ja.md](./calibration_backup_ja.md)

How to carry a calibration across days, machines and people **without recalibrating**.

## First, two things that get confused: the id is not the calibration

| Command | What it does | Where it is written |
|---|---|---|
| `set-port follower --id X` | finds the serial port and decides that **this arm is called `X`**. It sets **no** zero | `.so101_arms.json` |
| `calibrate follower` | decides **the zero (`homing_offset`) and the range of motion** | `~/.cache/.../calibration/robots/so101_follower/`**`X`**`.json`, and the servos |

**"Calibration" and "setting the zero" are the same thing.** The `id` is separate — it is just
the *filename* the calibration is filed under.

```
set-port follower --id food_follower   -> "this arm is food_follower"
calibrate follower                      -> writes zero and range into food_follower.json
(every later connection)                -> looks for food_follower.json and loads it
```

So the id is a **pointer to the calibration file**. Change it and lerobot looks for a different
file; if there is none, calibration starts there and then.

> The calibration also lives **in the servos' own registers** (`Homing_Offset`,
> `Min_Position_Limit`, `Max_Position_Limit`). The JSON is a copy. lerobot's `is_calibrated`
> checks that **the file and the servos agree**.

## Why you must not recalibrate mid-project

Change `homing_offset` and **the same physical pose reads as a different angle**.

```
recorded under calibration A:  some pose -> "shoulder = 30 deg"
after recalibration B:         same pose -> "shoulder = 35 deg"
```

The dataset says "given this image, output 30", but on the robot 30 now means a different pose.
**Every joint is off, and nothing raises an error.**

```
calibrate -> record -> train -> run on the arm
          └────── do not recalibrate in here ──────┘
```

---

# A. What to do the first time

```bash
# 1. Register the port and the id. Pick the id yourself and write it down
#    (leaving the default my_awesome_follower_arm is how a calibration gets orphaned).
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader

# 2. Only if motor IDs are unset or a motor was replaced.
pixi run setup-motors follower

# 3. Diagnose. Catch a non-responding motor or an out-of-range joint here.
pixi run check follower
pixi run check leader

# 4. Calibrate. Both the leader and the follower need it.
pixi run calibrate follower
pixi run calibrate leader

# 5. Back it up. Once is enough — there is no periodic saving to do.
mkdir -p ~/so101_backup
cp -r ~/.cache/huggingface/lerobot/calibration ~/so101_backup/
cp .so101_arms.json ~/so101_backup/
pixi run check follower > ~/so101_backup/check_follower.txt
pixi run check leader   > ~/so101_backup/check_leader.txt
```

- `calibrate` reads the saved port and id, so it **cannot run before `set-port`**.
- Motor IDs have to exist before calibration, or the bus cannot talk to the motors.
- The `check_*.txt` from step 5 is the **fingerprint** you will diff against later.

> **Skip calibration and `teleop` or `record` will start it for you, mid-session.** lerobot's
> `connect()` is `if not self.is_calibrated: self.calibrate()`. Being asked to pose the arm in
> the middle of a recording run is not what you want.

---

# B. What to do every time after that

**Normally nothing.** The calibration sits in `~/.cache` and is loaded automatically on connect.
By situation:

## B-1. Same PC, carrying on (the arm was not touched)

**Nothing to do.** To check the fingerprint anyway:

```bash
pixi run arms                                    # ids and ports
pixi run check follower > /tmp/now.txt
diff ~/so101_backup/check_follower.txt /tmp/now.txt
```

`raw_pos` and `true_pos` move with the arm's current pose, so differences there are fine.
For **the `homing_off` column only**:

```bash
diff <(awk '{print $1, $4}' ~/so101_backup/check_follower.txt) \
     <(awk '{print $1, $4}' /tmp/now.txt)
```

A difference here means someone recalibrated, or something moved physically.

## B-2. Re-cloned the repository (same PC)

`.so101_arms.json` is gitignored and therefore gone, but **the calibration is in `~/.cache` and
survived.** Just register again under the same id.

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
pixi run arms
```

**A different id here loses the calibration.** Do not take the default name.

## B-3. Another PC, or `~/.cache` was lost

Restore from the backup.

```bash
cp -r ~/so101_backup/calibration ~/.cache/huggingface/lerobot/
cp ~/so101_backup/.so101_arms.json .
pixi run arms
```

**Ports differ per machine.** If the restored ports are wrong, register again **keeping the same
id** — the calibration is kept.

```bash
pixi run set-port follower --id food_follower
pixi run set-port leader   --id food_leader
```

## B-4. When the calibration prompt appears

On connect, or whenever the servos and the file disagree:

```
Press ENTER to use provided calibration file associated with the id food_follower,
or type 'c' and press ENTER to run calibration:
```

| Input | Result |
|---|---|
| **ENTER** | **writes the existing file back to the servos and returns.** No posing required |
| `c` + ENTER | runs a real calibration and **overwrites both the file and the servos** |

**Press ENTER.** Only type `c` when you mean to redo it.

The prompt only appears **when the file exists**. With no file, the real calibration procedure
(middle of the range, then end to end) starts immediately.

---

# Redoing a calibration

## What gets overwritten

Running `calibrate` under the same id and answering `c`:

- `<id>.json` is replaced. **The old values are gone** (unrecoverable without a backup).
- **The servo registers are rewritten too.**
- Data recorded under the old calibration becomes **invalid**.
- A policy trained on that data becomes **invalid**.

## Redo without losing the old one (A/B)

**Calibrate under a different id and the old file stays untouched.**

```bash
pixi run set-port follower --id food_follower_v2
pixi run calibrate follower        # creates food_follower_v2.json
```

The servos still get the new values — that part is unavoidable.

To go back, register under the old id and connect. The file is still there, so the B-4 prompt
appears: **press ENTER and the old values are written back to the servos.**

```bash
pixi run set-port follower --id food_follower
pixi run check follower            # press ENTER at the prompt
```

> The `homing_off` that `check` prints is **the servos' current value**. Switching the id alone
> does not change it — it stays on the new values **until the write-back happens**. Keep that in
> mind when comparing fingerprints.

## Deciding whether to recalibrate

| Situation | Recalibrate | Training data |
|---|---|---|
| Just a new day, arm untouched | **no** | still valid |
| `homing_off` matches the saved fingerprint | **no** | still valid |
| Moved to another PC (backup available) | no — restore, see B-3 | still valid |
| Re-cloned but registered under the same id | no — see B-2 | still valid |
| `homing_off` changed | **yes** | **record again** |
| Horn or motor was touched | **yes** | **record again** |

---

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
