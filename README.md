# PLAN_Classic_HybridAStar

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `planning.path_motion_planning` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | random box maps generated in the code |
| Verdict | **pass** - success above the direct Dubins curve, all plans valid |
| Metric | planning success = **0.73** (reference: chance / trivial baseline = 0.18) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Hybrid A* (Dolgov et al. 2010): own Python implementation, 0.5 m / 5 deg lattice, 5 steering values, forward and reverse, obstacle-aware 2D distance heuristic, analytic Dubins expansion; no path smoothing (not the Nav2 Smac planner); 100 problems, 0 plans rejected by the re-check, 27 stopped at 20000 expansions, 0 without a lattice plan, median 276 expansions, mean length 18.5 m; 46 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_plan.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_plan.py --model hybrid_astar
python - <<'EOF'
import json; print(json.load(open("runs/nbp_hybrid_astar/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
