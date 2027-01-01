# QUACK Representative Benchmarks

This document summarizes representative validation benchmarks for **`quack`** across four analytical modalities: **tandem mass spectrometry (`MS2`)**, **ion mobility collision cross section (`CCS`)**, **electrospray ionization efficiency (`IE`)**, and **blind gas-phase infrared ion spectroscopy (`IRIS` / `IRMPD`) fragment structure verification**.

> **Scope Note:** External spectral libraries (`NIST2020`, `MultiMS2`, `MSnLib`), benchmark datasets, and evaluation scripts are not bundled in this distribution repository. Results below summarize evaluations performed against public and reference datasets using the `quack` engine.

---

## Executive Overview

| Modality | Benchmark Dataset & Scope | Headline Accuracy | Throughput / Latency | Modeling Regime |
| :--- | :--- | :--- | :--- | :--- |
| **MS² Spectra** | `NIST2020` (`stride=10`, `98,310` held-out spectra, `0–200 eV`, all adducts) | `[M+H]+ 10–50 V`: `Cos = 0.623`, `WtCov = 87.0%`<br>`[M-H]- 10–50 V`: `Cos = 0.593`, `WtCov = 82.9%`<br>`ALL` (`cid-gnn`): `Cos = 0.492`, `WtCov = 79.4%` | `2,587 spec/s` GPU (`cid-gnn`, `38.0 s`)<br>`QDM1 P4` OOS `AUROC = 0.731` | Quantum-chemical reaction DAG + `FlowDAG` `QG3D v8.2` (`0` NIST spectra in train) |
| **CCS** | Enveda-180 `timsTOF Pro 2` ($N=500$, 8 adducts) & 7 IM-MS/MS studies ($n=358$ prec / $359$ frag) | Enveda: `MedRE = 1.62%`, `MAE = 3.53 Å²`, `r = 0.988`<br>IM-MS/MS Prec: `MedRE = 1.15%`, `MRE = 2.33%`<br>Blind Frag: `MedRE = 2.15%`, `±5% = 99.2%`, `r = 0.974` | `119.7 µs/ion` (CPU) | First-principles 3D PA (`Lebedev-26`) + Slater–Kirkwood + $\text{N}_2/\text{He}$ dipole/quadrupole |
| **ESI IE** | KruveLab (`Liigand 2020`) + `MS2Quant` 13-lab (`Sepman 2023`) + OOD (`12,495` total) | `Official SPLIT` RMSE: `0.898` built-in (`0.801` ens) vs. `0.950` RF / `1.010` FP<br>13-Lab LODO median $\rho = 0.530$ vs. `0.418` FP | `0.211–0.252 ms/call`<br>(`~230 µs/mol`, CPU) | Fast-physics 48-descriptor `OCT_26` SASA / dielectric $\Delta\mathrm{p}K_a$ + Ridge/GBDT |
| **IRIS MS²** | 89-ion gas-phase IR-verified benchmark (`quack v1.4.6`) | Pooled (`n=89`, cold): **`92.1%` Top-1** (`82/89`), **`100.0%` Top-5** (`auto == accurate`); `tb`: `79.8%` | `~0.47 s` median (`auto`) | Layer-A rearrangement DAG + `GFN2-xTB` / `CI-xTB` + Wilson mRRHO + Marcus ME |

---

## 1. Tandem Mass Spectrometry (`MS2` — `NIST2020`)

QUACK predicts tandem MS spectra across `CID`, `HCD`, `IT-CID`, `EAD`/`EXD`/`EID`, `EI`, `ECD`, `UVPD`, and multistage `MSn` by combining tight-binding or built-in `GFN2-xTB` electronic structure, microcanonical RRKM / Master Equation cascades, and method-specific reaction-DAG intensity models (`FlowDAG`).

![NIST2020 MS2 Benchmark Across Predictors](assets/benchmarks/ms2_nist2020_benchmark.png)

![NIST2020 Dual-Polarity Accuracy Across All Adducts and Collision Energies](assets/benchmarks/ms2_nist2020_dual_polarity_all.png)

### Evaluation Protocol & Key Results
- **Precursor-Excluded Scoring:** Peaks with $m/z \ge m/z_{\text{precursor}} - 1.5\text{ Da}$ are excluded prior to normalization; fragment peaks are matched within `0.05 Da` via bipartite matching across the full `0–200 eV` collision energy range and all adducts (`stride=10`, ~98.3k–99.0k held-out spectra across ~2,702–2,720 compounds).
- **`QUACK v1.4.6` (`QG3D v8.2` CID, `0% NIST2020`):** On standard `10–50 V` adducts (`0.05 Da` matching), default **`QUACK v1.4.6 (fast, cid-gnn)`** explains **`86.98%`** (`[M+H]+`, `Cos = 0.6227`) and **`82.89%`** (`[M-H]-`, `Cos = 0.5932`) of experimental fragment ion current. Across **ALL `98,310` `NIST2020` spectra** (all adducts and `0–200 eV`), `QUACK v1.4.6` achieves **`Cos = 0.4916`, `WtCov = 79.37%`** in **`38.00 s` GPU (`2,587 spec/s`)**, and holds at **`Cos = 0.4714`, `WtCov = 79.86%`** on strict zero-overlap OOS (`1,709` compounds, `58,522` spectra). Under strict 1-to-1 `max(5 mDa, 15 ppm)` scoring (`10–50 V` OOS), `cid-gnn` ranks **`#1` in both polarities** (`[M+H]+ F1 = 42.88%`, `[M-H]- F1 = 41.82%`).
- **Pure-Physics Zero-Prior Mode (`--intensity-prior none`, uncapped WR-RRKM + scattering-MD):** Replacing the legacy `s_eff ≤ 16.4` cap and `b_quad` transfer with uncapped 3-group Einstein WR-RRKM + `GFN2-xTB` N₂ scattering-MD (`⟨η_TV⟩ = 0.134`) reduces positive-mode mean peaks from `89.6` to **`36.5`**, raising strict 15-ppm **precision from `8.8%` to `12.67%`** and **F1 from `14.6%` to `18.04%`** (`ALL Cos = 0.2317`, `WtCov = 49.46%` at `0.05 Da`; `[M+H]+ 0.2859 / 58.42%`, `[M-H]- 0.2999 / 61.85%`).
- **Applicability Domain (`QDM1 P4`):** On strict-OOS `NIST2020` (`n = 1,696`), the calibrated 14-feature `QDM1 P4` risk score achieves **`AUROC50 = 0.7310`** (vs. legacy `0.5956`, Spearman $\rho = -0.5275$).
- **Corpus Hygiene & Caveats:** `FlowDAG` (`cid-gnn`, `QG3D v8.2` weights) is trained with **`0` `NIST2020` spectra**; however, public non-NIST training libraries (`MSnLib`, `MassBank`, `MassSpecGym`, `MultiMS2`, `Enveda180`) can share `InChIKey-14` connectivity blocks with `NIST2020`. On strict zero-overlap `NIST2020` OOS (`1,709` compounds, `58,522` spectra), `QG3D v8.2` holds **`Cos = 0.4714 / WtCov = 79.86%`** (`0.05 Da`) and ranks **`#1`** in strict 15-ppm `10–50 V` F1 in both polarities (`[M+H]+ 42.9%`, `[M-H]- 41.8%`).

| Configuration / Predictor | `[M+H]+ (10–50 V)` Cos / `WtCov` | `[M-H]- (10–50 V)` Cos / `WtCov` | `ALL (+)` / `ALL (-)` Cos | `ALL` Held-Out Cos / `WtCov` | Throughput |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`QUACK v1.4.6 (fast, cid-gnn)`** *(Default)* | `0.6227` / **`86.98%`** | `0.5932` / `82.89%` | **`0.4916`** *(OOS `0.4714`)* | **`0.4916`** / **`79.37%`** | **`2,587 spec/s`** GPU (`38.00 s`) |
| **`QUACK v1.4.6 (fast, none)`** *(0 ML params)* | `0.2859` / `58.42%` | `0.2999` / `61.85%` | `0.2317` *(OOS `0.2363`)* | `0.2317` / `49.46%` | CPU (`15 ppm Prec 12.7% / F1 18.0%`) |
| **`SPHERE-MS (0% NIST)`** | `0.6119` / `84.99%` | `0.6042` / `85.20%` | `0.3740` / `0.4225` | `0.3859` / `65.90%` | `349 spec/s` GPU |
| **`FraGNNet (DAG+GNN)`** | `0.6447` / `76.57%` | `0.6039` / `75.41%` | `0.3773` / `0.3968` | `0.3821` / `54.61%` | `3,846 spec/s` GPU |
| **`GLACIER (Graphormer)`** | `0.6453` / `86.83%` | `0.1977` / `61.73%` | `0.3998` / `0.1479` | `0.3384` / `63.46%` | `903 spec/s` GPU |
| **`ICEBERG (2-Stage GNN)`** | `0.5774` / `85.79%` | `0.2089` / `64.66%` | `0.3514` / `0.1462` | `0.3014` / `59.70%` | `120 spec/s` GPU |
| **`FlexMS (GFv2+MLP)`** | `0.5438` / `54.79%` | `0.4402` / `43.66%` | `0.3700` / `0.3078` | `0.3548` / `39.46%` | `15,778 spec/s` GPU |
| **`CFM-ID 4.0`** | `0.3354` / `69.26%` | `0.3472` / `66.54%` | `0.2710` / `0.2808` | `0.2734` / `61.15%` | `2.00 spec/s` CPU |
| **`QCxMS (10 ps BO-MD)`** | `0.2067` / `39.39%` | `0.1429` / `39.35%` | `0.1300` / `0.1037` | `0.1444` / `29.32%` | `1.29 spec/s` CPU |

### `v1.4.6` High-Resolution (`15 ppm`) & `MultiMS2` CID/EAD Summary

Strict high-resolution one-to-one matching (`max(0.005 Da, 15 ppm)` with adaptive TOF widening capped at `20 mDa`) on **`quack v1.4.6`** (`QG3D v8.2` CID / `QG3D v8.3` EAD):

| Benchmark Suite | Prior / Mode | `ALL` Score | Key Slice / 1-to-1 Metric | Elapsed / Backend |
| :--- | :--- | :---: | :--- | :--- |
| **`NIST2020 s=10`** (`98,310` specs, `15 ppm`) | `cid-gnn` (`FlowDAG v8.2`) | **`Cos 0.4923`** / `WtCov 73.66%` / `Ent 0.4997` | `[M+H]+` 10–50 `0.6203` · `[M-H]-` 10–50 `0.5915` · `[M+Na]+` `0.4840` · `1:1` `0.4999` (`54.95%` rec / `31.49%` prec) | `38.59 s` GPU (`2,548 spec/s`) |
| **`NIST2020 s=20`** (`49,185` specs, `15 ppm`) | `cid-gnn` (`FlowDAG v8.2`) | **`Cos 0.4952`** / `WtCov 74.01%` / `Ent 0.5017` | `[M+H]+` 10–50 `0.6166` · `[M-H]-` 10–50 `0.5961` · `[M+Na]+` `0.4988` | `19.14 s` GPU |
| **`NIST2020 s=20`** (`49,185` specs, `15 ppm`) | `none` *(0 ML params)* | **`Cos 0.2170`** / `WtCov 43.17%` | Neg `0.2475 / 49.06%` · `1:1` `30.99%` rec / **`12.69%` prec** / `43.11%` cov (`0.2182`) *(GPU parity: `0.2168 / 43.10%`)* | `0.70 s` CPU (`2.47 s` GPU, K14 `54.5 ms`) |
| **Full `MultiMS2` CID** (`35,673` specs, `15 ppm`) | `cid-gnn` (`FlowDAG v8.2`) | **`SqrtCos 0.6965`** / `Ent 0.6733` | `Top-5 0.6626` · `1:1` `0.6959` (`46.44%` rec / **`35.41%` prec** / `72.99%` cov) | GPU batch |
| **Full `MultiMS2` EAD clean** (`7,807` specs, `15 ppm`) | `ead-gnn` (`FlowDAG v8.3`) | **`SqrtCos 0.7019`** / `Ent 0.6919` | `Top-5 0.5840` · `1:1` `0.5855` (`43.42%` rec / **`15.39%` prec** / `58.46%` cov) | CPU decoder |

For deeper mechanistic analysis across MS² predictors, see [The Fragmentome](https://metabolomics.blog/2026/11/the-fragmentome/).

---

## 2. Ion Mobility Collision Cross Section (`CCS`)

`quack predict ccs` computes $\Omega_{\text{N}_2}$, $\Omega_{\text{He}}$, and $1/K_0$ from 3D conformer geometry (`Principal-Axis Lebedev-26` projection area), Slater–Kirkwood dispersion, ion–induced-dipole and $\text{N}_2$ quadrupole polarization shifts, and exact Mason–Schamp transport—maintaining exact $E(3)$ mirror-symmetry invariance across enantiomers.

![Enveda-180 TIMS CCS Validation](assets/benchmarks/ccs_enveda_tims.png)

![Precursor vs Post-Fragmentation CCS Evaluation](assets/benchmarks/ccs_precursors_vs_fragments.png)

### Summary Across Precursors, Non-Covalent Dimers & MS² Fragments

| Benchmark Corpus | `n` | `MAE` ($\text{\AA}^2$) | `MRE` / `MedRE` | Within `±3%` / `±5%` | Pearson $r$ | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Enveda-180 `timsTOF Pro 2`** (`8` adducts) | `500` | `3.53` | `1.85%` / **`1.62%`** | `81.2%` / **`98.6%`** | **`0.9882`** | `1/K0 MAE = 0.0181 V·s·cm⁻²`; **`119.7 µs/ion`** CPU |
| **7 IM-MS/MS Studies — Intact Precursors** (`N₂` & `He`) | `358` | `4.79` | `2.33%` / **`1.15%`** | `74.3%` / `85.2%` | `0.9459` | Covers `cIMS`, `TWIMS`, `DTIMS` (steroids, PCBs, peptides, sulfates) |
| **7 IM-MS/MS Studies — Blind Rank-1 MS² Fragments** | `358` | `3.72` | `2.24%` / **`2.15%`** | `76.5%` / **`99.2%`** | **`0.9741`** | `99.7%` (`358/359`) candidate recall; includes rearranged product ions |
| **Fragmentation Shift $\Delta\text{CCS}$ (`Frag − Prec`)** | `235` | `4.25` | — | — | `0.9254` | **`99.1%`** directional sign agreement |

- **Precursors vs. Post-Fragmentation Ions:** While empirical ML models achieve `1.18–1.87%` MedRE on closed-shell precursors, they do not generalize cleanly to rearranged MS² fragments or arbitrary protomers/adducts. `QUACK` matches classical `DFT+TM` accuracy (`2.16–3.20%`) in sub-milliseconds per ion and extends seamlessly to fragment structures (`quack depict ccs`).
- **Scope Caveat:** Across multi-candidate fragment ions, median isomer separation is ~`1.13%` (`2.25 Å²`), below the ~`2.49%` prediction error floor; CCS is therefore strongest for macroscopic topology, adduction, large protomer shifts ($\ge 3\%$), and soft re-ranking (`--exp-ccs`) rather than standalone covalent isomer confirmation.

---

## 3. Electrospray Ionization Efficiency (`IE`)

`quack predict ie` evaluates $\log_{10}(\mathrm{IE})$ and relative $\mathrm{IE}$ in `0.211–0.252 ms/call` (`~230 µs/mol` CPU, zero `GFN2-xTB` SCF overhead) from a `48`-element physical vector combining `OCT_26` 3D solvent-accessible surface area (`SASA`), amphiphilic dipole–surface separation, mobile-phase dielectric $\Delta\mathrm{p}K_a$ shifts, droplet cavitation work, `QEq` charge delocalization, and alkali/ammonium ion competition.

![Fast-Physics ESI Ionization Efficiency Benchmark](assets/benchmarks/ie_benchmark.png)

### Cross-Validation, Cross-Lab LODO & Solvent-Shift Summary (`12,495` Measurements)

| Benchmark Regime | `quack predict ie` Built-In | `quack IE` Ensemble | Literature Baseline (`RDKit + Morgan FP` / `Liigand RF`) |
| :--- | :---: | :---: | :---: |
| **`Official SPLIT` Strictly Unseen (`ESI+`, $n=39$)** | **`0.898` RMSE** | **`0.801` RMSE** | `0.950` (`Liigand 2020 RF`) / `1.010` (`RDKit+FP`) |
| **`Liigand ESI+` 5-fold `InChIKey-14` CV** | `0.818` ($R^2=0.620$) | **`0.782` ($R^2=0.653$)** | `0.900` ($R^2=0.540$) |
| **`Liigand ESI+` 5-fold Bemis–Murcko Scaffold CV** | **`0.834` ($R^2=0.605$)** | `0.837` ($R^2=0.602$) | `0.995` ($R^2=0.439$) |
| **`MS2Quant ESI+` 5-fold `InChIKey-14` CV** | `0.788` | **`0.752` ($R^2=0.566$)** | `0.813` ($R^2=0.492$) |
| **`MS2Quant ESI+` 5-fold Scaffold CV** | **`0.775` ($R^2=0.538$)** | `0.796` | `0.868` ($R^2=0.421$) |
| **`MS2Quant` 13-Lab Leave-One-Dataset-Out (LODO)** | **`0.530` median $\rho$** | **`0.528` median $\rho$** (`0.934` RMSE) | `0.418` median $\rho$ (`0.974` RMSE) |
| **`Liigand ESI−` 5-fold `InChIKey-14` CV** | **`0.803` (`2.68×` medFold)** | `—` | `0.793` (`3.17×` medFold) |
| **Leave-One-Modifier-Out (`MeOH -> MeCN`)** | **`0.960`** (`ESI+`) / **`1.025`** (`ESI−`) | `—` | `1.052` (`ESI+`) / `1.214` (`ESI−`) |

- **Solvent & Ionization Regimes:** Across matched-analyte mobile-phase shifts ($\Delta\log\mathrm{IE}$), `quack` achieves `74.1%–79.5%` sign agreement in `ESI+` and `72.7%–78.7%` in `ESI−`, and lowers error over `RDKit+Morgan FP` on permanent cations (`0.576` vs. `0.845`), strong bases (`0.721` vs. `0.837`), very weak/neutral species (`0.983` vs. `1.162`), and strong acids (`0.613` vs. `0.685`).
- **Scope Caveat:** `RDKit+Morgan FP` remains slightly lower on intermediate weak acids ($5 < a\mathrm{p}K_a \le 10$: `0.945` vs. `1.071`), and cross-laboratory scale differences dominate absolute `IE` uncertainty (`90%` calibrated fold factor $\sim 20\times$ without external matrix-matched standards).

---

## 4. Blind Gas-Phase IR Spectroscopy (`IRIS` / `IRMPD`) MS² Structure Verification

Experimental gas-phase infrared ion spectroscopy (`IRIS` / `IRMPD` / cryo-IR) provides definitive covalent connectivity ground truth for rearranged MS² product ions (oxazolines vs. diketopiperazines, 1,3-dioxolan-2-ylium rings, Curtius/Wolff `-N2` migrations, ETD $z_n^{\bullet+}$ radical ions, anionic 5-oxazolones, and sulfate migrations). All cohorts below were evaluated strictly **cold** (`QUACK_XTB_CACHE=off`) across `149` independent product ions (`van Tetering et al. 2024` excluded as in-sample).

![Blind Gas-Phase IRIS MS2 Verification Benchmark](assets/benchmarks/iris_benchmark.png)

### `v1.4.6` 89-Ion Cold IRIS Verification Summary (`auto == accurate` 89/89)

| Arm (`quack v1.4.6`, cold) | All (`n = 89`) Top-1 / Top-5 | `dev` (`n = 33`) Top-1 | `vanTetering2024` (`n = 17`) Top-1 | `H2–H16` (`n = 39`) Top-1 / Top-5 | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`--isomer-tier auto`** | **`92.1%` (`82/89`) / `100.0%`** | **`97.0%`** (`32/33`) | `76.5%` (`13/17`) | **`94.9%` (`37/39`) / `100.0%`** | Exact parity with `accurate` (`0` disagreements) |
| **`--isomer-tier accurate`** | **`92.1%` (`82/89`) / `100.0%`** | **`97.0%`** (`32/33`) | `76.5%` (`13/17`) | **`94.9%` (`37/39`) / `100.0%`** | Stage-2 `CI-xTB` regression resolved |
| **`--isomer-tier tb`** | `79.8%` (`71/89`) / **`100.0%`** | `87.9%` (`29/33`) | `82.4%` (`14/17`) | `71.8%` (`28/39`) / **`100.0%`** | Exact McNemar `p = 0.0074` vs. `auto` |
| **`--isomer-tier auto --protomers 1`** | `88.8%` (`79/89`) / **`100.0%`** | — | — | `87.2%` (`34/39`) / **`100.0%`** | Single-protomer ablation |

> **Provenance note:** `H2–H16` (`n = 39`) served as a strictly untouched blind benchmark at `v1.4.0` (`61.5%` Top-1 `auto`, `69.2%` with `MACE-OMol25` Tier-3) and subsequently informed general mechanistic operator refinements in `v1.4.6` (zero per-compound hardcoding or MS²/ML weights).

### Historical `v1.3.x` Cross-Wave Verification Summary (`n = 149` Independent MS² Ions)

| Cohort | Studies / Scope | `n` | `--isomer-tier auto` Top-1 / Top-5 | `--isomer-tier tb` Top-1 / Top-5 | Median Cold Latency (`tb` / `auto`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Wave 1** | 6 FELIX / FHI studies | `33` | **`81.8%`** (`27/33`) / **`90.9%`** (`30/33`) | `78.8%` (`26/33`) / `90.9%` (`30/33`) | `324 ms` / `1,287 ms` |
| **Held-out** | 5 independent studies | `26` | `53.8%` (`14/26`) / `73.1%` (`19/26`) | **`57.7%`** (`15/26`) / `73.1%` (`19/26`) | `208 ms` / `687 ms` |
| **Wave 2** | 14 OA Europe PMC studies | `44` | **`68.2%`** (`30/44`) / `86.4%` (`38/44`) | `65.9%` (`29/44`) / **`93.2%`** (`41/44`) | `388 ms` / `791 ms` |
| **Wave 3** | 6 chemical mechanism tracks | `46` | **`71.7%`** (`33/46`) / **`89.1%`** (`41/46`) | `69.6%` (`32/46`) / `89.1%` (`41/46`) | `210 ms` / `260 ms` |
| **Pooled** | **All 4 independent cohorts** | **`149`** | **`69.8%` (`104/149`) / `85.9%` (`128/149`)** | **`68.5%` (`102/149`) / `87.9%` (`131/149`)** | **`~210–388 ms`** / **`~260–1,287 ms`** |

- **Mechanistic Coverage & Remaining Gaps:** General organic rearrangement operators recover `6/6` (`100%`) ETD peptide radical ions, `8/8` (`100%` Top-5) glycosyl neighboring-group participation ions, `11/15` Top-1 (`13/15` Top-5) EI skeletal-contraction radical cations, and `4/5` deprotonated flavonoid/amino-acid anions in Wave 3. Remaining misses primarily stem from finite-temperature $T\Delta S$ entropy favoring ring-opened intermediates over rigid bicyclic ions and multi-bond heteroaromatic ring-walk extrusions.

---

## 5. Fragmentation Maps & Interactive Blog Demos

See [`README.md`](README.md#fragmentation-maps--interactive-visualizations) for static map previews and exact `quack depict` CLI commands, or explore the live interactive HTML5 trees, PES energy landscapes, protomer/isomer explorers, CCS × MS² maps, and 4K dissociation movies on the Zamboni Lab blog:

- **[Visualizing MS/MS fragmentation](https://metabolomics.blog/2026/12/visualizing-ms2/)** — interactive 2D trees, PES energy landscapes, spectrum-first views, protomer explorers, CCS × MS² heatmaps, and 4K MP4 cinema.
- **[The Fragmentome](https://metabolomics.blog/2026/11/the-fragmentome/)** — comprehensive NIST2020 & MultiMS2 MS/MS benchmark analysis.
- **[First-principles calculation of multimodal spectroscopy data in milliseconds](https://metabolomics.blog/2026/10/quack-spectroscopy/)** — overview of the QUACK first-principles computational spectroscopy engine.
