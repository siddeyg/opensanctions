# OpenSanctions Project - Comprehensive Documentation

This project contains crawlers that import source data, such as sanctions lists and other KYC/AML screening data, into the FollowTheMoney entities. It puts an emphasis on data cleaning. Much of the input data is semi-structured information published by government bodies - often rife with inconsistencies, manual data entry errors, etc. Our goal is to bring strict interpretation to these source datasets.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Repository Layout](#repository-layout)
4. [Zavod ETL Framework](#zavod-etl-framework)
5. [Datasets and Crawlers](#datasets-and-crawlers)
6. [User Interface](#user-interface)
7. [Development Workflow](#development-workflow)
8. [Testing](#testing)
9. [Deployment](#deployment)
10. [Data Model](#data-model)
11. [Command Reference](#command-reference)

---

## Project Overview

### Mission
OpenSanctions processes and standardizes sanctions lists, politically exposed persons (PEP) data, and other compliance-relevant information from government sources worldwide into a unified, machine-readable format using the FollowTheMoney (FtM) schema.

### Key Features
- **89+ Dataset Sources** covering sanctions, PEPs, and enforcement data
- **Statement-Based Data Model** enabling full lineage tracking and temporal queries
- **Automated ETL Pipeline** with caching, deduplication, and validation
- **Data Quality Tools** including assertions, change detection, and structured error logging
- **Review Interface** for manual verification and correction
- **Multi-Format Export** (FtM JSON, CSV, statements)
- **Cloud-Ready Infrastructure** with Docker, Kubernetes, and cloud storage integration

### Technology Stack

**Backend:**
- Python 3.11/3.12
- FollowTheMoney 4.3.3 (entity schema)
- Nomenklatura 4.2.0 (deduplication)
- Rigour 1.4.2 (data cleaning)
- SQLAlchemy + PostgreSQL
- LevelDB (plyvel) for local caching
- lxml, pdfplumber, openpyxl for parsing

**Frontend:**
- Next.js 15.4.7 with React 18
- TypeScript 5
- Kysely ORM + PostgreSQL
- React Bootstrap + CodeMirror

---

## Architecture

### High-Level Data Flow

```
Source Data (Government Websites/APIs)
    ↓
[HTTP Fetching + Caching] (context.fetch_resource)
    ↓
[Parsing] (XML/CSV/JSON/HTML/PDF via lxml/pdfplumber)
    ↓
[Entity Generation] (context.make, entity.add)
    ↓
[Data Cleaning] (helpers module + rigour)
    ↓
[Lookups] (datapatch value mapping)
    ↓
[Statement Storage] (LevelDB + PostgreSQL)
    ↓
[Deduplication] (Nomenklatura resolver)
    ↓
[Export] (ftm.json, CSV, statements)
    ↓
[Publishing] (GCS/S3 archives)
    ↓
[Review UI] (Next.js web interface)
```

### Core Components

1. **Zavod Framework** (`/zavod/`) - Python ETL package (v0.8.0)
2. **Datasets** (`/datasets/`) - 89 crawler configurations + implementations
3. **UI** (`/ui/`) - Next.js review interface
4. **Contrib** (`/contrib/`) - Utility scripts and configuration
5. **Analysis** (`/analysis/`) - Data analysis tools
6. **Docs** (`/docs/`) - MkDocs documentation

---

## Repository Layout

### Root Structure

```
opensanctions/
├── zavod/                    # ETL framework (Python package)
│   ├── zavod/               # Source code
│   │   ├── entity.py        # Entity class extending FtM
│   │   ├── context.py       # Crawler context API
│   │   ├── cli.py           # Command-line interface
│   │   ├── meta/            # Dataset metadata management
│   │   ├── runtime/         # HTTP, caching, sinks, timestamps
│   │   ├── helpers/         # Data cleaning utilities (17 modules)
│   │   ├── exporters/       # Output format generators
│   │   ├── stateful/        # Database models for UI
│   │   └── tests/           # Comprehensive test suite
│   ├── pyproject.toml       # Package configuration + dependencies
│   ├── mkdocs.yml           # Documentation configuration
│   └── docs/                # User documentation
│
├── datasets/                # Crawler configurations (89 sources)
│   ├── us/ofac/            # US OFAC SDN, CAPTA, etc.
│   ├── eu/                 # EU sanctions
│   ├── gb/                 # UK sanctions
│   ├── _collections/       # Merged datasets
│   └── ...                 # 89 country/org folders
│
├── ui/                     # Next.js review interface
│   ├── app/                # Next.js app directory
│   ├── lib/                # DB, auth, FtM integration
│   ├── components/         # React components
│   └── package.json        # Frontend dependencies
│
├── contrib/                # Utility scripts
├── analysis/               # Data analysis tools
├── data/                   # Generated data (gitignored)
├── Dockerfile             # Container image definition
├── docker-compose.yml     # Development environment
├── Makefile               # Build automation
└── CLAUDE.md              # This file
```

### Important File Locations

**Core Framework:**
- `zavod/zavod/entity.py` - Entity class (165 lines)
- `zavod/zavod/context.py` - Context class (600+ lines)
- `zavod/zavod/cli.py` - CLI commands (400+ lines)
- `zavod/zavod/helpers/__init__.py` - All 39 exported helper functions

**Configuration:**
- `zavod/pyproject.toml` - Python dependencies (48 packages)
- `zavod/mkdocs.yml` - Documentation site config
- `.github/workflows/build.yml` - CI/CD pipeline (145 lines)

**Dataset Examples:**
- `datasets/us/ofac/us_ofac_sdn.yml` - Large crawler config (728 lines)
- `datasets/us/ofac/ofac_advanced.py` - Complex parser (500+ lines)

**Database:**
- `zavod/zavod/stateful/model.py` - SQLAlchemy schema (95 lines)
- `ui/lib/db.ts` - Kysely TypeScript schema (synced with Python)

---

## Zavod ETL Framework

### Overview

Zavod is a Python package (v0.8.0) providing:
- Entity generation and validation using FollowTheMoney
- HTTP fetching with intelligent caching
- Data cleaning helpers for names, addresses, dates, etc.
- Statement-based storage with full lineage
- Export to multiple formats
- CLI for crawling, validation, and publishing

### Core Classes

#### zavod.entity.Entity

Location: `zavod/zavod/entity.py:16-165`

Extended FtM entity with OpenSanctions-specific features:

```python
from zavod import Context

def crawl(context: Context) -> None:
    entity = context.make("Person")  # Create entity with schema
    entity.id = context.make_id("unique-identifier")

    # Add properties
    entity.add("name", "John Doe", fuzzy=True)
    entity.add("birthDate", "1970-01-01")
    entity.add("nationality", "US")

    # Check entity type
    if entity.schema.is_a("Person"):
        entity.add("gender", "male")

    # Emit to storage
    context.emit(entity)
```

**Key Methods:**
- `add(prop, value, fuzzy=False, lang=None)` - Add property with cleaning
- `add_cast(schema, prop, value)` - Add property with schema casting
- `add_schema(schema)` - Apply/modify entity schema
- `to_nested_dict(...)` - Convert to hierarchical JSON representation

**Properties:**
- `target` - Boolean indicating if entity is sanctioned
- `schema` - FtM schema object (Person, Organization, etc.)
- `caption` - Human-readable entity label

#### zavod.context.Context

Location: `zavod/zavod/context.py:42-100+`

Main crawler context providing:

```python
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    # Fetch resource with caching
    path = context.fetch_resource(
        "source.xml",
        "https://example.com/data.xml"
    )

    # Access metadata
    dataset_name = context.dataset.name
    prefix = context.dataset.prefix

    # Generate entity IDs
    entity_id = context.make_id("person", "12345")
    # Result: "prefix-person-12345-hash"

    # Create entities
    entity = context.make("Person")
    entity.id = entity_id

    # Log issues
    context.log.info("Processing entity", entity_id=entity_id)
    context.log.warning("Missing birth date", entity_id=entity_id)

    # Emit entity
    context.emit(entity)
```

**Key Properties:**
- `dataset` - Dataset metadata object
- `cache` - Nomenklatura cache for HTTP responses
- `log` - structlog logger instance
- `timestamps` - First-seen time index
- `data_url` - Public URL for dataset data

**Key Methods:**
- `make(schema)` - Create new entity with schema
- `make_id(*parts)` - Generate deterministic entity ID
- `emit(entity)` - Store entity in sink
- `fetch_resource(name, url)` - Download and cache web resource
- `fetch_json(url)` - Fetch and parse JSON
- `fetch_html(url)` - Fetch and parse HTML
- `get_resource_path(name)` - Get local path to cached resource

### Helper Functions

Location: `zavod/zavod/helpers/`

17 specialized modules with 39+ exported functions for data cleaning:

#### Names (`helpers/names.py`)

```python
from zavod import helpers as h

# Apply name components
h.apply_name(
    entity,
    first_name="John",
    middle_name="Q.",
    last_name="Doe",
    name_prefix="Dr.",
    name_suffix="Jr.",
    lang="eng",
    quiet=False
)

# Split comma-separated names
for name in h.split_comma_names("Doe, John; Smith, Jane"):
    entity.add("name", name)

# Generate full name
full_name = h.make_name(
    first_name="John",
    last_name="Doe"
)  # "John Doe"
```

#### Addresses (`helpers/addresses.py`)

```python
from zavod import helpers as h

# Apply address components
h.apply_address(
    context,
    entity,
    street="123 Main St",
    city="New York",
    region="NY",
    postal_code="10001",
    country="US"
)

# Format address string
address_str = h.format_address(
    context,
    street="123 Main St",
    city="New York",
    country="us"
)

# Copy address from one entity to another
h.copy_address(entity, from_entity)
```

#### Dates (`helpers/dates.py`)

```python
from zavod import helpers as h

# Apply date with flexible parsing
h.apply_date(
    entity,
    "birthDate",
    "15.03.1970"  # Parsed automatically
)

# Parse multiple date formats
date = h.parse_formats(
    "15/03/1970",
    ["%d/%m/%Y", "%m/%d/%Y", "%Y-%m-%d"]
)

# Apply multiple dates
h.apply_dates(
    entity,
    "birthDate",
    ["1970", "15.03.1970", "March 1970"]
)
```

#### Sanctions (`helpers/sanctions.py`)

```python
from zavod import helpers as h

# Create sanction relationship
sanction = h.make_sanction(
    context,
    entity,
    program="US-OFAC-SDN",
    start_date="2015-01-01",
    end_date=None,  # Still active
    country="us",
    authority="Office of Foreign Assets Control",
    key="12345"
)

# Check if sanction is active
is_active = h.is_active(
    start_date="2015-01-01",
    end_date=None
)  # True

# Lookup sanction program
program_key = h.lookup_sanction_program_key(context, "OFAC-SDN")
```

#### Positions (`helpers/positions.py`)

```python
from zavod import helpers as h

# Create position (PEP)
position = h.make_position(
    context,
    person_entity,
    "Minister of Finance",
    country="de",
    start_date="2020-01-01",
    end_date="2024-01-01",
    categorisation="legislative"
)

# Create occupancy (organizational role)
h.make_occupancy(
    context,
    person_entity,
    organization_entity,
    role="CEO",
    start_date="2020-01-01"
)
```

#### HTML/XML Parsing (`helpers/html.py`, `helpers/xml.py`)

```python
from zavod import helpers as h

# Parse HTML table
path = context.fetch_resource("page.html", url)
doc = html.parse(path)

for row in h.parse_html_table(doc.find(".//table")):
    name = row.get("Name")
    dob = row.get("Date of Birth")

# Get element text
text = h.element_text(element)

# Get links as dictionary
links = h.links_to_dict(element)

# Remove XML namespace
from lxml import etree
doc = etree.parse(path)
h.remove_namespace(doc)
```

#### Excel/PDF (`helpers/excel.py`, `helpers/pdf.py`)

```python
from zavod import helpers as h

# Parse Excel
path = context.fetch_resource("data.xlsx", url)
for row in h.parse_xlsx_sheet(path, "Sheet1"):
    name = row.get("Name")

# Convert Excel date
date = h.convert_excel_date("44197")  # "2021-01-01"

# Parse PDF table
path = context.fetch_resource("doc.pdf", url)
for row in h.parse_pdf_table(path, page=1):
    process_row(row)

# Create page images
images = h.make_pdf_page_images(path, pages=[1, 2, 3])
```

#### Text Cleaning (`helpers/text.py`)

```python
from zavod import helpers as h

# Clean notes/text
cleaned = h.clean_note("  Some  text\n\nwith   spaces  ")
# "Some text with spaces"

# Multi-split
parts = h.multi_split("a;b,c|d", [";", ",", "|"])
# ["a", "b", "c", "d"]

# Check if empty
h.is_empty("")        # True
h.is_empty("   ")     # True
h.is_empty("text")    # False

# Remove bracketed text
text = h.remove_bracketed("Name (alias)")
# "Name"
```

### Dataset Configuration

Location: Dataset YAML files (e.g., `datasets/us/ofac/us_ofac_sdn.yml`)

```yaml
# Dataset metadata
title: US OFAC Specially Designated Nationals (SDN) List
summary: |
  The Specially Designated Nationals list identifies individuals and entities
  blocked under U.S. sanctions programs.

# Entry point
entry_point: ofac_advanced.py  # Crawler script
prefix: ofac                   # Entity ID prefix

# Coverage
coverage:
  frequency: daily
  start: "2015-12-05"
  schedule: "0 */2 * * *"  # Cron schedule

# Publisher
publisher:
  name: Office of Foreign Assets Control
  acronym: OFAC
  description: US Treasury department managing sanctions
  url: https://www.treasury.gov/
  country: us

# Data source
data:
  url: https://www.treasury.gov/ofac/downloads/sanctions/1.0/sdn_advanced.xml
  format: XML
  lang: eng

# Deployment configuration
deploy:
  memory: 2000Mi
  memory_limit: "2500Mi"
  cpu: "800m"

# Quality assertions
assertions:
  min:
    schema_entities:
      Person: 6245
      Organization: 7330
  max:
    schema_entities:
      Person: 14690

# Lookups for value mapping
lookups:
  sanction.program:
    options:
      - match: [CUBA, CUBA-EO13992]
        value: US-CUBA
      - match: [IRAN, IRAN-EO13846]
        value: US-IRAN
      - match: UNKNOWN
        value: null

  country:
    lowercase: true
    normalize: true
    options:
      - match: "United States"
        value: US
      - match: "Russian Federation"
        value: RU
```

### Lookups System

Lookups use `datapatch` for value normalization:

```python
# In crawler code - lookups are applied automatically
entity.add("country", "United States")
# Normalized to "US" via lookup

# Sanction program lookup
sanction_entity.add("program", "CUBA-EO13992")
# Normalized to "US-CUBA"
```

**Lookup Features:**
- Case-insensitive matching (`lowercase: true`)
- Fuzzy matching via normalization (`normalize: true`)
- Multiple match values (`match: [val1, val2]`)
- Null mapping for invalid values (`value: null`)

---

## Datasets and Crawlers

### Dataset Statistics

- **89 sources** across countries and organizations
- **Major sources:** US (OFAC, CIA, FBI), EU, UK, UN, Interpol
- **Coverage:** Sanctions, PEPs, law enforcement, corporate registries
- **Update frequency:** Daily to monthly depending on source

### Crawler Structure

Each crawler consists of:

1. **YAML configuration** (`.yml`) - Metadata, assertions, lookups
2. **Python entry point** (`.py`) - Data fetching and parsing logic

**Minimal crawler example:**

```python
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    # Fetch source data
    path = context.fetch_resource("source.csv", context.data_url)

    # Parse CSV
    with open(path, "r") as fh:
        for row in csv.DictReader(fh):
            # Create entity
            entity = context.make("Person")
            entity.id = context.make_id(row["id"])

            # Apply data
            h.apply_name(
                entity,
                full_name=row["name"],
                lang="eng"
            )
            h.apply_date(entity, "birthDate", row["dob"])
            entity.add("nationality", row["nationality"])

            # Create sanction
            h.make_sanction(
                context,
                entity,
                program=row["program"]
            )

            # Emit
            context.emit(entity)
```

### Common Crawler Patterns

#### 1. CSV Processing

```python
import csv
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    path = context.fetch_resource("data.csv", context.data_url)

    with open(path, "r", encoding="utf-8") as fh:
        reader = csv.DictReader(fh)
        for row in reader:
            entity = context.make("Person")
            entity.id = context.make_id(row["ID"])
            entity.add("name", row["Name"])
            context.emit(entity)
```

#### 2. XML Processing

```python
from lxml import etree
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    path = context.fetch_resource("data.xml", context.data_url)
    doc = etree.parse(path)

    for node in doc.findall(".//Person"):
        entity = context.make("Person")
        entity.id = context.make_id(node.get("id"))
        entity.add("name", node.findtext("Name"))
        entity.add("birthDate", node.findtext("BirthDate"))
        context.emit(entity)
```

#### 3. HTML Table Scraping

```python
from lxml import html
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    doc = context.fetch_html(context.data_url)

    for row in h.parse_html_table(doc.find(".//table")):
        entity = context.make("Person")
        entity.id = context.make_id(row["ID"])
        entity.add("name", row["Name"])
        context.emit(entity)
```

#### 4. JSON API

```python
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    data = context.fetch_json(context.data_url)

    for record in data["results"]:
        entity = context.make("Person")
        entity.id = context.make_id(record["id"])
        entity.add("name", record["name"])
        context.emit(entity)
```

#### 5. Paginated API

```python
from zavod import Context, helpers as h

def crawl(context: Context) -> None:
    page = 1
    while True:
        url = f"{context.data_url}?page={page}"
        data = context.fetch_json(url)

        if not data["results"]:
            break

        for record in data["results"]:
            entity = context.make("Person")
            entity.id = context.make_id(record["id"])
            entity.add("name", record["name"])
            context.emit(entity)

        page += 1
```

### Output Structure

After running `zavod crawl datasets/example/crawler.yml`:

```
data/datasets/example/
├── entities.ftm.json          # FtM JSON entities
├── index.json                 # Dataset metadata
├── issues.log                 # Line-based JSON warnings/errors
├── source.csv                 # Cached source data
└── statistics.json            # Crawl statistics
```

**issues.log format:**
```json
{"level": "warning", "message": "Missing birth date", "entity_id": "ofac-person-12345"}
{"level": "error", "message": "Invalid country code", "value": "XX"}
```

---

## User Interface

### Overview

Next.js 15 application for manual review of extracted data.

**Location:** `/ui/`

**Features:**
- Position verification (PEP roles)
- Data review and correction
- Sanction program management
- Audit trail with user authentication

### Architecture

```
ui/
├── app/
│   ├── api/               # API routes
│   ├── layout.tsx         # Root layout
│   ├── positions/         # Position review pages
│   │   └── [id]/page.tsx
│   ├── review/            # Data review interface
│   └── readyz/            # Health check
├── lib/
│   ├── auth.ts            # JWT authentication
│   ├── db.ts              # Kysely database client
│   ├── ftm.ts             # FtM schema integration
│   └── pageProps.ts       # Server-side props
├── components/
│   ├── EntityEditor.tsx   # Entity editing UI
│   └── CodeEditor.tsx     # CodeMirror integration
└── middleware.ts          # Auth middleware
```

### Database Models

TypeScript types (synced with `zavod/zavod/stateful/model.py`):

```typescript
// lib/db.ts
interface Position {
  id: string;
  dataset: string;
  person_id: string;
  person_name: string;
  role: string;
  country: string | null;
  status: 'pending' | 'approved' | 'rejected';
  created_at: Date;
  updated_at: Date;
}

interface Review {
  id: string;
  entity_id: string;
  property: string;
  value: string;
  decision: 'accept' | 'reject';
  reason: string | null;
  reviewer: string;
  created_at: Date;
}

interface Program {
  key: string;
  label: string;
  authority: string;
  country: string | null;
  categories: string[];
}
```

### Running the UI

```bash
cd ui
npm install
npm run dev         # Development server on http://localhost:3000
npm run build       # Production build
npm start           # Production server
```

---

## Development Workflow

### Initial Setup

```bash
# Clone repository
git clone https://github.com/opensanctions/opensanctions.git
cd opensanctions

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install zavod in editable mode
pip install -e zavod[dev]

# Verify installation
zavod --help
```

### Creating a New Crawler

**1. Create dataset directory:**

```bash
mkdir -p datasets/xx/example
cd datasets/xx/example
```

**2. Create YAML configuration (`xx_example.yml`):**

```yaml
title: Example Sanctions List
entry_point: crawler.py
prefix: example

publisher:
  name: Example Government
  country: xx
  url: https://example.gov

data:
  url: https://example.gov/sanctions.csv
  format: CSV

coverage:
  frequency: daily
  start: "2024-01-01"

assertions:
  min:
    schema_entities:
      Person: 10
```

**3. Create crawler script (`crawler.py`):**

```python
import csv
from typing import Dict
from zavod import Context, helpers as h

def parse_row(context: Context, row: Dict[str, str]) -> None:
    entity = context.make("Person")
    entity.id = context.make_id(row["id"])

    h.apply_name(entity, full_name=row["name"])
    h.apply_date(entity, "birthDate", row["dob"])

    h.make_sanction(context, entity, program="XX-SANCTIONS")

    context.emit(entity)

def crawl(context: Context) -> None:
    path = context.fetch_resource("source.csv", context.data_url)

    with open(path, "r") as fh:
        for row in csv.DictReader(fh):
            parse_row(context, row)
```

**4. Run crawler:**

```bash
cd /path/to/opensanctions
zavod crawl datasets/xx/example/xx_example.yml
```

**5. Review output:**

```bash
ls -la data/datasets/xx_example/
cat data/datasets/xx_example/issues.log
cat data/datasets/xx_example/statistics.json
```

### Development Commands

```bash
# Run specific crawler
zavod crawl datasets/us/ofac/us_ofac_sdn.yml

# Run with debug logging
zavod --debug crawl datasets/us/ofac/us_ofac_sdn.yml

# Clear cache and re-run
zavod crawl --clear datasets/us/ofac/us_ofac_sdn.yml

# Validate output
zavod validate datasets/us/ofac/us_ofac_sdn.yml

# Export to different formats
zavod export datasets/us/ofac/us_ofac_sdn.yml
```

### Testing Zavod Changes

```bash
cd zavod

# Run tests
pytest zavod/tests/

# Run specific test
pytest zavod/tests/test_entity.py::test_make_id

# Type checking
mypy --strict --exclude zavod/tests zavod/

# Linting
ruff check zavod/

# All checks
make check
```

### Adding Helper Functions

**1. Create or modify helper module:**

```python
# zavod/zavod/helpers/custom.py
from typing import Optional
from zavod.context import Context
from zavod.entity import Entity

def apply_custom_field(
    context: Context,
    entity: Entity,
    value: Optional[str]
) -> None:
    """Apply custom field with validation.

    Args:
        context: Crawler context
        entity: Entity to modify
        value: Field value to apply
    """
    if value is None:
        return

    cleaned = value.strip().upper()
    if cleaned:
        entity.add("notes", f"Custom: {cleaned}")
```

**2. Export in `__init__.py`:**

```python
# zavod/zavod/helpers/__init__.py
from zavod.helpers.custom import apply_custom_field

__all__ = [
    # ... existing exports
    "apply_custom_field",
]
```

**3. Add tests:**

```python
# zavod/zavod/tests/test_helpers.py
from zavod.helpers import apply_custom_field

def test_apply_custom_field(vcontext):
    entity = vcontext.make("Person")
    apply_custom_field(vcontext, entity, "test value")
    assert "CUSTOM: TEST VALUE" in entity.get("notes")
```

---

## Testing

### Test Structure

Location: `zavod/zavod/tests/`

```
tests/
├── conftest.py              # pytest configuration and fixtures
├── fixtures/                # Test datasets
│   ├── testdataset1/
│   │   ├── testdataset1.yml
│   │   └── crawler.py
│   └── testdataset2/
├── test_entity.py           # Entity class tests
├── test_context.py          # Context tests
├── test_helpers.py          # Helper function tests
├── test_crawl.py            # Crawl orchestration tests
└── test_exporters.py        # Export format tests
```

### Key Fixtures

```python
# Available in all tests via conftest.py

def test_example(vcontext, testdataset1):
    """
    vcontext: Context instance for testing
    testdataset1: Test dataset metadata
    """
    entity = vcontext.make("Person")
    entity.id = vcontext.make_id("test-123")
    entity.add("name", "Test Person")
    vcontext.emit(entity)

    # Access stored entities
    view = vcontext.view(vcontext.dataset)
    assert len(list(view.entities())) == 1
```

### Running Tests

```bash
cd zavod

# All tests
pytest

# Specific file
pytest zavod/tests/test_entity.py

# Specific test
pytest zavod/tests/test_entity.py::test_make_id

# With coverage
pytest --cov=zavod zavod/tests/

# Verbose output
pytest -v

# Stop on first failure
pytest -x

# Run in parallel
pytest -n auto
```

### Writing Tests

```python
from zavod import helpers as h

def test_apply_name(vcontext):
    """Test name application."""
    entity = vcontext.make("Person")

    h.apply_name(
        entity,
        first_name="John",
        last_name="Doe"
    )

    assert "John Doe" in entity.get("name")
    assert entity.caption == "John Doe"

def test_make_sanction(vcontext):
    """Test sanction creation."""
    person = vcontext.make("Person")
    person.id = vcontext.make_id("person-1")

    sanction = h.make_sanction(
        vcontext,
        person,
        program="TEST-SANCTIONS"
    )

    assert sanction.schema.name == "Sanction"
    assert sanction.get("entity") == [person.id]
    assert sanction.get("program") == ["TEST-SANCTIONS"]
```

---

## Deployment

### Docker

**Build image:**

```bash
docker build -t opensanctions:latest .
```

**Run container:**

```bash
docker run -v $(pwd)/data:/opensanctions/data opensanctions:latest \
    zavod crawl datasets/us/ofac/us_ofac_sdn.yml
```

**Docker Compose (development):**

```bash
docker-compose up
```

### Kubernetes

Dataset YAML files include deployment specs:

```yaml
# datasets/us/ofac/us_ofac_sdn.yml
deploy:
  memory: 2000Mi
  memory_limit: "2500Mi"
  cpu: "800m"
  schedule: "0 */2 * * *"  # Cron schedule
```

These are used to generate Kubernetes CronJob manifests.

### CI/CD Pipeline

Location: `.github/workflows/build.yml`

**Triggers:**
- Push to main
- Pull requests
- Daily schedule

**Jobs:**

1. **Python Testing**
   - Run pytest with coverage
   - Type checking with mypy
   - Linting with ruff
   - Test all modified datasets

2. **Docker Build**
   - Build image
   - Push to ghcr.io/opensanctions/opensanctions:latest

3. **PyPI Publishing**
   - Build wheel
   - Publish to PyPI (on version tags)

4. **Dataset Updates**
   - Crawl modified datasets
   - Validate assertions
   - Export data
   - Publish to cloud storage

### Publishing Data

```bash
# Export dataset
zavod export datasets/us/ofac/us_ofac_sdn.yml

# Publish to cloud storage (GCS/S3)
zavod publish datasets/us/ofac/us_ofac_sdn.yml

# Full pipeline
zavod run datasets/us/ofac/us_ofac_sdn.yml
```

**Output files published:**
- `entities.ftm.json` - FtM entities
- `entities.csv` - Simplified CSV
- `statements.csv` - Statement-level data
- `names.txt` - Name index for search
- `index.json` - Dataset metadata

---

## Data Model

### FollowTheMoney Schema

OpenSanctions uses the FollowTheMoney (FtM) schema for entity representation.

**Documentation:** https://followthemoney.tech/

**Common schemata:**

| Schema | Description | Key Properties |
|--------|-------------|----------------|
| **Person** | Individual human | name, birthDate, nationality, gender |
| **Organization** | Company/institution | name, jurisdiction, registrationNumber |
| **Company** | Commercial entity | name, incorporationDate, sector |
| **PublicBody** | Government agency | name, country, classification |
| **Sanction** | Sanctions entry | entity, program, startDate, endDate |
| **Position** | Political role | person, organization, role, startDate |
| **Ownership** | Ownership stake | owner, asset, percentage, startDate |
| **Family** | Family relationship | person, relative, relationship |
| **Address** | Physical address | full, street, city, country |
| **Identification** | ID document | holder, number, type, country |

**Property types:**
- `name` - Person/organization names (phonetic matching)
- `country` - ISO 2-letter country code
- `date` - ISO 8601 date (YYYY-MM-DD)
- `url` - Web URL
- `phone` - Phone number
- `email` - Email address
- `iban` - Bank account number

### Statement Model

All data stored as RDF-style statements:

```python
Statement(
    entity_id="ofac-person-12345",
    prop="name",
    schema="Person",
    value="John Doe",
    dataset="us_ofac_sdn",
    first_seen="2024-01-01T00:00:00Z",
    last_seen="2024-11-16T00:00:00Z"
)
```

**Benefits:**
- Full provenance tracking (which dataset produced which fact)
- Temporal queries (when was fact first/last seen)
- Statement-level deduplication
- Efficient delta exports
- Multi-source entity merging

### Entity IDs

Deterministic ID generation:

```python
# Format: {prefix}-{schema}-{key_parts}-{hash}
entity_id = context.make_id("person", "12345")
# Result: "ofac-person-12345-a1b2c3"

# Multiple parts
entity_id = context.make_id("john", "doe", "1970-01-01")
# Result: "ofac-d4e5f6"
```

IDs are:
- **Deterministic** - Same inputs always produce same ID
- **Unique** - Hash prevents collisions
- **Traceable** - Prefix identifies dataset
- **Stable** - Don't change across crawls

---

## Command Reference

### zavod crawl

Run a crawler to extract and emit entities.

```bash
zavod crawl [OPTIONS] DATASET_PATH
```

**Arguments:**
- `DATASET_PATH` - Path to dataset YAML file

**Options:**
- `--debug` - Enable debug logging
- `--clear` - Clear cached data before running
- `--dry-run` - Don't emit entities (validation mode)
- `--latest` - Mark this version as latest

**Examples:**

```bash
# Basic crawl
zavod crawl datasets/us/ofac/us_ofac_sdn.yml

# Debug mode with cache clearing
zavod --debug crawl --clear datasets/us/ofac/us_ofac_sdn.yml

# Dry run (test without saving)
zavod crawl --dry-run datasets/us/ofac/us_ofac_sdn.yml
```

**Output:**
- Entities written to `data/datasets/{name}/entities.ftm.json`
- Issues logged to `data/datasets/{name}/issues.log`
- Statistics in `data/datasets/{name}/statistics.json`

### zavod validate

Validate dataset output against assertions.

```bash
zavod validate [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Validate dataset
zavod validate datasets/us/ofac/us_ofac_sdn.yml
```

Checks:
- Entity count assertions (min/max)
- Schema distribution
- Required properties
- Statement integrity

### zavod export

Generate output files in various formats.

```bash
zavod export [OPTIONS] DATASET_PATH
```

**Generated files:**
- `entities.ftm.json` - FtM JSON entities
- `entities.csv` - Simplified CSV export
- `statements.csv` - Statement-level data
- `names.txt` - Name index
- `index.json` - Dataset metadata

**Examples:**

```bash
# Export all formats
zavod export datasets/us/ofac/us_ofac_sdn.yml

# Export with debug output
zavod --debug export datasets/us/ofac/us_ofac_sdn.yml
```

### zavod publish

Upload dataset files to cloud storage (GCS/S3).

```bash
zavod publish [OPTIONS] DATASET_PATH
```

**Environment variables:**
- `GOOGLE_APPLICATION_CREDENTIALS` - GCS service account key
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` - AWS credentials

**Examples:**

```bash
# Publish to configured archive
zavod publish datasets/us/ofac/us_ofac_sdn.yml

# Publish as latest version
zavod publish --latest datasets/us/ofac/us_ofac_sdn.yml
```

### zavod run

Complete pipeline: crawl + export + publish.

```bash
zavod run [OPTIONS] DATASET_PATH
```

**Examples:**

```bash
# Full pipeline
zavod run datasets/us/ofac/us_ofac_sdn.yml

# With cache clearing
zavod run --clear datasets/us/ofac/us_ofac_sdn.yml
```

### zavod dedupe

Run entity deduplication across datasets.

```bash
zavod dedupe [OPTIONS]
```

Uses Nomenklatura resolver to merge duplicate entities.

### zavod xref

Generate cross-references between entities.

```bash
zavod xref [OPTIONS]
```

Links entities across datasets (e.g., same person in multiple sanctions lists).

### zavod enrich

Run enrichment pipeline.

```bash
zavod enrich [OPTIONS] DATASET_PATH
```

Apply enrichers to enhance entity data.

### Development Commands

```bash
# Run tests
cd zavod && pytest

# Type checking
cd zavod && mypy --strict --exclude zavod/tests zavod/

# Linting
cd zavod && ruff check zavod/

# Build package
cd zavod && python -m build

# Install locally
pip install -e zavod[dev]
```

---

## Coding Hints

### Best Practices

1. **Type Everything**
   ```python
   from typing import Optional, Dict, List
   from zavod import Context

   def process_data(
       context: Context,
       data: Dict[str, str],
       optional_field: Optional[str] = None
   ) -> None:
       ...
   ```

2. **Be Explicit**
   ```python
   # Good
   if value is None:
       return

   # Bad
   if not value:  # Could catch empty strings, 0, False
       return
   ```

3. **Distrust Input**
   ```python
   def parse_row(context: Context, row: Dict[str, str]) -> None:
       # Crash on missing required field
       name = row["name"]  # KeyError if missing

       # Handle optional field
       dob = row.get("dob")
       if dob is not None:
           h.apply_date(entity, "birthDate", dob)
   ```

4. **Use Helpers**
   ```python
   # Good - consistent, validated
   from zavod import helpers as h
   h.apply_name(entity, full_name=name)

   # Bad - direct property addition
   entity.add("name", name)
   ```

5. **Log Issues**
   ```python
   if not entity.has("birthDate"):
       context.log.warning(
           "Missing birth date",
           entity_id=entity.id,
           name=entity.caption
       )
   ```

6. **Prefer Crash to Ambiguity**
   ```python
   program = row["program"]
   if program not in KNOWN_PROGRAMS:
       raise ValueError(f"Unknown program: {program}")
   ```

### Common Patterns

**Pattern: Relationship entities**

```python
# Create person
person = context.make("Person")
person.id = context.make_id("person", person_data["id"])
person.add("name", person_data["name"])
context.emit(person)

# Create organization
org = context.make("Organization")
org.id = context.make_id("org", org_data["id"])
org.add("name", org_data["name"])
context.emit(org)

# Create relationship
position = context.make("Position")
position.id = context.make_id("position", person.id, org.id)
position.add("holder", person.id)
position.add("organization", org.id)
position.add("role", "CEO")
context.emit(position)
```

**Pattern: Handling uncertainty with lookups**

```yaml
# In dataset.yml
lookups:
  country:
    options:
      - match: "Russian Federation"
        value: RU
      - match: "Russia"
        value: RU
      - match: "UNKNOWN"
        value: null
```

```python
# Lookup applied automatically
entity.add("country", "Russian Federation")  # Becomes "RU"
entity.add("country", "UNKNOWN")  # Becomes null (not added)
```

**Pattern: Date handling**

```python
from zavod import helpers as h

# Flexible date parsing
h.apply_date(entity, "birthDate", "15.03.1970")
h.apply_date(entity, "birthDate", "March 1970")
h.apply_date(entity, "birthDate", "1970")

# Multiple formats
date = h.parse_formats(
    "15/03/1970",
    ["%d/%m/%Y", "%m/%d/%Y"]
)
```

---

## Additional Resources

### External Documentation

- **FollowTheMoney:** https://followthemoney.tech/
  - Schema explorer: https://followthemoney.tech/explorer/schemata/
  - Property types: https://followthemoney.tech/explorer/types/

- **Rigour (data cleaning):** https://rigour.followthemoney.tech/

- **Project documentation:** Built with MkDocs (see `zavod/mkdocs.yml`)

### Related Repositories

- **Nomenklatura:** Entity resolution and deduplication
- **FollowTheMoney:** Schema and data model
- **Rigour:** Data cleaning functions

### Getting Help

- GitHub Issues: https://github.com/opensanctions/opensanctions/issues
- Discussions: https://github.com/opensanctions/opensanctions/discussions
- Documentation: Check `zavod/docs/` directory

---

## Recent Changes and Development

See `git log` for recent changes. Key branches:
- `main` - Stable release
- Feature branches prefixed with `claude/`

Latest commits:
```
4b923ce Merge pull request #3038 from opensanctions/nca-enforcements
6f20303 Tighten up address prompt
6a2125b change the prefix
fa30a37 rename
6b2dc31 More-fixes-14-11 (#3069)
```

---

*Last updated: 2024-11-16*
