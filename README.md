# Domain-Adaptation-for-OCR-Models
This project develops unsupervised domain adaptation methods for OCR systems. We aim to train models on labeled printed documents that can accurately transcribe unlabeled handwritten text without manual annotation. By eliminating the need for domain-specific labeled data, we enable OCR to work across diverse document types like historical records.

## Using Git LFS

Large binary model files (for example, `*.keras`) are stored using Git Large File Storage (Git LFS) to avoid GitHub's 100 MB file-size limit.

Quick setup (macOS):

```bash
brew install git-lfs
git lfs install
git lfs pull
```

If you just cloned the repo, run:

```bash
git lfs install
git lfs pull --all
```

After the repository history was migrated to LFS, collaborators should either re-clone the repository or update their local `main` safely:

```bash
git fetch origin
git checkout main
git reset --hard origin/main
```

More info: https://git-lfs.github.com
