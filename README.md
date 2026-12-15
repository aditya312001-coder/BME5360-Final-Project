# BME5360 Final Project

## Can kinase–substrate models recognize human AMPKα1 substrate preferences?

This inference project evaluates two published classifiers, KINBERT and Phosformer-ST, using frozen model weights. Each receives a human kinase domain and a peptide centered on a serine or threonine. We asked whether changing the kinase changes the ordering of peptides, whether an attention head contributes to that preference, and how well each model ranks experimentally reported AMPKα1 sites alongside a biochemical motif baseline.

## Read the results

[Full report](reports/Inference_03_consolidated.html) · [Paired comparisons](results/paired_comparisons.csv) · [Per-site scores](results/site_scores.csv) · [Reporter audit](results/reporter_scores.csv)

GitHub may show the HTML as source. Download the report using **Download raw file** and open it locally. The tables and figure are embedded and can be viewed offline.

![Within-panel rank percentiles of 181 reported AMPKα1 sites](reports/rank_distributions.png)

| Method | Median percentile of reported AMPKα1 sites |
| --- | ---: |
| Johnson AMPKα1 motif | 88.85 |
| Phosformer-ST | 87.60 |
| KINBERT | 76.81 |

Percentiles measure rank among the 1,122 eligible human sites. Half of the 181 sites reported for AMPKα1 scored at or above the median shown. Phosformer-ST's median **paired** gain over KINBERT was 8.30 percentile points (95% protein-group bootstrap interval 2.91 to 12.22). Relative to the motif, Phosformer-ST's paired gain was −1.16 points (−1.97 to +0.35). Paired gains are computed site by site before taking the median. The clearest gain over KINBERT was among the 147 serine positives. The estimate for the 34 threonine positives was imprecise.

## Experiments

1. **Reporter-score audit.** We traced KINBERT's two logits and reconstructed its class-1 probability as sigmoid(z1 − z0). All four reporter probabilities differed from both columns of paper Table S11 at printed precision. The pinned public checkpoint and inputs are documented. The identity of the weights and domains used for the published table remains unverified. The two pre-fine-tuning “-1” rows have a bfloat16 re-scoring caveat.
2. **Kinase swaps and domain boundaries.** Both models changed the relative preference for HSF1 S121 and IKK-SPARK-novel across kinases, including among naturally length-matched 253-residue human domains. Some kinases shared the same preference as AMPKα1. Extending the AMPKα1 domain by one terminal lysine shifted KINBERT's HSF1 margin by +0.879 and Phosformer-ST's by about −0.005. In KINBERT, extending the kinase also moves the peptide's absolute token position.
3. **Attention and intervention.** Turning off the nominated head changed the AMPKα1 HSF1-minus-IKK-novel logit gap by +0.099 in KINBERT (layer 12, head 8) and −0.093 in Phosformer-ST (layer 12, head 13). Both peptide preferences survived. The HSF1 pair is a worked example. Head selection used the worked peptides, and additional examples were reserved for checking its effect.
4. **Measured human sites.** Sugiyama et al. reported kinase-associated sites in a lysate screen. Of 1,591 sites in the three-kinase union, 1,417 had usable mapped windows, 1,132 had S1 support for the center, and 1,122 remained after excluding worked-example groups. AMPKα1 had 181 reported sites. The other 941 have unknown AMPKα1 activity. The analysis ranks the full panel, flags near-identical windows across proteins, and resamples 606 groups for 2,000 bootstrap replicates.

## What the evidence supports

Sequence context and kinase identity affect both classifiers' scores. Phosformer-ST ranks reported sites better than KINBERT on this panel. The motif performs comparably to Phosformer-ST. Phosformer-ST training used Johnson motif-derived labels. Training-set overlap for individual sites remains unverified, and the current panel cannot resolve memorization, calibrated binding probabilities, or specificity against measured negatives. These results concern human AMPKα1. Transfer to parasite AMPKα remains an open question.

## Reproduce the comparison

1. Open `notebooks/Inference_03_Phosformer_ST.ipynb` in Google Colab. Select a T4 GPU if available.
2. Choose **Runtime → Run all** and upload `data/Inference_02_Sugiyama_overlap_manifest.csv` when prompted. The notebook checks the file digest and downloads the public checkpoints. The CPU/float32 step reconstructs the KINBERT and motif baselines. The Phosformer step can use the GPU.
3. Compare the exported rankings and intervals with `results/paired_comparisons.csv`. The repository's HTML combines the benchmark and figure from the second recorded run with the equal-length controls from the first. Both runs used the same Phosformer weight digest. The revised notebook freezes the control sequences, which removes the second run's dependency on a live UniProt lookup for those controls. This packaging step did not rerun either model.

`notebooks/Inference_01_02_KINBERT.ipynb` preserves the chronological KINBERT analysis source, with Colab cell outputs removed. It documents reporter scoring, head ablation, mapping and the motif calculation. Some historical discovery cells query external resources. The Inference 03 notebook is the run-all entry point for the frozen benchmark. `results/reporter_audit.json` records the original KINBERT environment, input tokens and checkpoint information. `SHA256SUMS` identifies the packaged files.

## Data and models

- [KINBERT paper](https://pubmed.ncbi.nlm.nih.gov/42990412/) and [pinned public checkpoint](https://huggingface.co/vanvalenlab/kinbert_v2_long/tree/d24e84a1e665c16d1ca649f1a9fa011d2933cde7).
- [Phosformer-ST paper](https://doi.org/10.1093/bioinformatics/btae033) and [pinned author deployment](https://huggingface.co/spaces/gravelcompbio/Phosformer-ST/tree/b0379f6496d5c09fe16adb0c27a3858d8b4edb97).
- [Sugiyama et al., human kinase–substrate screen and supplementary tables S1 and S2](https://doi.org/10.1038/s41598-019-46385-4).
- [Johnson et al., human serine/threonine kinase specificity atlas](https://doi.org/10.1038/s41586-022-05575-3) and [Kinase Library 0.1.0](https://pypi.org/project/kinase-library/0.1.0/).
- Human protein coordinates and kinase-domain annotations used UniProt release 2026_04.
