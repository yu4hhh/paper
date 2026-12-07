# Results figures

`main.tex` includes `error_profiles.pdf`, `fig2_brick_pair_compact_large_text.pdf`, and the cropped Misviz image `2.png`. The PNG beside Figure 2's PDF is a preview. Figure 2 uses the original VisDeception chart images with enlarged axis titles and tick labels; model verdicts are in the paper caption and text. `error_profiles.png` is a preview of the Figure 1 vector PDF.
`source_balanced_accuracy.png` is a graphical alternative to Table 2; do not use both in a short paper unless space permits.
`misviz_003_false_positive.png` is the full source image for the false-positive example in Section 3.4. `1.png` is a crop that retains its title; `2.png`, used in the paper, omits the title to enlarge the plot. The paper caption supplies the original title. The full image can be used in a poster or supplement.

The study samples 48 VisDeception, 28 Misviz, and 24 CALVI charts (100 total). The results compare the 99 charts with valid responses from both models: 48 VisDeception, 27 Misviz, and 24 CALVI. One normal Misviz chart (`Misviz/004.png`) has no valid GLM response and is excluded for both models. All reported rates, Figure 1, and the optional source-level plot use this common subset. The VisDeception pair analysis covers the same 24 pairs.

The common-sample figures were generated from the local experiment outputs in `results/modelrouter_20261205/` by `paper/result_figures/generate_figures.swift`. Their PNG previews were rendered from the generated PDFs. Those paths are relative to the parent `chart_evaluation_20261205` workspace and are not part of this paper repository. The paired brick charts originate from VisDeception; the ridgeline chart originates from Misviz.
