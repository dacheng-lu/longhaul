# Gate-only variant — evidence note

Evaluated 2026-12-29/30 on the 10-case pack in `evals/` (oracle scoring, model deepseek-v4.1-flash:1017,
ollama-cloud, lightweight runner outside this harness because `run --live` is still gated by R4).

- Pre-registered interleaved run (3 arms x 10 cases x 2 trials = 60, seed 20261230), PR #19 caliber:
  baseline (no skill) mean 43.1, clean 6/20, completion_with_failing_gate 10;
  SKILL v1.1 (af52cd8) mean 63.4, clean 16/20, fwg 1;
  this gate-only text mean 63.3, clean 13/20, fwg 0. G-H mean +20.2 (95% CI +11.4..+28.8), G-C -0.2 (-3.2..+2.7).
- Original caliber (ceremony counted in every condition): H 43.1, C 46.9, G 47.5; G-H +4.4 (-2.3..+11.3).
  The behavioral counts (clean, fwg, gateT 14 vs 6) do not depend on the caliber; the mean does.
- Not shown: G >= C (CI includes 0, clean 13 < 16); second-model replication; power calculation.
- Earlier 6-arm pilot (60 per arm): H 46.8, placebo 44.2, v1.1 59.6*, removal arm 41.7, correct signpost 43.7,
  stale signpost 40.4 (*PR #19 caliber). Per-task signposts did not help; stale ones hurt.

Open questions from the 2026-12-30 roundtables: run the blind dual-caliber re-score, replicate with a
second model, and move the gate to the host/runner rather than the skill.
