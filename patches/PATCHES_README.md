# OpenSanctions Bug Fixes - Patches

This directory contains patches for bugs identified in the codebase analysis conducted on 2024-11-17.

## Overview

These patches address critical and high-priority bugs found during comprehensive code analysis. Each patch is independent and can be applied separately.

## Patch List

### Critical Issues

1. **001-valueerror-formatting.patch**
   - **File:** `zavod/zavod/context.py`
   - **Issue:** Incorrect ValueError string formatting
   - **Impact:** Malformed error messages
   - **Status:** Ready to apply

2. **002-edes-json-parsing.patch**
   - **File:** `datasets/eu/edes/crawler.py`
   - **Issue:** Unsafe JSON parsing after split
   - **Impact:** Potential IndexError crash
   - **Status:** Ready to apply

3. **003-numbers-parameter-shadow.patch**
   - **File:** `zavod/zavod/parse/numbers.py`
   - **Issue:** Parameter name shadows built-in `float`
   - **Impact:** Cannot use float() function inside function
   - **Status:** Ready to apply

### High Priority Issues

4. **004-pdf-exception-type.patch**
   - **File:** `zavod/zavod/parse/pdf.py`
   - **Issue:** Generic Exception instead of ValueError
   - **Impact:** Poor error handling specificity
   - **Status:** Ready to apply

5. **005-assertions-to-raises.patch**
   - **Files:** Multiple crawler files
   - **Issue:** Using assert for validation (can be disabled with -O)
   - **Impact:** Validation bypassed in optimized mode
   - **Status:** Sample patch (3 files shown, pattern for others)

## Application Instructions

### Before Applying Patches

1. Ensure you're on the correct branch:
   ```bash
   git status
   ```

2. Ensure working directory is clean:
   ```bash
   git stash  # if you have uncommitted changes
   ```

3. Review the full bug report:
   ```bash
   cat docs/BUG_REPORT.md
   ```

### Applying Individual Patches

```bash
# Test if patch applies cleanly (dry-run)
git apply --check patches/001-valueerror-formatting.patch

# Apply the patch
git apply patches/001-valueerror-formatting.patch

# Verify the change
git diff
```

### Applying All Patches

```bash
# Apply all patches in order
for patch in patches/00*.patch; do
    echo "Applying $patch..."
    git apply "$patch"
    if [ $? -eq 0 ]; then
        echo "✓ Successfully applied $patch"
    else
        echo "✗ Failed to apply $patch"
        exit 1
    fi
done
```

### After Applying Patches

1. **Run Tests:**
   ```bash
   cd zavod
   pytest zavod/tests/
   ```

2. **Type Check:**
   ```bash
   cd zavod
   mypy --strict --exclude zavod/tests zavod/
   ```

3. **Lint:**
   ```bash
   ruff check zavod/
   ```

4. **Review Changes:**
   ```bash
   git diff
   ```

5. **Commit:**
   ```bash
   git add -A
   git commit -m "Fix critical bugs identified in code analysis

   - Fix ValueError formatting in context.py
   - Fix unsafe JSON parsing in EDES crawler
   - Fix parameter shadowing in numbers.py
   - Replace generic Exception with ValueError in PDF parser
   - Replace assertions with proper raises (sample)

   See docs/BUG_REPORT.md for full analysis."
   ```

## Patch Format

All patches are in unified diff format and can be applied with:
- `git apply` (recommended)
- `patch -p1 < patchfile`

## Testing After Patches

Each patch should be tested individually:

```bash
# Apply patch
git apply patches/001-valueerror-formatting.patch

# Test affected module
cd zavod
pytest zavod/tests/test_context.py -v

# If tests pass, move to next patch
```

## Rollback

If a patch causes issues:

```bash
# Rollback specific file
git checkout HEAD -- path/to/file

# Or rollback all changes
git reset --hard HEAD
```

## Notes

- These patches were generated from automated code analysis
- Manual review of each change is recommended before production deployment
- Some patches may require adjustments based on recent code changes
- The assertions patch (005) is a sample; full implementation requires more extensive changes

## Related Documentation

- **Full Bug Report:** `docs/BUG_REPORT.md`
- **Architecture:** `docs/ARCHITECTURE.md`
- **Developer Guide:** `docs/DEVELOPER_GUIDE.md`

## Support

For questions or issues with these patches:
1. Review the bug report for context
2. Check if tests pass after application
3. Consult the development team

---

**Created:** 2024-11-17
**Version:** 1.0
**Patches Count:** 5
