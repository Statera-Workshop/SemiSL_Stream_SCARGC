# SemiSL_Stream_SCARGC

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | synthetic drifting stream |
| Verdict | **pass** - above the reference |
| Metric | mean stream accuracy (steps 1-99) = **0.9814** (reference: chance / trivial baseline = 0.2409) |
| Compute | 0.0 GPU-h on one RTX 4090, seed 777 |


## Notes

SCARGC (Souza et al. 2015): pool of labelled points; every step k-means (K = 4, initialised at the previous centroids) on the new batch, clusters matched to the nearest previous labelled centroid, points classified by 1-NN on the pool, the pool replaced by the newly labelled batch; 4 rotating Gaussian classes, 100 steps x 200 points, only step 0 labelled; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model scargc
python - <<'EOF'
import json; print(json.load(open("runs/semib_scargc/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
