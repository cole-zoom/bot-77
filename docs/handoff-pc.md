# Handoff: bot-77 moves to the home PC

**Date:** 2026-12-05. **For:** the agent working on Cole's home PC. **Read first:** this file, then `decisions.md`
(newest entries at the bottom; 2026-11-17 to 11-19 cover the pro-replay plan) and `docs/training-architecture.md`.

## Why the move

The second laptop recorded **4,791 new TV Royale replays** (2026-11-18 to 12-05; 312 h, 836 GB) onto the LaCie. They
still have to be **read**: every replay is processed into hands, plays, units and tower HP, then turned into training
files. On the Mac that's about 5-6 min a replay, which is around **18 days** for the whole set. The PC (RTX 4060 Ti
16 GB, 32 GB RAM) should be much faster, and it has the disk space the Mac doesn't.

The goal after reading: **retrain on far more pro data.** v10 overfit after one epoch on the ~480 pro matches we had.
The plan is general pretraining on all pro games, then a Hog 2.6 / Earthquake fine-tune. Live play stays on the Mac
for now (phone + scrcpy).

## What's where

**Code:** this repo, plus the sim engine fork as a submodule (`third_party/clash-royale-env` →
`cole-zoom/clash-royale-env`). Everything is pushed.

**Data:** on the **LaCie** (exFAT; Windows reads it natively), under `bot-77-data/`:

| Path on the LaCie | What | On the PC |
|---|---|---|
| `pc/lancedb/` (23 GB) | All tables: readings, Cole's review labels, the model registry | **Copy to the PC's own disk** as `data/lancedb` |
| `pc/models/` (8 GB) | Checkpoints, including the unit detector the reader needs (`bot77_detector/v5l/epoch15.pt`) | Copy as `data/models` |
| `pc/{ground_truth,reviews,cards,calibration,slices,lab,live,opponent,logs,rl}` | Small folders, some hand-made | Copy into `data/` |
| `pc/links.tsv` | Every symlink the Mac's `data/` had (path, target). exFAT can't hold symlinks | Rebuild the ones you need (below) |
| `raw/` | Every video: the new `tv_royale/2026-11-18 … 12-05`, older TV and Battle Log replays, live games, Cole's own games | Leave on the LaCie or copy to an internal drive; link it in |
| `raw/replays/_ui_a16/` | The A16 replay-viewer templates (`REPLAY_UI`) | Read by the reader |
| `external/` (11 GB on the Mac, 55 GB on the LaCie) | Detector training datasets | Only to retrain the detector |
| `pc/external_links.tsv` | The 954 symlinks inside `external/` (`synth_v1`, `gen_dataset` → `katacr_dataset`), both paths relative to `external/` | Rebuild before retraining the detector |

`data/cache/` (training shards) was **not** copied; it can be rebuilt. Each day folder's `runner_log.jsonl` has one row
per replay: `tab` is the TV league (0 = top, 15 = lowest), plus `end_seen`, `video_s`, `bytes`.

## Rules (Cole's standing rules, unchanged)

- **The repo is public.** Commit and push after every working step. Use explicit `git add <paths>`, never `-A`. Scan
  every diff for secrets, personal paths and binaries. `data/` stays gitignored. Opponent footage never leaves Cole's
  machines.
- **Log every measured finding in `decisions.md`** as it happens, including negative results. Use the commit trailer
  the other commits use.
- **Never use the bot's own live games as a positive training signal.**
- **Trust Cole's corrections on game mechanics.** He's a high-ladder player.
- **Ask Cole first** before anything that costs money, deletes data, or is outward-facing (posting, PRs to other
  people's repos).
- **No memory reading, no anti-cheat workarounds, no running downloaded third-party code** without reading it first.
- **Test what the question is actually about.** A/B the real condition, not a convenient neighbour.
- Credit borrowed work (KataCR: Wu et al. 2025; Hasty-CR, MIT).

## Setup

1. **Use WSL2 (Ubuntu) with CUDA**, not plain Windows. The code expects Linux/Mac paths, shell scripts and
   symlinks, and the engine builds most easily on Linux. Install the NVIDIA Windows driver (WSL gets CUDA through
   it), then in Ubuntu:
   ```bash
   sudo apt install -y build-essential cmake ffmpeg git
   curl -LsSf https://astral.sh/uv/install.sh | sh
   git clone --recurse-submodules https://github.com/cole-zoom/bot-77.git && cd bot-77
   uv sync            # then check torch sees the GPU: uv run python -c "import torch; print(torch.cuda.is_available())"
   ```
   `uv sync` also builds the engine (C++, about 10 s on the Mac). Then run `uv run pytest tests/test_sim.py
   tests/test_obs_parity.py`. Both pass on the Mac.
2. **Data:**
   - The LaCie shows up as `/mnt/<letter>/` in WSL.
   - Put `data/lancedb` and `data/models` on WSL's own disk (ext4). Lance is slow over the Windows-drive bridge.
   - `data/raw` must be a **real folder on ext4** with links into the LaCie, because the reader creates symlinks in
     `data/raw/replay_links/` and exFAT can't hold them.
     ```bash
     L=/mnt/<letter>/bot-77-data
     mkdir -p data && rsync -a $L/pc/ data/          # lancedb, models, small folders
     mkdir -p data/raw && for p in $L/raw/*; do ln -s "$p" "data/raw/$(basename "$p")"; done
     ```
   - The old Mac links in `pc/links.tsv` mostly point at `/Volumes/LaCie/bot-77-data/raw/...`. Map them to
     `$L/raw/...` only where something still needs them (old YouTube / pov videos named by id).
   - If the PC has ~900 GB free on an internal drive, copy `raw/tv_royale` there first. Reading 836 GB over USB and
     the WSL bridge will be the bottleneck.
3. **Apple GPU → NVIDIA:** a few places assume Apple's GPU (MPS):
   - `src/bot77/detect/yolo.py` already reads `BOT77_DETECT_DEVICE`. Set it to `0` (CUDA).
   - `src/bot77/detect/units.py:47` and `src/bot77/mine.py:43` fall back to CPU when there's no MPS. Make them prefer
     `cuda`.
   - `scripts/train_detector.py` and `scripts/build_real_v3.py` hardcode `"mps"`. These are only for detector work.
   - `scripts/train_bc.py --device cuda` already works.
4. **Worker counts:** `scripts/run_all.py` uses `CPU_WORKERS, GPU_WORKERS = 2, 2`, sized for a 16 GB Mac. On the PC,
   raise them to fit its CPU cores and 32 GB of RAM, by measurement.

## The work, in order

1. **Time one replay, with a breakdown.** Pick one new TV replay and run it through `scripts/ingest_replays.py`.
   Record:
   - minutes for stage 1 (clock, hand, elixir, plays) and stage 2 (unit detection + crops);
   - MB added to each LanceDB table;
   - whether CPU or GPU is the limit.

   Tell Cole the numbers and the projected total before going further. **Watch `unit_crops`:** it stores an image
   crop and embedding per detection and is already 14.7 GB. If the crops aren't needed for training (check where
   they're used), ask Cole about skipping them for TV replays.
2. **Read the new replays in priority order:** leagues 0-5 first (~2,560 replays), then the rest. Re-running
   `ingest_replays.py` skips what's done, and `scripts/ingest_loop.sh` repeats it. Drop replays with `end_seen =
   false` (9) or under 60 s (5).
3. **Build the training files** through the live path: `scripts/build_bc_dataset.py --step 0.1 --out
   data/cache/bc/shards_t03` (pro shards so far are `shards_t02`). The elixir-spent inputs are zeroed in training by
   default (`train_bc.py`, `SPENT_COLS`; decisions.md 2026-11-18).
4. **At the first data checkpoint (~1,000 new matches):**
   - count pro matches with Hog Rider + Earthquake;
   - shift the batch mix toward pro data;
   - consider weighting by league.

   Retrain and score against v10 the same way v10 was scored. Repeat at ~2,000 and ~4,000; keep going only while the
   score climbs.
5. **Then:** general pretraining on all pro data → Hog EQ fine-tune → live test on the Mac. Before any RL run, add
   the behaviour supervisor + rollback and the exploit probe (decisions.md, Hasty-CR borrow plan).

## Open items to ask Cole about

- **LanceDB cleanup:** old versions inflate `unit_crops` (34,669 versions) and `events` (6,663). Cleaning them is
  permanent: old table states can no longer be read. It needs his go.
- How much internal disk the PC has, and which CPU. These set the worker counts and whether to copy the videos off
  the LaCie.
- **Recording is stopped.** The LaCie is full: **1.3 GB free** after this copy (191 GB before). exFAT stores every
  file in 128 KB blocks, so the 11 GB of small detector images take 55 GB there. Once `external/` is on the PC's own
  disk it can be deleted from the LaCie to get about 55 GB back, but only with Cole's go. Nothing new can be written to
  the LaCie until then.
