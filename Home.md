Welcome to the MotionAGFormer-biomech wiki!
# 0. Train
```bash
cd ~/github_work/paperc4_work/MotionAGFormer-biomech-routing
conda activate motionagformer-nightly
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

if you want to evaluate **original MotionAGFormer**, don't use "--use_motion_fusion".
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
PYTHONPATH=. python scripts/eval_occlusion_benchmark.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_60ep/best_epoch.pth.tr \
  --output results/noise_confdrop_biomech3stream.json \
  --use_motion_fusion \
  --corrupt-confidence \
  --confidence-scale 0.3 \
  --sigmas 0.00 0.01 0.03 0.05 \
  2>&1 | tee logs_noise_confdrop_biomech3stream.txt
```

## No Confidence Dropping
```bash
PYTHONPATH=. python scripts/eval_occlusion_benchmark.py \
  --config configs/h36m/MotionAGFormer-small.yaml \
  --checkpoint checkpoint/h36m81_small_biomech3stream_routing_rs02_rawfeat_60ep/best_epoch.pth.tr \
  --output results/noise_routing_rs02_rawfeat.json \
  --use_motion_fusion \
  --sigmas 0.00 0.01 0.03 0.05
```