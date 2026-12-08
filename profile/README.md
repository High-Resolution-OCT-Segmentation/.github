# High Resolution OCT Segmentation Workflow

The High Resolution OCT Segmentation Workflow is a local, cross-platform pipeline for segmenting, reviewing, correcting, and quantitatively analyzing high-resolution OCT volumes.

## One-time computer setup

Do this **once per computer**. Open the indicated terminal, copy the complete
block for the operating system, paste it, and press Enter. The block installs
Git, Git LFS, GitHub CLI, and Python 3.11. It then opens GitHub's browser login
so an invited organization member can authorize access to the private
repositories. No personal access token and no GitHub password in the terminal
are required.

After this setup finishes, open the repository of the application you want and
paste its single build block. That second block downloads or updates the app,
fetches its Git LFS model files, builds it, verifies it, and opens the folder
containing the finished application.

### Windows 10 or 11

Open **PowerShell** from the Start menu and paste this complete block:

```powershell
$ErrorActionPreference = "Stop"
$winget = Get-Command winget -ErrorAction SilentlyContinue
if (-not $winget) { throw "Windows App Installer (winget) is missing. Install 'App Installer' from Microsoft Store once, reopen PowerShell, and paste this same block again." }
$packages = @("Git.Git", "GitHub.GitLFS", "GitHub.cli", "Python.Python.3.11")
foreach ($package in $packages) {
    winget install --id $package --exact --silent --accept-package-agreements --accept-source-agreements
    if ($LASTEXITCODE -ne 0) { throw "Installation failed: $package" }
}
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")
git lfs install
if ($LASTEXITCODE -ne 0) { throw "Git LFS setup failed." }
gh auth status --hostname github.com *> $null
if ($LASTEXITCODE -ne 0) { gh auth login --hostname github.com --git-protocol https --web }
if ($LASTEXITCODE -ne 0) { throw "GitHub login failed." }
gh auth setup-git --hostname github.com
if ($LASTEXITCODE -ne 0) { throw "GitHub Git setup failed." }
Write-Host "Computer setup is complete. Now open the required app repository and paste its build block." -ForegroundColor Green
```

### macOS

Open **Terminal** and paste this complete block. macOS may ask for the computer
password while Homebrew is installed; typed password characters are not shown.

```bash
set -euo pipefail
if ! command -v brew >/dev/null 2>&1; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi
if [[ -x /opt/homebrew/bin/brew ]]; then
  eval "$(/opt/homebrew/bin/brew shellenv)"
else
  eval "$(/usr/local/bin/brew shellenv)"
fi
brew update
brew install git git-lfs gh python@3.11
export PATH="$(brew --prefix python@3.11)/libexec/bin:$PATH"
git lfs install
if ! gh auth status --hostname github.com >/dev/null 2>&1; then
  gh auth login --hostname github.com --git-protocol https --web
fi
gh auth setup-git --hostname github.com
echo "Computer setup is complete. Now open the required app repository and paste its build block."
```

### Ubuntu or Debian Linux

Open **Terminal** and paste this complete block. It deliberately continues when
an unrelated broken third-party APT source reports an error, then installs the
required packages from the working repositories.

```bash
set -euo pipefail
sudo apt-get update || echo "A third-party package source failed; continuing with the working package indexes."
sudo apt-get install -y ca-certificates curl gpg git git-lfs python3 python3-venv python3-pip build-essential libgl1 libegl1 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-xinerama0 libxcb-xkb1 libxkbcommon-x11-0
if ! command -v gh >/dev/null 2>&1; then
  sudo mkdir -p -m 755 /etc/apt/keyrings
  curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg >/dev/null
  sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list >/dev/null
  sudo apt-get update || echo "A third-party package source failed; continuing with the working package indexes."
  sudo apt-get install -y gh
fi
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv python install 3.11
git lfs install
if ! gh auth status --hostname github.com >/dev/null 2>&1; then
  gh auth login --hostname github.com --git-protocol https --web
fi
gh auth setup-git --hostname github.com
echo "Computer setup is complete. Now open the required app repository and paste its build block."
```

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

| Step | Application | Repository |
| --- | --- | --- |
| 1. Segmentation | HROCT Inference | [HROCTInferenceApp](https://github.com/High-Resolution-OCT-Segmentation/HROCTInferenceApp) |
| 2. Review and correction | Annotation Framework | [AnnotationFramework](https://github.com/High-Resolution-OCT-Segmentation/AnnotationFramework) |
| 3. Quantitative analysis | ETDRS & QAF Analysis | [ETDRS_QAF_App](https://github.com/High-Resolution-OCT-Segmentation/ETDRS_QAF_App) |

Every application processes research data locally. Environment setup, repository
access, installation, and packaging are managed by the respective project users.

> **Research software:** These applications are not certified medical devices. Qualified investigators must review segmentation boundaries, foveal landmarks, QC coverage, and quantitative outputs before scientific or clinical interpretation.

## Citation

If any application or any part of this workflow is used for research, analysis, figures, derived data, or a publication, the associated High Resolution OCT Segmentation Workflow paper **must be cited**.

> **Citation pending:** The paper is currently under review. The complete citation and BibTeX entry will be added here after acceptance. Until then, record the repository URL, application version or commit, and access date so the exact software version remains traceable.
