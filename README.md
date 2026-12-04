# BeliefView

[Open the live 3D demo](https://beliefview.reidsendroff.com/)

## 3D simulation overview

In the procedural forest simulator, three camera views show how the same scene looks from different positions. An external view and replay let a reviewer see when trees block a camera's view. The public materials include the recorded vision results below. The runnable study and example clips in this repository are 2D.

## Synthetic vision results

The simulator produces aligned RGB images, semantic class masks and depth maps. The dataset contains 72,000 examples from 1,200 synthetic worlds, with 57,600 training images and 7,200 each for validation and testing. On the 7,200 held-out synthetic test images, the segmentation model reached an intersection over union of 0.959 for the person class and a mean intersection over union of 0.9864 across the six classes. Intersection over union measures the overlap between predicted and reference masks for a class, and the mean averages it over the six classes. [Recorded evaluation](demo3d/vision/trained-model-results.json).

## Graph neural network pilot

A small graph neural network pilot across six simulated worlds did not improve on simply holding position. On held-out waypoints, root mean squared error was 12.23 m for the graph neural network against 6.89 m for holding position (lower is better), so the analytic coordinator remained the default.

## Frozen 2D search study

A separate, reproducible 2D simulation asks whether a grid Bayes filter over position and heading, with a greedy viewpoint planner, finds an occluded subject more often than simple search patterns. The configuration was frozen before a single final run.

In the matched scenario, over 200 paired episodes, it reacquired the subject in 0.60 of episodes against 0.51 for flying to the last-seen point and scanning, at about twice the travel. Under mismatched motion or sensing the two were indistinguishable. Enabling the update on missed detections produced no distinguishable gain in reacquisition in any scenario, but it did shorten travel by 3.8 to 6.5 units per episode.

![Cumulative and final reacquisition rates for four scenarios and six policy arms](results/v2/comparison.png)

Read the [technical report](docs/TECHNICAL_REPORT.md), the [result tables](results/v2/results.md) and the [frozen config](config/frozen_v2.json). The [local demo page](demo/index.html) plays both animations.

```
make setup
.venv/bin/python -m pytest -q tests/
```

## Limits

Everything here is simulation: abstract 2D geometry on one hand-built map, perfect self-pose, a sensor that never reports false positives, and a 3D demo not validated against real flights. Nothing in this repository predicts real-world performance.

## Contributions and AI assistance

Reid Sendroff contributed to both the 3D simulator and the original 2D study. For the 2D study, he defined the research question, scope and evaluation criteria. Claude implemented the 2D study, and Codex independently reviewed it. Claude and Codex also implemented and reviewed the 3D learned belief model.
