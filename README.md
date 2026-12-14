# BME5360 Final Project

## Can kinase–substrate models recognize human AMPKα1 substrate preferences?

This project compares two frozen sequence models, KINBERT and Phosformer-ST, with the experimentally measured AMPKα1 motif from Johnson et al. The question is whether a model changes its ordering of candidate peptides when the kinase changes, and how well its ranking agrees with sites reported for human AMPKα1 in the Sugiyama lysate screen.

### Main result

| Scoring method | Median rank percentile of 181 reported AMPKα1 sites |
| --- | ---: |
| Johnson AMPKα1 motif | 88.85 |
| Phosformer-ST | 87.60 |
| KINBERT | 76.81 |

All three methods scored the same 1,122 human sites. Phosformer-ST ranked 114 of the 181 reported sites higher than KINBERT. The median site-by-site gain was 8.30 percentile points (95% protein-group bootstrap interval 2.91 to 12.22). Relative to the motif, the median paired gain was −1.16 points (−1.97 to +0.35). The intervals use 2,000 resamples of 606 protein groups. The other 941 sites have unknown AMPKα1 activity.

### Experiments

1. **Trace the score.** We verified KINBERT's tokenization and reconstructed the class-1 probability from the two logits. None of the four reporter probabilities matched either probability column in Table S11 at printed precision. The public checkpoint was pinned, but the exact weights and domain boundaries used for the paper's table remain unverified.
2. **Change the kinase while holding peptides fixed.** Both models reversed the relative ranking of HSF1 S121 and IKK-SPARK-novel for some naturally length-matched human kinase domains. Several kinases shared AMPKα1's preference. Extending the AMPKα1 domain by one terminal lysine changed KINBERT's HSF1 logit margin by +0.879 and Phosformer-ST's by approximately −0.005.
3. **Test an attention head by intervention.** Disabling the nominated head shifted AMPKα1's HSF1-minus-IKK-novel gap by +0.099 for KINBERT (layer 12, head 8) and −0.093 for Phosformer-ST (layer 12, head 13). Both models preserved their original peptide preference.
4. **Benchmark reported sites.** Phosformer-ST improved on KINBERT most clearly for serine sites. The 34 threonine positives gave a less precise estimate. Phosformer-ST used motif-derived training labels, and row-level training overlap remains unknown. This panel therefore leaves memorization and generalization to new substrates unresolved.

### Sources

- [KINBERT paper](https://pubmed.ncbi.nlm.nih.gov/42990412/) and [public checkpoint](https://huggingface.co/vanvalenlab/kinbert_v2_long/tree/d24e84a1e665c16d1ca649f1a9fa011d2933cde7)
- [Phosformer-ST paper](https://doi.org/10.1093/bioinformatics/btae033) and [author deployment](https://huggingface.co/spaces/gravelcompbio/Phosformer-ST/tree/b0379f6496d5c09fe16adb0c27a3858d8b4edb97)
- [Sugiyama human kinase–substrate screen](https://doi.org/10.1038/s41598-019-46385-4)
- [Johnson human serine/threonine kinase specificity atlas](https://doi.org/10.1038/s41586-022-05575-3)
