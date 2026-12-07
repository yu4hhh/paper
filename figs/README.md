# Results figures

`main.tex` includes `error_profiles.png`, `brick_pair_predictions.png`, and a cropped excerpt of `misviz_003_false_positive.png`.
`source_balanced_accuracy.png` is a graphical alternative to Table 2; do not use both in a short paper unless space permits.
`misviz_003_false_positive.png` is the full source image for the false-positive example in Section 3.3 and can also be used in a poster or supplement.

The study samples 48 VisDeception, 28 Misviz, and 24 CALVI charts for each model (100 total). Figure labels showing sampled counts use these shared numbers. Rates use all valid responses for each model: MiMo-V2.6-Flash 100/100 and GLM-5.3-Flash 99/100; GLM has 27/28 valid responses on Misviz because one normal chart was truncated. The VisDeception pair analysis covers the same 24 pairs for both models.

The figures were generated from the local experiment outputs in `results/modelrouter_20261205/` by `paper/result_figures/generate_figures.swift --per-model-valid`. Those paths are relative to the parent `chart_evaluation_20261205` workspace and are not part of this paper repository. The paired brick charts originate from VisDeception; the ridgeline chart originates from Misviz.
