# Orionsbelt Project Review & Enhancement Suggestions

## Project Summary

Orionsbelt is a collection of shell script tools and configurations for Debian-based seedbox systems. It provides thin wrapper scripts around rclone operations (copy, move, sync, dedupe), a system benchmarking tool, and a few utility scripts. The wrapper scripts fetch and execute remote scripts from GitHub at runtime.

---

## Current State Assessment

### Strengths
- **Consistent wrapper pattern** - All rclone scripts follow the same structure
- **Clean separation** - Each operation has its own script
- **Centralized config** - Remote execution allows updating behavior without modifying local files
- **Appropriate tech choice** - Bash is the right tool for system-level seedbox operations

### Issues Identified

| Category | Severity | Description |
|----------|----------|-------------|
| Security | High | `curl \| bash` pattern with no integrity verification |
| Error handling | High | No validation of arguments, curl failures, or exit codes |
| Documentation | Medium | README is 3 lines; no usage instructions |
| Testing | Medium | No automated tests or linting |
| Maintenance | Medium | No CI/CD; last commit was 2018 |
| Code quality | Low | Inconsistent indentation in Bench.sh; copy-paste comments |
| Configuration | Low | Hardcoded URLs; no way to override settings |

---

## Enhancement Suggestions

### 1. Security: Add Integrity Checks for Remote Script Execution

**Problem:** Every rclone wrapper downloads and pipes remote code directly into bash with no verification. This is vulnerable to man-in-the-middle attacks and compromised upstream repositories.

**Suggestion:** Add checksum verification before executing fetched scripts.

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_URL="https://raw.githubusercontent.com/The-OMG/rclone_tools/master/rclone_copy.sh"
EXPECTED_SHA256="<known-hash>"

tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT

if ! curl -fsSL "$SCRIPT_URL" -o "$tmpfile"; then
    echo "Error: Failed to download script" >&2
    exit 1
fi

actual_hash=$(sha256sum "$tmpfile" | awk '{print $1}')
if [ "$actual_hash" != "$EXPECTED_SHA256" ]; then
    echo "Error: Script integrity check failed" >&2
    exit 1
fi

bash "$tmpfile" "$@"
```

**Alternative:** Bundle the remote scripts locally as git submodules so they can be audited and pinned to specific commits.

---

### 2. Error Handling: Validate Inputs and Check Exit Codes

**Problem:** Scripts silently fail if curl encounters network issues (the `-s` flag suppresses errors), and no argument validation is performed.

**Suggestion for rclone wrappers:**

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ $# -lt 2 ]; then
    echo "Usage: $(basename "$0") <source> <destination>" >&2
    exit 1
fi

if ! command -v curl &>/dev/null; then
    echo "Error: curl is required but not installed" >&2
    exit 1
fi

curl -fsS https://raw.githubusercontent.com/The-OMG/rclone_tools/master/rclone_copy.sh | bash /dev/stdin "$1" "$2"
```

Key changes:
- `set -euo pipefail` to catch errors
- Argument count validation with usage message
- Dependency check for curl
- Use `-f` (fail on HTTP errors) and `-S` (show errors) instead of just `-s`

---

### 3. Documentation: Expand README with Usage and Installation

**Problem:** The README contains only a project title and one-line description. There are no installation instructions, usage examples, prerequisites, or script descriptions.

**Suggestion:** Expand README.md to include:

- **Prerequisites** - List required tools (rclone, curl, wget, bash 4+)
- **Installation** - Clone instructions and PATH setup
- **Script reference** - Table of scripts with purpose and arguments
- **Usage examples** - Real command examples for each wrapper
- **Configuration** - How to set up rclone remotes
- **Benchmark tool** - Document all flags (-sys, -io, -6, -46, etc.)

---

### 4. Code Quality: Add ShellCheck Linting

**Problem:** No static analysis is performed on the shell scripts. Issues like unquoted variables, missing error handling, and inconsistent style go undetected.

**Suggestion:**
- Add a `shellcheck` step that can be run manually or in CI
- Fix existing issues (Bench.sh has many unquoted variables like `$HOME/bench.log` which should be `"$HOME/bench.log"`)
- Add a `.shellcheckrc` to configure project-wide settings

---

### 5. Configuration: Support Environment Variables and Config Files

**Problem:** All URLs and settings are hardcoded. Users cannot customize behavior without editing scripts.

**Suggestion:** Add a configuration file that wrappers source at startup:

```bash
# ~/.config/orionsbelt/config
RCLONE_TOOLS_BASE_URL="https://raw.githubusercontent.com/The-OMG/rclone_tools/master"
RCLONE_EXTRA_FLAGS=""
BENCH_LOG_DIR="$HOME"
```

Each script would source this with a fallback:

```bash
CONFIG_FILE="${XDG_CONFIG_HOME:-$HOME/.config}/orionsbelt/config"
[ -f "$CONFIG_FILE" ] && source "$CONFIG_FILE"
RCLONE_TOOLS_BASE_URL="${RCLONE_TOOLS_BASE_URL:-https://raw.githubusercontent.com/The-OMG/rclone_tools/master}"
```

---

### 6. Project Structure: Reorganize File Layout

**Problem:** Scripts are in the repo root with no consistent naming. `Benchmark Tool/` uses spaces in the directory name (problematic for shell scripts). `rootless-plexdrive.sh` is documentation pretending to be a script.

**Suggested structure:**

```
orionsbelt/
├── bin/
│   ├── rclone-copy
│   ├── rclone-move
│   ├── rclone-sync
│   ├── rclone-dedupe
│   └── rclone-copy-noinput
├── benchmark/
│   └── bench.sh
├── utils/
│   └── deezbeezkneez
├── docs/
│   └── rootless-plexdrive.md    # Convert to actual docs
├── install.sh                    # Optional installer script
├── .shellcheckrc
├── .gitignore
└── README.md
```

Benefits:
- `bin/` directory can be added to PATH easily
- No spaces in directory names
- Documentation separated from scripts
- Clean separation of concerns

---

### 7. CI/CD: Add GitHub Actions Workflow

**Problem:** No automated checks. The README references a Travis CI badge from a different repo (youtube-dl), but no CI config exists.

**Suggestion:** Add `.github/workflows/lint.yml`:

```yaml
name: Lint
on: [push, pull_request]
jobs:
  shellcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run ShellCheck
        uses: ludeeus/action-shellcheck@master
        with:
          scandir: '.'
```

---

### 8. Bench.sh: Modernize the Benchmark Tool

**Problem:** Bench.sh (315 lines) is the largest file in the project and has several issues:
- Inconsistent indentation (mix of tabs and spaces)
- Unquoted variables throughout
- Hardcoded speed test URLs (many are likely stale after 8+ years)
- Repetitive `| tee -a $HOME/bench.log` on every line
- No timeout on wget calls (could hang indefinitely)
- Uses `rm -rf` without safeguards

**Suggestions:**
- Add a logging helper function to eliminate `| tee -a` repetition
- Add `--timeout=30` to all wget calls
- Quote all variable expansions
- Verify speed test URLs are still active (many test file endpoints go offline)
- Normalize indentation to consistent tabs or spaces
- Add a `--json` output option for machine-readable results

---

### 9. .gitignore: Update for Shell Script Projects

**Problem:** Current .gitignore only excludes `/.vs` (Visual Studio), which is irrelevant for a shell script project.

**Suggestion:** Replace with entries relevant to this project:

```gitignore
# Editor files
/.vs
*.swp
*.swo
*~
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db

# Logs and temp files
*.log
bench.log
test_*

# Credentials (never commit these)
.env
*.pem
*.key
rclone.conf
```

---

### 10. Fix rootless-plexdrive.sh

**Problem:** This file has a bash shebang but contains plain text documentation, not executable code. It will produce errors if run.

**Suggestion:** Either:
- Convert it to a proper markdown doc (`docs/rootless-plexdrive.md`)
- Or make it a functional script that actually installs/configures plexdrive

---

### 11. Fix Incorrect Comments in rclone_move and rclone_sync

**Problem:** Both `rclone_move` and `rclone_sync` have the comment `# Purpose: Use the same settings every time when copying with rclone.` -- this is copy-pasted from `rclone_copy` and doesn't describe their actual operations.

**Fix:**
- `rclone_move`: Change to `# Purpose: Use the same settings every time when moving with rclone.`
- `rclone_sync`: Change to `# Purpose: Use the same settings every time when syncing with rclone.`

---

### 12. Add a LICENSE File

**Problem:** No license file exists in the repository. Bench.sh references GPL 3.0 for its portion, but the project as a whole has no declared license. This creates legal ambiguity for anyone wanting to use or contribute to the project.

**Suggestion:** Add a LICENSE file. Given that Bench.sh is already GPL 3.0, using GPL 3.0 for the entire project would be the most compatible choice.

---

## Priority Order for Implementation

1. **Fix incorrect comments** in rclone_move/rclone_sync (trivial, immediate)
2. **Add error handling** to wrapper scripts (high impact, low effort)
3. **Expand README** with usage docs (high impact, medium effort)
4. **Update .gitignore** (low effort, immediate)
5. **Add LICENSE** (low effort, important for open source)
6. **Fix rootless-plexdrive.sh** (low effort)
7. **Add configuration file support** (medium effort)
8. **Reorganize project structure** (medium effort, breaking change)
9. **Add ShellCheck + CI** (medium effort)
10. **Add integrity checks** for remote execution (medium effort)
11. **Modernize Bench.sh** (high effort, most code change)
