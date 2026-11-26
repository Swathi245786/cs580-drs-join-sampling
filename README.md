# CS580 Project — Uniform join sampling with DRS

Implementation of **DRS (degree-based rejection sampling)** from

> K. Kim, J. Ha, G. Fletcher, W.-S. Han.
> *Guaranteeing the Õ(AGM/OUT) Runtime for Uniform Sampling and Size Estimation over Joins.*
> PODS 2023. DOI 10.1145/3584372.3588676

Group: Maliha Syeda, Swathi Mohan Kumar

---

## How to run it

```bash
pip3 install -r requirements.txt     # once
python3 run_tests.py                 # ~1 min: proves the code is correct
python3 run_experiments.py | tee results/run_log.txt    # ~5 min: the experiments
```

`run_tests.py` must end with **ALL CHECKS PASSED** before any experiment number
means anything. `run_experiments.py` writes a `.csv` and a `.png` per experiment
into `results/`.

---

## The files

| File | What it is |
|---|---|
| `src/graphs.py` | loads SNAP graphs; generates uniform, skewed, and core+padding graphs |
| `src/index.py` | the index: Degree, Access, Exist, Sample in O(1), as the paper assumes |
| `src/cover.py` | fractional edge cover (one LP per query) and the AGM bound |
| `src/drs.py` | **DRS itself**, plus the OUT estimator |
| `src/exact.py` | ground truth: GenericJoin, Yannakakis counting, brute force |
| `src/baselines.py` | the samplers we compare against |
| `run_tests.py` | correctness checks |
| `run_experiments.py` | the six experiments |

---

## What the experiments found

**E1 — DRS is uniform, the naive sampler is not.** Five independent chi-square
tests, 20,000 samples each:

| | run 1 | run 2 | run 3 | run 4 | run 5 | verdict |
|---|---|---|---|---|---|---|
| DRS | 0.667 | 0.542 | 0.136 | 0.831 | 0.934 | uniform, 5/5 |
| naive | 0 | 0 | 0 | 0 | 0 | biased, 0/5 |

**E2 — the main result. Cost follows AGM/OUT.** IN fixed at 1500 edges (so AGM
is fixed too), only OUT varies:

| OUT | AGM/OUT | measured trials/sample | predicted (8·AGM/OUT) | ratio |
|---|---|---|---|---|
| 67 | 867.1 | 7571 | 6937 | 1.09 |
| 157 | 370.0 | 3133 | 2960 | 1.06 |
| 416 | 139.7 | 1171 | 1117 | 1.05 |
| 1012 | 57.4 | 450 | 459 | 0.98 |
| 1945 | 29.9 | 234 | 239 | 0.98 |
| 3339 | 17.4 | 125 | 139 | 0.90 |

Across a 50× range of AGM/OUT the measurement stays within 10% of theory.

**E3 — cost per sample falls as the graph grows**, because OUT grows faster
than AGM: 27.6 ms/sample at IN=500 down to 0.80 ms/sample at IN=8000.

**E4 — estimate error shrinks like 1/√c**, as predicted: 35% at c=10, 8.7% at
c=100, 1.8% at c=1000.

**E5a — for *counting*, exact evaluation wins at our sizes.** GenericJoin counts
triangles in 0.016 s at IN=16000; DRS needs 0.34 s to estimate within 1%. We
report this honestly: the exact counter is a tight loop, while DRS pays Python
overhead on every trial.

**E5b — for *sampling*, DRS wins, and the gap grows.** Drawing 100 uniform
samples:

| IN | OUT | materialise-then-sample | its memory | DRS |
|---|---|---|---|---|
| 2000 | 6,283 | 0.006 s | 0.6 MB | 0.039 s |
| 8000 | 69,085 | 0.048 s | 5.2 MB | 0.040 s |
| 32000 | 620,990 | 0.369 s | 47.1 MB | 0.039 s |

Materialising costs time and memory proportional to OUT; DRS stays flat and
stores nothing. They cross at about IN = 8000.

**E6 — skew helps both samplers**, because a skewed graph has far more
triangles, so OUT is larger and AGM/OUT smaller.

---

## The core+padding generator

`graphs.gen_core_padding(m_total, m_core)` is what makes E2 possible. It always
returns exactly `m_total` edges, so IN and the AGM bound never change, while
`m_core` sets how many triangles there are.

Two parts: a small dense **core** where all the triangles live, and **padding**
that is a one-directional bipartite block on separate vertices. Padding can
contain no triangle, because a triangle needs a vertex with both an incoming
and an outgoing edge and the padding has none.
