# Within-image compositional grounding in CROG

Experiment companion for **A within-image diagnostic for compositional grounding in CROG: Effects and limits of low-rank text adaptation**.

**[Download the complete reproducibility package](crog-paper-reproducibility.zip)** · [View recomputed real-scene tables](recomputed-real-tables.md)

The diagnostic asks whether CROG changes its selected target when one attribute in a command changes in the same image. It reports target selection and mask selectivity separately.

![Frozen color–category diagnostic results](figure-4-diagnostic.png)

## Recompute results on a CPU

Extract the package and open its `crog-compositional-grounding` directory. From that directory, using Python 3.10 or newer:

```sh
python -m pip install -r requirements.txt
python scripts/verify_files.py
python data/strict/replay.py
python scripts/replay_real.py
```

The first replay reconstructs the diagnostic from archived integer overlaps, including the stricter target-IoU rule, multi-instance coverage and the shared-threshold sensitivity analysis. The second reselects development thresholds and reproduces the archived external segmentation and arm-specific offline grasp results.

## What the package contains

- `docs/paper-map.md` maps the paper's sections, tables and figures to the corresponding files.
- `data/` contains the frozen procedural RGB scenes and masks, the candidate training manifest and renderer metadata, and the numeric replay archives.
- `model/` contains training and inference entry points, documented checkpoint fingerprints and twelve archived low-rank factor pairs.
- `docs/model-runs.md` gives the full-model requirements and a public-CROG smoke example. We verified the smoke predictions against the archived masks. Exact E and projector-family checkpoint binaries are unavailable in this package, so the CPU replay supplies the check on results for those arms.

On the frozen color–category suite, fixed-color category-switch accuracy changes from **11.46%** for frozen E to **35.94%** for the archived dual-site residual at threshold 0.35. Requiring both selected targets to meet IoU 0.5 reduces the gain to **4.69 percentage points**. On the archived external scenes, the separate projector-only adapter changes from **+0.787** to **−0.563** mIoU points relative to E when using development-locked thresholds.

[Diagnostic design](figure-1-diagnostic.png) · [Model architecture](figure-2-architecture.png) · [Archived mask cases](figure-3-masks.png) · [Real-scene threshold results](figure-5-real-evaluation.png)

The third-party real datasets are obtained separately from their source projects. The package includes the release's data and attribution notes. [Official CROG code](https://github.com/HilbertXu/CROG) · [OCID-VLG](https://github.com/gtziafas/OCID-VLG) · [RealVLG-11B](https://github.com/lif314/RealVLG-R1) · [LABCLIP](https://arxiv.org/abs/2502.03566)

Vector figures: [1](figure-1-diagnostic.svg), [2](figure-2-architecture.svg), [3](figure-3-masks.svg), [4](figure-4-diagnostic.svg), [5](figure-5-real-evaluation.svg).
