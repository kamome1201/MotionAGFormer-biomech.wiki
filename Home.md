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
#   --use_motion_fusionは使わず、yamlファイルの中で、use_motion_fusion: Trueにして使う

PYTHONPATH=. python train_3dhp.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_official_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --eval-only \
  2>&1 | tee logs_eval_mpi_small_official_90ep_clean.txt

PYTHONPATH=. python train_3dhp.py \
   --config configs/mpi/MotionAGFormer-small.yaml \
   --checkpoint checkpoint/mpi_small_biomech3stream_90ep \
   --checkpoint-file best_epoch.pth.tr \
   --eval-only \
   --use_motion_fusion \
   2>&1 | tee logs_eval_mpi_small_biomech3stream_90ep_clean.txt

PYTHONPATH=. python train_3dhp.py \
   --config configs/mpi/MotionAGFormer-small.yaml \
   --checkpoint checkpoint/mpi_small_routing_90ep \
   --checkpoint-file best_epoch.pth.tr \
   --eval-only \
   --use_motion_fusion \
   2>&1 | tee logs_eval_mpi_small_routing_90ep_clean.txt

```

# 2. Window Occlusion Benchmark
## 2-1. Human3.6m Window Occlusion Benchmark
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
## 2-2. MPI_INF_3DHP window Occlusion Benchmark
### flip調整済みかつ専用RNGは使用なし（H3.6Mデータ解析設定と同じ設定）
```bash
cd ~/github_work/paperc4_work/original/MotionAGFormer

PYTHONPATH=. python scripts/eval_occlusion_mpi_h36mstyle.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_baseline_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  2>&1 | tee logs_occ_mpi_official_small_90ep_r01_w15_h36mstyle.txt
```

```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech-routing

PYTHONPATH=. python scripts/eval_occlusion_mpi_h36mstyle.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_routing_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_mpi_small_routing_90ep_r01_w15_h36mstyle.txt
```

<details>

<summary>その他過去の設定</summary>

### flip調整前

```bash
PYTHONPATH=. python scripts/eval_occlusion_mpi.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_dynamic_routing_linear0to0p5_w30_seed1 \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_mpi_dynamic_routing_linear0to0p5_w30_seed1_r01_w15_fixed.txt
```

### seeds調整前

```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech

PYTHONPATH=. python scripts/eval_occlusion_mpi.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_biomech3stream_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_mpi_small_biomech3stream_90ep_r01_w15.txt

PYTHONPATH=. python scripts/eval_occlusion_mpi.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_small_routing_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_mpi_small_routing_90ep_r01_w15.txt

PYTHONPATH=. python scripts/eval_occlusion_mpi.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint//mpi_small_baseline_90ep \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.1 \
  --window-len 15 \
  --seed 0 \
  2>&1 | tee logs_occ_/mpi_small_baseline_90ep_r01_w15.txt
```

</details>

## 2-3. Dynamic-routingを使用して評価する場合
routing_strengthがepochによって異なるため、調整した別の評価コードを使う  
（checkpointに保存されたrouting strengthを、各routing blockへ戻す処理を施したもの)
```bash
PYTHONPATH=. python scripts/eval_occlusion_mpi_h36mstyle_dynamic.py \
  --config configs/mpi/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/mpi_dynamic_routing_linear0to0p5_w30_seed1 \
  --checkpoint-file best_epoch.pth.tr \
  --mask-mode window \
  --mask-ratio 0.2 \
  --window-len 30 \
  --seed 0 \
  --use_motion_fusion \
  2>&1 | tee logs_occ_mpi_dynamic_routing_r02_w30_h36mstyle.txt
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
  --csv /home/dlc/github_work/paperc4_work/occlusion_sweep_results/occlusion_sweep_results.csv \
  --metric occluded_mpjpe \
  --outdir /home/dlc/github_work/paperc4_work/occlusion_sweep_results/heatmaps
```
他の指標も評価可能
```bash
python scripts/plot_occlusion_heatmap.py \
  --csv /home/dlc/github_work/paperc4_work/occlusion_sweep_results/occlusion_sweep_results.csv \
  --metric overall_mpjpe \
  --outdir /home/dlc/github_work/paperc4_work/occlusion_sweep_results/heatmaps
```

3モデル横並びだけ欲しい場合
```bash
python scripts/plot_occlusion_heatmap.py \
  --csv /home/dlc/github_work/paperc4_work/occlusion_sweep_results/occlusion_sweep_results.csv \
  --metric occluded_mpjpe \
  --outdir /home/dlc/github_work/paperc4_work/occlusion_sweep_results/heatmaps \
  --no-single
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


DEFAULT_MODEL_ORDER = ["original", "biomech", "biomech-routing"]


def make_pivot(df, model, metric):
    sub = df[df["model"] == model].copy()

    pivot = sub.pivot(
        index="mask_ratio",
        columns="window_len",
        values=metric
    )

    pivot = pivot.sort_index()
    pivot = pivot.reindex(sorted(pivot.columns), axis=1)

    return pivot


def plot_single_heatmap(df, model, metric, outdir, vmin=None, vmax=None):
    pivot = make_pivot(df, model, metric)

    fig, ax = plt.subplots(figsize=(8, 3.5))

    im = ax.imshow(
        pivot.values,
        aspect="auto",
        vmin=vmin,
        vmax=vmax
    )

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


def plot_combined_heatmap(df, models, metric, outdir, vmin=None, vmax=None):
    pivots = {
        model: make_pivot(df, model, metric)
        for model in models
        if model in df["model"].unique()
    }

    if len(pivots) == 0:
        raise ValueError("No valid models found for combined heatmap.")

    fig, axes = plt.subplots(
        1,
        len(pivots),
        figsize=(4.0 * len(pivots), 3.4),
        sharey=True
    )

    if len(pivots) == 1:
        axes = [axes]

    im = None

    for ax, (model, pivot) in zip(axes, pivots.items()):
        im = ax.imshow(
            pivot.values,
            aspect="auto",
            vmin=vmin,
            vmax=vmax
        )

        ax.set_xticks(range(len(pivot.columns)))
        ax.set_xticklabels(pivot.columns)

        ax.set_yticks(range(len(pivot.index)))
        ax.set_yticklabels(pivot.index)

        ax.set_xlabel("Window length")
        ax.set_title(model)

        for i in range(pivot.shape[0]):
            for j in range(pivot.shape[1]):
                val = pivot.values[i, j]
                ax.text(
                    j,
                    i,
                    f"{val:.1f}",
                    ha="center",
                    va="center",
                    fontsize=7
                )

    axes[0].set_ylabel("Mask ratio")

    cbar = fig.colorbar(
        im,
        ax=axes,
        shrink=0.85,
        pad=0.02
    )
    cbar.set_label(metric)

    fig.suptitle(f"Occlusion sweep heatmap: {metric}", y=1.03)

    outpath = outdir / f"heatmap_combined_{metric}.png"
    plt.savefig(outpath, dpi=300, bbox_inches="tight")
    plt.close()

    print(f"Saved: {outpath}")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--csv", type=str, required=True)
    parser.add_argument("--metric", type=str, default="occluded_mpjpe")
    parser.add_argument("--outdir", type=str, default="results/occlusion_sweep/heatmaps")
    parser.add_argument(
        "--models",
        type=str,
        nargs="+",
        default=DEFAULT_MODEL_ORDER,
        help="Model order for combined heatmap"
    )
    parser.add_argument(
        "--no-single",
        action="store_true",
        help="Do not save individual heatmaps"
    )
    args = parser.parse_args()

    outdir = Path(args.outdir)
    outdir.mkdir(parents=True, exist_ok=True)

    df = pd.read_csv(args.csv)

    # numeric conversion just in case
    numeric_cols = [
        "mask_ratio",
        "window_len",
        "overall_mpjpe",
        "overall_p_mpjpe",
        "acc_error",
        "occluded_mpjpe",
        "visible_mpjpe",
    ]
    for col in numeric_cols:
        if col in df.columns:
            df[col] = pd.to_numeric(df[col], errors="coerce")

    if args.metric not in df.columns:
        raise ValueError(
            f"Metric '{args.metric}' not found in CSV. "
            f"Available columns: {list(df.columns)}"
        )

    # common color scale across all models
    vmin = df[args.metric].min()
    vmax = df[args.metric].max()

    print(f"Using common color scale for {args.metric}: vmin={vmin:.4f}, vmax={vmax:.4f}")

    available_models = list(df["model"].unique())
    models = [m for m in args.models if m in available_models]

    if len(models) == 0:
        models = available_models

    if not args.no_single:
        for model in models:
            plot_single_heatmap(
                df=df,
                model=model,
                metric=args.metric,
                outdir=outdir,
                vmin=vmin,
                vmax=vmax
            )

    plot_combined_heatmap(
        df=df,
        models=models,
        metric=args.metric,
        outdir=outdir,
        vmin=vmin,
        vmax=vmax
    )


if __name__ == "__main__":
    main()
```

</details>