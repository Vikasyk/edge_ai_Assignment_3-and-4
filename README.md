# Vikas Y K | Team 12 (Parallax)

This repository contains my work on Tasks 4–6 of the ESP32-S3 doorbell gesture assignment.

- **Task 4** — Measured post-training quantisation (PTQ) accuracy at 8, 6, 4, 3 and 2 weight bits.
- **Task 5** — Implemented `fake_quant` with a straight-through estimator and ran quantisation-aware training (QAT). At 2 bits, accuracy rose from 59.2% to 96.7%.
- **Task 6** — Exported the four models, uploaded each to the board and compared its predictions with Python on 120 held-out windows.

![PTQ and QAT accuracy on 120 windows](ptq_vs_qat.png)

| Export | Board accuracy (C kernel) | Predictions matching Python |
| --- | ---: | ---: |
| Float | 92.5% | 120/120 |
| PTQ 8-bit | 91.7% | 120/120 |
| PTQ 2-bit | 59.2% | 120/120 |
| QAT 2-bit | 96.7% | 120/120 |

## Files and reproduction

[The notebook](doorbell_gesture.ipynb) preserves the original Task 4–6 cells and saved outputs. It depends on the setup, trained float model and quantiser from Tasks 1–3. To rerun it, execute those earlier cells in the [team notebook](https://github.com/Vikasyk/edge_ai_Assignment_034/blob/4fab4314a050f031544bfbb0dae548903b40c1b0/doorbell_gesture.ipynb) first, then run Tasks 4–6 in the same kernel.

The four `model_*.npz` files are Task 6 exports. The final generated header in `doorbell_gesture/model.h` contains QAT 2-bit weights. The four `results_*.json` files retain the first board run's accuracy, predictions and scores for each model. Timing and placement data are omitted.

For a hardware rerun, use the [shared course tools and sketch](https://github.com/Vikasyk/edge_ai_Assignment_034/tree/4fab4314a050f031544bfbb0dae548903b40c1b0) with the export and upload steps in Task 6. Use team number 12 and the board's USB port.
