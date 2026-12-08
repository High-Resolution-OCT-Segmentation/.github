# High Resolution OCT Segmentation Workflow

The High Resolution OCT Segmentation Workflow is a local, cross-platform pipeline for segmenting, reviewing, correcting, and quantitatively analyzing high-resolution OCT volumes.

## Workflow

### 1. HROCT Inference

**HROCT Inference** recursively discovers OCT volumes below a selected parent folder and segments their B-scans. For every processed image, it stores the segmentation boundaries and the Combined-QC confidence information beside the original image. The source images remain in their existing folders.

### 2. Annotation Framework — optional but recommended

**Annotation Framework** opens the same image folders produced by the inference step. It automatically loads each image together with its segmentation file and, when available, its Combined-QC confidence file. Investigators can inspect the Combined-QC support map and manually correct segmentation boundaries or foveal landmarks. Saved corrections remain beside the corresponding source image in the format used by the other applications.

Images without segmentation or confidence files can still be opened. In that case, no segmentation or Combined-QC overlay is shown until the corresponding data are created.

### 3. ETDRS & QAF Analysis

**ETDRS & QAF Analysis** reads the current segmentation files directly from the OCT volume folders. These may be the original results from HROCT Inference or the manually corrected results saved by Annotation Framework. The application validates the available scans, supports volumes containing 121 or 241 B-scans plus one square en-face image, determines or imports the foveal position, and calculates regional layer-thickness results and individual or group thickness maps.

Raw Heidelberg `.vol` data are optional. If a matching `.vol` file is available, raw reflectivity analysis can be added; without one, the complete thickness analysis remains available. Missing or corrupted segmented scans are skipped and reported through coverage information rather than being replaced with invented measurements.

## Data flow

```text
OCT image folders
        |
        v
1. HROCT Inference
   - segmentation boundaries beside every processed B-scan
   - Combined-QC confidence data beside every processed B-scan
        |
        +------------------------------+
        |                              |
        v                              v
2. Annotation Framework           3. ETDRS & QAF Analysis
   - visual quality control           - direct analysis of inference output
   - manual corrections               - no manual correction step
        |
        v
3. ETDRS & QAF Analysis
   - analysis of reviewed and corrected segmentation data
```

The recommended research workflow is **HROCT Inference → Annotation Framework → ETDRS & QAF Analysis**. For automated processing, inference results can also be passed directly from **HROCT Inference → ETDRS & QAF Analysis**. No separate export is required: the applications exchange data through the files stored alongside the OCT images.

| Step | Application | Repository | Windows | Linux | macOS |
| --- | --- | --- | --- | --- | --- |
| 1. Segmentation | HROCT Inference | [HROCTInferenceApp](https://github.com/High-Resolution-OCT-Segmentation/HROCTInferenceApp) | Self-build: CPU or NVIDIA GPU | Self-build: NVIDIA GPU with CPU fallback | Self-build: CPU |
| 2. Review and correction | Annotation Framework | [AnnotationFramework](https://github.com/High-Resolution-OCT-Segmentation/AnnotationFramework) | Release download or self-build | Release download or self-build | Self-build |
| 3. Quantitative analysis | ETDRS & QAF Analysis | [ETDRS_QAF_App](https://github.com/High-Resolution-OCT-Segmentation/ETDRS_QAF_App) | Release download or self-build | Release download or self-build | Self-build |

## Windows and Linux downloads

- [Annotation Framework releases](https://github.com/High-Resolution-OCT-Segmentation/AnnotationFramework/releases/latest) provide the Windows `.exe` and Linux executable.
- [ETDRS & QAF Analysis releases](https://github.com/High-Resolution-OCT-Segmentation/ETDRS_QAF_App/releases/latest) provide the Windows `.exe` and Linux executable.
- HROCT Inference must be built locally. Its packaged model and runtime files exceed GitHub's per-file release-asset limit, so the repository provides one-command Windows, Linux, and macOS build scripts instead of downloadable binaries.

## Install an application — one copy-and-paste block

There is no separate manual Python, Git, Git LFS, or GitHub CLI setup anymore.
Choose an application below, select the block for Windows, macOS, or
Ubuntu/Debian, copy the **entire single block**, and paste it once into
PowerShell or Terminal. That block installs every missing prerequisite,
opens the one-time GitHub member sign-in automatically, clones or updates the
private repository, builds and verifies the app, and opens the folder containing
the finished clickable application. No personal access token is created or used.

Requirements are a 64-bit computer, an internet connection, organization
membership with repository read access, and at least 10 GB of free disk space.
The first GitHub sign-in is unavoidable for a private repository, but it is
started automatically and requires no terminal password. Later updates use the
stored login without asking again.

### Choose an application

Each linked README contains exactly one self-contained copy-and-paste block per
operating system:

- [Install or update HROCT Inference](https://github.com/High-Resolution-OCT-Segmentation/HROCTInferenceApp#install-or-update-with-one-copy-and-paste-block)
- [Install or update Annotation Framework](https://github.com/High-Resolution-OCT-Segmentation/AnnotationFramework#install-or-update-with-one-copy-and-paste-block)
- [Install or update ETDRS & QAF Analysis](https://github.com/High-Resolution-OCT-Segmentation/ETDRS_QAF_App#install-or-update-with-one-copy-and-paste-block)

Build on the target operating system: Windows apps on Windows, Linux apps on Linux, and macOS apps on macOS. WSL can create a Linux file, but that file must be opened from a graphical Linux desktop, not from Windows PowerShell.

Every application processes research data locally. Project-specific requirements, launch commands, build commands, and output locations are documented in the linked README.

> **Research software:** These applications are not certified medical devices. Qualified investigators must review segmentation boundaries, foveal landmarks, QC coverage, and quantitative outputs before scientific or clinical interpretation.

## Citation

If any application or any part of this workflow is used for research, analysis, figures, derived data, or a publication, the associated High Resolution OCT Segmentation Workflow paper **must be cited**.

> **Citation pending:** The paper is currently under review. The complete citation and BibTeX entry will be added here after acceptance. Until then, record the repository URL, application version or commit, and access date so the exact software version remains traceable.
