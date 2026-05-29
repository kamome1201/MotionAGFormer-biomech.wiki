Welcome to the MotionAGFormer-biomech wiki!
# 0. Train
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

# 1. Clean Evaluation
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