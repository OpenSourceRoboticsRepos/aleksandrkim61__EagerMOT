# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

EagerMOT (Kim, Osep, Leal-Taixe, ICRA 2021): online 3D multi-object tracking that fuses
precomputed 3D (LiDAR) and 2D (image) detections. Each frame, 3D boxes and 2D boxes/masks are
fused into instances (projected-3D vs 2D IoU), then a two-stage association updates tracks: first
stage matches fused/3D instances to tracks in 3D (Kalman filter, AB3DMOT-style), second stage
matches remaining 2D-only detections to leftover tracks in the image. Pure Python (numpy, numba,
scipy, filterpy); no neural network inside, no GPU. Supports KITTI tracking and NuScenes.

## Layout

- `run_tracking.py` - entry point; `run_on_kitti()` / `run_on_nuscenes()` with `KITTI_BEST_PARAMS` /
  `NUSCENES_BEST_PARAMS` from `configs/params.py`.
- `configs/local_variables.py` - data/work paths and `SPLIT` (upstream default points to the authors'
  cluster and `SPLIT='mini_val'`, which KITTI code does not accept; use `training`/`testing`).
- `inputs/` - detection loaders (`utils.py` hard-codes `/storage/<source>/<SPLIT>` paths built from
  `MOUNT_PATH`), `adapt_input.py` (adds detection info to MOTSFusion segmentations).
- `dataset_classes/{kitti,nuscenes}/` - dataset/sequence/frame classes and result writers.
- `tracking/` - `tracking_manager.py` (association stages, track lifecycle), `tracks.py` (KF tracks),
  `data_association.py`.
- `objects/fused_instance.py`, `transform/`, `utils/` (geometry, Open3D viz).
- `visualize.py` - Open3D visualization of results (GUI, not used by the demo).

## Inputs (KITTI)

KITTI tracking `image_02` (only frame list + image size are used), `calib`, `label_02`; ego-motion
`.npy` per sequence in `<KITTI_WORK_DIR>/<split>/ego_motion`; PointGNN 3D detections; 2D: MOTSFusion
RRC (cars) + TrackR-CNN (pedestrians) for `TRACKING_BEST`. Outputs: KITTI tracking format text
files under `<work>/<split>/<det>_<seg>/tracking_<variant>_cleaning_0_{3d,2d_projected_3d}/<seq>.txt`.
A sequence that already has a results file is skipped.

Known upstream issues: `adapt_kitti_motsfusion_input.py` lacks its imports (`mot_kitti`,
`input_utils`); `requirements_pip.txt` omits `ujson`, `matplotlib`, `imageio`, `open3d`.

## Docker (replication)

Files added (untracked): `Dockerfile`, `docker/fetch_data.sh`, `docker/run_kitti.py`,
`docker/eval_kitti.py`, `docker/run_demo.sh`.

```bash
docker build --progress=plain -t osrr/aleksandrkim61__eagermot:demo .
mkdir -p $HOME/eagermot_storage
docker run --rm --name osrr_eagermot --user $(id -u):$(id -g) -e HOME=/tmp \
    -v $HOME/eagermot_storage:/storage osrr/aleksandrkim61__eagermot:demo
```

- Base `python:3.7-slim-bookworm`, pins from `requirements_pip.txt` (numpy 1.17.2, numba 0.46, ...),
  nuscenes-devkit 1.1.0, open3d 0.13 (both `--no-deps`), TrackEval at a pinned commit.
- `fetch_data.sh` downloads ~1.2 GB into `/storage` once (KITTI calib/labels, left images of the
  `DEMO_SEQS` val sequences via HTTP range requests, authors' Google Drive PointGNN dets +
  ego-motion, MOTSFusion RRC drive zip, RWTH TrackR-CNN detections).
- `run_kitti.py` injects a replacement `configs.local_variables` module (no tracked file edited),
  adapts the RRC segmentations, runs `run_tracking.perform_tracking_with_params` exactly like
  `run_on_kitti()`.
- `eval_kitti.py` scores the 2D-projected tracks with TrackEval `Kitti2DBox` (HOTA/CLEAR/IDF1);
  `run_demo.sh` prints `[demo] RESULT: PASS` if car HOTA >= `DEMO_MIN_HOTA_CAR` (60).
- CPU only; no GPU path exists or is needed.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/aleksandrkim61__eagermot:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/aleksandrkim61__eagermot:demo osrr/aleksandrkim61__eagermot:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
