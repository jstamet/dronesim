# What objective does an expert drone pilot optimize?

Inverse reward learning on real drone-racing flight logs: recover reward
functions for human pilots and an autonomous controller flying the same
tracks, and test whether they are genuinely different objectives — or
artifacts of track memorization.

Datasets: TII [Race Against the Machine](https://github.com/Drone-Racing/drone-racing-dataset)
(18 human-piloted + 18 autonomous flights, synchronized 500 Hz state/control/gate
telemetry) and the [UZH Eye Gaze](https://osf.io/gvdse/) drone-racing dataset
for cross-dataset validation.

## Contents

- [`reward_synthesis.ipynb`](reward_synthesis.ipynb) — the capstone notebook,
  with outputs preserved from a real run. Earlier project stages (behavior
  cloning, model-based AIRL with a learned dynamics ensemble, frozen V-JEPA 2
  vision latents) each recovered rewards independently; this notebook puts the
  evidence side by side:
  1. **§1** — three cross-evaluation matrices (discriminative, AIRL,
     pixels-only V-JEPA latents), retrained over 5 seeds
  2. **§2** — the champion cohort: the six world-champion flights as a third
     demonstrator, a 3×3 reward cross-matrix
  3. **§3** — cross-track transfer: rewards trained with a track held out
     still separate expert from perturbed behavior on it (e.g. state-feature
     rewards: 0.71 / 0.64 transfer accuracy vs. 0.5 chance on the autonomous
     cohort's held-out tracks; ~0.83 for ordinary human pilots)
  4. **§4** — a disentangled state-only reward trained on dynamics
     counterfactuals: the exportable artifact for a downstream simulator
  5. **§5** — verdict: what's supported, what's still open

## Headline findings

- Human pilots and the autonomous controller are best explained by **different
  objectives**, and the 2×2 structure replicates across all three reward-learning
  methods — including one that sees only pixels.
- The asymmetry is systematic: autonomous flight violates the human objective
  far more than the reverse — the human (smoothness-dominated) objective is the
  more restrictive one.
- Transfer accuracies well above chance on held-out tracks say the recovered
  rewards are transferable preferences, not track memorization.

## Notes

- This is a curated export from a larger private repo — the earlier-stage
  notebooks it quotes and the `src/` helpers (data pipeline, reward models,
  dynamics ensemble) are not included. Meant to be read with its outputs, not
  re-run as-is.
- Flight logs are fetched from the public dataset releases and not included.
