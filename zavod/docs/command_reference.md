# Command Reference

Complete reference for all `zavod` CLI commands with detailed usage examples.

## Table of Contents

1. [Core Commands](#core-commands)
2. [Data Pipeline Commands](#data-pipeline-commands)
3. [Validation Commands](#validation-commands)
4. [Integration Commands](#integration-commands)
5. [Development Commands](#development-commands)
6. [Advanced Usage](#advanced-usage)

---

## Core Commands

### zavod crawl

Extract data from a source and emit entities.

**Synopsis:**

```bash
zavod crawl [OPTIONS] DATASET_PATH
```

**Arguments:**

- `DATASET_PATH` - Path to dataset YAML configuration file

**Options:**

- `--debug` - Enable verbose debug logging
- `--clear` - Clear cached resources before running
- `--dry-run` - Parse data without emitting entities (validation mode)
- `--latest` - Mark this crawl version as latest
- `--force` - Force crawl even if source hasn't changed

**Examples:**

```bash
# Basic crawl
zavod crawl datasets/us/ofac/us_ofac_sdn.yml

# Crawl with debug output
zavod --debug crawl datasets/us/ofac/us_ofac_sdn.yml

# Clear cache and re-download all resources
zavod crawl --clear datasets/us/ofac/us_ofac_sdn.yml

# Dry run to test crawler without saving data
zavod crawl --dry-run datasets/us/ofac/us_ofac_sdn.yml

# Crawl and mark as latest version
zavod crawl --latest datasets/us/ofac/us_ofac_sdn.yml

# Combine options
zavod --debug crawl --clear --latest datasets/us/ofac/us_ofac_sdn.yml
```

**Output Location:**

```
data/datasets/{dataset_name}/
├── entities.ftm.json      # FtM entities (primary output)
├── index.json             # Dataset metadata
├── issues.log             # Warnings and errors (JSON lines)
├── statistics.json        # Crawl statistics
└── [cached resources]     # Source data files
```

**Exit Codes:**

- `0` - Success
- `1` - Crawl error
- `2` - Validation error (assertions failed)

**Common Workflows:**

```bash
# Development: Clear cache and debug
zavod --debug crawl --clear datasets/example/dataset.yml

# Production: Standard crawl with latest flag
zavod crawl --latest datasets/example/dataset.yml

# Testing: Dry run to validate crawler logic
zavod crawl --dry-run datasets/example/dataset.yml

# Debugging: Enable debug for specific crawler
ZAVOD_LOG_LEVEL=DEBUG zavod crawl datasets/example/dataset.yml
```

---

### zavod validate

Validate crawler output against configured assertions.

**Synopsis:**

```bash
zavod validate [OPTIONS] DATASET_PATH
```

**Arguments:**

- `DATASET_PATH` - Path to dataset YAML configuration file

**Options:**

- `--debug` - Enable verbose debug logging

**Examples:**

```bash
# Validate dataset output
zavod validate datasets/us/ofac/us_ofac_sdn.yml

# Validate with debug output
zavod --debug validate datasets/us/ofac/us_ofac_sdn.yml

# Validate all datasets (bash loop)
for dataset in datasets/*/*.yml; do
    zavod validate "$dataset"
done
```

**Validation Checks:**

1. **Entity Count Assertions:**
   ```yaml
   # In dataset.yml
   assertions:
     min:
       schema_entities:
         Person: 100
         Organization: 50
     max:
       schema_entities:
         Person: 1000
   ```

2. **Country Coverage:**
   ```yaml
   assertions:
     min:
       country_entities:
         US: 50
         RU: 30
   ```

3. **Statement Integrity:**
   - All entities have required properties
   - No orphaned relationships
   - Valid property types

**Output:**

```
Validating dataset: us_ofac_sdn
✓ Entity count checks passed
✓ Schema distribution within bounds
  - Person: 8,456 (min: 6,245, max: 14,690)
  - Organization: 6,778 (min: 7,330, max: N/A) [WARNING]
✓ No orphaned relationships
✓ All required properties present

Validation complete: 3 passed, 1 warning
```

---

### zavod export

Generate output files in various formats.

**Synopsis:**

```bash
zavod export [OPTIONS] DATASET_PATH
```

**Arguments:**

- `DATASET_PATH` - Path to dataset YAML configuration file

**Options:**

- `--debug` - Enable verbose debug logging
- `--format FORMAT` - Export specific format (ftm, csv, statements, names, metadata)

**Examples:**

```bash
# Export all formats
zavod export datasets/us/ofac/us_ofac_sdn.yml

# Export only FtM JSON
zavod export --format ftm datasets/us/ofac/us_ofac_sdn.yml

# Export only CSV
zavod export --format csv datasets/us/ofac/us_ofac_sdn.yml

# Export with debug output
zavod --debug export datasets/us/ofac/us_ofac_sdn.yml
```

**Generated Files:**

```
data/datasets/{dataset_name}/
├── entities.ftm.json      # FtM JSON format
├── entities.csv           # Simplified CSV
├── statements.csv         # Statement-level data
├── names.txt              # Name index for search
└── index.json             # Dataset metadata
```

**Format Details:**

**1. FtM JSON (`entities.ftm.json`):**

```json
{
  "id": "ofac-person-12345",
  "schema": "Person",
  "properties": {
    "name": ["John Doe"],
    "birthDate": ["1970-01-01"],
    "nationality": ["US"]
  }
}
```

**2. Simplified CSV (`entities.csv`):**

```csv
id,schema,name,birth_date,nationality
ofac-person-12345,Person,John Doe,1970-01-01,US
```

**3. Statements CSV (`statements.csv`):**

```csv
entity_id,prop,schema,value,dataset,first_seen,last_seen
ofac-person-12345,name,Person,John Doe,us_ofac_sdn,2024-01-01,2024-11-18
ofac-person-12345,birthDate,Person,1970-01-01,us_ofac_sdn,2024-01-01,2024-11-18
```

**4. Names Index (`names.txt`):**

```
John Doe
JOHN DOE
Doe, John
```

**5. Metadata (`index.json`):**

```json
{
  "name": "us_ofac_sdn",
  "title": "US OFAC Specially Designated Nationals",
  "version": "2024-11-18",
  "entities": 15234,
  "updated": "2024-11-18T10:05:30Z"
}
```

---

### zavod publish

Upload dataset files to cloud storage (GCS/S3).

**Synopsis:**

```bash
zavod publish [OPTIONS] DATASET_PATH
```

**Arguments:**

- `DATASET_PATH` - Path to dataset YAML configuration file

**Options:**

- `--debug` - Enable verbose debug logging
- `--latest` - Update 'latest' symlinks to this version
- `--bucket BUCKET` - Override default bucket

**Environment Variables:**

```bash
# Google Cloud Storage
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json

# Amazon S3
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

**Examples:**

```bash
# Publish to configured archive
zavod publish datasets/us/ofac/us_ofac_sdn.yml

# Publish and update latest links
zavod publish --latest datasets/us/ofac/us_ofac_sdn.yml

# Publish to specific bucket
zavod publish --bucket my-custom-bucket datasets/us/ofac/us_ofac_sdn.yml

# Publish with debug output
zavod --debug publish datasets/us/ofac/us_ofac_sdn.yml
```

**Published Structure (GCS):**

```
gs://opensanctions-data/
├── datasets/
│   └── us_ofac_sdn/
│       ├── 2024-11-18/              # Versioned directory
│       │   ├── entities.ftm.json
│       │   ├── entities.csv
│       │   ├── statements.csv
│       │   ├── names.txt
│       │   └── index.json
│       └── latest/                   # Symlink to current version
│           ├── entities.ftm.json -> ../2024-11-18/entities.ftm.json
│           └── ...
```

**Output:**

```
Publishing dataset: us_ofac_sdn
Version: 2024-11-18

Uploading files:
✓ entities.ftm.json (2.5 MB)
✓ entities.csv (1.8 MB)
✓ statements.csv (4.2 MB)
✓ names.txt (0.3 MB)
✓ index.json (0.01 MB)

Updating latest links:
✓ latest/entities.ftm.json -> 2024-11-18/entities.ftm.json
✓ latest/entities.csv -> 2024-11-18/entities.csv

Publication complete!
Public URL: https://data.opensanctions.org/datasets/us_ofac_sdn/latest/
```

---

## Data Pipeline Commands

### zavod run

Execute complete pipeline: crawl + export + publish.

**Synopsis:**

```bash
zavod run [OPTIONS] DATASET_PATH
```

**Arguments:**

- `DATASET_PATH` - Path to dataset YAML configuration file

**Options:**

- `--debug` - Enable verbose debug logging
- `--clear` - Clear cached resources
- `--latest` - Mark as latest version
- `--skip-publish` - Skip publishing step

**Examples:**

```bash
# Full pipeline
zavod run datasets/us/ofac/us_ofac_sdn.yml

# Full pipeline with cache clearing
zavod run --clear datasets/us/ofac/us_ofac_sdn.yml

# Pipeline without publishing
zavod run --skip-publish datasets/us/ofac/us_ofac_sdn.yml

# Production run
zavod run --latest datasets/us/ofac/us_ofac_sdn.yml
```

**Pipeline Stages:**

```
1. Crawl
   ├── Fetch resources
   ├── Parse data
   ├── Generate entities
   └── Store statements

2. Validate
   ├── Check assertions
   └── Verify data integrity

3. Export
   ├── Generate FtM JSON
   ├── Generate CSV
   ├── Generate statements
   ├── Generate name index
   └── Generate metadata

4. Publish (optional)
   ├── Upload to cloud storage
   └── Update latest links
```

---

### zavod load-statements

Load statements from previous crawl (stateful operation).

**Synopsis:**

```bash
zavod load-statements [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Load statements for incremental update
zavod load-statements datasets/us/ofac/us_ofac_sdn.yml
```

**Use Case:**

Enables incremental crawling by loading previous statements:

```yaml
# In dataset.yml
load_statements: true
```

```python
# In crawler - entities retain history
def crawl(context: Context) -> None:
    # Previous entities automatically loaded
    # Only emit changed/new entities
    for row in data:
        entity = context.make("Person")
        entity.id = context.make_id(row["id"])
        # ... populate entity
        context.emit(entity)  # Merges with previous statements
```

---

## Validation Commands

### zavod check-assertions

Verify assertions without running full validation.

**Synopsis:**

```bash
zavod check-assertions [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Check entity count assertions
zavod check-assertions datasets/us/ofac/us_ofac_sdn.yml
```

---

## Integration Commands

### zavod dedupe

Run entity deduplication across datasets using Nomenklatura resolver.

**Synopsis:**

```bash
zavod dedupe [OPTIONS]
```

**Options:**

- `--resolver PATH` - Path to resolver configuration
- `--datasets PATTERN` - Dataset pattern to dedupe (glob)

**Examples:**

```bash
# Dedupe all datasets
zavod dedupe

# Dedupe specific datasets
zavod dedupe --datasets "datasets/us/*/*.yml"

# Use custom resolver
zavod dedupe --resolver ./resolver.json
```

**Deduplication Process:**

```
1. Load entities from multiple datasets
2. Generate candidate pairs (fuzzy name matching)
3. Score pairs using resolver rules
4. Merge duplicate entities
5. Update cross-references
```

**Resolver Configuration:**

```json
{
  "canonical": {
    "ofac-person-12345": ["eu-person-67890", "gb-person-54321"]
  },
  "rules": {
    "name_threshold": 0.85,
    "require_birthdate_match": true
  }
}
```

---

### zavod xref

Generate cross-references between entities across datasets.

**Synopsis:**

```bash
zavod xref [OPTIONS]
```

**Options:**

- `--datasets PATTERN` - Dataset pattern (glob)
- `--output PATH` - Output file for xrefs

**Examples:**

```bash
# Generate cross-references
zavod xref

# Cross-reference specific datasets
zavod xref --datasets "datasets/us/*/*.yml"

# Save to file
zavod xref --output xrefs.json
```

**Cross-Reference Output:**

```json
{
  "ofac-person-12345": {
    "matches": [
      {"dataset": "eu_fsf", "entity_id": "eu-person-67890", "score": 0.92},
      {"dataset": "gb_hmt", "entity_id": "gb-person-54321", "score": 0.88}
    ]
  }
}
```

---

### zavod enrich

Run enrichment pipeline to enhance entity data.

**Synopsis:**

```bash
zavod enrich [OPTIONS] DATASET_PATH
```

**Options:**

- `--enricher NAME` - Specific enricher to run
- `--debug` - Enable debug logging

**Examples:**

```bash
# Run all enrichers
zavod enrich datasets/us/ofac/us_ofac_sdn.yml

# Run specific enricher
zavod enrich --enricher wikidata datasets/us/ofac/us_ofac_sdn.yml
```

**Available Enrichers:**

- `wikidata` - Match entities to Wikidata
- `opencorporates` - Enrich company data
- `worldbank` - Add World Bank sanctions
- `custom` - Run custom enrichment logic

---

## Development Commands

### zavod test-crawler

Test a crawler without full execution.

**Synopsis:**

```bash
zavod test-crawler [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Test crawler logic
zavod test-crawler datasets/example/dataset.yml

# Test with sample data
zavod test-crawler --sample 10 datasets/example/dataset.yml
```

---

### zavod stats

Generate statistics for a dataset.

**Synopsis:**

```bash
zavod stats [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Generate statistics
zavod stats datasets/us/ofac/us_ofac_sdn.yml

# Statistics for all datasets
for dataset in datasets/*/*.yml; do
    zavod stats "$dataset"
done
```

**Statistics Output:**

```json
{
  "dataset": "us_ofac_sdn",
  "entities": {
    "total": 15234,
    "by_schema": {
      "Person": 8456,
      "Organization": 6778
    },
    "by_country": {
      "US": 2345,
      "RU": 1890,
      "CN": 1234
    }
  },
  "statements": {
    "total": 234567,
    "by_prop": {
      "name": 15234,
      "birthDate": 8456,
      "address": 12345
    }
  },
  "coverage": {
    "start": "2015-12-05",
    "end": "2024-11-18",
    "updates": 2845
  }
}
```

---

### zavod summarize

Generate human-readable summary of dataset.

**Synopsis:**

```bash
zavod summarize [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Generate summary
zavod summarize datasets/us/ofac/us_ofac_sdn.yml
```

**Summary Output:**

```
Dataset: US OFAC Specially Designated Nationals (SDN) List
Version: 2024-11-18
Entities: 15,234

Breakdown by Schema:
  Person:        8,456 (55.5%)
  Organization:  6,778 (44.5%)

Breakdown by Country:
  US: 2,345 (15.4%)
  RU: 1,890 (12.4%)
  CN: 1,234 (8.1%)
  [... 143 more countries]

Sanctions Programs:
  US-OFAC-SDN:   8,234 entities
  US-CUBA:       2,345 entities
  US-IRAN:       1,890 entities

Last Updated: 2024-11-18 10:05:30 UTC
Update Frequency: Every 2 hours
```

---

## Advanced Usage

### Batch Processing

**Process multiple datasets:**

```bash
# Sequential processing
for dataset in datasets/us/*/*.yml; do
    zavod run "$dataset"
done

# Parallel processing (GNU parallel)
find datasets/ -name "*.yml" | \
    parallel -j 4 zavod run {}

# Selective processing (modified datasets)
git diff --name-only HEAD~1 | \
    grep "datasets/.*\.yml$" | \
    xargs -I {} zavod run {}
```

### Environment Configuration

**Development environment:**

```bash
export ZAVOD_DATA_PATH=./data
export ZAVOD_LOG_LEVEL=DEBUG
export ZAVOD_CACHE_DAYS=7

zavod --debug crawl datasets/example/dataset.yml
```

**Production environment:**

```bash
export ZAVOD_DATA_PATH=/data/opensanctions
export ZAVOD_LOG_LEVEL=INFO
export GOOGLE_APPLICATION_CREDENTIALS=/credentials/gcs.json
export DATABASE_URL=postgresql://user:pass@db:5432/opensanctions

zavod run --latest datasets/example/dataset.yml
```

### Cron Jobs

**Daily updates:**

```cron
# /etc/cron.d/opensanctions
0 */2 * * * opensanctions cd /app && zavod run --latest datasets/us/ofac/us_ofac_sdn.yml
0 0 * * * opensanctions cd /app && zavod dedupe
0 1 * * * opensanctions cd /app && zavod xref
```

### Docker Usage

**Run in container:**

```bash
# Basic crawl
docker run -v $(pwd)/data:/data \
    opensanctions:latest \
    zavod crawl datasets/us/ofac/us_ofac_sdn.yml

# Full pipeline
docker run -v $(pwd)/data:/data \
    -e GOOGLE_APPLICATION_CREDENTIALS=/credentials/gcs.json \
    -v $(pwd)/credentials:/credentials \
    opensanctions:latest \
    zavod run --latest datasets/us/ofac/us_ofac_sdn.yml
```

### Error Handling

**Check for errors:**

```bash
# Run crawler and check exit code
if zavod crawl datasets/example/dataset.yml; then
    echo "Crawl successful"
else
    echo "Crawl failed with exit code $?"
    cat data/datasets/example/issues.log | grep '"level":"error"'
    exit 1
fi
```

**Parse issues log:**

```bash
# Count warnings and errors
cat data/datasets/example/issues.log | \
    jq -r '.level' | \
    sort | uniq -c

# Extract specific error types
cat data/datasets/example/issues.log | \
    jq 'select(.level=="error") | .message' -r

# Filter by entity
cat data/datasets/example/issues.log | \
    jq 'select(.entity_id=="ofac-person-12345")'
```

### Performance Tuning

**Optimize cache:**

```bash
# Pre-warm cache
zavod crawl --clear datasets/example/dataset.yml

# Use cached data
zavod crawl datasets/example/dataset.yml  # Fast!
```

**Parallel execution:**

```bash
# Use GNU parallel for multiple datasets
find datasets/ -name "*.yml" | \
    parallel -j $(nproc) --progress \
    zavod crawl {}
```

### Debugging

**Enable verbose logging:**

```bash
# Debug mode
zavod --debug crawl datasets/example/dataset.yml

# Specific log levels
ZAVOD_LOG_LEVEL=DEBUG zavod crawl datasets/example/dataset.yml

# Debug specific module
ZAVOD_LOG_JSON=1 zavod --debug crawl datasets/example/dataset.yml | \
    jq 'select(.logger_name=="zavod.runtime.http")'
```

**Inspect crawler output:**

```bash
# View entities
cat data/datasets/example/entities.ftm.json | jq .

# Count entities by schema
cat data/datasets/example/entities.ftm.json | \
    jq -r '.schema' | sort | uniq -c

# Find specific entity
cat data/datasets/example/entities.ftm.json | \
    jq 'select(.id=="ofac-person-12345")'
```

---

## Quick Reference

**Common Workflows:**

```bash
# Development: Test new crawler
zavod crawl --dry-run datasets/new/dataset.yml
zavod crawl --clear datasets/new/dataset.yml
zavod validate datasets/new/dataset.yml

# Production: Update dataset
zavod run --latest datasets/example/dataset.yml

# Maintenance: Regenerate all exports
for dataset in datasets/*/*.yml; do
    zavod export "$dataset"
done

# Integration: Cross-reference all datasets
zavod dedupe
zavod xref

# Debugging: Investigate issues
zavod --debug crawl datasets/example/dataset.yml
cat data/datasets/example/issues.log | jq .
```

**Environment Variables:**

| Variable | Purpose | Example |
|----------|---------|---------|
| `ZAVOD_DATA_PATH` | Data directory | `/data/opensanctions` |
| `ZAVOD_LOG_LEVEL` | Logging level | `DEBUG`, `INFO`, `WARNING` |
| `ZAVOD_CACHE_DAYS` | Cache retention | `7` |
| `GOOGLE_APPLICATION_CREDENTIALS` | GCS credentials | `/path/to/key.json` |
| `AWS_ACCESS_KEY_ID` | AWS access key | `AKIAIOSFODNN7EXAMPLE` |
| `DATABASE_URL` | PostgreSQL URL | `postgresql://user:pass@host/db` |

**Exit Codes:**

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Crawl/processing error |
| `2` | Validation failed (assertions) |
| `3` | Configuration error |
| `4` | Network/resource error |

---

For more information, see:

- [Tutorial](tutorial.md) - Step-by-step crawler development
- [Architecture](architecture.md) - System design and data flow
- [Metadata](metadata.md) - Dataset YAML configuration reference
- [Best Practices](best_practices/) - Advanced patterns and techniques
