# Jiatong Li

I am a third-year Computer Science undergraduate at Universiti Putra Malaysia. My work so far is on reproducing published machine-learning results: checking which reported numbers can be recovered from the released code and data, and finding out why some cannot.

Research interests: evaluation of tabular models, efficient inference and quantization, TinyML.

### Current work

**A reproduction of TabZilla (NeurIPS 2023)**<br>
XGBoost, CatBoost and LightGBM on 12 OpenML tasks: 30 of 36 cells are within 2% of the published accuracy. The audit found a LightGBM learning-rate range reaching 30, timers that record CPU time rather than elapsed time, and published results that pool several runs of the same search. The neural-network runs are in progress.<br>
[Repository](https://github.com/TONGResearch/TONGResearch-tabzilla-subset-reproduction) · [Comparison table](https://github.com/TONGResearch/TONGResearch-tabzilla-subset-reproduction/blob/main/results/comparison/comparison.md)

**INT8 quantization of the MLPerf Tiny ToyCar anomaly detector**<br>
Three training seeds, with paired FP32 and INT8 models evaluated on 2,459 recordings: mean AUC 0.8669 and 0.8558. A Dense bias missing from the reference BatchNorm folding was corrected before the comparison, so that conversion errors are not counted as quantization loss. Deployment on an STM32F407 is in progress.<br>
[Repository](https://github.com/TONGResearch/mlperf-tiny-toycar-reproduction)

**A reproduction of TinyAD (IEEE TII), in progress**<br>
Per-layer peak memory of CNN anomaly detection on microcontrollers. Two of the reductions reported in Fig. 8 exceed the 3× bound implied by the paper's own formula.<br>
[Repository](https://github.com/TONGResearch/tinyad-reproduction)

**The eco-credit negotiation in *Agentic Agriculture 5.0* (Agricultural Systems, 2026), in progress**<br>
A re-implementation compared with the authors' supplementary code, then extended to a municipal climate-adaptation office.<br>
[Repository](https://github.com/TONGResearch/agentic-agriculture-reproduction)

### Contact

226802@student.upm.edu.my · [Notes and reading](https://tongresearch.github.io/research-archive/)
