# QUACK Representative Benchmarks

This document summarizes representative validation benchmarks for **`quack`** across four analytical modalities: **tandem mass spectrometry (`MS2`)**, **ion mobility collision cross section (`CCS`)**, **electrospray ionization efficiency (`IE`)**, and **blind gas-phase infrared ion spectroscopy (`IRIS` / `IRMPD`) fragment structure verification**.

> **Scope Note:** External spectral libraries (`NIST2020`, `MultiMS2`, `MSnLib`), benchmark datasets, and evaluation scripts are not bundled in this distribution repository. Results below summarize evaluations performed against public and reference datasets using the `quack` engine.

---

## Executive Overview

| Modality | Benchmark Dataset & Scope | Headline Accuracy | Throughput / Latency | Modeling Regime |
| :--- | :--- | :--- | :--- | :--- |
| **MS² Spectra** | `NIST2020` (`stride=10`, ~99k held-out spectra, `0–200 eV`, all adducts) | `[M+H]+ 10–50 V`: `Cos = 0.622`, `WtCov = 87.1%`<br>`[M-H]- 10–50 V`: `Cos = 0.595`, `WtCov = 83.3%`<br>`ALL` (`+` / `-`): `Cos = 0.493` / `0.536`, `WtCov = 80.2%` | `866–1,758 spec/s` (GPU, `gnn3d`)<br>`1,041 spec/s` (CPU SIMD)<br>`70,177 spec/s` (GPU, `no prior`) | Quantum-chemical reaction DAG + `QuackFlowDAG-3D` (`0` NIST spectra in train) |
| **CCS** | Enveda-180 `timsTOF Pro 2` ($N=500$, 8 adducts) & 7 IM-MS/MS studies ($n=358$ prec / $359$ frag) | Enveda: `MedRE = 1.62%`, `MAE = 3.53 Å²`, `r = 0.988`<br>IM-MS/MS Prec: `MedRE = 1.39%`, `MRE = 2.47%`<br>Blind Frag: `MedRE = 2.33%`, `MRE = 2.49%` | `119.7 µs/ion` (CPU) | First-principles 3D PA (`Lebedev-26`) + Slater–Kirkwood + $\text{N}_2/\text{He}$ dipole/quadrupole |
| **ESI IE** | KruveLab (`Liigand 2020`) + `MS2Quant` 13-lab (`Sepman 2023`) + OOD (`12,495` total) | `Official SPLIT` RMSE: `0.898` built-in (`0.801` ens) vs. `0.950` RF / `1.010` FP<br>13-Lab LODO median $\rho = 0.530$ vs. `0.418` FP | `0.211–0.252 ms/call`<br>(`~230 µs/mol`, CPU) | Fast-physics 48-descriptor `OCT_26` SASA / dielectric $\Delta\mathrm{p}K_a$ + Ridge/GBDT |
| **IRIS MS²** | 149 blind MS² ions across 4 independent cold cohorts (`FELIX`, `FHI`, `Europe PMC`) | Pooled (`n=149`, cold): **`69.8%` Top-1** (`104/149`), **`85.9%` Top-5** (`128/149`, `auto`) / **`87.9%` Top-5** (`tb`) | `208–388 ms` median (`tb`)<br>`260–1,287 ms` median (`auto`) | Layer-A rearrangement DAG + tight-binding / `GFN2-xTB` isomer ranking |

---

## 1. Tandem Mass Spectrometry (`MS2` — `NIST2020`)

QUACK predicts tandem MS spectra across `CID`, `HCD`, `IT-CID`, `EAD`/`EXD`/`EID`, `EI`, `ECD`, `UVPD`, and multistage `MSn` by combining tight-binding or built-in `GFN2-xTB` electronic structure, microcanonical RRKM / Master Equation cascades, and method-specific reaction-DAG intensity models (`QuackFlowDAG-3D`).

![NIST2020 MS2 Benchmark Across Predictors](assets/benchmarks/ms2_nist2020_benchmark.png)

![NIST2020 Dual-Polarity Accuracy Across All Adducts and Collision Energies](assets/benchmarks/ms2_nist2020_dual_polarity_all.png)

### Evaluation Protocol & Key Results
- **Precursor-Excluded Scoring:** Peaks with $m/z \ge m/z_{\text{precursor}} - 1.5\text{ Da}$ are excluded prior to normalization; fragment peaks are matched within `0.05 Da` via bipartite matching across the full `0–200 eV` collision energy range and all adducts (`stride=10`, ~98.3k–99.0k held-out spectra across ~2,702–2,720 compounds).
- **Balanced Polarity & Coverage (`[M+H]+` / `[M-H]-` & `ALL` Spectra):** On standard `10–50 V` adducts, default `QUACK (turbo, gnn3d)` explains **`87.14%`** (`[M+H]+`, `Cos = 0.6223`) and **`83.32%`** (`[M-H]-`, `Cos = 0.5953`) of experimental fragment ion current. Across **ALL `NIST2020` spectra** (all `6,239` adducts and `0–200 eV`), `QUACK` maintains balanced performance across **Positive (`n = 74,822`: `Cos = 0.4933`, `WtCov = 80.95%`)** and **Negative (`n = 24,107`: `Cos = 0.5355`, `WtCov = 77.87%`)** modes (`#1` overall across both polarities), whereas positive-trained neural models drop sharply in negative mode (`GLACIER`: `0.3998 -> 0.1479`; `ICEBERG`: `0.3514 -> 0.1462`), and `FlexMS` trades ion-current coverage (`32.6%–41.7%` `WtCov`) for ultra-sparse `3`-peak spectra.
- **Pure-Physics Zero-Prior Mode (`--intensity-prior none`):** With zero learned neural/lookup parameters, `QUACK` recovers **`71.16%`** (`[M+H]+`) and **`68.77%`** (`[M-H]-`) `WtCov` (`64.33% / 66.38%` across all adducts) at up to **`70,177 spec/s`** on GPU (`133k–177k spec/s` with pure `cascade`).
- **Corpus Hygiene & Caveats:** `QuackFlowDAG-3D` (`cid-gnn`) is trained with **`0` `NIST2020` spectra**; however, public non-NIST training libraries (`MSnLib`, `MassBank`, `MassSpecGym`, `MultiMS2`, `Enveda180`) can share `InChIKey-14` connectivity blocks with `NIST2020`. On strict unseen-`InChIKey-14` validation splits (`N = 72,549`), `QuackFlowDAG-3D` achieves `Cos = 0.7193`, `SqrtCos = 0.7124`, and `WtCov = 91.19%`.

| Configuration / Predictor | `[M+H]+ (10–50 V)` Cos / `WtCov` | `[M-H]- (10–50 V)` Cos / `WtCov` | `ALL (+)` / `ALL (-)` Cos | `ALL` Held-Out Cos / `WtCov` | Throughput |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`QUACK (turbo, gnn3d)`** *(Default)* | `0.6223` / `87.14%` | `0.5953` / `83.32%` | **`0.4933` / `0.5355`** | **`0.5037`** / **`80.20%`** | `866–1,758 spec/s` GPU (`1,041` CPU) |
| **`QUACK (turbo, no prior)`** *(0 ML params)* | `0.2820` / `71.16%` | `0.2860` / `68.77%` | `0.2502` / `0.2814` | `0.2578` / `64.83%` | **`70,177 spec/s`** GPU |
| **`SPHERE-MS (0% NIST)`** | `0.6119` / `84.99%` | `0.6042` / `85.20%` | `0.3740` / `0.4225` | `0.3859` / `65.90%` | `349 spec/s` GPU |
| **`FraGNNet (DAG+GNN)`** | `0.6447` / `76.57%` | `0.6039` / `75.41%` | `0.3773` / `0.3968` | `0.3821` / `54.61%` | `3,846 spec/s` GPU |
| **`GLACIER (Graphormer)`** | `0.6453` / `86.83%` | `0.1977` / `61.73%` | `0.3998` / `0.1479` | `0.3384` / `63.46%` | `903 spec/s` GPU |
| **`ICEBERG (2-Stage GNN)`** | `0.5774` / `85.79%` | `0.2089` / `64.66%` | `0.3514` / `0.1462` | `0.3014` / `59.70%` | `120 spec/s` GPU |
| **`FlexMS (GFv2+MLP)`** | `0.5438` / `54.79%` | `0.4402` / `43.66%` | `0.3700` / `0.3078` | `0.3548` / `39.46%` | `15,778 spec/s` GPU |
| **`CFM-ID 4.0`** | `0.3354` / `69.26%` | `0.3472` / `66.54%` | `0.2710` / `0.2808` | `0.2734` / `61.15%` | `2.00 spec/s` CPU |
| **`QCxMS (10 ps BO-MD)`** | `0.2067` / `39.39%` | `0.1429` / `39.35%` | `0.1300` / `0.1037` | `0.1444` / `29.32%` | `1.29 spec/s` CPU |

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
| **7 IM-MS/MS Studies — Intact Precursors** (`N₂` & `He`) | `358` | `5.12` | `2.47%` / **`1.39%`** | `74.6%` / `84.4%` | `0.9514` | Covers `cIMS`, `TWIMS`, `DTIMS` (steroids, PCBs, peptides, sulfates) |
| **7 IM-MS/MS Studies — Blind Rank-1 MS² Fragments** | `359` | `4.13` | `2.49%` / **`2.33%`** | — / **`96.1%`** | **`0.9696`** | `100.0%` (`359/359`) candidate recall; includes rearranged product ions |
| **Fragmentation Shift $\Delta\text{CCS}$ (`Frag − Prec`)** | `236` | `4.52` | — | — | `0.912` | **`99.2%`** directional sign agreement |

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

### Cold Cross-Wave Verification Summary (`n = 149` Independent MS² Ions)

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
