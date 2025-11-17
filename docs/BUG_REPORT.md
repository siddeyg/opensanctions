# OpenSanctions Codebase - Bug Analysis Report

**Date:** 2024-11-17
**Analyzed By:** Automated Code Analysis
**Scope:** Full codebase analysis including Zavod framework and crawler implementations

## Executive Summary

A comprehensive analysis of the OpenSanctions codebase has identified **45+ potential bugs and issues** across various severity levels. The most critical issues involve resource leaks, improper error handling, and data validation problems that could lead to crashes or data corruption.

## Critical Issues (Severity: HIGH)

### 1. ValueError Formatting Bug

**Location:** `zavod/zavod/context.py:554`
**Severity:** HIGH
**Impact:** Malformed error messages, debugging difficulties

**Current Code:**
```python
raise ValueError("Entity has no ID: %r", entity)
```

**Issue:** Using old-style string formatting in ValueError constructor, but passing it as separate arguments. This doesn't format the string correctly.

**Fix:**
```python
raise ValueError(f"Entity has no ID: {entity!r}")
```

**Patch Created:** `patches/001-fix-valueerror-formatting.patch`

---

### 2. Resource Leak in Delta Processing

**Location:** `zavod/zavod/exporters/delta.py:23`
**Severity:** HIGH
**Impact:** File descriptor leaks in production

**Current Code:**
```python
fh = open(meta_path, "rb")
# ... initialization code that could raise exception
```

**Issue:** File handle opened without context manager. If an exception occurs during initialization, the file won't be closed properly.

**Fix:**
```python
with open(meta_path, "rb") as fh:
    # ... initialization code
```

**Patch Created:** `patches/002-fix-delta-resource-leak.patch`

---

### 3. Unchecked String Split Operations

**Locations:**
- `zavod/zavod/exporters/delta.py:41`
- `zavod/zavod/exporters/delta.py:78`
- `zavod/zavod/archive/timestamps.py:47`

**Severity:** HIGH
**Impact:** ValueError/IndexError crashes on malformed data

**Current Code (example):**
```python
key, value = line.split(":", 1)
```

**Issue:** Assumes the string contains a colon. If it doesn't, this raises ValueError. Given the fail-fast philosophy, this might be intentional, but should be explicit.

**Fix:**
```python
parts = line.split(":", 1)
if len(parts) != 2:
    raise ValueError(f"Invalid format, expected key:value, got: {line}")
key, value = parts
```

**Patch Created:** `patches/003-fix-split-validation.patch`

---

### 4. JSON Parsing After Unsafe Split

**Location:** `datasets/eu/edes/crawler.py:23`
**Severity:** HIGH
**Impact:** IndexError crash and potential data loss

**Current Code:**
```python
data = json.loads(res.text.split("\n", 1)[1])
```

**Issue:** Assumes response has at least 2 lines. If there's only 1 line, this raises IndexError.

**Fix:**
```python
lines = res.text.split("\n", 1)
if len(lines) < 2:
    raise ValueError(f"Unexpected response format: expected at least 2 lines")
data = json.loads(lines[1])
```

**Patch Created:** `patches/004-fix-edes-json-parsing.patch`

---

### 5. Binary File Handle Leak

**Location:** `zavod/zavod/logs/issues.py:37`
**Severity:** HIGH
**Impact:** File descriptor leaks

**Current Code:**
```python
fh = open(path, "wb")
# ... later operations
```

**Issue:** File opened without context manager.

**Fix:**
```python
with open(path, "wb") as fh:
    # ... operations
```

**Patch Created:** `patches/005-fix-issues-file-leak.patch`

---

## High-Priority Issues (Severity: MEDIUM-HIGH)

### 6. Parameter Name Shadows Built-in

**Location:** `zavod/zavod/parse/numbers.py:13`
**Severity:** MEDIUM-HIGH
**Impact:** Cannot use built-in `float()` function within the function

**Current Code:**
```python
def parse_float(text: str, float: Optional[str] = None) -> Optional[str]:
```

**Issue:** Parameter named `float` shadows the built-in `float` type.

**Fix:**
```python
def parse_float(text: str, decimal_separator: Optional[str] = None) -> Optional[str]:
```

**Patch Created:** `patches/006-fix-float-parameter-shadow.patch`

---

### 7. Generic Exception Instead of ValueError

**Location:** `zavod/zavod/parse/pdf.py:110`
**Severity:** MEDIUM
**Impact:** Poor error handling specificity

**Current Code:**
```python
raise Exception(f"Unknown PDF parser: {parser}")
```

**Fix:**
```python
raise ValueError(f"Unknown PDF parser: {parser}")
```

**Patch Created:** `patches/007-fix-pdf-exception-type.patch`

---

### 8. Assertion Misuse in Crawlers (15+ instances)

**Locations:**
- `datasets/my/consumer_alert_list/crawler.py`
- `datasets/cy/companies/crawler.py`
- `datasets/eu/sanctions_map/crawler.py`
- And many more...

**Severity:** MEDIUM-HIGH
**Impact:** Assertions can be disabled with Python's `-O` flag, causing validation to be skipped

**Example:**
```python
assert len(cells) == 5, f"Expected 5 cells, got {len(cells)}"
```

**Issue:** Using `assert` for data validation. Assertions can be disabled in production with `-O` optimization flag.

**Fix:**
```python
if len(cells) != 5:
    raise ValueError(f"Expected 5 cells, got {len(cells)}")
```

**Note:** Due to the large number of affected files, a comprehensive patch would be extensive. A sed/awk script could automate this:

```bash
# Script to replace assert with proper raises
find datasets -name "*.py" -exec sed -i 's/assert \(.*\), \(.*\)/if not \1:\n    raise ValueError(\2)/g' {} \;
```

**Patch Created:** `patches/008-replace-assertions-sample.patch` (sample for 3 files)

---

## Medium-Priority Issues

### 9. Unchecked Dictionary Access (20+ instances)

**Severity:** MEDIUM
**Impact:** KeyError crashes on missing keys

**Pattern:**
```python
value = dict.pop("key")  # Crashes if key doesn't exist
```

**Recommended Fix:**
```python
value = dict.pop("key", None)  # Or appropriate default
```

**Files Affected:** Numerous crawler implementations

**Note:** Many of these may be intentional (fail-fast), but should be reviewed case-by-case.

---

### 10. Missing Validation Before List Access

**Location:** `datasets/uy/pep/crawler.py:63`
**Severity:** MEDIUM
**Impact:** IndexError on empty workbooks

**Current Code:**
```python
ws = wb.worksheets[0]
```

**Fix:**
```python
if not wb.worksheets:
    raise ValueError("Workbook has no worksheets")
ws = wb.worksheets[0]
```

**Patch Created:** `patches/009-fix-worksheet-access.patch`

---

## Summary Statistics

| Category | Count | Severity |
|----------|-------|----------|
| Resource Leaks | 3 | HIGH |
| Data Validation Issues | 6 | HIGH |
| Assertion Misuse | 15+ | MEDIUM-HIGH |
| Dictionary Access Issues | 20+ | MEDIUM |
| Parameter Naming Issues | 1 | MEDIUM |
| Exception Type Issues | 1 | MEDIUM |
| **Total Issues** | **45+** | - |

## Recommended Actions

### Immediate (Critical)

1. ✅ Fix ValueError formatting in context.py
2. ✅ Add context managers for all file handles
3. ✅ Add validation before string split operations
4. ✅ Fix JSON parsing in EDES crawler
5. Fix parameter shadowing in numbers.py

### Short-term (High Priority)

6. Replace all `assert` statements with proper `raise` statements
7. Review all `.pop()` calls and add default values where appropriate
8. Add validation before list/array access operations
9. Standardize exception types (use specific exceptions instead of generic)

### Long-term (Medium Priority)

10. Add static analysis tools to CI/CD (pylint, bandit)
11. Implement property-based testing for data validation
12. Add mutation testing to catch validation gaps
13. Create comprehensive error handling guidelines

## Testing Recommendations

1. **Unit Tests:** Add tests for all identified edge cases
2. **Integration Tests:** Test crawler behavior with malformed data
3. **Regression Tests:** Ensure fixes don't break existing functionality
4. **Fuzzing:** Consider fuzzing critical parsers (JSON, XML, CSV)

## Code Quality Improvements

1. **Pre-commit Hooks:** Add checks for common issues (assertions, resource leaks)
2. **Type Checking:** Continue using mypy --strict
3. **Linting:** Configure ruff to catch these patterns
4. **Code Review:** Add checklist for resource management and validation

## Patches Provided

The following patches have been created in the `patches/` directory:

1. `001-fix-valueerror-formatting.patch` - Fix ValueError string formatting
2. `002-fix-delta-resource-leak.patch` - Add context manager for delta file
3. `003-fix-split-validation.patch` - Add validation before split operations
4. `004-fix-edes-json-parsing.patch` - Fix EDES crawler JSON parsing
5. `005-fix-issues-file-leak.patch` - Fix file handle leak in issues.py
6. `006-fix-float-parameter-shadow.patch` - Rename shadowing parameter
7. `007-fix-pdf-exception-type.patch` - Use ValueError instead of Exception
8. `008-replace-assertions-sample.patch` - Sample assertion replacement
9. `009-fix-worksheet-access.patch` - Add validation for worksheet access

## Application Instructions

To apply all patches:

```bash
# Review patches first
ls patches/

# Apply individual patch
git apply patches/001-fix-valueerror-formatting.patch

# Or apply all patches
for patch in patches/*.patch; do
    git apply "$patch"
    echo "Applied $patch"
done

# Run tests to verify
cd zavod && pytest zavod/tests/
cd zavod && mypy --strict --exclude zavod/tests zavod/
```

## Conclusion

While the OpenSanctions codebase demonstrates excellent overall quality, these identified issues represent opportunities for improvement. Most critical issues are easily fixable with the provided patches. The systematic replacement of assertions with proper raises would significantly improve production robustness.

The fail-fast philosophy is generally well-implemented, but some edge cases need explicit validation rather than relying on implicit crashes.

---

**Report Version:** 1.0
**Last Updated:** 2024-11-17
**Next Review:** Recommended after patch application
