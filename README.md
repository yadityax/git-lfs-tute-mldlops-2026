# 🚀 Git LFS + GitHub Actions for PyTorch Projects

Working with PyTorch repositories often involves handling **large files** such as:

* Model weights (`.pth`, `.pt`, `.safetensors`)
* Checkpoints (`.ckpt`)
* Datasets (`.h5`, `.csv`, `.npy`)

Standard Git struggles with these due to:

* 📦 Repository bloat
* 🐌 Slow performance
* 🚫 GitHub’s **100MB file limit**

This guide explains how to:

1. Use **Git LFS (Large File Storage)** to manage large ML assets
2. Configure **GitHub Actions** to properly load these files during CI

---

## 📦 What is Git LFS?

Git LFS replaces large files with lightweight **pointer files** in your repo, while storing the actual data remotely.

⚠️ Important:
If GitHub Actions doesn’t fetch LFS files, your PyTorch code will fail because it loads a **pointer instead of real weights**.

---

# 🧩 Phase 1: Setting Up Git LFS Locally

## Step 1: Install Git LFS

### macOS

```bash
brew install git-lfs
```

### Windows

* Download from Git LFS website
* Or:

```bash
winget install GitHub.GitLFS
```

### Linux (Debian/Ubuntu)

```bash
sudo apt-get install git-lfs
```

### Initialize Git LFS

```bash
git lfs install
```

---

## Step 2: Track PyTorch Artifacts

Tell Git LFS which files to manage:

```bash
git lfs track "*.pth"
git lfs track "*.pt"
git lfs track "*.ckpt"
git lfs track "*.safetensors"
```

---

## Step 3: Commit `.gitattributes`

```bash
git add .gitattributes
git commit -m "Track PyTorch model weights with Git LFS"
```

This file is critical it defines which files Git LFS manages.

---

## Step 4: Add & Push Model Files

```bash
git add checkpoints/best_resnet50_model.pth
git commit -m "Add fine-tuned ResNet50 model"
git push origin main
```

Git LFS will automatically handle large file uploads.

---

# ⚙️ Phase 2: Configuring GitHub Actions

By default, GitHub Actions **does NOT download LFS files**.

---

## ✅ Basic Setup (Recommended for most cases)

Create `.github/workflows/test_model.yml`:

```yaml
name: Test PyTorch Model

on:
  push:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

      - name: Evaluate Model
        run: python evaluate.py --weights checkpoints/best_resnet50_model.pth
```

---

## ⚡ Advanced Setup (With LFS Caching)

Avoid repeated downloads of large files:

```yaml
name: Optimized PyTorch Tests with LFS Cache

on:
  push:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Cache Git LFS files
        uses: actions/cache@v4
        with:
          path: .git/lfs
          key: ${{ runner.os }}-lfs-${{ hashFiles('.git/lfs/**') }}
          restore-keys: |
            ${{ runner.os }}-lfs-

      - name: Pull LFS files
        run: git lfs pull

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'
          cache: 'pip'

      - name: Install PyTorch
        run: pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

      - name: Run inference tests
        run: python test_inference.py
```

---

# ⚠️ Common Gotchas (Important)

### ❌ UnpicklingError / "invalid load key"

Cause:

* LFS pointer file downloaded instead of real weights

Fix:

* Use `lfs: true` OR run:

```bash
git lfs pull
```

---

### 💸 Bandwidth Limits

GitHub LFS Free Tier:

* Storage: **1GB**
* Bandwidth: **1GB/month**

🚨 Example problem:

* 200MB model × 5 CI runs/day = quota exceeded in **1 day**

✅ Solution:

* Always enable **LFS caching**

---

### 📁 Tracking Wrong Files

Avoid tracking:

* `runs/` (TensorBoard logs)
* `logs/`
* Raw datasets (if not needed in repo)

Use:

* `.gitignore` → for temporary/generated files
* `.gitattributes` → only for important large assets

---

# ✅ Best Practices

* ✔ Track only necessary model files
* ✔ Use caching in CI pipelines
* ✔ Keep datasets external if possible
* ✔ Version control only reproducible artifacts

---

# 🎯 Summary

| Problem                   | Solution                      |
| ------------------------- | ----------------------------- |
| Large model files         | Git LFS                       |
| CI failing to load models | `lfs: true` or `git lfs pull` |
| High bandwidth usage      | Cache `.git/lfs`              |
| Repo bloat                | Track selectively             |
