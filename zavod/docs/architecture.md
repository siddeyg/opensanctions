# Architecture Guide

## Overview

OpenSanctions is a production-grade ETL (Extract-Transform-Load) system designed to process sanctions lists, PEP data, and compliance information from government sources worldwide into a unified, machine-readable format.

## System Architecture

### Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      OpenSanctions Platform                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐ │
│  │   Zavod    │  │  Datasets  │  │     UI     │  │  Contrib │ │
│  │ Framework  │  │ (89 sources)│ │  (NextJS)  │  │  Scripts │ │
│  └────────────┘  └────────────┘  └────────────┘  └──────────┘ │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                      Data Layer                                  │
│  ┌────────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   LevelDB      │  │ PostgreSQL  │  │  Cloud Storage      │ │
│  │   (Cache)      │  │ (Stateful)  │  │  (GCS/S3)           │ │
│  └────────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Core Components

#### 1. Zavod Framework (`/zavod/`)

Python ETL package (v0.8.0) providing:

- **Entity Management**: FollowTheMoney entity generation and validation
- **Data Ingestion**: HTTP fetching with intelligent caching
- **Data Cleaning**: 39+ helper functions for names, addresses, dates, etc.
- **Storage**: Statement-based persistence with full lineage tracking
- **Export Pipeline**: Multiple output formats (FtM JSON, CSV, statements)
- **CLI Tools**: Command-line interface for all operations

**Key Modules:**

```
zavod/zavod/
├── entity.py          # Entity class extending FtM
├── context.py         # Crawler execution context
├── cli.py             # Command-line interface
├── meta/              # Dataset metadata management
│   ├── dataset.py     # Dataset configuration
│   └── catalog.py     # Dataset catalog
├── runtime/           # Execution infrastructure
│   ├── http_.py       # HTTP client with caching
│   ├── sink.py        # Entity storage pipeline
│   ├── resources.py   # Resource management
│   ├── timestamps.py  # Change detection
│   └── issues.py      # Error/warning logging
├── helpers/           # Data cleaning utilities (17 modules)
├── exporters/         # Output format generators
├── stateful/          # Database models for UI
└── tests/             # Comprehensive test suite
```

#### 2. Datasets (`/datasets/`)

89 crawler configurations organized by country/organization:

- **Configuration**: YAML files defining metadata, schedules, assertions
- **Implementation**: Python crawlers with entry points
- **Coverage**: Sanctions (OFAC, EU, UN), PEPs, law enforcement, corporate registries
- **Update Frequency**: Daily to monthly depending on source

**Directory Structure:**

```
datasets/
├── us/               # United States sources
│   ├── ofac/        # OFAC SDN, CAPTA, etc.
│   ├── cia/         # CIA World Leaders
│   └── fbi/         # FBI Most Wanted
├── eu/               # European Union sanctions
├── gb/               # United Kingdom sanctions
├── un/               # United Nations sanctions
├── _collections/     # Merged/aggregated datasets
└── [86 more countries/orgs]
```

#### 3. User Interface (`/ui/`)

Next.js 15 application for manual review:

- **Technology**: React 18, TypeScript 5, Kysely ORM
- **Features**: Position verification, data review, program management
- **Authentication**: JWT-based user authentication
- **Database**: PostgreSQL with models synced to zavod.stateful

**Application Structure:**

```
ui/
├── app/                  # Next.js app directory
│   ├── api/             # API routes
│   ├── positions/       # Position review interface
│   ├── review/          # Data review pages
│   └── readyz/          # Health check
├── lib/
│   ├── auth.ts          # JWT authentication
│   ├── db.ts            # Kysely database client
│   ├── ftm.ts           # FtM schema integration
│   └── pageProps.ts     # Server-side props
├── components/          # React components
└── middleware.ts        # Auth middleware
```

## Data Flow Architecture

### ETL Pipeline

```
┌───────────────────────────────────────────────────────────────┐
│ 1. SOURCE DATA                                                 │
│    Government Websites, APIs, PDF Documents, Excel Files      │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 2. FETCH & CACHE (context.fetch_resource)                     │
│    • HTTP client with retry logic                             │
│    • ETag-based caching via Nomenklatura                      │
│    • Local LevelDB storage                                    │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 3. PARSE (lxml, pdfplumber, openpyxl)                         │
│    • XML/HTML parsing                                          │
│    • PDF table extraction                                      │
│    • Excel/CSV parsing                                         │
│    • JSON deserialization                                      │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 4. ENTITY GENERATION (context.make, entity.add)               │
│    • Create FtM entities with schema validation               │
│    • Generate deterministic entity IDs                        │
│    • Build relationship entities                              │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 5. DATA CLEANING (helpers module + rigour)                    │
│    • Name normalization and parsing                           │
│    • Address formatting                                        │
│    • Date parsing with multiple formats                       │
│    • Text cleaning and validation                             │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 6. VALUE MAPPING (datapatch lookups)                          │
│    • Country code normalization                               │
│    • Program code mapping                                     │
│    • Custom value transformations                             │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 7. STATEMENT STORAGE (sink.py)                                │
│    • Convert entities to RDF-style statements                 │
│    • Track first_seen/last_seen timestamps                    │
│    • Store in LevelDB + PostgreSQL                            │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 8. DEDUPLICATION (Nomenklatura resolver)                      │
│    • Cross-dataset entity matching                            │
│    • Statement-level deduplication                            │
│    • Merge duplicate entities                                 │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 9. EXPORT (exporters/)                                        │
│    • FtM JSON (entities.ftm.json)                             │
│    • Simplified CSV (entities.csv)                            │
│    • Statements CSV (statements.csv)                          │
│    • Name index (names.txt)                                   │
│    • Metadata (index.json)                                    │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 10. PUBLISHING (archive/)                                     │
│     • Upload to GCS/S3                                        │
│     • Version management                                      │
│     • Public data distribution                                │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ 11. REVIEW UI (Next.js)                                       │
│     • Manual verification                                     │
│     • Correction workflow                                     │
│     • Audit trail                                             │
└───────────────────────────────────────────────────────────────┘
```

## Data Model

### Statement-Based Architecture

OpenSanctions uses a **statement-based data model** rather than traditional document storage. This provides several key advantages:

**Statement Structure:**

```python
Statement(
    entity_id="ofac-person-12345",    # Unique entity identifier
    prop="name",                       # Property name
    schema="Person",                   # FtM schema type
    value="John Doe",                  # Property value
    dataset="us_ofac_sdn",             # Source dataset
    first_seen="2024-01-01T00:00:00Z", # First observation
    last_seen="2024-11-18T00:00:00Z"   # Last observation
)
```

**Benefits:**

1. **Full Provenance**: Track which dataset contributed each fact
2. **Temporal Queries**: Know when facts were first/last seen
3. **Multi-Source Merging**: Combine data from multiple sources
4. **Statement-Level Deduplication**: Avoid redundant data
5. **Delta Exports**: Efficiently export only changes
6. **Audit Trail**: Complete history of all modifications

### Entity ID Generation

Deterministic ID generation ensures stability across crawls:

```python
# Format: {prefix}-{hash_of_parts}
entity_id = context.make_id("person", "12345")
# Result: "ofac-a1b2c3d4e5f6"

# Multiple parts
entity_id = context.make_id("john", "doe", "1970-01-01")
# Result: "ofac-7g8h9i0j1k2l"
```

**ID Properties:**

- **Deterministic**: Same inputs always produce same ID
- **Unique**: Cryptographic hash prevents collisions
- **Traceable**: Prefix identifies source dataset
- **Stable**: IDs don't change across crawl runs

### FollowTheMoney Schema

OpenSanctions leverages the FollowTheMoney (FtM) ontology:

**Core Entity Types:**

```
Person
├── LegalEntity (parent)
│   ├── name: string[]
│   ├── country: country[]
│   └── topics: topic[]
└── Person (specific)
    ├── birthDate: date
    ├── nationality: country[]
    ├── gender: gender
    └── idNumber: identifier[]

Organization
├── LegalEntity (parent)
└── Organization (specific)
    ├── jurisdiction: country
    ├── registrationNumber: string
    └── sector: string[]

Sanction (relationship)
├── entity: entity          # Link to Person/Organization
├── program: string         # Sanctions program code
├── startDate: date         # When sanctioned
├── endDate: date          # When lifted (if applicable)
└── authority: string       # Sanctioning authority

Position (relationship)
├── holder: Person          # Person holding position
├── organization: Organization
├── role: string           # Position title
├── startDate: date
└── endDate: date
```

## Storage Architecture

### Multi-Tier Storage Strategy

#### 1. LevelDB (Local Cache)

**Purpose**: Fast local caching of HTTP responses and intermediate data

**Location**: `data/cache/`

**Technology**: plyvel (Python LevelDB bindings)

**Use Cases:**
- HTTP response caching
- Statement staging during crawl
- Timestamp index for change detection

**Advantages:**
- Extremely fast key-value lookups
- Minimal dependencies
- Embedded (no server needed)
- Persistent across runs

#### 2. PostgreSQL (Stateful Data)

**Purpose**: Structured storage for UI and operational data

**Tables:**

```sql
-- Position review queue
CREATE TABLE position (
    id TEXT PRIMARY KEY,
    dataset TEXT NOT NULL,
    person_id TEXT NOT NULL,
    person_name TEXT NOT NULL,
    role TEXT NOT NULL,
    country TEXT,
    status TEXT CHECK(status IN ('pending', 'approved', 'rejected')),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Statement storage with lineage
CREATE TABLE statement (
    id TEXT PRIMARY KEY,
    entity_id TEXT NOT NULL,
    prop TEXT NOT NULL,
    schema TEXT NOT NULL,
    value TEXT,
    dataset TEXT NOT NULL,
    first_seen TIMESTAMP NOT NULL,
    last_seen TIMESTAMP NOT NULL,
    INDEX idx_entity (entity_id),
    INDEX idx_dataset (dataset)
);

-- Sanction program catalog
CREATE TABLE program (
    key TEXT PRIMARY KEY,
    label TEXT NOT NULL,
    authority TEXT,
    country TEXT,
    categories TEXT[]
);

-- User review decisions
CREATE TABLE review (
    id TEXT PRIMARY KEY,
    entity_id TEXT NOT NULL,
    property TEXT NOT NULL,
    value TEXT,
    decision TEXT CHECK(decision IN ('accept', 'reject')),
    reason TEXT,
    reviewer TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### 3. Cloud Storage (GCS/S3)

**Purpose**: Public data distribution and archival

**Published Files:**
- `entities.ftm.json` - Complete FtM entities
- `entities.csv` - Simplified tabular format
- `statements.csv` - Statement-level data
- `names.txt` - Name index for search
- `index.json` - Dataset metadata

**Versioning Strategy:**
- Each crawl produces a versioned output
- `latest/` symlinks point to current version
- Historical versions retained for audit

## Caching Strategy

### HTTP Response Caching

**Implementation**: Nomenklatura cache with HTTP ETag support

**Process:**

```python
# First request
response = context.fetch_resource("data.xml", url)
# → Downloads from URL
# → Stores in LevelDB with ETag
# → Returns local path

# Subsequent request
response = context.fetch_resource("data.xml", url)
# → Checks ETag with HEAD request
# → Returns cached version if unchanged
# → Re-downloads only if modified
```

**Benefits:**
- Reduced network traffic
- Faster development iteration
- Respectful of source servers
- Automatic change detection

### Resource Management

**Cache Invalidation:**

```bash
# Clear all cached resources
zavod crawl --clear datasets/example/dataset.yml

# Selective clearing via deletion
rm -rf data/cache/
```

**Resource Naming:**

```python
# Consistent naming across crawls
path = context.fetch_resource("source.xml", url)
# Always stored as: data/datasets/{name}/source.xml

# Multiple resources
path1 = context.fetch_resource("page1.html", url1)
path2 = context.fetch_resource("page2.html", url2)
# Stored separately, retrieved by name
```

## Deployment Architecture

### Containerization

**Dockerfile Structure:**

```dockerfile
# Multi-stage build
FROM ubuntu:24.04 AS build
  # Install Python 3.12, dependencies
  # Build zavod package

FROM ubuntu:24.04 AS runtime
  # Minimal runtime image
  # Non-root user (uid 10023)
  # Environment configuration
  CMD ["zavod"]
```

**Environment Variables:**

```bash
ZAVOD_DATA_PATH=/opensanctions/data
GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
DATABASE_URL=postgresql://user:pass@host/db
```

### Kubernetes Deployment

**CronJob Pattern:**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: crawler-us-ofac-sdn
spec:
  schedule: "0 */2 * * *"  # Every 2 hours
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: crawler
            image: ghcr.io/opensanctions/opensanctions:latest
            command: ["zavod", "run", "datasets/us/ofac/us_ofac_sdn.yml"]
            resources:
              requests:
                memory: "2000Mi"
                cpu: "800m"
              limits:
                memory: "2500Mi"
            env:
            - name: ZAVOD_DATA_PATH
              value: "/data"
            volumeMounts:
            - name: data
              mountPath: /data
            - name: credentials
              mountPath: /credentials
          volumes:
          - name: data
            persistentVolumeClaim:
              claimName: opensanctions-data
          - name: credentials
            secret:
              secretName: gcs-credentials
          restartPolicy: OnFailure
```

### CI/CD Pipeline

**GitHub Actions Workflow:**

```yaml
name: Build and Deploy

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: '0 0 * * *'  # Daily

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.12'
      - run: pip install -e zavod[dev]
      - run: pytest zavod/tests/
      - run: mypy --strict zavod/
      - run: ruff check zavod/

  crawl:
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - run: zavod crawl datasets/modified/*.yml
      - run: zavod validate datasets/modified/*.yml
      - run: zavod export datasets/modified/*.yml

  docker:
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - run: docker build -t ghcr.io/opensanctions/opensanctions:latest .
      - run: docker push ghcr.io/opensanctions/opensanctions:latest

  publish:
    needs: [crawl, docker]
    runs-on: ubuntu-latest
    steps:
      - run: zavod publish datasets/modified/*.yml
```

## Scalability Considerations

### Horizontal Scaling

**Crawler Parallelization:**

Each dataset can run independently:

```bash
# Parallel execution of multiple datasets
zavod run datasets/us/ofac/us_ofac_sdn.yml &
zavod run datasets/eu/eu_fsf.yml &
zavod run datasets/gb/gb_hmt_sanctions.yml &
wait
```

**Kubernetes Scaling:**

```yaml
# Multiple crawler pods
replicas: 5

# Resource-based autoscaling
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

### Performance Optimization

**Statement Batching:**

```python
# Batch entity emissions
entities = []
for row in data:
    entity = parse_row(row)
    entities.append(entity)

# Emit in batches
for entity in entities:
    context.emit(entity)
```

**Caching Strategy:**

- **Local LevelDB**: Fast key-value access
- **HTTP ETag**: Conditional requests
- **Statement Deduplication**: Avoid redundant storage

## Security Architecture

### Data Integrity

**Hash-Based Change Detection:**

```python
from zavod import helpers as h

# Assert source data hasn't changed unexpectedly
h.assert_url_hash(
    context,
    url="https://example.com/data.xml",
    expected_hash="sha256:abcdef123456..."
)
```

**Input Validation:**

```python
# Distrust all input
name = row["name"]  # Crash if missing
if name not in VALID_NAMES:
    raise ValueError(f"Invalid name: {name}")
```

### Authentication

**UI Authentication:**

- JWT-based tokens
- Token verification middleware
- User audit trail in reviews

**API Access:**

- Environment-based credentials
- Service account keys for cloud storage
- Role-based access control

## Monitoring and Observability

### Structured Logging

**Log Levels:**

```python
context.log.debug("Parsing row", row_num=123)
context.log.info("Processing entity", entity_id=entity.id)
context.log.warning("Missing birth date", entity_id=entity.id)
context.log.error("Invalid country code", value="XX")
```

**Issues Log:**

```jsonl
{"level": "warning", "message": "Missing birth date", "entity_id": "ofac-person-12345", "timestamp": "2024-11-18T10:00:00Z"}
{"level": "error", "message": "Invalid country code", "value": "XX", "timestamp": "2024-11-18T10:00:01Z"}
```

### Statistics Collection

**Crawl Statistics:**

```json
{
  "dataset": "us_ofac_sdn",
  "start_time": "2024-11-18T10:00:00Z",
  "end_time": "2024-11-18T10:05:30Z",
  "duration_seconds": 330,
  "entities_total": 15234,
  "entities_by_schema": {
    "Person": 8456,
    "Organization": 6778
  },
  "statements_total": 234567,
  "issues_warning": 45,
  "issues_error": 2
}
```

### Health Checks

**UI Health Endpoint:**

```typescript
// ui/app/readyz/route.ts
export async function GET() {
  try {
    await db.selectFrom('position').limit(1).execute();
    return Response.json({ status: 'healthy' });
  } catch (error) {
    return Response.json({ status: 'unhealthy' }, { status: 503 });
  }
}
```

## Conclusion

OpenSanctions' architecture emphasizes:

1. **Data Quality**: Multiple validation layers, assertions, and manual review
2. **Traceability**: Statement-based model with full lineage tracking
3. **Scalability**: Horizontal scaling, parallelization, efficient caching
4. **Maintainability**: Type safety, comprehensive testing, structured logging
5. **Flexibility**: Pluggable crawlers, multiple export formats, cloud-agnostic

This architecture supports processing 89+ datasets with varying update frequencies, data formats, and quality requirements while maintaining a unified, auditable data model.
