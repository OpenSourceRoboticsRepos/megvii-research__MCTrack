# CLAUDE.md

This file gives guidance to Claude Code when working with this repository.

## What it is

MCTrack (IROS 2025, arXiv 2409.16149) is a rule-based 3D multi-object tracker (tracking by
detection) for KITTI, nuScenes and Waymo. There is no network: it reads published detections,
converted to one JSON format ("BaseVersion"), and writes tracks. CPU only, pure Python.

## Architecture

- `main.py`: loads `config/<dataset>.yaml` (`-m`: `_offline.yaml`), runs one tracker per scene (`-p` processes), saves and evaluates (`-e`).
- `dataset/baseversion_dataset.py`: detections of one frame, score threshold, NMS (nuScenes only).
- `tracker/base_tracker.py`: predict, first matching on the BEV plane, second matching on the image (RV) plane, birth and death.
- `tracker/cost_function.py`: Ro_GDIoU (BEV) and SDIoU (RV). `tracker/matching.py`: Hungarian (`lap`) and greedy.
- `tracker/trajectory.py`, `kalmanfilter/`: pose (CV, CA or CTRA), size and yaw filters; interpolation for the offline mode.
- `evaluation/static_evaluation/kitti/`: TrackEval copy (HOTA, CLEAR) and the KITTI training labels.
- `preprocess/`: conversion of raw detections to BaseVersion.

## Docker

```
docker build -t osrr/megvii-research__mctrack:demo .
mkdir -p data && chmod 777 data
docker run --rm --cpus=3 --memory=24g -v "$PWD/data:/data" osrr/megvii-research__mctrack:demo
```

- `docker/fetch_data.py`: downloads the authors' KITTI detections (VirConv 51 MB, CasA 178 MB) with checksums.
- `docker/run_demo.py`: online and offline runs on the 21 KITTI training sequences, compared with the README table; `--ablation` adds the runs for paper Tables 6 and 7 and the motion models. `OUTPUT_DIR` keeps tracks and logs.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/megvii-research__mctrack:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/megvii-research__mctrack:demo osrr/megvii-research__mctrack:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).

## Points to know

- `lap` is not pinned; wheels >= 0.5.12 do not import with the pinned NumPy 1.22.0. The Dockerfile compiles lap 0.4.0.
- Since pull request #37 the evaluator reads `<detector>/training/data`, but `SPLIT: 'val'` writes `<detector>/val/data`. The demo sets `SPLIT: training` in a temporary copy.
- nuScenes and Waymo evaluations need datasets behind an account or a licence.
