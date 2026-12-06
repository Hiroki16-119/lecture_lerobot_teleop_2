# Running SmolVLA on a real SO-101

🇯🇵 日本語版: [smolvla_so101_ja.md](./smolvla_so101_ja.md)

How to drive an SO-101 with the VLA "SmolVLA", starting from
[`lerobot/smolvla_base`](https://huggingface.co/lerobot/smolvla_base).

> **Verification status (2026-12-06)**: the environment definition and the command construction
> were checked. **Running on real hardware and training the model are not verified yet.**
> Have a staff member present for the first run.

## The key difference from MolmoAct2: there is no zero-shot

The [MolmoAct2 guide](./molmoact2_so101.md) runs a pretrained model as-is. **SmolVLA cannot do
that.** Its model card is explicit:

> **Intended use: Base model to fine tune on your specific use case**

`lerobot/smolvla_base` is a starting point, not a finished policy. Deployed untouched it moves
at random. So the flow is:

```
collect demonstrations by teleoperation  ->  fine-tune from smolvla_base  ->  run on the arm
```

Collection and training follow [README §6](../README.md). This document covers only what is
specific to SmolVLA: the environment, camera naming, training and deployment.

## Why SmolVLA

| | SmolVLA | MolmoAct2 |
|---|---|---|
| Model size | **0.9 GB** (~450M parameters) | 21.8 GB (~5.5B parameters) |
| Zero-shot | **no** — must be fine-tuned | yes |
| Full fine-tune | **fits a 16 GB GPU** | needs 55 GiB+ |
| Language conditioned | yes | yes |
| Cameras | up to 3 | exactly 2 |

MolmoAct2 runs out of the box but cannot be adapted on your hardware. SmolVLA needs training but
can be specialised for your task on the GPU you have. To raise the success rate of one task,
SmolVLA is the one to use.

## 0. What you need

| Item | Requirement | Source |
|---|---|---|
| PC (training) | a ~16 GB GPU | a 0.9 GB model leaves room for a full fine-tune |
| PC (deployment) | the PC the robot is plugged into | the control loop reads cameras and joints every 33 ms |
| Disk | about 5 GB free | base model 0.9 GB plus dataset and checkpoints |
| Cameras | 2 (different viewpoints, e.g. top and wrist) | up to 3 are supported |
| Arm | leader + follower | demonstrations come from teleoperation |
| Demonstrations | **50 or more** (100+ is better) | rule of thumb per task |

Training and deployment may be different machines; move the dataset and the checkpoint between them.

## 1. Prepare the arm

Follow README §5 through port registration, motor check and calibration.

```bash
pixi run set-port leader
pixi run set-port follower
pixi run check follower
pixi run calibrate follower
pixi run calibrate leader
```

Unlike MolmoAct2, SmolVLA learns from data *you* record, so the same calibration is in force at
training and at deployment and its absolute accuracy matters less. But **re-calibrating after
recording shifts what the policy learned** — leave the calibration alone for the whole exercise.
To carry a calibration across days without redoing it, see
[calibration_backup.md](./calibration_backup.md).

## 2. Install the SmolVLA environment

SmolVLA lives in a separate environment, `smolvla`. The default hands-on environment is unchanged.

```bash
pixi install -e smolvla
pixi run -e smolvla python -c "from lerobot.policies.smolvla.modeling_smolvla import SmolVLAPolicy; import torch; print('env OK |', 'cuda:', torch.cuda.is_available())"
```

Run every command below as `pixi run -e smolvla ...`.

> This adds dependencies to `pixi.toml`, so the first `pixi install -e smolvla` updates the lock.
> What it pulls in is `transformers`, `num2words` and `accelerate`.

## 3. Download the base model (about 0.9 GB)

Quick, unlike MolmoAct2's 44 GB.

```bash
pixi run -e smolvla hf download lerobot/smolvla_base
```

## 4. Register two cameras (the names matter)

`lerobot/smolvla_base` declares its inputs as `observation.images.camera1` / `camera2` /
`camera3`. **Name the cameras to match and no renaming is ever needed**, at training or at
deployment.

```bash
pixi run find-cameras opencv          # look up the indices

pixi run set-camera camera1 --index 0   # top view
pixi run set-camera camera2 --index 1   # wrist
pixi run arms                           # check what is registered
```

A third camera would be `camera3`. Two is fine — SmolVLA tolerates a missing camera.

For a dataset already recorded under other names, remap **at training time**:

```bash
--rename_map='{"observation.images.front": "observation.images.camera1", "observation.images.wrist": "observation.images.camera2"}'
```

`--rename_map` only applies with a pretrained checkpoint; a from-scratch run takes its feature
names from the dataset.

## 5. Collect data

Same as README §6.1. **Keep the task string identical across every episode.**

```bash
pixi run record --task "pick up the carrot and put it on the cutting board" \
  --repo-id food-to-board --episodes 50 --episode-time 30 --reset-time 15
```

This step decides the success rate:

- **Move the object between episodes** — position and orientation. Recording it from one spot
  teaches one memorised trajectory and nothing else.
- Shift the destination (the cutting board) a little too.
- Discard a bad episode with the left arrow (re-record) rather than keeping it.
- To drop episodes later: `pixi run drop --repo-id food-to-board --episodes 3,7`

Check what you got:

```bash
pixi run viz --repo-id food-to-board --episode 0
```

## 6. Train

**Always pass `--pretrained`.** Without it the run starts from scratch and the pretraining is
thrown away.

```bash
pixi run -e smolvla train --repo-id food-to-board --pretrained lerobot/smolvla_base --steps 20000 --batch-size 8 --job-name smolvla_food_v1
```

- `--pretrained`: what to fine-tune from. It **cannot be combined with `--policy`** — the
  checkpoint already carries its policy type, and lerobot rejects the pair with
  `Cannot specify both --policy.path and --policy.type`.
- `--job-name`: **always pass it** (why, below).
- `--steps 20000`: the figure SmolVLA's own documentation works with.
- `--batch-size`: lower it if the GPU runs out of memory.
- Training takes hours and needs no robot, so another GPU machine is fine.

> **Writing it across lines.** A trailing `\` only continues the line when it is the **last
> character**. One space after it ends the line, and the next line runs as its own command —
> `--job-name: command not found`. When in doubt, use the single line above.

### Why `--job-name`

Output goes to `outputs/train/<job-name>/`. Omitted, the name is
`<tail of --pretrained>_<dataset>` — here `smolvla_base_food-to-board`. **It is the same every
time, so a second training run stops with:**

```
FileExistsError: Output directory outputs/train/smolvla_base_food-to-board already exists
and resume is False. Please change your output directory
```

That is lerobot refusing to **overwrite an earlier result**. It stops before training, so
nothing is damaged — rerun with a different `--job-name`.

Naming the runs `smolvla_food_v1` → `v2` → `v3` keeps them apart when you compare them on the
arm later.

```bash
ls outputs/train/                                   # every run so far
ls outputs/train/smolvla_food_v1/checkpoints/       # checkpoints (last is the newest)
du -sh outputs/train/*                              # if disk gets tight
```

For a baseline, ACT trains on the same dataset — useful for measuring what the pretraining buys:

```bash
pixi run train --repo-id food-to-board --policy act --steps 20000 --job-name act_food_v1
```

## 6-b. Training again after adding data

What to run depends on **where the new data went**.

### Appended to the same `--repo-id` with `--resume`

Still one dataset, so just train again under a different job name.

```bash
pixi run -e smolvla train --repo-id food-to-board \
  --pretrained lerobot/smolvla_base \
  --steps 20000 --batch-size 8 \
  --job-name smolvla_food_v2        # one name per run (see section 6)
```

### Recorded under a different `--repo-id` (e.g. `food-to-board-2`)

**`lerobot-train` takes a single dataset.** Passing a list stops with
`NotImplementedError: LeRobotMultiDataset is not currently implemented`. Two options:

#### Option A: merge first (the right one when it is more of the same task)

```bash
pixi run merge --repo-ids food-to-board,food-to-board-2 --into food-merged
pixi run viz --repo-id food-merged --episode 0        # check the result

pixi run -e smolvla train --repo-id food-merged \
  --pretrained lerobot/smolvla_base \
  --steps 30000 --batch-size 8 \
  --job-name smolvla_food_merged
```

Merging requires the sources to agree on **fps, robot_type and features (the same cameras)**;
otherwise it stops with something like `Same fps is expected`. **Task strings may differ** —
the merged dataset keeps a unified task table and every episode keeps its own instruction.

#### Option B: continue from the previous checkpoint on the new data only

```bash
pixi run -e smolvla train --repo-id food-to-board-2 \
  --pretrained outputs/train/smolvla_food_v1/checkpoints/last \
  --steps 10000 --batch-size 8 \
  --job-name smolvla_food_v2
```

No merge step and fewer steps. But **during this run the model only ever sees
`food-to-board-2`**, so with a small dataset it drifts away from what the first one taught
(catastrophic forgetting).

### Which to pick

| What `food-to-board-2` is | Use |
|---|---|
| **More demonstrations of the same task** | **Option A.** B wastes the first dataset |
| A different condition (lighting, layout) you want to handle *as well* | **Option A** |
| A different condition, and only the new one matters | Option B, or train from scratch on `food-to-board-2` |
| The first dataset was a bad take (aborted session) | Train on `food-to-board-2` alone; do not merge |

When in doubt, Option A: every batch mixes all the data, so nothing is forgotten and the
behaviour is easier to reason about.

### Keep the old model

With separate `--job-name`s you can compare them on the arm.

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last \
  --task "..." --repo-id rollout_v1 --episodes 10 --max-rel 5
pixi run -e smolvla eval --policy outputs/train/smolvla_food_merged/checkpoints/last \
  --task "..." --repo-id rollout_v2 --episodes 10 --max-rel 5
```

"How much did the success rate move when the dataset grew" is the experiment.

## 7. Run it on the arm

Use the directory named by the `--job-name` from section 6. Check it first:

```bash
ls outputs/train/smolvla_food_v1/checkpoints/      # use last if it is there
```

**Run one slow episode first.**

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last --task "pick up the carrot and put it on the cutting board" --repo-id rollout_food_v1 --episodes 1 --max-rel 3 --no-display
```

Once the motion looks sane, run the real count:

```bash
pixi run -e smolvla eval --policy outputs/train/smolvla_food_v1/checkpoints/last --task "pick up the carrot and put it on the cutting board" --repo-id rollout_food_v1 --episodes 10 --max-rel 5 --no-display
```

- `--policy`: the directory **named by section 6's `--job-name`**. `checkpoints/last` is enough;
  `pretrained_model` is filled in automatically.
- `--task`: **the same instruction you trained with, word for word.** SmolVLA conditions on it,
  so a different string is a different task.
- `--repo-id`: the dataset recording this run; must start with `rollout_`. **Change it per
  training run** (`rollout_food_v1` -> `v2`) so the results stay comparable.
- `--max-rel`: cap on how far a joint may move per step. **Always use it here.** Unlike
  recording, this is autonomous motion and needs the guard (see the note in section 5).
- `--no-display`: no Rerun viewer. Required where `batcher_output: Sender has been blocked ...`
  appears.
- The inference device is picked automatically; force it with `--device cuda`.

With the camera names kept the same as at training, no `--rename_map` is needed.

Review afterwards:

```bash
pixi run viz --repo-id rollout_food_v1 --episode 0
```

### Comparing versions

Keep `--job-name` and `--repo-id` in step and the runs line up:

| Training | Deployment |
|---|---|
| `--job-name smolvla_food_v1` | `--policy outputs/train/smolvla_food_v1/checkpoints/last --repo-id rollout_food_v1` |
| `--job-name smolvla_food_v2` | `--policy outputs/train/smolvla_food_v2/checkpoints/last --repo-id rollout_food_v2` |

"How many out of 10 did the success rate move when the dataset grew" is the experiment. Decide
what counts as a success (e.g. "on the board within 30 s") **before** you run.

## 8. Safety

- For the first run, clear the area around the arm and keep one hand on the power switch or the
  Esc key.
- Remove `--max-rel 5` only after the motion looks reasonable. Start at `--max-rel 3` if unsure.
- **An undertrained policy moves at random.** The fewer steps a checkpoint has, the smaller
  `--max-rel` should be.
- Start every run from the same resting pose. If the arm does something unexpected, stop first
  and discuss after.

## 9. Troubleshooting

| Symptom | What to check |
|---|---|
| Error about missing `transformers` / `num2words` | `-e smolvla` was left out, or `pixi install -e smolvla` was not run |
| `Cannot specify both --policy.path and --policy.type` | `--pretrained` and `--policy` were both given; use one |
| `All image features are missing from the batch` | cameras are not named `camera1` / `camera2`; check `pixi run arms` or pass `--rename_map` |
| `Visual feature mismatch ...` | same cause: deployment camera names differ from training |
| CUDA out of memory | lower `--batch-size`; check that nothing else is using the GPU |
| Very slow or frozen motion | the log shows `device=cpu` (force `--device cuda`); add `--no-display` |
| Motion unrelated to the task | not enough steps or demonstrations; instruction differs from training |
| Reproduces one trajectory only | the object never moved during recording — record again |

## References

- [SmolVLA model card](https://huggingface.co/lerobot/smolvla_base) (intended use, inputs/outputs, objective)
- [SmolVLA paper](https://arxiv.org/abs/2506.01844)
- [`lerobot/svla_so101_pickplace`](https://huggingface.co/datasets/lerobot/svla_so101_pickplace) (the official SO-101 demo dataset: 50 episodes, cameras `up` / `side`)
- [Running MolmoAct2 on a real arm](./molmoact2_so101.md) (when you want zero-shot instead)
