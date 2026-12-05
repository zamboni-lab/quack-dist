<p align="center">
  <img src="quack.png" alt="QUACK Logo" width="220">
</p>

# QUACK Public Distribution

**`quack`** is a standalone, self-contained executable suite for first-principles Quantum-Chemical Mass Spectrometry (`CID`, `HCD`, `IT-CID`, `EAD`/`EXD`/`EID`, `EI`, `ECD`, `UVPD`, multistage `MSn`), Ion Mobility Collision Cross Section (`CCS`), Liquid Chromatography Retention Time (`RT`), Quantum Properties (`QM`), Fragmentation Tree Depiction (`depict`), Zero-ML `GS-FingerID`, SELFIES / Group-SELFIES (`selfies`), and interactive 3D Time-Resolved Activation & Dissociation Cinema (`movie`).

**Copyright & License**: (c) 2026 Zamboni Lab, ETH Zurich. See [`LICENSE`](LICENSE).

---

## Binaries

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `quack.exe` | Windows | x86-64 | Single self-contained executable (CPU + NVIDIA CUDA + WebGPU Vulkan/DX12, all modalities & 3D movie cinema) |
| `quack` | Linux / WSL2 | x86-64 | Single self-contained executable (CPU + NVIDIA CUDA + WebGPU Vulkan, all modalities & 3D movie cinema) |

No external Python installation, RDKit runtime, CUDA toolkit, or external model weights are required. Both binaries bundle dynamic NVIDIA CUDA (`nvcuda.dll` / `libcuda.so.1`) and portable WebGPU (`Vulkan` / `DirectX 12` / `Metal`) GPU acceleration alongside multi-core CPU (`rayon` + SIMD) execution.

### GPU Acceleration

Select compute backend and GPU adapter with `--device` and `--gpu-id` (global flags accepted before or after any subcommand):

- `--device auto` *(default)*: Runs small batches on CPU (`rayon`) and dispatches larger workloads automatically to NVIDIA CUDA if available, otherwise portable WebGPU (`Vulkan`/`DirectX 12`/`Metal`), otherwise CPU.
- `--device cuda` / `--device gpu`: Require NVIDIA CUDA Driver API (`--device gpu` also falls back cleanly to WebGPU/CPU).
- `--device wgpu` / `--device vulkan` / `--device dx12` / `--device metal`: Portable WebGPU acceleration on NVIDIA, AMD, Intel, or Apple Silicon GPUs without requiring CUDA.
- `--device cpu`: Force multi-core CPU (`rayon` + SIMD) execution; use `--threads <N>` to cap CPU worker threads.
- `--gpu-id <N>`: Select adapter index `N` (default `0`).

---

## Licensing & Execution Modes

Run `quack status` to inspect your local license state and remaining quota:

- **Unlicensed (Public Free Mode, no `quack.lic`)**:
  - Allows **`annotate`** for **1 compound at a time** (`-c <SMILES>` or single-record `.mol`/`.sdf`/`.xyz`), default **`cid`** method, **`full`** preset, **`3d`** geometry, single adduct, with a fixed **60-second delay**.
  - Allows **`movie`** ONLY for **CID** and **EAD (12 eV and 24 eV)** (no UVPD, HCD, EI, or ECD), always generating **4K UHD (`3840x2160`) MP4 + HTML** together with a minimum **30-minute hold** in encrypted RAM before either file is written to disk.
  - Fails closed (exit code `77`) on `predict`, `ccs`, `rt`, `uv`, `qm`, `depict`, `finger-id`, `selfies`, `msp2lib3`, batch `--input` / multi-record `.sdf`, `--formula`, `--precursor-mz`, `--msn`, non-`cid` methods, `.msp`/`.msp.zip`/`.lib3` exports, depiction formats, and restricted `movie` options (`UVPD`/`HCD`, `EAD` outside `12`/`24` eV, `--html`/`--mp4`/`--json`, `--resolution` != `4k`, `--compare`, `--protomers`).
- **Licensed (`quack.lic` via `quack activate`)**:
  - Unlocks all modalities (`predict`, `movie` with all 7 methods including `UVPD`, `HCD`, `EI`, `ECD`, `--html` / `--mp4` / `--both` / `--json`, `720p`/`1080p`/`4k`, `--compare`, `--protomers`, zero artificial delay), `ccs`, `rt`, `uv`, `qm`, `depict`, `finger-id`, `selfies`, `msp2lib3`, multistage `--msn` pipelines, high-throughput batch processing, closed-world `PubChem` isomer lookup, and `.msp.zip` / `.lib3` exports according to server policy.

---

## Quick Start

### 1. Public Free `annotate` & `movie`

```powershell
# Single-compound CID `full` annotate (60-second delay)
.\quack.exe annotate -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -f examples\caffeine_cid_peaks.txt

# Unlicensed 3D Cinema: CID + EAD 12/24 eV only -> 4K MP4 + HTML (30-min wait before release)
.\quack.exe movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine -o caffeine_free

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
# Interactive offline HTML5 3D Cinema (all 7 modalities: CID, HCD, EAD 12/24 eV, UVPD 213/266/355 nm; zero delay)
.\quack.exe movie -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --name Caffeine --html -o caffeine_movie.html

# 4K / 1080p MP4 Video or split-screen --compare duel (--html, --mp4, --both, --json; zero delay)
.\quack.exe movie -c "CC(=O)Oc1ccccc1C(=O)O" -m EAD:24 -m UVPD:213 --mp4 --resolution 4k -o aspirin_4k.mp4
.\quack.exe movie -c "CC(=O)Oc1ccccc1C(=O)O" -m CID:30 -m UVPD:213 --both --compare --resolution 1080p -o aspirin_duel

# MS/MS spectrum prediction (EAD, CID, HCD, UVPD, EI, ECD, or MSn pipeline -> text, json, msp, msp.zip, lib3, mgf)
.\quack.exe predict -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead -e 12,16,20 --format json -o caffeine_ead.json
.\quack.exe predict -i examples\compounds.smi -m cid -e 15,30,45 -o library.lib3
.\quack.exe predict -c "CCO" --msn "CID 25 -> EAD 18"

# Ion Mobility CCS, LC Retention Time, UVPD Activation, QM Properties, Depiction, FingerID, SELFIES
.\quack.exe ccs -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --protomer auto
.\quack.exe rt -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" --column rplc
.\quack.exe uv activate -c "COc1cc2ccc(=O)oc2cc1O" -w 266
.\quack.exe uv resolve --smiles "Oc1ccccc1C(=O)O;Oc1cccc(O)c1C(=O)O" --wavelengths 213,266
.\quack.exe qm -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C"
.\quack.exe depict -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C" -m ead --format svg -o caffeine_tree.svg
.\quack.exe finger-id --peaks "138.066:1000,110.071:320,83.060:110" --precursor-mz 195.0877 --formula C8H10N4O2
.\quack.exe selfies -c "Cn1cnc2c1c(=O)n(C)c(=O)n2C"
.\quack.exe msp2lib3 -i spectra.msp.zip -o spectra.lib3
```

---

## Commands Summary

- `annotate`: Annotate observed MS/MS fragment `m/z` values (`text`, `json`, `csv`, `tsv`, `smiles`, `svg`, `html`, `dot`, `mermaid`, `msp`, `msp.zip`, `lib3`).
- `predict`: Simulate spectra and build `.lib3` / `.msp.zip` / `.msp` / `.mgf` / `.json` spectral libraries across `cid`, `hcd`, `it-cid`, `ead`/`exd`/`eid`, `ei`, `ecd`, `uvpd`, and `--msn`.
- `movie`: Generate self-contained offline HTML5 3D activation & dissociation cinema players (`--modality <METHOD:ENERGY>`, default all 6 modalities).
- `ccs`: Predict ion-mobility $\Omega_{\text{N}_2}$, $\Omega_{\text{He}}$, and $1/K_0$.
- `rt`: Predict LC retention times and 90%/95% windows (`rplc`, `hilic`, `mmc`).
- `uv`: `uv activate` (chromophore photoactivation) and `uv resolve` (isomer wavelength differentiation).
- `qm`: Compute precursor quantum-chemical properties (HOMO/LUMO, `QEq` charges, BDEs, proton affinities, valence MOs).
- `depict`: Render publication-grade MS/MS fragmentation trees (`svg`, `html`, `dot`, `mermaid`, `json`).
- `finger-id`: Zero-ML Group-SELFIES substructure fingerprint inference from MS/MS peaks.
- `selfies`: Encode SMILES or decode SELFIES / Group-SELFIES / 3D-SELFIES tokens.
- `msp2lib3`: Convert `.msp` or `.msp.zip` libraries into indexed `.lib3` SQLite3 databases.
- `activate` / `deactivate` (alias `reset`) / `status`: Manage local `quack.lic` certificates.

Run `quack --help` or `quack <COMMAND> --help` for full option details.
