# OpenSanctions Architecture Documentation

## Overview

OpenSanctions is a production-grade ETL (Extract, Transform, Load) platform designed to process sanctions lists, politically exposed persons (PEP) data, and other KYC/AML screening data. The project emphasizes data quality, provenance tracking, and semantic consistency across diverse international data sources.

## Project Scale

- **~75,000** lines of code across all components
- **293** crawler implementations
- **89** country-specific dataset directories
- **175** Python modules in the Zavod framework (~16,896 LOC)
- **30** TypeScript/React files for the admin UI
- **11** export format types
- **20** collection datasets aggregating multiple sources

## Core Architecture

### 1. Statement-Based Data Model

OpenSanctions uses an **event-sourcing architecture** through statements:

```
Statement = (Entity ID, Property, Value, Dataset, First Seen, Last Seen)
```

**Key Benefits:**
- **Complete data lineage**: Every fact is traceable to its source
- **Temporal tracking**: Track when data appeared/disappeared
- **Multi-source reconciliation**: Merge data from multiple sources
- **Audit compliance**: Full history of all changes
- **Efficient storage**: Deduplication at the statement level

**Example:**
```python
Statement(
    entity_id="NK-abc123",
    prop="name",
    value="John Smith",
    dataset="us_ofac_sdn",
    first_seen="2024-01-15",
    last_seen="2024-11-17"
)
```

### 2. Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Data Sources                          │
│  (Sanctions Lists, PEP Data, Court Records, etc.)       │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                  Zavod Framework                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Context (Dependency Injection, Resource Mgmt)    │  │
│  ├──────────────────────────────────────────────────┤  │
│  │ Entity Model (FollowTheMoney Schema)             │  │
│  ├──────────────────────────────────────────────────┤  │
│  │ Helpers (17 modules, 60+ utility functions)      │  │
│  ├──────────────────────────────────────────────────┤  │
│  │ Storage Backends (FS, Cloud, S3)                 │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                Dataset Crawlers                          │
│  - 293 crawler implementations                           │
│  - YAML configuration + Python code                      │
│  - Country-specific directory structure                  │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                 Output Layer                             │
│  - 11 export formats (JSON, CSV, Senzing, etc.)         │
│  - Multi-backend storage (PostgreSQL, SQLite, Cloud)    │
│  - LevelDB deduplication cache                           │
└──────────────────────────────────────────────────────────┘
```

### 3. Zavod Framework Components

#### 3.1 Context (`zavod.context.Context`)

The Context object provides **dependency injection** for crawler execution:

```python
class Context:
    """Main execution context for crawlers"""

    # Resource fetching with caching
    fetch_resource(name, url)
    fetch_html(url, cache_days)
    fetch_json(url, cache_days)

    # Entity management
    make(schema)  # Create entity
    emit(entity)  # Save entity

    # Lookup overrides
    lookup(type, value)
    lookup_value(type, value, default)

    # Inspection and logging
    inspect(data)  # Pretty-print for debugging
    log.info(message)
    log.warning(message)
```

**Benefits:**
- Isolated crawler execution
- Automatic resource caching
- Consistent logging and error handling
- Easy testing through context mocking

#### 3.2 Entity Model (`zavod.entity.Entity`)

Based on **FollowTheMoney (FtM)** schema language:

```python
# Create a Person entity
person = context.make("Person")
person.id = context.make_id("John", "Smith", "1970-01-01")
person.add("name", "John Smith")
person.add("birthDate", "1970-01-01")
person.add("nationality", "US")
person.add("topics", "sanction")

# Create relationships
sanction = context.make("Sanction")
sanction.id = context.make_slug("ofac", "sdn", "12345")
sanction.add("entity", person.id)
sanction.add("authority", "Office of Foreign Assets Control")
sanction.add("program", "SDGT")
sanction.add("startDate", "2023-01-15")
```

**Schema Types:**
- `Person` - Natural persons
- `Organization` - Legal entities
- `Company` - Commercial entities
- `Sanction` - Sanctions designations
- `Asset` - Frozen assets
- `LegalEntity` - Generic legal entities
- `Address` - Physical locations
- `Identification` - ID documents
- Many more at https://followthemoney.tech/explorer/schemata/

#### 3.3 Helper Library (`zavod.helpers`)

**17 specialized modules** providing reusable functionality:

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| `addresses` | Address parsing | `make_address()`, `apply_address()` |
| `dates` | Date normalization | `parse_date()`, `check_no_year()` |
| `identifiers` | ID validation | `is_iban()`, `is_bic()`, `is_lei()` |
| `sanctions` | Sanctions modeling | `make_sanction()`, `make_designation()` |
| `persons` | Person entities | `apply_name()`, `make_person()` |
| `organizations` | Organizations | `make_organization()` |
| `xml` | XML parsing | `ElementOrTree`, `remove_namespace()` |
| `crypto` | Crypto addresses | Wallet validation |
| `gender` | Gender inference | ML-based gender detection |
| `names` | Name parsing | Split, normalize names |
| `countries` | Country codes | ISO 3166 validation |
| `emails` | Email parsing | Extract, validate emails |
| `phones` | Phone numbers | Normalize phone numbers |
| `urls` | URL handling | Parse, validate URLs |

**Example Usage:**
```python
from zavod import helpers as h

# Parse a messy date
date = h.parse_date("15/03/2023", ["%d/%m/%Y"])  # "2023-03-15"

# Validate IBAN
if h.is_iban("DE89370400440532013000"):
    entity.add("iban", "DE89370400440532013000")

# Make sanction with proper structure
sanction = h.make_sanction(context, entity, key="unique-key")
```

#### 3.4 Storage Backends

**Multi-backend architecture** supports various deployment scenarios:

```python
# File System (Development)
Store(DEFAULT, FSBackend("/data/opensanctions"))

# Cloud Storage (Production)
Store(DEFAULT, CloudBackend("gs://opensanctions-data"))

# S3-Compatible (AWS, MinIO)
Store(DEFAULT, S3Backend("s3://bucket/prefix"))
```

**Storage Layers:**
1. **Statement Store**: Core facts (PostgreSQL/SQLite)
2. **Dataset Cache**: Exported entities per dataset
3. **LevelDB Cache**: Fast local deduplication
4. **Resource Cache**: Downloaded source files

### 4. Data Processing Pipeline

```
┌──────────────┐
│ YAML Config  │ ← Dataset metadata, validation rules
└──────┬───────┘
       │
┌──────▼───────┐
│ Entry Point  │ ← crawler.py, crawl() function
└──────┬───────┘
       │
┌──────▼───────┐
│ HTTP Fetch   │ ← context.fetch_resource() with caching
└──────┬───────┘
       │
┌──────▼───────┐
│ Parse & Map  │ ← Extract data, create entities
└──────┬───────┘
       │
┌──────▼───────┐
│ Lookups      │ ← Override ambiguous values
└──────┬───────┘
       │
┌──────▼───────┐
│ Validation   │ ← Type checking, schema validation
└──────┬───────┘
       │
┌──────▼───────┐
│ Entity Emit  │ ← context.emit(entity)
└──────┬───────┘
       │
┌──────▼───────┐
│ Statement    │ ← Store in database
│ Generation   │
└──────┬───────┘
       │
┌──────▼───────┐
│ Export       │ ← JSON, CSV, Senzing, Delta, etc.
└──────────────┘
```

### 5. Dataset Configuration (YAML)

Each crawler is defined by a YAML file:

```yaml
name: us_ofac_sdn
title: US OFAC Specially Designated Nationals
prefix: us-ofac
coverage:
  frequency: daily
  start: "2021-01-01"
deploy:
  memory: "2000Mi"
  disk: "4Gi"
  schedule: "@daily"
ci_test: true
entry_point: crawler.py
publisher:
  name: Office of Foreign Assets Control
  description: The primary US sanctions authority
  country: us
  url: https://ofac.treasury.gov/
  official: true
data:
  url: https://www.treasury.gov/ofac/downloads/sdn.xml
  format: XML
exports:
  - statistics.json
  - entities.ftm.json
  - targets.simple.csv
```

**Key Fields:**
- `name`: Unique dataset identifier
- `prefix`: Entity ID prefix
- `entry_point`: Python file to execute
- `coverage`: Update frequency
- `deploy`: Resource requirements
- `publisher`: Source authority information
- `data`: Source file metadata

### 6. Entity ID Generation

**Deterministic IDs** ensure stability across crawler runs:

```python
# Method 1: make_id (deterministic hash)
person.id = context.make_id("John", "Smith", "1970-01-01")
# Result: "NK-abc123def456..."

# Method 2: make_slug (readable slug)
sanction.id = context.make_slug("ofac", "sdn", "12345")
# Result: "us-ofac-sdn-12345"

# Method 3: External ID
entity.id = context.make_id(external_id)
```

**ID Prefixes:**
- Dataset prefix (e.g., `us-ofac-`) identifies the source
- Enables multi-source entity resolution
- Prevents ID collisions across datasets

### 7. Lookup System

**Lookups** resolve ambiguous data without changing crawler code:

```yaml
# datasets/us/ofac/us_ofac_sdn.yml
lookups:
  type.country:
    normalize: true
    options:
      - match: "RUSSIAN FEDERATION"
        value: RU
      - match: "UNITED STATES"
        value: US
      - match: "IRAN"
        value: IR
```

```python
# In crawler code
country_name = "RUSSIAN FEDERATION"
country_code = context.lookup_value("type.country", country_name)
# Returns: "RU"
entity.add("country", country_code)
```

**Lookup Types:**
- `type.country`: Country name normalization
- `type.gender`: Gender mapping
- `type.date`: Date format resolution
- Custom types: Per-dataset specific mappings

### 8. Export Formats

**11 export formats** for different use cases:

| Format | File | Purpose |
|--------|------|---------|
| **FtM JSON** | `entities.ftm.json` | Full entity graph with relationships |
| **Simple CSV** | `targets.simple.csv` | Flat table of sanctioned entities |
| **Nested CSV** | `targets.nested.csv` | Multi-value properties in arrays |
| **Senzing** | `senzing.json` | Entity resolution platform format |
| **Delta Lake** | `delta/*` | Big data analytics format |
| **Names** | `names.txt` | Plain text name list |
| **Statistics** | `statistics.json` | Dataset metrics and counts |
| **Issues** | `issues.log` | Validation warnings/errors |
| **Coverage** | `index.json` | Dataset metadata |
| **Statements** | `statements.csv` | Raw statement table |
| **OpenRefine** | `openrefine.json` | Data wrangling tool format |

### 9. Testing Infrastructure

**Comprehensive testing** with pytest:

```python
# zavod/tests/test_context.py
def test_make_entity():
    context = get_test_context()
    person = context.make("Person")
    assert person.schema.name == "Person"
    assert person.id is None

def test_entity_emit():
    context = get_test_context()
    person = context.make("Person")
    person.id = context.make_id("test")
    person.add("name", "John Doe")
    context.emit(person)
    assert context.entity_count() == 1
```

**Test Coverage:**
- Unit tests for all helper functions
- Integration tests for crawler execution
- Type checking with `mypy --strict`
- Linting with `ruff` pre-commit hooks
- CI/CD validation on every push

### 10. Deployment Architecture

```
┌───────────────────────────────────────────────────┐
│              GitHub Actions CI/CD                  │
│  - Run tests on push                              │
│  - Build Docker images                            │
│  - Push to GHCR                                   │
│  - Deploy to Kubernetes                           │
└────────────────┬──────────────────────────────────┘
                 │
┌────────────────▼──────────────────────────────────┐
│           Docker Container                         │
│  ┌──────────────────────────────────────────┐    │
│  │ zavod CLI                                 │    │
│  │  - zavod crawl <dataset>                 │    │
│  │  - zavod export <dataset>                │    │
│  │  - zavod publish                         │    │
│  └──────────────────────────────────────────┘    │
└────────────────┬──────────────────────────────────┘
                 │
┌────────────────▼──────────────────────────────────┐
│         Storage Layer                              │
│  ┌──────────────┐  ┌──────────────┐              │
│  │  PostgreSQL  │  │  Cloud Store │              │
│  │  (metadata)  │  │  (datasets)  │              │
│  └──────────────┘  └──────────────┘              │
└────────────────────────────────────────────────────┘
```

**Production Setup:**
- Kubernetes CronJobs for scheduled crawlers
- PostgreSQL for statement storage
- Google Cloud Storage / S3 for datasets
- GitHub Container Registry for Docker images
- Horizontal scaling for parallel processing

## Design Principles

### 1. **Fail-Fast Philosophy**

Crawlers crash on unexpected data rather than emit ambiguous information:

```python
# Good: Explicit failure
if value not in EXPECTED_VALUES:
    raise ValueError(f"Unexpected value: {value}")

# Bad: Silent assumption
if value in EXPECTED_VALUES:
    entity.add("property", value)
# Missing else clause - silently drops data
```

### 2. **Minimal Dependencies**

- **Core parsing**: `lxml` for HTML/XML
- **Data fetching**: Built-in `context.fetch_*` methods
- **No heavyweight frameworks**: Direct, explicit code
- **Rationale**: Reduce supply chain risk, improve maintainability

### 3. **Type Safety**

All Zavod code is **fully typed** and checked with `mypy --strict`:

```python
def make_sanction(
    context: Context,
    entity: Entity,
    key: str,
    program: Optional[str] = None,
    start_date: Optional[str] = None,
) -> Entity:
    """Create a sanction entity with proper typing."""
    sanction: Entity = context.make("Sanction")
    # ...
    return sanction
```

### 4. **Data Lineage**

Every fact is traceable to its source through statements:

```python
# Each entity property becomes a statement
entity.add("name", "John Smith")
# Generates:
# Statement(entity_id, "name", "John Smith", dataset="us_ofac_sdn",
#           first_seen="2024-11-17", last_seen="2024-11-17")
```

### 5. **Declarative Configuration**

YAML files define metadata, validation rules, and deployment:

```yaml
# Declarative deployment
deploy:
  memory: "2000Mi"
  schedule: "@daily"

# Declarative validation
lookups:
  type.country:
    normalize: true
```

## Performance Characteristics

- **Crawler execution**: 1-30 minutes per dataset (varies by size)
- **Entity deduplication**: O(1) lookups via LevelDB cache
- **Statement storage**: ~1M statements/minute insertion rate
- **Export generation**: Parallelized per dataset
- **Memory usage**: 500MB - 4GB depending on dataset size
- **Disk usage**: ~100GB for full statement history

## Security & Compliance

- **Data provenance**: Full audit trail via statements
- **Access control**: PostgreSQL role-based permissions
- **Encryption**: TLS for data in transit, encrypted storage at rest
- **Privacy**: No PII collected beyond public sanctions data
- **Compliance**: GDPR-compliant data handling
- **Authentication**: UI protected by authentication middleware

## Future Enhancements

1. **Performance**: Parallel crawler execution, async I/O
2. **Observability**: Metrics, tracing, real-time monitoring
3. **UI**: Enhanced review workflows, bulk operations
4. **API**: RESTful API for entity access
5. **ML**: Advanced entity resolution, PEP classification
6. **Testing**: Property-based testing, mutation testing

## References

- FollowTheMoney Schema: https://followthemoney.tech/
- Rigour Data Cleaning: https://rigour.followthemoney.tech/
- OpenSanctions Website: https://opensanctions.org/
- GitHub Repository: https://github.com/opensanctions/opensanctions

---

**Document Version**: 1.0
**Last Updated**: 2024-11-17
**Maintainer**: OpenSanctions Team
