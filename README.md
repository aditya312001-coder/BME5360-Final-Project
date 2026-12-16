# AMPK substrate inference | Pilot series

Can a sequence model rank phosphosites that decrease after depletion of the regulatory AMPKγ subunit in *Toxoplasma gondii*? This supplement extends the [human AMPKα1 inference project](../README.md) with the perturbation experiment and its controls.

**The human AMPKα1 motif ranked the depletion response best.** Changing the Phosformer-ST kinase input from the human domain to the equally long parasite domain had little effect on overall AUROC. The endpoint measures a response after 48 hours of depletion. Direct phosphorylation by AMPKα and physical binding require independent evidence.

## Results on the frozen panel

| Method | All S/T | Serine | Threonine |
|---|---:|---:|---:|
| Human AMPKα1 biochemical motif | 0.5939 | 0.6067 | 0.5905 |
| Phosformer-ST, Tg domain | 0.5595 | 0.5773 | 0.5188 |
| Phosformer-ST, human domain | 0.5556 | 0.5726 | 0.5269 |
| KINBERT, Tg domain | 0.5159 | 0.5101 | 0.5605 |

AUROC is the probability that a decreased site outranks a comparison site, with half credit for ties. The primary panel contains 5,466 protein-sites on 2,152 proteins, including 92 decreased sites. Serines account for 77 of those decreases and threonines for 15. Confidence intervals use 2,000 paired protein-level bootstrap draws. Serine and threonine analyses are secondary. The observed subgroup difference does not establish an interaction between residue type and method.

![Paired AUROC differences between Tg-domain Phosformer-ST and KINBERT](figures/Pilot4_Tg_model_comparison.svg)

The all-site gain for Tg-domain Phosformer over Tg-domain KINBERT was +0.0436 (95% interval −0.0036 to +0.0906). The serine gain was +0.0672 (+0.0213 to +0.1189). The threonine estimate was −0.0418 (−0.2132 to +0.1124). The motif exceeded Tg-domain Phosformer by 0.0344 overall (0.0100 to 0.0597). The Tg-minus-human Phosformer domain effect was +0.0039 (−0.0019 to +0.0099).

## Project chronology

1. [Pilot 1](notebooks/TgAMPK_KINBERT_pilot.ipynb) audits the measured background and scores two published human TBK1 reporter controls with frozen weights. The later four-reporter audit in the [main project](../README.md) gives the definitive checkpoint-provenance assessment. The exact Table S11 checkpoint remains unverified.
2. [Pilot 2](notebooks/TgAMPK_KINBERT_Pilot_2.ipynb) evaluates existing Tg and human KINBERT scores on the same parasite sites. Its embedded numerical snapshot includes anonymous protein groups. It supports an offline ranking and uncertainty analysis. The [original slides](reports/KINBERT_TgAMPK_results.pptx) and [exploratory plots](figures/TgAMPKa_KINBERT_summary.webp) document this earlier stage. The original 0.481 AUROC used different filters and label definitions from the frozen 0.5159 comparison.
3. [Pilot 3](notebooks/Pilot3_Human_AMPKa1.ipynb) uses the human HSF1 peptide experiment as a positive control. All three methods ranked P6 first by their maximum candidate-site score. Within P6, KINBERT favored T142, while the motif and Phosformer favored S121. The assay measured peptides. [Cached site scores](results/Pilot3_HSF1_site_scores.csv).
4. The [human inference project](../README.md) tests kinase dependence, position effects, attention-head ablation and ranking of experimentally reported human sites. Its two original Phosformer run reports are preserved under [reports](reports/). The first had a figure-generation issue and the second encountered a UniProt lookup failure in a control. The main repository explains how the consolidated report uses both runs.
5. [Pilot 4 results review](notebooks/Pilot4_results_review.ipynb) compares all four methods on the frozen perturbation panel. The [paired reference comparisons](results/Pilot4_reference_comparisons.csv), [domain swap](results/Pilot4_Phosformer_domain_swap_reported.csv) and [same-domain comparison](results/Pilot4_Tg_Phosformer_vs_KINBERT_reported.csv) contain the numerical results.

## Reproduce the results review

Open the Pilot 4 results-review notebook in Jupyter from the extracted repository, or in Colab on CPU. Colab asks for the included `Pilot4_paired_bootstrap_reference.csv.gz` if it cannot locate it. The notebook reconstructs three paired comparisons from the reference draws and plots the final same-domain comparison from the reported table. It runs offline with NumPy, pandas and Matplotlib once those packages are installed. The [original human-control cell](notebooks/Pilot4_human_domain_control.ipynb) is also preserved for readers with the frozen input CSV.

[Methods, data provenance and release coverage](PROVENANCE.md) · [Supplement file checksums](SHA256SUMS)

