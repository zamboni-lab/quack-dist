<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zamboni-lab/quack-dist/main/docs/assets/quack-lockup-dark-transparent.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zamboni-lab/quack-dist/main/docs/assets/quack-lockup-light-transparent.svg">
    <img alt="QUACK" src="https://raw.githubusercontent.com/zamboni-lab/quack-dist/main/docs/assets/quack-lockup-light-transparent.svg" height="96">
  </picture>
</p>

# QUACK - QUAntum Chemical Kit, or Kalopsia

**`quack`** is a standalone, self-contained executable suite for first-principles Quantum-Chemical Mass Spectrometry (`CID`, `HCD`, `IT-CID`, `EAD`/`EXD`/`EID`, `EI`, `ECD`, `UVPD`, multistage `MSn`), Ion Mobility Collision Cross Section (`CCS`), Liquid Chromatography Retention Time (`RT`), Electrospray Ionization Efficiency (`IE`), Quantum Properties (`QM`), Zero-ML `GS-FingerID`, and interactive visualization of fragmentation mechanisms.

**Copyright & License**: Copyright (c) 2026 ETH Zurich (Zamboni Lab) — released under the **QUACK Noncommercial License 1.0** (noncommercial academic/personal research only; no for-profit, commercial, fee-for-service, or clinical/diagnostic use; no redistribution, reverse engineering, or license circumvention; commercial licenses via Zamboni Lab / ETH transfer at ETH Zurich). See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).

---

## Binaries

| File | Platform | Architecture | Version | Description |
| :--- | :--- | :--- | :--- | :--- |
| `quack.exe` | Windows | x86-64 | `v1.4.9` | Single self-contained executable |
| `quack` | Linux / WSL2 | x86-64 | `v1.4.9` | Single self-contained executable |
| `quack-macos-arm` | macOS | arm64 | `v1.2.48` | Single self-contained executable *(built separately on macOS)* |

Pre-packaged `.zip` / `.tar.gz` bundles (with `LICENSE`, `THIRD_PARTY_NOTICES.txt`, `README.md`, `BENCHMARKS.md`, and `examples/`) and `SHA256SUMS.txt` are available on the **[QUACK v1.4.9 Release](https://github.com/zamboni-lab/quack-dist/releases/tag/v1.4.9)**.

No external Python installation, RDKit runtime, CUDA toolkit, or external model weights are required. The Windows and Linux binaries bundle dynamic NVIDIA CUDA (`nvcuda.dll` / `libcuda.so.1`), and all platforms (Windows, Linux, and macOS Apple Silicon) bundle portable WebGPU (`Vulkan` / `DirectX 12` / `Metal`) GPU acceleration alongside multi-core CPU (`rayon` + SIMD) execution.

---

## What's New in v1.4.9

- **`explain` / `predict` / `depict` CLI triad:** `quack explain` is now the primary command for explaining observed MS/MS fragment peaks (with `annotate` kept as a visible alias), alongside `--accurate` shorthand for Stage-2 `CI-xTB` isomer re-ranking, strict conflict validation, and public-tier license gating.
- **Documentation audit & clearer terminology:** Standardized on **Explain MS/MS** and **Predict MS/MS** workflow names across `README.md` and `docs/`, aligned CLI/API references, removed retired symbol references, and refreshed `MANUAL.pdf`.
- **QC-physics depictions, movies & unified `depict studio`:** Upgraded all depictions and 3D cinema with live `P(E*)`, Einstein `T_vib`, transition-state waypoints, `IT-CID` resonant RF/He cues, anion `UVPD` `VDE`/EPD (removing bogus `e⁻` beams on closed-shell CID), chiral wedges/dashes and amber OOD halos, Instrument & Solvent Teleportation (`Q-TOF ↔ HCD ↔ IT-CID`, `Gas ↔ MeCN ↔ Water`), drag-and-drop experimental peak overlay, 2D curved-arrow electron pushing, real `CI-xTB` `.xyz` trajectory export (`--xyz`), and the 6-tab offline HTML5 `quack depict studio` workbench.
- **Includes all `v1.4.6` physics & model upgrades:** stereo-preserving 3D fragment graphs, adaptive Stage-2 `CI-xTB`, general active-zone spectator pruning, `mRRHO` to 72 atoms, uncapped 3-group Einstein WR-RRKM, 21 verified `ORCA 7.0.0` TS saddles (`MAE = 0.112 eV`, `r = 0.9913`), `QG3D v8.2` CID & `QG3D v8.3` EAD (`0% NIST2020`), calibrated `QDM1 P4` `--domain-check`, and `--explain-physics`.

---

## Licensing & Execution Modes

> **Note:** **QUACK is under active development.** While public access is intentionally scoped for fair-use evaluation, **additional functionalities** (including additional computational modalities, batch workflows, closed-world isomer lookup, higher quotas, and zero artificial delay) **can be unlocked for collaborations** with Zamboni Lab (ETH Zurich).

A valid **`.lic` certificate file** is **required** to execute `quack`. Each run verifies your `.lic` certificate online against the Zamboni Lab licensing server, which uses it to monitor usage and enforce per-license quotas and rate limits (failing closed with exit code `77` if the server is unreachable or your quota is exhausted). Run `quack status` at any time to inspect your active `.lic` file, tier, expiry, and remaining quota.

- **Automatic `public-anon` License (`public.lic`, no token needed)**:
  - Default fair-use limits monitored under `public-anon`: **30 queries/day** and **2 queries/minute**.
  - Allows **`annotate`** for **1 compound at a time** (`-c <SMILES>` or single-record `.mol`/`.sdf`/`.xyz`), default **`cid`** method, **`full`** preset, **`3d`** geometry, single adduct, up to 4 energies, and table/CSV/TSV/JSON output.
  - Allows restricted **`depict movie`** (`CID` and `EAD 12/24 eV` only, 4K UHD `3840x2160` MP4 + HTML together).
- **Collaboration / Dedicated License (`quack.lic` via `quack activate`)**:
  - Issued for **research collaborations** and licensed partners.
  - Run `quack deactivate` (alias `reset`) to remove a local `quack.lic` and revert to automatic `public-anon` mode.

---

## Quick Start

### 1. Public `annotate` & `depict movie` (Auto-Enrolls `public-anon`)

```powershell
# Automatically generates public-anon (public.lic) on first run; single-compound CID `full` annotate (60-second delay)
.\quack.exe annotate -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -f examples\caffeine_cid_peaks.txt

# Public 3D Cinema: CID + EAD 12/24 eV only -> 4K MP4 + HTML (30-min wait before release)
.\quack.exe depict movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine -o caffeine_free

# Linux / WSL2
chmod +x ./quack
./quack annotate -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m "138.0662,110.0713,83.0604"

# macOS (Apple Silicon)
chmod +x ./quack-macos-arm
./quack-macos-arm annotate -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m "138.0662,110.0713,83.0604"
```

### 2. Activate, Check Status, or Deactivate a License

```powershell
.\quack.exe activate <host:port>/<64-hex-secret>
.\quack.exe status
.\quack.exe deactivate   # alias: reset
```

### 3. Licensed Modality Examples

```powershell
# MS/MS spectrum prediction (EAD, CID, HCD, UVPD, EI, ECD, or MSn pipeline -> text, json, msp, msp.zip, lib3, mgf)
.\quack.exe predict ms -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead -e 12,16,20 --format json -o caffeine_ead.json
.\quack.exe predict ms -i examples\compounds.smi -m cid -e 15,30,45 -o library.lib3
.\quack.exe predict ms -c "CCO" --msn "CID 25 -> EAD 18"

# Ion Mobility CCS, LC Retention Time (with reusable calibration model), UVPD Activation, ESI IE, QM Properties, FingerID, Single-Pass All, SELFIES
.\quack.exe predict ccs -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --protomer auto
.\quack.exe calibrate rt -i standards.tsv --column rplc -o rplc_model.json
.\quack.exe predict rt -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --column rplc
.\quack.exe predict rt -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --model rplc_model.json
.\quack.exe predict uv -c "COc1cc2ccc(=O)oc2cc1O" -w 266
.\quack.exe predict ie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --modifier mecn --organic-pct 80 --ph 2.7 --format json
.\quack.exe predict qm -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C"
.\quack.exe predict fp --peaks "138.066:1000,110.071:320,83.060:110" --precursor-mz 195.0877 --formula C8H10N4O2
.\quack.exe predict all -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m cid --column rplc --modifier mecn --format json -o caffeine_all.json

# Fragmentation Trees, PES Energy Landscapes, CCS x MS2 Maps, and Interactive Offline HTML5 / 4K MP4 3D Cinema (zero delay)
.\quack.exe depict tree -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --method ead --format svg -o caffeine_tree.svg
.\quack.exe depict tree -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --method ead --color-by mz -o caffeine_tree.png
.\quack.exe depict energy -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --unit kJ/mol -o caffeine_energy.html
.\quack.exe depict energy -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --format svg -o caffeine_pes.svg
.\quack.exe depict ccs -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --resolution 200 --color-by ccs -o caffeine_ccs_ms2.html
.\quack.exe depict movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine --html -o caffeine_movie.html
.\quack.exe depict movie -c "CCO" --name Ethanol -m CID:25 --accurate --html --xyz ethanol_ci_xtb.xyz -o ethanol_movie.html
.\quack.exe depict studio -c "NC(=O)NCCC[C@H](N)C(=O)O" --name Citrulline -m CID -e 25 --protomers auto -o citrulline_studio.html
.\quack.exe depict movie -c "CC(=O)Oc1ccccc1C(=O)O" -m EAD:24 -m UVPD:213 --mp4 --resolution 4k -o aspirin_4k.mp4
.\quack.exe depict movie -c "CC(=O)Oc1ccccc1C(=O)O" -m CID:30 -m UVPD:213 --both --compare --resolution 1080p -o aspirin_duel

# Diagnostic & Comparative Interactive Depictions (missing peaks, ER-MS, charge/radical movie, isomers, flux Sankey, MSn designer)
.\quack.exe depict missing-peaks -c "O=C(c1ccccc1)c1ccccc1" -m HCD -e 58 --gases N2,H2O --peaks "77.0381:97.9,95.0486:49.1,105.0333:1.3,105.0443:100" -o benzophenone_missing.html
.\quack.exe depict erms -c "CC(=O)Oc1ccccc1C(=O)O" -m cid -e 5,10,15,20,30,40,50,65 --name Aspirin -o aspirin_erms.html
.\quack.exe depict charge-movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead -e 20 --name Caffeine -o caffeine_charge_movie.html
.\quack.exe depict isomers --smiles-a "Cc1ccccc1O" --smiles-b "Cc1ccc(O)cc1" --name-a "o-Cresol" --name-b "p-Cresol" -m cid,ead -o cresol_isomers.html
.\quack.exe depict sankey -c "CCC(=O)N(C1CCN(CC1)CCC2=CC=CC=C2)C3=CC=CC=C3" -m cid -e 10,20,30,40,55 --name Fentanyl -o fentanyl_sankey.html
.\quack.exe depict msn-designer -c "Cc1ccccc1O,Cc1ccc(O)cc1" --candidate-name "o-Cresol,p-Cresol" --ms2-method cid --ms3-methods cid,ead,uvpd -o cresol_msn.html

```

---

## Commands Summary

- `annotate`: Annotate observed MS/MS fragment `m/z` values (`text`, `json`, `csv`, `tsv`, `smiles`, `svg`, `html`, `dot`, `mermaid`, `msp`, `msp.zip`, `lib3`) using first-principles reaction chemistry and rearrangement pathways (proton/hydride/H-atom transfers, daughter equilibration, metalated lipid channels, EAD radical walks, and glycan migration — also active in `depict` and `--msn`). Defaults to a `[15, 30, 50] V` CID grid, enables `--protomers auto` and `--split-isomers` automatically in licensed mode (`--no-split-isomers` to disable), and supports `--isomer-tier` (`tb`, `auto`, `accurate`), `--exp-ccs`, and `--ccs-gas` (`n2`, `he`).
- `predict`: First-principles property and spectrum predictions:
  - `predict ms` (aliases `ms2`, `spectrum`): Simulate spectra and build `.lib3` / `.msp.zip` / `.msp` / `.mgf` / `.json` spectral libraries across `cid`, `hcd`, `it-cid`, `ead`/`exd`/`eid`, `ei`, `ecd`, `uvpd`, and `--msn` (uses the built-in default intensity prior, or `--intensity-prior none` for prior-free physics; opt-in `--extended-chemistry` enables additional rearrangement channels for prior-free predictions).
  - `predict ccs`: Predict ion-mobility $\Omega_{\text{N}_2}$, $\Omega_{\text{He}}$, and $1/K_0$ (`text`, `json`).
  - `predict rt`: Predict LC retention times and 90%/95% windows (`rplc`, `hilic`, `mmc`, or `--model` JSON).
  - `predict qm`: Compute precursor quantum-chemical properties (HOMO/LUMO, `QEq` charges, BDEs, proton affinities, valence MOs).
  - `predict uv`: Predict Boltzmann-weighted chromophore UVPD absorption and surgical bond activation.
  - `predict ie`: Predict electrospray ionization efficiency ($\log_{10}\text{IE}$ and relative $\text{IE}$) from 3D physics and mobile-phase conditions (`--polarity`, `--modifier`, `--organic-pct`, `--ph`, `--nh4`).
  - `predict fp`: Zero-ML Group-SELFIES substructure fingerprint inference from MS/MS peaks.
  - `predict all`: Single-pass prediction of MS/MS, CCS, RT, IE, and precursor QM sharing 3D molecular geometry (`--method`, `--column`, `--solvent`, `--modifier`, `--format`).
- `calibrate` (alias `tune`): Fit and export calibration models from experimental standards (e.g., `calibrate rt` for reusable LC retention-time models).
- `depict`: Render publication-grade visualizations and interactive viewers:
  - `depict tree`: Fragmentation trees (`svg`, `html`, `png`, `jpg`, `dot`, `mermaid`, `json`; `--mode predicted` shows forward model reactions, `--mode measured` maps observed peaks, and `--mode auto` picks based on whether peaks are supplied; supports `--isomer-tier` / `--accurate`, `--exp-ccs`, `--ccs-gas`, and `--split-isomers` / `--no-split-isomers`).
  - `depict energy` (aliases `landscape`, `pes`): Reaction-coordinate Potential Energy Surface (PES) depictions (`svg`, `html`, `json`).
  - `depict ccs` (aliases `ccs-ms2`, `im-ms2`): Interactive CCS × MS² 2D heatmaps, extracted ion mobilograms, and MS² spectra (`html`, `svg`, `json`).
  - `depict movie`: Self-contained offline HTML5 3D activation & dissociation cinema and 4K/1080p MP4 video (`--modality <METHOD:ENERGY>`, optional `--xyz` multi-frame trajectory export using real `CI-xTB` saddle paths when `--accurate` runs).
  - `depict studio` (aliases `workbench`, `all`): Unified 6-tab offline HTML5 workbench combining Fragmentation Tree + 2D curved-arrow electron pushing, PES Landscape, 3D Cinema (`--xyz`), CCS × MS², ER-MS, Reaction Flux Sankey, and Charge Movie with global Instrument/Solvent Teleportation and drag-and-drop experimental peak overlay (`html`, `json`, `xyz`).
  - `depict missing-peaks` (aliases `missing`, `mirror`): Experimental/predicted mirror plot with clickable unexplained peaks, candidate sub-formulas (with optional `--gases` adducts), probable mechanisms, and pipeline rejection reasons (`html`, `svg`, `json`).
  - `depict erms` (aliases `er-ms`, `breakdown`, `ce-map`): Interactive `m/z × energy` heatmap with precursor survival (`E50`), fragment appearance/peak/disappearance curves, and live spectrum slice (`html`, `svg`, `json`).
  - `depict charge-movie` (aliases `charge-radical`, `crm`): Interactive 2D/3D HTML5 canvas animation of electron impact, charge increase (`z → z+1`/`z−1`), mobile proton migration, radical spin movement, and bond dissociation (`html`, `json`).
  - `depict isomers` (aliases `isomer`, `compare`, `discriminate`): Side-by-side isomer discrimination dashboard with shared/unique MS/MS mirror plot, `CCS(N₂/He)` & `RT(RPLC/HILIC)` overlays, and ranked discriminating experiments (`html`, `svg`, `json`).
  - `depict sankey` (aliases `flux`, `flux-sankey`): Animated energy-swept reaction flux Sankey diagram across competing fragmentation pathways (`html`, `svg`, `json`).
  - `depict msn-designer` (aliases `msn`, `designer`, `ms3`): Ranks `(precursor m/z, MS³ method, energy)` protocols maximizing discrimination between 2–6 candidate structures (`html`, `svg`, `json`).
- `selfies`: Convert between SMILES, Atomic SELFIES, Group-SELFIES, and 3D-SELFIES (licensed).
- `msp2lib3`: Convert an `.msp` or `.msp.zip` spectral library into an indexed SQLite `.lib3` database (licensed).
- `activate` / `deactivate` (alias `reset`) / `status`: Manage local `quack.lic` certificates.

Run `quack --help` or `quack <COMMAND> --help` for full option details.

---

## Representative Benchmarks

Representative validation results across four modalities (**`MS2`**, **`CCS`**, **`IE`**, and blind **`IRIS`** fragment structure verification) — with full plots, tables, and scope caveats — are collected in **[`BENCHMARKS.md`](BENCHMARKS.md)**:

| Modality | Representative Benchmark | Headline Result | Speed / Latency | Details |
| :--- | :--- | :--- | :--- | :--- |
| **MS² Spectra** | `NIST2020` (`stride=10`, `98,310` held-out spectra, all adducts) | `[M+H]+ 10–50 V`: `Cos 0.623`, `WtCov 87.0%`<br>`[M-H]- 10–50 V`: `Cos 0.593`, `WtCov 82.9%`<br>`ALL` (`cid-gnn`): `Cos 0.492`, `WtCov 79.4%`<br>Strict OOS (`1,709` cmpds): `Cos 0.471`, `WtCov 79.9%` | `2,587 spec/s` GPU (`cid-gnn`, `38.0 s`)<br>`QDM1 P4` OOS `AUROC = 0.731` | [MS² Benchmark](BENCHMARKS.md#1-tandem-mass-spectrometry-ms2--nist2020) |
| **CCS** | Enveda-180 `timsTOF Pro 2` ($N=500$, 8 adducts) & 7 IM-MS/MS studies ($n=358$ prec / $359$ frag) | Enveda: `MedRE 1.62%`, `MAE 3.53 Å²`, `r = 0.988`<br>IM-MS/MS Prec `MedRE 1.15%` / Frag `2.15%` (`±5% 99.2%`, `r = 0.974`) | `119.7 µs/ion` (CPU) | [CCS Benchmark](BENCHMARKS.md#2-ion-mobility-collision-cross-section-ccs) |
| **ESI IE** | KruveLab + `MS2Quant` 13-lab + OOD (`12,495` measurements) | `Official SPLIT`: `0.898` built-in (`0.801` ens) vs. `0.950` RF<br>13-Lab LODO median $\rho = 0.530$ vs. `0.418` FP | `0.211–0.252 ms/call` (CPU) | [IE Benchmark](BENCHMARKS.md#3-electrospray-ionization-efficiency-ie) |
| **IRIS MS²** | 89-ion gas-phase IR-verified benchmark (`auto == accurate`, `100%` Top-5) | Pooled (`n=89`): **`92.1%` Top-1** (`82/89`), **`100.0%` Top-5**<br>`H2–H16` (`n=39`): **`94.9%`** (`37/39`); `tb`: `79.8%` | `~0.47 s` median (`auto`) | [IRIS Benchmark](BENCHMARKS.md#4-blind-gas-phase-ir-spectroscopy-iris--irmpd-ms-structure-verification) |

> **`v1.4.6` Highlights (`QG3D v8.2` CID, `0% NIST2020`):** On strict 1-to-1 `max(5 mDa, 15 ppm)` scoring across unseen `NIST2020` OOS (`10–50 V`), `cid-gnn` ranks **`#1` in both polarities** (`[M+H]+ F1 42.9%`, `[M-H]- F1 41.8%`), while pure physics (`none`, uncapped WR-RRKM + scattering-MD) improves strict 15-ppm precision (`8.8% → 12.7%`, `F1 14.6% → 18.0%`) at `36.5` positive peaks/spectrum. On the 89-ion IRIS panel, `v1.4.6` eliminates the earlier Stage-2 `CI-xTB` gap (`depict_auto == depict_accurate` on `89/89` ions; `H2–H16` served as untouched blind test at `v1.4.0` before informing general mechanistic operator refinements in `v1.4.6`).

---

## Fragmentation Maps & Interactive Visualizations

QUACK generates publication-grade 2D fragmentation pathways, reaction-coordinate Potential Energy Surfaces (PES), coordinated `CCS × MS2` ion-mobility heatmaps, missing-peak mirror diagnostics, energy-resolved fragmentation maps, 2D/3D charge & radical movies, isomer discrimination dashboards, animated reaction flux Sankey diagrams, MSⁿ experiment designers, and interactive 3D activation/dissociation cinema directly from SMILES or structure files (`svg`, `html`, `png`, `mp4`, `json`).

### Live Interactive Examples & Blog Walkthroughs

Explore interactive HTML5 maps (zoomable trees, spectrum-first views, protomer/isomer explorers, energy landscapes, and 4K dissociation movies) on the Zamboni Lab blog:

- **[Visualizing MS/MS fragmentation](https://metabolomics.blog/2026/12/visualizing-ms2/)** — interactive 2D trees, PES energy landscapes, protomer explorers, CCS × MS² maps, and 4K MP4 dissociation cinema.
- **[The Fragmentome](https://metabolomics.blog/2026/11/the-fragmentome/)** — large-scale NIST2020 and MultiMS2 tandem-MS evaluation across physics and deep-learning predictors.
- **[First-principles calculation of multimodal spectroscopy data in milliseconds](https://metabolomics.blog/2026/10/quack-spectroscopy/)** — overview of QUACK's multi-modal quantum-chemical architecture.

### 1. Mechanistic Fragmentation Tree (`depict tree`)

```powershell
.\quack.exe depict tree -c "NC(=O)NCCC[C@H](N)C(=O)O" --name Citrulline --method cid --orientation left-right --max-nodes 8 --format svg -o citrulline_tree.svg
```

![Citrulline CID Fragmentation Tree](assets/maps/map_fragmentation_tree.png)

Interactive HTML5 example: [`assets/maps/map_fragmentation_tree.html`](assets/maps/map_fragmentation_tree.html)

### 2. Potential Energy Surface Landscape (`depict energy`)

```powershell
.\quack.exe depict energy -c "CC(=O)Oc1ccccc1C(=O)O" -n Aspirin -m cid -e 25 --unit kJ/mol --format svg -o aspirin_pes.svg
```

![Aspirin CID Potential Energy Surface](assets/maps/map_energy_landscape.png)

Interactive HTML5 example: [`assets/maps/map_energy_landscape.html`](assets/maps/map_energy_landscape.html)

### 3. Coordinated CCS × MS² Heatmap & Mobilogram (`depict ccs`)

```powershell
.\quack.exe depict ccs -c "NC(=O)NCCC[C@H](N)C(=O)O" -n Citrulline --protomers auto --resolution 200 --format svg -o citrulline_ccs_ms2.svg
```

![Citrulline CCS x MS2 Map](assets/maps/map_ccs_ms2.png)

Interactive HTML5 example: [`assets/maps/map_ccs_ms2.html`](assets/maps/map_ccs_ms2.html)

### 4. Missing Peak Explorer (`depict missing-peaks`)

Compare an experimental scan against the predicted spectrum, click unexplained peaks (zoomable to `±0.1 Da`), and inspect candidate ionic sub-formulas (including optional collision-cell `--gases` adducts), probable fragmentation mechanisms with 2D structures, and exact pipeline rejection stages.

```powershell
# Inline observed peaks with N2/H2O collision-cell gas hypotheses
.\quack.exe depict missing-peaks -c "O=C(c1ccccc1)c1ccccc1" -m HCD -e 58 --gases N2,H2O `
  --peaks "77.0381:97.9,95.0486:49.1,105.0333:1.3,105.0443:100" -o benzophenone_missing.html

# Or supply a peak-list file (lines: mz intensity [charge]) as static SVG
.\quack.exe depict missing-peaks -c "O=C(c1ccccc1)c1ccccc1" -m HCD -e 58 `
  --observed peaks.tsv --format svg -o benzophenone_missing.svg
```

![Benzophenone Missing Peak Explorer](assets/maps/map_missing_peaks.png)

Interactive HTML5 example: [`assets/maps/map_missing_peaks.html`](assets/maps/map_missing_peaks.html)

### 5. Energy-Resolved Fragmentation Map (`depict erms`)

Visualize an interactive `m/z × collision-energy` heatmap with precursor survival (`E50`), fragment appearance (`E_app`), peak (`E_max`), and disappearance (`E_dis`) breakdown curves, TIC vs. base-peak normalization toggle, and live spectrum slicing.

```powershell
.\quack.exe depict erms -c "CC(=O)Oc1ccccc1C(=O)O" -m cid -e 5,10,15,20,30,40,50,65 --name Aspirin -o aspirin_erms.html
.\quack.exe depict erms -c "CC(=O)Oc1ccccc1C(=O)O" -m cid --max-ions 16 --format svg -o aspirin_erms.svg
```

![Aspirin Energy-Resolved Fragmentation Map](assets/maps/map_erms.png)

Interactive HTML5 example: [`assets/maps/map_erms.html`](assets/maps/map_erms.html)

### 6. Charge and Radical Movie (`depict charge-movie`)

Scrub or play an interactive 2D/3D HTML5 canvas animation stepping through precursor equilibrium, electron impact and charge increase (`z → z+1` / `z−1`, with GFN2-xTB vertical IE₂ when available), mobile `H⁺` proton migration arcs, radical spin-density waves (`•`), and subsequent bond dissociation synchronized with the emerging MS/MS spectrum.

```powershell
.\quack.exe depict charge-movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead -e 20 --name Caffeine -o caffeine_charge_movie.html
.\quack.exe depict charge-movie -c "CC(=O)Oc1ccccc1C(=O)O" -m ead -e 24 --frames 200 --theme light -o aspirin_charge_movie.html
```

![Caffeine Charge and Radical Movie](assets/maps/map_charge_movie.png)

Interactive HTML5 example: [`assets/maps/map_charge_movie.html`](assets/maps/map_charge_movie.html)

### 7. Isomer Discrimination Dashboard (`depict isomers`)

Compare two competing constitutional isomers side by side with shared vs. unique MS/MS fragment mirror plots across swept methods/energies, simulated Gaussian `CCS(N₂)` mobilograms (interactive `R = 50..400` slider), `RT(RPLC / HILIC)` chromatogram overlays, and ranked orthogonal discriminating experiment recommendations.

```powershell
.\quack.exe depict isomers --smiles-a "Cc1ccccc1O" --smiles-b "Cc1ccc(O)cc1" `
  --name-a "o-Cresol" --name-b "p-Cresol" -m cid,ead -o cresol_isomers.html
.\quack.exe depict isomers -a "Cc1ccccc1O" -b "Cc1ccc(O)cc1" -m cid --format svg -o cresol_isomers.svg
```

![o-Cresol vs p-Cresol Isomer Discrimination Dashboard](assets/maps/map_isomers.png)

Interactive HTML5 example: [`assets/maps/map_isomers.html`](assets/maps/map_isomers.html)

### 8. Reaction Flux Sankey (`depict sankey`)

Animate the redistribution of ion current through competing fragmentation pathways as activation energy sweeps across the grid, with mechanism or generation coloring, flow particles, and per-node population sparklines.

```powershell
.\quack.exe depict sankey -c "CCC(=O)N(C1CCN(CC1)CCC2=CC=CC=C2)C3=CC=CC=C3" -m cid -e 10,20,30,40,55 --name Fentanyl -o fentanyl_sankey.html
.\quack.exe depict sankey -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead --max-nodes 12 --format svg -o caffeine_sankey.svg
```

![Fentanyl Reaction Flux Sankey](assets/maps/map_sankey.png)

Interactive HTML5 example: [`assets/maps/map_sankey.html`](assets/maps/map_sankey.html)

### 9. MSⁿ Experiment Designer (`depict msn-designer`)

Screen shared, ambiguous MS² fragment ions across 2–6 competing candidate structures, sweep `(target m/z × MS³ method × MS³ energy)` combinations, inspect isolated fragment structures and MS³ daughter spectra, and copy the top-ranked `--msn` protocol.

```powershell
.\quack.exe depict msn-designer -c "Cc1ccccc1O,Cc1ccc(O)cc1" --candidate-name "o-Cresol,p-Cresol" `
  --ms2-method cid --ms3-methods cid,ead,uvpd -o cresol_msn.html
.\quack.exe depict msn-designer -c "Cc1ccccc1O,Cc1ccc(O)cc1" --ms2-method cid --ms3-methods cid,ead --format svg -o cresol_msn.svg
```

![Cresol MSn Experiment Designer](assets/maps/map_msn_designer.png)

Interactive HTML5 example: [`assets/maps/map_msn_designer.html`](assets/maps/map_msn_designer.html)

### 10. Time-Resolved 3D Activation & Dissociation Cinema (`depict movie`)

Scrub or play an interactive multi-modal 3D molecular activation and dissociation cinema spanning `10⁻¹⁵·⁵` to `10⁻² s` with live `P(E*)` energy distributions, Einstein vibrational temperatures (`T_vib`), transition-state bond-cleavage waypoints, and synchronized Master-Equation population and spectrum panels.

```powershell
# Interactive multi-modal offline HTML5 player (CID, HCD, IT-CID, EAD, UVPD)
.\quack.exe depict movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine `
  -m CID:30 -m HCD:35 -m IT-CID:30 -m EAD:24 -m UVPD:213 --html -o caffeine_movie.html

# Compact H.264 MP4 animation clip
.\quack.exe depict movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine `
  -m CID:30 --mp4 --resolution 1080p -o caffeine_movie.mp4
```

![Caffeine 3D Activation & Dissociation Cinema](assets/maps/map_movie.png)

Interactive HTML5 example: [`assets/maps/map_movie.html`](assets/maps/map_movie.html) · Short MP4 clip: [`assets/maps/map_movie.mp4`](assets/maps/map_movie.mp4)
