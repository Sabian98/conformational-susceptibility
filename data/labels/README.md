# BENDER-MT labels

`bender_mt_labels.csv` holds the per-chain results of the BENDER-MT simulations, one row per force field and chain, 21,671 rows in all
(10,282 chains in CALVADOS-2, 10,282 in Mpipi-Recharged and 1,107 in Mpipi-GG). It is the table from which ResponseNet was trained
([Sabian98/responsenet](https://github.com/Sabian98/responsenet)) and from which the proteome-wide results of the paper are summarized.
The simulated trajectories are not part of this release.

## Columns

| Column | Meaning |
|---|---|
| `ff` | Force field, `C` for CALVADOS-2, `R` for Mpipi-Recharged and `G` for Mpipi-GG |
| `id` | UniProt accession of the protein, as in the BENDER set |
| `group` | Representative of the cluster of 30 percent sequence identity (MMseqs2) used for the homology splits of ResponseNet |
| `group_bio` | The cluster identifier of the BENDER-BIO table that `group` replaced |
| `kingdom` | Taxon of the source organism |
| `sequence` | The simulated sequence, standard amino acids only |
| `lnRg_<T>` | Natural logarithm of the mean radius of gyration in nm at T = 278, 288, 300, 310 and 320 K, empty where the temperature was not simulated |
| `chi_<T>` | Susceptibility of the plain force field from the fluctuation-response relation, 100 chi / mean Rg, in percent per K |
| `chise_<T>` | Standard error of `chi_<T>`, same units |
| `hyd`, `tea` | Covariance terms of the charged-group hydration forcing and of the TEA forcing at 300 K, in percent per K per unit strength |
| `total` | The calibrated response at 300 K in percent per K, `chi_300 + gamma_tea * tea + gamma_h * hyd` |

## Strengths of the hydration terms

| Force field | gamma_tea | gamma_h | Basis |
|---|---|---|---|
| CALVADOS-2 (`C`) | 2.0 | 2.893 | gamma_h calibrated on four smFRET constructs of Wuttke et al. (2014), gamma_tea at its prior |
| Mpipi-Recharged (`R`) | 0.4 | 0.927 | the same procedure |
| Mpipi-GG (`G`) | 0.369 | 0.734 | from the relative size of the two terms in the other two models, not calibrated on temperature series, so the least well founded of the three |

Both forcings act on the contact number of each residue and saturate at two contacts. The TEA term is that of Chen and Zeng
(JACS Au 2026, 6, 4478). The charged-group term (D, E, K and R) is added by this work.

## Coverage

CALVADOS-2 chains have all five temperatures. Mpipi-Recharged chains have 300 K only. Mpipi-GG chains have the five temperatures, with the
278 K values missing for 150 of the 1,107. All simulations used 150 mM ionic strength and pH 7.5.

## Check and cite

```bash
cd data/labels && shasum -a 256 -c SHA256SUMS
```

Cite the paper "The Rules of Conformational Susceptibility of Intrinsically Disordered Proteins across the Tree of Life" (manuscript in
preparation) and this repository.
