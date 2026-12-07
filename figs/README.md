# Results figures

`main.tex` includes `error_profiles.pdf`, `brick_pair_predictions.png`, and the complete, unannotated `misviz_003_false_positive.png` image. Model verdicts for the Misviz case appear in the caption and body text. `error_profiles.png` is a preview of the same vector figure.
`source_balanced_accuracy.png` is a graphical alternative to Table 2; do not use both in a short paper unless space permits.
`misviz_003_false_positive.png` is the full source image for the false-positive example in Section 3.3 and can also be used in a poster or supplement.

The study samples 48 VisDeception, 28 Misviz, and 24 CALVI charts (100 total). The results compare the 99 charts with valid responses from both models: 48 VisDeception, 27 Misviz, and 24 CALVI. One normal Misviz chart (`Misviz/004.png`) has no valid GLM response and is excluded for both models. All reported rates, Figure 1, and the optional source-level plot use this common subset. The VisDeception pair analysis covers the same 24 pairs.

The common-sample figures were generated from the local experiment outputs in `results/modelrouter_20261205/` by `paper/result_figures/generate_figures.swift`. Their PNG previews were rendered from the generated PDFs. Those paths are relative to the parent `chart_evaluation_20261205` workspace and are not part of this paper repository. The paired brick charts originate from VisDeception; the ridgeline chart originates from Misviz.
