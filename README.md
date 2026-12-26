# CLS_Hybrid_FastViT

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | supervised (ImageNet weights, fine-tuned here) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 2/2 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (36-class letter crops, 224 px) |
| Verdict | **pass** - converged, above the random-weight probe |
| Metric | top-1 accuracy (36 classes) = **0.9346** (reference: chance / trivial baseline = 0.714) |
| Training loss, first 10 % → last 10 % | 2.31317 → 0.13273 |
| Compute | 0.013 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 2/2 pass |

![training loss](results/curve.png)

## Notes

FastViT-T8 (Vasu et al. 2023), training form; fastvit_t8.apple_in1k, 3.3 M parameters; ImageNet weights; 1000 steps x 64 crops at 224 px; linear probe on the frozen ImageNet features 0.7886; 26716 / 6699 crops; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/edge_cls.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/edge_cls.py --model fastvit
python - <<'EOF'
import json; print(json.load(open("runs/edge_fastvit/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
