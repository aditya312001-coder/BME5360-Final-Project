# Methods and release coverage

This supplement accompanies the human inference repository as observed at commit `3449c3ffc12ab999d29026f173db446d03937852`. Paths are additive under `pilot-series/`.

## Cohort and endpoints

Li et al. measured phosphosite and parent-protein abundance after AMPKγ depletion. Pilot 4 began with 10,700 measurements and retained single, localized S/T sites (localization probability ≥0.75), complete canonical 15-residue windows and single-protein valid coordinates. The final eligible set contained 5,528 protein-sites. The analysis used the phosphosite log fold change, substituting the reported protein-adjusted change where the parent-protein p-value was ≤0.05. Decreases required phosphosite p <0.05 and effect below −log2(1.5). The corresponding upper threshold removed 62 increased sites. The 5,374 comparison sites have measured responses and unknown direct-substrate status. Among the 5,466 sites, 5,464 peptide windows were distinct.

Panel identifier (SHA-256 of the canonical sorted Protein, Position, peptide_15mer and decreased columns with LF endings): `906ddbd12ac470c24e8f648f9081967c27dc244b0e825c9f3c42be560bdae65a`. Each bootstrap replicate samples proteins with replacement and carries all their sites into each method's AUROC. Draw zero is the observed panel; draws 1–2,000 use seed 2026.

## Model and motif references

- KINBERT public checkpoint revision `d24e84a1e665c16d1ca649f1a9fa011d2933cde7`. The human reporter audit verifies the scoring arithmetic. Exact paper checkpoint identity is unresolved. [Paper](https://pubmed.ncbi.nlm.nih.gov/42990412/) · [Release](https://huggingface.co/vanvalenlab/kinbert_v2_long/tree/d24e84a1e665c16d1ca649f1a9fa011d2933cde7)
- Phosformer-ST author deployment revision `b0379f6496d5c09fe16adb0c27a3858d8b4edb97`. Both domain inputs were 254 residues. The human HSF1 S121 margin control was 1.608530. [Paper](https://doi.org/10.1093/bioinformatics/btae033) · [Release](https://huggingface.co/spaces/gravelcompbio/Phosformer-ST/tree/b0379f6496d5c09fe16adb0c27a3858d8b4edb97)
- The human AMPK motif uses the Johnson AMPKA1 scaled matrix at positions −5 through −1 and +1 through +4, with center weights 1.0 for S and 0.5548 for T. [Specificity atlas](https://doi.org/10.1038/s41586-022-05575-3)
- [Li et al., AMPKγ perturbation](https://doi.org/10.1038/s41467-023-36084-0) · [Sugiyama et al., human kinase screen](https://doi.org/10.1038/s41598-019-46385-4)

## Where each file came from

The Pilots 1–3 notebooks, HSF1 score export, exploratory WebP figures, PowerPoint, two historical human benchmark HTML reports, human-control CSV, and compressed reference draws are original saved files. The optional Pilot 4 human-control notebook wraps the archived Colab cell. The results-review notebook, SVG and this guide were created for this release.

The original reference archive contains 6,003 rows (three panels × 2,001 entries) with AUROCs for human-domain Phosformer-ST, the motif and Tg-domain KINBERT. The release recomputes the 2,000 paired differences for each of three method contrasts and verifies the human-control result against the original CSV.

The two CSVs ending in `_reported.csv` transcribe the final paired tables displayed in Colab at their posted precision. Their confidence intervals come from those completed runs. The full-precision final exports, the Tg-domain Phosformer bootstrap draw archive and the frozen site-level CSV were not supplied for packaging. The results review uses the posted final estimates and does not claim to regenerate those two intervals from the human-control archive. The SVG uses the reported same-domain estimates and bounds.

Public analytical coverage includes aggregate perturbation results, the anonymous Pilot 2 score snapshot and the human worked-example data. The original parasite per-site prediction export, candidate shortlists and upstream candidate-scoring notebook are outside this public supplement. Third-party source workbooks and model weights are available through their authors. The overarching biological questions of direct TgAMPKα substrates and upstream kinases remain open.

