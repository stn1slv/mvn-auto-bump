# Maven Patch Version Auto-Increment Hook

This repository template provides a **per-repository configurable Git pre-commit hook** that automatically increments the **patch version** in your Maven `pom.xml` file using the [Maven Versions Plugin](https://www.mojohaus.org/versions/versions-maven-plugin/index.html).

It works seamlessly on both **macOS/Linux** and **Windows**, requires **no global configuration**, and uses the globally installed `mvn` binary (not the wrapper).


---

## 🚀 Features

- **Per-repository setup** – does not affect other Git repositories
- **Cross-platform** – tested on macOS, Linux, and Windows (Git Bash / PowerShell)
- **Automatic patch bump** – increments the patch part of the version (e.g., `1.2.3 → 1.2.4`)
- **No global installs required** – uses the system `mvn` binary
- **Easy enable/disable scripts** – simple one-line commands
- **Zero manual intervention** – version updates happen automatically on commit

---

## 📋 Table of Contents

- [Folder Structure](#-folder-structure)
- [Pre-commit Hook](#%EF%B8%8F-pre-commit-hook)
- [Quick Start](#-quick-start)
- [How It Works](#-how-it-works)
- [Uninstall](#-uninstall)
- [Requirements](#-requirements)

---

## 📁 Folder Structure

```
.
├── .githooks/
│   └── pre-commit           # The actual pre-commit hook script
├── version-hook.sh          # Enable/disable script for macOS/Linux
└── version-hook.ps1         # Enable/disable script for Windows
```

---

## ⚙️ Pre-commit Hook

### `.githooks/pre-commit`

This script runs automatically on each commit and bumps the patch version in `pom.xml`.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Only run when pom.xml exists at repo root
if [ ! -f "pom.xml" ]; then
  exit 0
fi

# Optional safety: do nothing if this commit already staged pom.xml changes.
# Comment this block out if you truly want to bump on every single commit no matter what.
if git diff --cached --name-only | grep -qx "pom.xml"; then
  # If pom.xml is already staged, do not auto-bump to avoid surprising extra changes.
  exit 0
fi

# Every tracked pom.xml: the root one and those of the modules
POMS=':(glob)**/pom.xml'

# The bump stages whole files, so edits that were left out of this commit would get into it.
unstaged="$(git diff --name-only -- "$POMS")"
if [ -n "$unstaged" ]; then
  echo "pre-commit: version not bumped, these files have unstaged changes:" >&2
  echo "$unstaged" | sed 's/^/  /' >&2
  exit 0
fi

# Bump patch version without -SNAPSHOT
mvn -q build-helper:parse-version versions:set \
  -DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.minorVersion}.\${parsedVersion.nextIncrementalVersion} \
  -DgenerateBackupPoms=false
mvn -q versions:commit

# Stage every pom.xml that the bump changed. In a multi-module project this includes the modules.
git add -u -- "$POMS"

# Continue the commit
exit 0
```

---

## 🚀 Quick Start

### macOS / Linux

Use `version-hook.sh` to enable or disable the hook:

```bash
# Enable the pre-commit hook in this repository
./version-hook.sh enable

# Disable the pre-commit hook in this repository
./version-hook.sh disable
```

This command sets (or unsets) `core.hooksPath` to `.githooks` in the local Git config for this repository.

### Windows

Use `version-hook.ps1` (run in PowerShell):

```powershell
# Enable the pre-commit hook
./version-hook.ps1 enable

# Disable the pre-commit hook
./version-hook.ps1 disable
```

---

## 🧠 How It Works

1. **On commit**: When you run `git commit`, the `.githooks/pre-commit` script executes automatically.

2. **Version check**: If `pom.xml` exists at the repo root, is not already staged, and no `pom.xml` in the repository has unstaged changes:
   - Maven increments the patch version using the Versions Plugin:
     ```bash
     mvn build-helper:parse-version versions:set \
       -DnewVersion=${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}
     ```
   - Every updated `pom.xml` is automatically staged for the commit. In a multi-module project this includes the `pom.xml` files of the modules.

   If a `pom.xml` has unstaged changes, the hook prints their names and the commit continues without a new version. Otherwise these changes would get into the commit. To bump the version, stash or discard them and commit again.

3. **Commit proceeds**: The commit completes with the updated version.

### Example

| Before commit | After commit |
|---------------|--------------|
| `<version>1.4.6</version>` | `<version>1.4.7</version>` |

---

## ❌ What It Does NOT Do

- ✗ Does not modify any global Git settings
- ✗ Does not block manual edits to `pom.xml` (developers can still edit versions manually)
- ✗ Does not add the hook automatically — each developer must enable it with one command
- ✗ Does not affect other repositories on your system

---

## 🧹 Uninstall

To fully disable and remove the hook:

```bash
# Unset the hooks path
git config --unset core.hooksPath

# Remove the hooks directory
rm -rf .githooks
```

Or simply run the disable script:

```bash
./version-hook.sh disable    # macOS/Linux
./version-hook.ps1 disable   # Windows
```

---

## ✅ Requirements

- **Git** ≥ 2.13
- **Maven** ≥ 3.6 (must be available on `PATH`)
- **Operating System**: macOS, Linux (bash), or Windows (PowerShell / Git Bash)

---

## 💡 Tips

- **Bypass the hook for a single commit**: Use `git commit --no-verify` to skip the pre-commit hook.
- **Check current hook status**: Run `git config --get core.hooksPath` to see if hooks are enabled.
- **Test the hook**: Make a dummy change and commit to see the version increment in action.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests to improve this template.
