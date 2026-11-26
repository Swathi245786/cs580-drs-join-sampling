# Final report outline (due Dec 10)

The professor asked option (iii) groups for four things. One section each, plus
the code link. Everything you need is already in `results/`.

---

## 1. The algorithm we implemented

- The paper and what it claims (Theorem 1: a (1 ± ε)-approximation of OUT with
  high probability in Õ(AGM/OUT) time, for a fixed query with non-empty output,
  after index construction, ε and δ constant).
- DRS in pseudocode. Take it from the docstring at the top of `src/drs.py` and
  the body of `one_trial`.
- Explain in your own words **why the samples come out uniform**: every answer
  ends up with probability (1/AGM) × ∏(1/|E_I|), the same for all of them.
  That is also where the 8 comes from for the triangle: prodE = 2×2×2.
- Mention the tie rule (divide the keeping probability by the number of atoms
  tied for the largest relative degree) and say why it matters: without it the
  sampler is biased.
- What we did not implement: the GHD version (Algorithm 3 / Theorem 2), the
  geometric search over the OUT guess, the median trick.

## 2. Datasets

- Synthetic: Erdős–Rényi, Zipf, and the core+padding generator. Explain the
  core+padding trick in a short paragraph (README has the wording) — it is the
  reason E2 is possible at all.
- SNAP graphs if you ran them.
- Table of sizes: IN, OUT, AGM for each instance you used.

## 3. Experiments

One subsection per experiment, each with its plot from `results/`:

| | What it shows | Files |
|---|---|---|
| E1 | DRS is uniform, the naive sampler is biased | `e1_uniformity.{csv,png}` |
| E2 | **cost follows AGM/OUT** | `e2_trials_vs_agm_out.{csv,png}` |
| E3 | cost per sample as the graph grows | `e3_scaling.{csv,png}` |
| E4 | estimate error falls like 1/√c | `e4_accuracy.{csv,png}` |
| E5a | exact counting vs DRS for counting | `e5a_estimate_vs_exact.csv` |
| E5b | DRS vs materialising, for sampling | `e5b_sampling_vs_materialise.{csv,png}` |
| E6 | effect of skew | `e6_skew.{csv,png}` |

E2 is the centrepiece. Lead with it, and say clearly what it tests: the
predicted trial count is 8 × AGM/OUT, and the measurement stays within 10% of
that across a 50× range.

## 4. Conclusions and observations

Points worth making, with the numbers to back them:

- The theoretical cost model is accurate. Measured trials per sample tracked
  prodE × AGM/OUT within 10% over a 50× range of AGM/OUT.
- Uniformity is not free. The naive sampler is about 5× cheaper per accepted
  sample but fails every chi-square test (p ≈ 0); DRS passed 5 out of 5.
- The algorithm's advantage depends on the question asked. For *counting*,
  exact GenericJoin beat DRS at our sizes (E5a). For *sampling*, DRS beat
  materialisation from IN ≈ 8000 upwards, and used no output-sized memory
  (E5b, 47 MB vs essentially none at IN = 32000).
- Where the constants came from: our implementation is Python, roughly 270,000
  trials per second, so wall-clock comparisons flatter the exact counter, which
  is a tight loop. Trial counts are the implementation-independent measure, and
  those matched theory closely.
- What we would do next: the GHD extension, which is exactly the small-OUT
  regime where DRS's guarantee is weakest.

## 5. Code

Link to the GitHub repository. To create it:

```bash
cd ~/Desktop/drs_project
git init
git add .
git commit -m "DRS implementation and experiments"
```

then make an empty repo on github.com and follow the two commands it shows.
Add `venv/` to a `.gitignore` first so you do not upload the whole environment.
