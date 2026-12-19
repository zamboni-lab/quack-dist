<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/quack-lockup-dark-transparent.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/quack-lockup-light-transparent.svg">
    <img alt="QUACK" src="docs/assets/quack-lockup-light-transparent.svg" height="96">
  </picture>
</p>

# QUACK

**`quack`** is a standalone, self-contained executable suite for first-principles Quantum-Chemical Mass Spectrometry (`CID`, `HCD`, `IT-CID`, `EAD`/`EXD`/`EID`, `EI`, `ECD`, `UVPD`, multistage `MSn`), Ion Mobility Collision Cross Section (`CCS`), Liquid Chromatography Retention Time (`RT`), Electrospray Ionization Efficiency (`IE`), Quantum Properties (`QM`), Zero-ML `GS-FingerID`, and interactive visualization of fragmentation mechanisms.

**Copyright & License**: (c) 2026 Zamboni Lab, ETH Zurich — released under the **QUACK Noncommercial Binary License 1.0** (noncommercial academic/evaluation use only; no commercial services, redistribution, reverse engineering, or license circumvention; commercial licenses via Zamboni Lab / ETH Zurich). See [`LICENSE`](LICENSE).

---

## Binaries

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `quack.exe` | Windows | x86-64 | Single self-contained executable |
| `quack` | Linux / WSL2 | x86-64 | Single self-contained executable |

No external Python installation, RDKit runtime, CUDA toolkit, or external model weights are required. Both binaries bundle dynamic NVIDIA CUDA (`nvcuda.dll` / `libcuda.so.1`) and portable WebGPU (`Vulkan` / `DirectX 12` / `Metal`) GPU acceleration alongside multi-core CPU (`rayon` + SIMD) execution.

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
.\quack.exe depict movie -c "CC(=O)Oc1ccccc1C(=O)O" -m EAD:24 -m UVPD:213 --mp4 --resolution 4k -o aspirin_4k.mp4
.\quack.exe depict movie -c "CC(=O)Oc1ccccc1C(=O)O" -m CID:30 -m UVPD:213 --both --compare --resolution 1080p -o aspirin_duel

```

---

## Commands Summary

- `annotate`: Annotate observed MS/MS fragment `m/z` values (`text`, `json`, `csv`, `tsv`, `smiles`, `svg`, `html`, `dot`, `mermaid`, `msp`, `msp.zip`, `lib3`).
- `predict`: First-principles property and spectrum predictions:
  - `predict ms` (aliases `ms2`, `spectrum`): Simulate spectra and build `.lib3` / `.msp.zip` / `.msp` / `.mgf` / `.json` spectral libraries across `cid`, `hcd`, `it-cid`, `ead`/`exd`/`eid`, `ei`, `ecd`, `uvpd`, and `--msn`.
  - `predict ccs`: Predict ion-mobility $\Omega_{\text{N}_2}$, $\Omega_{\text{He}}$, and $1/K_0$ (`text`, `json`).
  - `predict rt`: Predict LC retention times and 90%/95% windows (`rplc`, `hilic`, `mmc`, or `--model` JSON).
  - `predict qm`: Compute precursor quantum-chemical properties (HOMO/LUMO, `QEq` charges, BDEs, proton affinities, valence MOs).
  - `predict uv`: Predict Boltzmann-weighted chromophore UVPD absorption and surgical bond activation.
  - `predict ie`: Predict electrospray ionization efficiency ($\log_{10}\text{IE}$ and relative $\text{IE}$) from 3D physics and mobile-phase conditions (`--polarity`, `--modifier`, `--organic-pct`, `--ph`, `--nh4`).
  - `predict fp`: Zero-ML Group-SELFIES substructure fingerprint inference from MS/MS peaks.
  - `predict all`: Single-pass prediction of MS/MS, CCS, RT, IE, and precursor QM sharing 3D molecular geometry (`--method`, `--column`, `--solvent`, `--modifier`, `--format`).
- `depict`: Render publication-grade visualizations and interactive viewers:
  - `depict tree`: Fragmentation trees (`svg`, `html`, `png`, `jpg`, `dot`, `mermaid`, `json`).
  - `depict energy` (aliases `landscape`, `pes`): Reaction-coordinate Potential Energy Surface (PES) depictions (`svg`, `html`, `json`).
  - `depict ccs` (aliases `ccs-ms2`, `im-ms2`): Interactive CCS × MS² 2D heatmaps, extracted ion mobilograms, and MS² spectra (`html`, `svg`, `json`).
  - `depict movie`: Self-contained offline HTML5 3D activation & dissociation cinema and 4K/1080p MP4 video (`--modality <METHOD:ENERGY>`).
- `activate` / `deactivate` (alias `reset`) / `status`: Manage local `quack.lic` certificates.

Run `quack --help` or `quack <COMMAND> --help` for full option details.

---

## Representative Benchmarks

Representative validation results across four modalities (**`MS2`**, **`CCS`**, **`IE`**, and blind **`IRIS`** fragment structure verification) — with full plots, tables, and scope caveats — are collected in **[`BENCHMARKS.md`](BENCHMARKS.md)**:

| Modality | Representative Benchmark | Headline Result | Speed / Latency | Details |
| :--- | :--- | :--- | :--- | :--- |
| **MS² Spectra** | `NIST2020` (`stride=10`, ~99k held-out spectra, all adducts) | `[M+H]+ 10–50 V`: `Cos 0.622`, `WtCov 87.1%`<br>`[M-H]- 10–50 V`: `Cos 0.595`, `WtCov 83.3%`<br>`ALL` (`+` / `-`): `Cos 0.493` / `0.536`, `WtCov 80.2%` | `866–1,758 spec/s` GPU (`gnn3d`)<br>`70,177 spec/s` GPU (`no prior`) | [MS² Benchmark](BENCHMARKS.md#1-tandem-mass-spectrometry-ms2--nist2020) |
| **CCS** | Enveda-180 `timsTOF Pro 2` ($N=500$, 8 adducts) & 7 IM-MS/MS studies ($n=358$ prec / $359$ frag) | Enveda: `MedRE 1.62%`, `MAE 3.53 Å²`, `r = 0.988`<br>IM-MS/MS Prec `MedRE 1.39%` / Frag `2.33%` | `119.7 µs/ion` (CPU) | [CCS Benchmark](BENCHMARKS.md#2-ion-mobility-collision-cross-section-ccs) |
| **ESI IE** | KruveLab + `MS2Quant` 13-lab + OOD (`12,495` measurements) | `Official SPLIT`: `0.898` built-in (`0.801` ens) vs. `0.950` RF<br>13-Lab LODO median $\rho = 0.530$ vs. `0.418` FP | `0.211–0.252 ms/call` (CPU) | [IE Benchmark](BENCHMARKS.md#3-electrospray-ionization-efficiency-ie) |
| **IRIS MS²** | 149 blind gas-phase IR-verified MS² ions (`4` cold cohorts) | Pooled (`n=149`): **`69.8%` Top-1** (`104/149`), **`85.9%` Top-5** (`auto`) / **`87.9%` Top-5** (`tb`) | `210–388 ms` (`tb`) / `260–1,287 ms` (`auto`) | [IRIS Benchmark](BENCHMARKS.md#4-blind-gas-phase-ir-spectroscopy-iris--irmpd-ms-structure-verification) |

---

## Fragmentation Maps & Interactive Visualizations

QUACK generates publication-grade 2D fragmentation pathways, reaction-coordinate Potential Energy Surfaces (PES), coordinated `CCS × MS2` ion-mobility heatmaps, and interactive 3D activation/dissociation cinema directly from SMILES or structure files (`svg`, `html`, `png`, `mp4`, `json`).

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

### 2. Potential Energy Surface Landscape (`depict energy`)

```powershell
.\quack.exe depict energy -c "CC(=O)Oc1ccccc1C(=O)O" -n Aspirin -m cid -e 25 --unit kJ/mol --format svg -o aspirin_pes.svg
```

![Aspirin CID Potential Energy Surface](assets/maps/map_energy_landscape.png)

### 3. Coordinated CCS × MS² Heatmap & Mobilogram (`depict ccs`)

```powershell
.\quack.exe depict ccs -c "NC(=O)NCCC[C@H](N)C(=O)O" -n Citrulline --protomers auto --resolution 200 --format svg -o citrulline_ccs_ms2.svg
```

![Citrulline CCS x MS2 Map](assets/maps/map_ccs_ms2.png)
