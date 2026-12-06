# Bimanual SO-101 with SmolVLA (official commands)

🇯🇵 日本語版: [bimanual_smolvla_ja.md](./bimanual_smolvla_ja.md)

Two leaders, two followers and three cameras (one overhead, one per wrist), from
**port discovery → motor IDs → calibration → teleoperation → data collection → fine-tuning
SmolVLA → running it on the arms**.

> **Verification status (2026-12-06)**: built from the lerobot v0.7.0 sources and its own
> command examples. **Not verified on hardware.** Have a staff member present for the first run.

## This guide does not use `pixi run <task>`

The single-arm walkthrough in the README uses short tasks like `pixi run record`. There are
**none for bimanual** — this guide calls lerobot's official commands directly instead.

```bash
pixi run lerobot-record --robot.type=bi_so_follower ...
```

`pixi run` executes any command inside the environment, not just a declared task. pixi's only
job here is the environment (lerobot 0.7.0, ffmpeg 7, Python 3.12, all pinned).

> On a lab PC whose environment is the conda `lerobot` env, drop the `pixi run ` prefix and the
> same commands work.

**Every `/dev/ttyACM*` and camera index below has to be replaced with your own values.**

## 0. What you need

| Item | Requirement |
|---|---|
| Arms | 2 leaders, 2 followers |
| Cameras | **3** (overhead, left wrist, right wrist) |
| PC (collect / deploy) | the one the robots are plugged into |
| PC (training) | a ~16 GB GPU; a different machine is fine |
| Demonstrations | 50 or more (100+ is better) |

## 1. Set up the environment

```bash
pixi install                 # default environment
pixi install -e smolvla      # SmolVLA extra (transformers / num2words / accelerate)
pixi run -e smolvla python -c "import torch; print(torch.cuda.is_available())"   # True
```

## 2. Find the ports

For each of the four boards, unplug **only that one** and see which port disappears.

```bash
pixi run lerobot-find-port
```

Write the results down; every command below needs them.

| Role | Port (example) |
|---|---|
| follower left | `/dev/ttyACM0` |
| follower right | `/dev/ttyACM1` |
| leader left | `/dev/ttyACM2` |
| leader right | `/dev/ttyACM3` |

## 3. Assign the motor IDs

**A freshly assembled arm always needs this.** Servos ship with **ID=1 on all of them**, so
without this step nothing answers to IDs 2-6 and the next step dies with
`Failed to enable torque ... on 'wrist_flex' (motor ID 4)` or similar.

Run it once per arm. **Leaders use `--teleop.*`, not `--robot.*`.**

```bash
# follower left
pixi run lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
# follower right
pixi run lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM1
# leader left
pixi run lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM2
# leader right
pixi run lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM3
```

### One motor on the bus at a time

```
Connect the controller board to the 'gripper' motor only and press enter.
'gripper' motor id set to 6
Connect the controller board to the 'wrist_roll' motor only and press enter.
'wrist_roll' motor id set to 5
...
```

- Only **that one motor** may be on the bus when you press Enter. Disconnect the rest.
- The order runs **from the gripper down to the base** (`reversed` internally).
- Re-chain the arm once all six are done.

Leaving them chained writes the same id to everything, so do take them one at a time.

### Check

The per-motor diagnostic lists every motor without aborting (the one place this guide uses a
short task).

```bash
pixi run set-port follower --id bimanual_follower_left    # register it temporarily
pixi run check follower
```

```
motor          id  raw_pos  homing_off  true_pos  calib_off
shoulder_pan    1     2041        -312      1729       -318
shoulder_lift   2     1987         145      2132         85
...
```

Numbers on all six means it worked. A remaining `NO RESPONSE` is an unassigned id or a cable.

> Skip this section for an arm whose ids are already set. To redo a single replaced motor, see
> [motor ID setup](./motor_setup.md).

## 4. Calibrate

**The bimanual type calibrates both arms in one go**, left first and then right.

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

Each stage is "put every joint at the **middle of its range**, press Enter", then "sweep every
joint end to end, press Enter". For the middle pose, see the
[official calibration video](https://huggingface.co/docs/lerobot/main/en/so101#calibration-video).

### `--id` becomes the calibration filename

`bi_so_*` names each arm's calibration **`<--id>_left` / `_right`**. The commands above write:

```
~/.cache/huggingface/lerobot/calibration/robots/so101_follower/bimanual_follower_left.json
                                                              /bimanual_follower_right.json
~/.cache/huggingface/lerobot/calibration/teleoperators/so101_leader/bimanual_leader_left.json
                                                                   /bimanual_leader_right.json
```

**Keep passing the same `--robot.id=bimanual_follower` everywhere.** A different id looks for a
different calibration.

**Do not recalibrate between recording, training and deployment** — the joint zero shifts and the
dataset stops matching. See [calibration_backup.md](./calibration_backup.md) for backup/restore.

## 5. Identify the cameras

```bash
pixi run lerobot-find-cameras opencv
```

A frame per camera lands in `outputs/captured_images/`. Open them and note which index is which.

| Camera | Index (example) | Name |
|---|---|---|
| overhead | 0 | `camera1` |
| left wrist | 1 | `camera2` |
| right wrist | 2 | `camera3` |

### Why `camera1/2/3`

`lerobot/smolvla_base` declares its inputs as `observation.images.camera1` / `camera2` /
`camera3`. **Record under those names and no `--rename_map` is ever needed**, at training or at
deployment.

### Why all three go in `--robot.cameras` (top level)

`bi_so_follower` accepts cameras in two places:

| Where | Dataset key |
|---|---|
| **`--robot.cameras` (top level)** | **`camera1`, unchanged** |
| `--robot.left_arm_config.cameras` | `left_camera2` — **prefixed** |

A wrist camera is physically on an arm, but putting it at the top level keeps the key as typed.
That is what lines the names up with SmolVLA, so all three go there.

The three-camera block below is referred to as `CAMERAS`; copy it into each command.

```
--robot.cameras='{ camera1: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, camera2: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}, camera3: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}'
```

> On `failed to set fps`, add `fourcc: MJPG` or drop the resolution to 320x240.

## 6. Teleoperate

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

Run it first with nothing on the table and check that each leader drives its own follower.

### If it freezes

`batcher_output: Sender has been blocked for over 5 seconds waiting for space in channel` means
Rerun cannot keep up and the control loop is blocked behind it. **Drop `--display_data=true`.**

### Going gently at first

To limit how far a follower joint moves per step, set it **per arm** — the bimanual config has no
top-level field for it.

```bash
  --robot.left_arm_config.max_relative_target=5 \
  --robot.right_arm_config.max_relative_target=5 \
```

## 7. Collect the dataset

The teleoperation command plus `lerobot-record` and the dataset flags.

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

| Flag | Why |
|---|---|
| `--dataset.no_stamp=true` | **Required.** Without it a date-time tag is appended to repo_id and later commands cannot find the dataset by the name you typed |
| `--dataset.episode_time_s=30` | default is 60; this advances without a keypress |
| `--dataset.reset_time_s=15` | time to reset the scene between episodes |
| `--dataset.single_task` | **identical across every episode** |
| no `max_relative_target` | see below |

### Do not cap the motion while recording

lerobot 0.7.0's `record_loop` stores the action **before** clipping:

```python
# Action can eventually be clipped using `max_relative_target`,
# TODO(...): we should use a pipeline step to clip the action, ...
_sent_action = robot.send_action(robot_action_to_send)   # return value unused
...
action_frame = build_dataset_frame(dataset.features, action_values, prefix=ACTION)
```

With a cap, the observations show the clipped motion while the actions are the unclipped command
— an internally inconsistent dataset. The guard belongs in section 9, not here.

### Keys during recording (terminal focused)

| Key | Effect |
|---|---|
| `→` / `n` | end this episode, continue |
| `←` / `r` | **re-record** this episode |
| `Esc` / `q` | **end the whole session** |

`q` ends everything — easy to hit by accident.

### Recording quality decides the success rate

- **Move the object between episodes** — position and orientation. One fixed spot teaches one
  memorised trajectory.
- Shift the destination too.
- Re-record a bad episode with `r`.

Check the result:

```bash
pixi run lerobot-dataset-viz --repo-id $HF_USER/bimanual-pickplace --episode-index 0
```

### Appending later

```bash
  --resume=true \
  --dataset.root=$HOME/.cache/huggingface/lerobot/$HF_USER/bimanual-pickplace \
  --dataset.num_episodes=5     # now means 5 ADDITIONAL episodes
```

**`--dataset.root` is required** — without it you get
`resume() requires an explicit 'root' directory`.

## 8. Fine-tune SmolVLA

**Twelve joints work as they are.** SmolVLA pads state and action to 32 internally and slices the
output back to the dataset's action dimension, so the joint count does not matter.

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

| Flag | Why |
|---|---|
| `--policy.path=lerobot/smolvla_base` | **cannot be combined with `--policy.type`** (`Cannot specify both --policy.path and --policy.type`). SmolVLA has no zero-shot ability, so always start from the base |
| `--output_dir` | **change it per run.** An existing directory is a `FileExistsError` — that is the overwrite guard |
| `--batch_size` | lower it if the GPU runs out of memory |

Training takes hours and **needs no robot**, so another GPU machine is fine. Checkpoints land in
`outputs/train/smolvla_bimanual_v1/checkpoints/last/pretrained_model/`.

For a baseline, ACT trains on the same data (`--policy.type=act`, no `--policy.path`).

## 9. Run the trained policy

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

| Flag | Why |
|---|---|
| `--task` | **the instruction you trained with, word for word.** SmolVLA conditions on it |
| `--dataset.repo_id` | **must start with `rollout_`** |
| `max_relative_target` | **always here.** This is autonomous motion. Note it is per arm |
| `--device` and `--policy.device` | otherwise the device saved in the checkpoint is used |
| cameras | **same names and same count as training** |

### First run

1. Clear the table.
2. One episode, slow (`--dataset.num_episodes=1`, `max_relative_target=3`).
3. Once the motion looks sane, run the real count.

**If a shoulder or elbow moves the wrong way, stop.** Suspect the camera names or the calibration.

## 10. Safety

- First run with nothing on the table, and **one person watching each arm**.
- `Ctrl+C` stops it. The motors release on exit and the arm can go limp — be ready to support it.
- Start every run from the same resting pose.
- Remove `max_relative_target` only after the motion looks reasonable.

## 11. Troubleshooting

| Symptom | What to check |
|---|---|
| `batcher_output: Sender has been blocked ...` | drop `--display_data=true`; lower camera resolution/fps |
| `resume() requires an explicit 'root'` | add `--dataset.root=...` next to `--resume=true` |
| `Cannot specify both --policy.path and --policy.type` | pass one of them |
| `FileExistsError: Output directory ... already exists` | change `--output_dir` and `--job_name` (it is the overwrite guard) |
| `All image features are missing from the batch` | cameras are not named `camera1/2/3`, or they went to `left_arm_config` and got prefixed |
| `Visual feature mismatch ...` | same cause: deployment camera names/count differ from training |
| CUDA out of memory | lower `--batch_size` |
| Very slow or frozen | force `--device=cuda`; drop `--display_data` |
| Motion unrelated to the task | `--task` differs from training; not enough data or steps |
| Reproduces one trajectory only | the object never moved during recording — record again |
| `Failed to enable torque ... (motor ID N)` | that id is unassigned (do section 3), then the daisy-chain cable, then the 12 V supply |
| One arm misbehaves | check that arm's calibration, and that `--robot.id` matches the one used to calibrate |

## Related

- [Saving and restoring the calibration](./calibration_backup.md)
- [Motor ID setup](./motor_setup.md)
- [Single-arm SmolVLA](./smolvla_so101.md) — the version that uses the short `pixi run` tasks
- [MolmoAct2 on a real arm](./molmoact2_so101.md) — single arm only; it cannot drive a pair
