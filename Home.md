Welcome to the MotionAGFormer-biomech wiki!
# 0. Train
## 0-1. Human3.6m Train

```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech-routing
conda activate motionagformer-nightly
```

biomechanical stream のときは `--use_motion_fusion` をつける
```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech-conf-gamma-bias

PYTHONPATH=. python train.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --new-checkpoint checkpoint/h36m81_small_biomech3stream_conf_gamma_bias_60ep \
  --use_motion_fusion \
  2>&1 | tee logs_h36m81_small_biomech3stream_conf_gamma_bias_60ep.txt
```

それ以外は例えばScreening attention版などでは、 `--use_motion_fusion` をつけない
```bash

```
## 0-2. MPI_INF_3DHP Train

```bash
python train_3dhp.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --new-checkpoint checkpoint/mpi_small_baseline_90ep

python train_3dhp.py \
  --config configs/mpi/MotionAGFormer-small-routing.yaml \
  --new-checkpoint checkpoint/mpi_small_routing_90ep
```


<details>

<summary>code contents</summary>
```sh

```

```python

```

</details>

# 1. Clean Evaluation
## 1-1. Human3.6m Evaluation
```bash
PYTHONPATH=. python train.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --eval-only \
  --use_motion_fusion \
  2>&1 | tee logs_eval_biomech3stream_clean.txt
```

**original MotionAGFormer**などのbiostreamを使用しない改善版については、 "--use_motion_fusion" をつけない。
```
PYTHONPATH=. python train.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_official_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --eval-only \
  2>&1 | tee logs_eval_small_official_60ep_clean.txt
```

## 1-2. MPI_INF_3DHP Evaluation

```bash
python train_3dhp.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_baseline_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --eval-only

python train_3dhp.py \
  --config configs/mpi/MotionAGFormer-small-routing.yaml \
  --checkpoint checkpoint/mpi_small_routing_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --eval-only
```

# 2. Window Occlusion Benchmark

```bash
PYTHONPATH=. python scripts/eval_occlusion.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_routing_rs02_rawfeat_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_routing_rs02_rawfeat_r01_w15.txt

PYTHONPATH=. python scripts/eval_occlusion.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.2 \
  --window-len 30 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_biomech3stream_r02_w30.txt

PYTHONPATH=. python scripts/eval_occlusion.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_routing_rs02_rawfeat_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.3 \
  --window-len 60 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_routing_rs02_rawfeat_r03_w60.txt
```

# 3. 2D Noise Benchmark
## Noise-conference-drop 
```bash
PYTHONPATH=. python scripts/eval_occlusion_benchmark_mm.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_60ep/best_epoch.pth.tr \
  --output results/noise_confdrop_biomech3stream.json \
  --use_motion_fusion \
  --corrupt-confidence \
  --confidence-scale 0.3 \
  --sigmas 0.00 0.01 0.03 0.05 \
  2>&1 | tee logs_noise_confdrop_biomech3stream.txt
```

## Non Confidence Dropping
```bash
PYTHONPATH=. python scripts/eval_occlusion_benchmark_mm.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_routing_rs02_rawfeat_60ep/best_epoch.pth.tr \
  --output results/noise_routing_rs02_rawfeat.json \
  --use_motion_fusion \
  --sigmas 0.00 0.01 0.03 0.05
```

# 4. Analyzing γ for Biomech stream
```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech-conf-gamma-bias-cs10

PYTHONPATH=. python scripts/visualize_fusion_weights_occlusion.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_conf_gamma_bias_cs10_maskaware_p03_lam2_60ep \
  --checkpoint-file best_epoch.pth.tr \
  --use_motion_fusion \
  --mask-ratio 0.2 \
  --window-len 30 \
  --outdir plots_fusion_gamma_cs10_maskaware_p03_lam2_r02_w30
```

# 5. Robustness Analyzing
```bash
PYTHONPATH=. python scripts/plot_quantitative_robustness.py
```
# 6. Occlusion Evaluation Sweep Heat-map
1. shで全条件評価してCSV保存
2. PythonでCSVからheatmap作成
- scripts/run_occlusion_sweep_eval.sh
- scripts/plot_occlusion_heatmap.py

```bash
bash scripts/run_occlusion_sweep_eval.sh
```

```bash
python scripts/plot_occlusion_heatmap.py \
  --csv results/occlusion_sweep/occlusion_sweep_results.csv \
  --metric occluded_mpjpe
```
他の指標も評価可能
```bash
python scripts/plot_occlusion_heatmap.py --csv results/occlusion_sweep/occlusion_sweep_results.csv --metric overall_mpjpe
python scripts/plot_occlusion_heatmap.py --csv results/occlusion_sweep/occlusion_sweep_results.csv --metric visible_mpjpe
python scripts/plot_occlusion_heatmap.py --csv results/occlusion_sweep/occlusion_sweep_results.csv --metric acc_error
```

<details>

<summary>code contents</summary>

**scripts/run_occlusion_sweep_eval.sh**

```sh
#!/bin/bash
set -e

RATIOS=(0.1 0.2 0.3)
WINDOWS=(1 5 10 15 20 30 45 60 90)

OUTDIR="/home/dlc/github_work/paperc4_work/occlusion_sweep_results"
mkdir -p ${OUTDIR}

CSV="${OUTDIR}/occlusion_sweep_results.csv"
echo "model,mask_ratio,window_len,overall_mpjpe,overall_p_mpjpe,acc_error,occluded_mpjpe,visible_mpjpe" > ${CSV}

run_eval () {
    MODEL_NAME=$1
    MODEL_ROOT=$2
    CHECKPOINT_DIR=$3
    USE_MOTION_FUSION=$4
    R=$5
    W=$6

    LOG="${OUTDIR}/${MODEL_NAME}_r${R}_w${W}.log"

    echo "===================================="
    echo "Evaluating ${MODEL_NAME}, ratio=${R}, window=${W}"
    echo "MODEL_ROOT=${MODEL_ROOT}"
    echo "CHECKPOINT=${CHECKPOINT_DIR}"
    echo "===================================="

    cd ${MODEL_ROOT}

    if [ "${USE_MOTION_FUSION}" = "yes" ]; then
        EXTRA_ARGS="--use_motion_fusion"
    else
        EXTRA_ARGS=""
    fi

    PYTHONPATH=. python scripts/eval_occlusion.py \
        --config configs/h36m/MotionAGFormer-small.yaml \
        --checkpoint ${CHECKPOINT_DIR} \
        --checkpoint-file best_epoch.pth.tr \
        --mask-mode window \
        --mask-ratio ${R} \
        --window-len ${W} \
        --seed 0 \
        ${EXTRA_ARGS} \
        2>&1 | tee ${LOG}

    python - <<EOF
import re

log_path = "${LOG}"
model = "${MODEL_NAME}"
ratio = "${R}"
window = "${W}"
csv_path = "${CSV}"

text = open(log_path).read()

def get(pattern):
    m = re.search(pattern, text)
    return m.group(1) if m else "nan"

overall = get(r"Overall MPJPE:\s+([0-9.]+)")
pmpjpe = get(r"Overall P-MPJPE:\s+([0-9.]+)")
acc = get(r"Overall Acc\. error:\s+([0-9.]+)")
occ = get(r"Occluded-joint MPJPE:\s+([0-9.]+)")
vis = get(r"Visible-joint MPJPE:\s+([0-9.]+)")

with open(csv_path, "a") as f:
    f.write(f"{model},{ratio},{window},{overall},{pmpjpe},{acc},{occ},{vis}\\n")
EOF
}

for R in "${RATIOS[@]}"
do
    for W in "${WINDOWS[@]}"
    do
        run_eval \
            "original" \
            "/home/dlc/github_work/paperc4_work/original/MotionAGFormer" \
            "/home/dlc/github_work/paperc4_work/original/MotionAGFormer/checkpoint/h36m81_small_official_60ep" \
            "no" \
            "${R}" \
            "${W}"

        run_eval \
            "biomech" \
            "/home/dlc/github_work/paperc4_work/MotionAGFormer-biomech" \
            "/home/dlc/github_work/paperc4_work/MotionAGFormer-biomech/checkpoint/h36m81_small_biomech3stream_60ep" \
            "yes" \
            "${R}" \
            "${W}"

        run_eval \
            "biomech-routing" \
            "/home/dlc/github_work/paperc4_work/MotionAGFormer-biomech-routing" \
            "/home/dlc/github_work/paperc4_work/MotionAGFormer-biomech-routing/checkpoint/h36m81_small_biomech3stream_routing_60ep" \
            "yes" \
            "${R}" \
            "${W}"
    done
done

echo "Saved CSV to ${CSV}"
```

**scripts/plot_occlusion_heatmap.py**

```python
import argparse
from pathlib import Path

import pandas as pd
import matplotlib.pyplot as plt


def plot_heatmap(df, model, metric, outdir):
    sub = df[df["model"] == model].copy()

    pivot = sub.pivot(
        index="mask_ratio",
        columns="window_len",
        values=metric
    )

    pivot = pivot.sort_index()
    pivot = pivot.reindex(sorted(pivot.columns), axis=1)

    fig, ax = plt.subplots(figsize=(8, 3.5))

    im = ax.imshow(pivot.values, aspect="auto")

    ax.set_xticks(range(len(pivot.columns)))
    ax.set_xticklabels(pivot.columns)

    ax.set_yticks(range(len(pivot.index)))
    ax.set_yticklabels(pivot.index)

    ax.set_xlabel("Window length")
    ax.set_ylabel("Mask ratio")
    ax.set_title(f"{model}: {metric}")

    for i in range(pivot.shape[0]):
        for j in range(pivot.shape[1]):
            val = pivot.values[i, j]
            ax.text(j, i, f"{val:.1f}", ha="center", va="center", fontsize=8)

    cbar = plt.colorbar(im, ax=ax)
    cbar.set_label(metric)

    plt.tight_layout()

    outpath = outdir / f"heatmap_{model}_{metric}.png"
    plt.savefig(outpath, dpi=300, bbox_inches="tight")
    plt.close()

    print(f"Saved: {outpath}")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--csv", type=str, required=True)
    parser.add_argument("--metric", type=str, default="occluded_mpjpe")
    parser.add_argument("--outdir", type=str, default="results/occlusion_sweep/heatmaps")
    args = parser.parse_args()

    outdir = Path(args.outdir)
    outdir.mkdir(parents=True, exist_ok=True)

    df = pd.read_csv(args.csv)

    for model in df["model"].unique():
        plot_heatmap(df, model, args.metric, outdir)


if __name__ == "__main__":
    main()
```

</details>