# Data for "Calibrated Mean-Difference Steering for Object Hallucination in Vision-Language Models: Gains, Costs and Limits"

This repository contains the generated outputs that support the results in the paper: model captions and
answers, steering directions and selected settings, calibration grids, official evaluator outputs and the
tables derived from them. Benchmark images and model weights are not included; they are available from
the original sources (MS-COCO 2014, AMBER, POPE, MME, HallusionBench, and the Hugging Face model cards).

In file names, `DoM-Gated` is the main method. `MAS-*` and `SAE-*` are the sparse-autoencoder variants,
`SSL-style` and `SAVE-style` are the re-implemented baselines, and `Random-*` are random-direction controls.
Files ending in `.gz` or `.tar.gz` are compressed to keep each file small; decompress them with `gunzip`
or `tar -xzf`.

## Folder layout

| Folder | Contents |
|---|---|
| `llava15_7b/`, `llava15_13b/`, `llavanext_7b/` | Per-model outputs (see below) |
| `qwen25vl_7b/` | Qwen2.5-VL-7B: selected setting, tables, official evaluator files, evaluator inputs |
| `official_eval/` | Official CHAIR and AMBER results for the LLaVA models, paired bootstrap results, HallusionBench scores, gate ablations, caption-position analysis and qualitative examples |
| `fp16_llava15_7b/` | 16-bit LLaVA-1.5-7B check: settings, bootstrap and timing results, captions |
| `vcd_llava15_7b/` | Visual contrastive decoding comparison on LLaVA-1.5-7B |
| `recall_by_size/` | Object recall by object size and by number of reference mentions |

Each LLaVA model folder contains:

- `directions.pt`: the difference-of-means direction (and comparison directions) at the reference layer.
- `selected_*.json`: the settings chosen by the selection rule.
- `predictions/*.jsonl.gz`: one JSON line per test item (captions and yes/no answers) for each method.
- `predictions/calibration_predictions.tar.gz`: outputs for every point of the calibration grid.
- `tables/`: tables computed in the notebooks (calibration grids, gate diagnostics, binary metrics,
  answer changes, run time, SAE diagnostics, paired bootstrap results).
- `manifests/`: image roles (held-out splits and test images), the evaluation manifest, the run
  configuration and the software environment.

## Where the paper's results come from

| Paper item | Files |
|---|---|
| Table 2 (settings) | `*/selected_*.json`, `*/tables/calibration_*.csv` |
| Table 3 (CHAIR) | `official_eval/official_chair.csv`, `official_eval/official_chair_bootstrap.csv`, `qwen25vl_7b/official_eval/`, `fp16_llava15_7b/official/`, `vcd_llava15_7b/` |
| Table 4 (AMBER and yes/no) | `official_eval/official_amber.csv`, `official_eval/official_hallusionbench.csv`, `*/tables/binary_metrics.csv`, `*/tables/answer_flips_vs_base.csv` |
| Table 5 (ablations and detection) | `official_eval/gate_ablation_official.csv`, `*/tables/gate_diagnostic.csv` |
| Table 6 (recall by object size) | `recall_by_size/` |
| Figure 2 (trade-off) | `official_eval/cross_model_summary_official.csv` |
| Figure 3 (position in caption) | `official_eval/position_analysis.csv`, `official_eval/first_change_position.csv` |
| Supplementary calibration grids | `*/tables/calibration_*.csv`, `*/predictions/calibration_predictions.tar.gz` |
| Supplementary qualitative examples | `official_eval/examples.csv` |

Code will be released after publication.
