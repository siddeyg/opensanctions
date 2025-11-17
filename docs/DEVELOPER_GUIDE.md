# OpenSanctions Developer Guide

## Table of Contents

1. [Getting Started](#getting-started)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Creating a New Crawler](#creating-a-new-crawler)
5. [Testing](#testing)
6. [Code Style and Standards](#code-style-and-standards)
7. [Common Patterns](#common-patterns)
8. [Debugging](#debugging)
9. [Performance Optimization](#performance-optimization)
10. [Contributing](#contributing)

## Getting Started

### Prerequisites

- **Python 3.12** or higher
- **Git** for version control
- **Docker** (optional, for containerized development)
- **PostgreSQL** (optional, for production-like testing)

### Clone and Setup

```bash
# Clone the repository
git clone https://github.com/opensanctions/opensanctions.git
cd opensanctions

# Create virtual environment
python3.12 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install zavod in development mode
cd zavod
pip install -e ".[dev]"
cd ..

# Install pre-commit hooks
pre-commit install
```

### Verify Installation

```bash
# Run tests
cd zavod
pytest zavod/tests/

# Type checking
mypy --strict --exclude zavod/tests zavod/

# Run a sample crawler
cd ..
zavod crawl datasets/us/ofac/us_ofac_sdn.yml
```

## Development Environment Setup

### IDE Configuration

#### VS Code

Create `.vscode/settings.json`:

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.mypyEnabled": true,
  "python.linting.mypyArgs": [
    "--strict",
    "--exclude",
    "zavod/tests"
  ],
  "python.formatting.provider": "black",
  "editor.formatOnSave": true,
  "[python]": {
    "editor.codeActionsOnSave": {
      "source.organizeImports": true
    }
  },
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": [
    "zavod/tests"
  ]
}
```

#### PyCharm

1. Configure Python interpreter: `Settings → Project → Python Interpreter`
2. Enable mypy: `Settings → Tools → Python Integrated Tools → Type Checker: mypy`
3. Set test runner: `Settings → Tools → Python Integrated Tools → Testing: pytest`

### Environment Variables

Create `.env` file in project root:

```bash
# Database configuration
DATABASE_URL=postgresql://user:password@localhost/opensanctions
# or for SQLite:
# DATABASE_URL=sqlite:///data/opensanctions.db

# Storage backend
OPENSANCTIONS_STORAGE_BACKEND=fs
OPENSANCTIONS_DATA_PATH=/path/to/data

# Optional: API keys for enhanced crawlers
ZYTE_API_KEY=your_zyte_api_key
OPENAI_API_KEY=your_openai_api_key

# Debug mode
ZAVOD_DEBUG=true
```

## Project Structure

```
opensanctions/
├── zavod/                      # Core ETL framework
│   ├── zavod/
│   │   ├── __init__.py
│   │   ├── context.py         # Context implementation
│   │   ├── entity.py          # Entity model
│   │   ├── meta.py            # Dataset metadata
│   │   ├── runtime/           # Execution runtime
│   │   ├── store/             # Storage backends
│   │   ├── helpers/           # Utility modules
│   │   │   ├── addresses.py
│   │   │   ├── dates.py
│   │   │   ├── sanctions.py
│   │   │   └── ...
│   │   └── tests/             # Unit tests
│   ├── pyproject.toml         # Dependencies
│   └── setup.py
├── datasets/                   # Crawler implementations
│   ├── us/                    # United States datasets
│   │   ├── ofac/
│   │   │   ├── us_ofac_sdn.yml
│   │   │   └── crawler.py
│   │   └── ...
│   ├── eu/                    # European Union datasets
│   ├── gb/                    # United Kingdom datasets
│   └── ...                    # 89 country directories
├── ui/                        # Next.js admin interface
│   ├── app/
│   ├── components/
│   └── package.json
├── docs/                      # Documentation
│   ├── ARCHITECTURE.md
│   ├── DEVELOPER_GUIDE.md
│   └── ...
├── data/                      # Output data (gitignored)
│   └── datasets/
│       └── <dataset_name>/
│           ├── entities.ftm.json
│           ├── issues.log
│           └── ...
└── CLAUDE.md                  # Project instructions
```

## Creating a New Crawler

### Step 1: Choose Dataset Location

Determine the appropriate directory based on jurisdiction:

```bash
# For US-based sources
datasets/us/agency_name/

# For EU-based sources
datasets/eu/agency_name/

# For international organizations
datasets/xx/organization_name/
```

### Step 2: Create YAML Configuration

Create `datasets/us/example/us_example_sanctions.yml`:

```yaml
name: us_example_sanctions
title: US Example Agency Sanctions List
prefix: us-ex
coverage:
  frequency: daily
  start: "2024-01-01"
deploy:
  memory: "1000Mi"
  disk: "2Gi"
  schedule: "@daily"
ci_test: true
entry_point: crawler.py
publisher:
  name: Example Sanctions Authority
  description: Fictional example for documentation
  country: us
  url: https://example.gov/sanctions
  official: true
data:
  url: https://example.gov/downloads/sanctions.xml
  format: XML
exports:
  - statistics.json
  - entities.ftm.json
  - targets.simple.csv
```

### Step 3: Create Crawler Implementation

Create `datasets/us/example/crawler.py`:

```python
from typing import Dict
from lxml import etree

from zavod import Context
from zavod import helpers as h


def crawl_person(context: Context, node: etree._Element) -> None:
    """Parse a person entry from XML."""
    # Extract basic information
    first_name = node.findtext("./FirstName")
    last_name = node.findtext("./LastName")
    dob = node.findtext("./DateOfBirth")

    # Validate required fields
    if not first_name or not last_name:
        context.log.warning("Missing name", node=etree.tostring(node))
        return

    # Create person entity
    person = context.make("Person")
    person.id = context.make_id(first_name, last_name, dob)

    # Add name
    full_name = h.make_name(
        first_name=first_name,
        last_name=last_name
    )
    person.add("name", full_name)
    person.add("firstName", first_name)
    person.add("lastName", last_name)

    # Add birth date with validation
    if dob:
        parsed_date = h.parse_date(dob, ["%Y-%m-%d", "%d/%m/%Y"])
        person.add("birthDate", parsed_date)

    # Add nationality
    nationality = node.findtext("./Nationality")
    if nationality:
        country_code = context.lookup_value("type.country", nationality)
        if country_code:
            person.add("nationality", country_code)

    # Add topic
    person.add("topics", "sanction")

    # Create sanction entity
    sanction_id = node.get("id")
    if sanction_id:
        sanction = h.make_sanction(
            context,
            person,
            key=sanction_id
        )

        # Add sanction details
        program = node.findtext("./Program")
        if program:
            sanction.add("program", program)

        listing_date = node.findtext("./ListingDate")
        if listing_date:
            parsed_date = h.parse_date(listing_date, ["%Y-%m-%d"])
            sanction.add("startDate", parsed_date)

        sanction.add("authority", "Example Sanctions Authority")
        sanction.add("sourceUrl", context.dataset.url)

        context.emit(sanction)

    # Emit person entity
    context.emit(person)


def crawl(context: Context) -> None:
    """Main crawler entry point."""
    # Fetch the XML file
    path = context.fetch_resource("source.xml", context.dataset.data.url)
    context.export_resource(path, "text/xml", title=context.SOURCE_TITLE)

    # Parse XML
    doc = context.parse_resource_xml(path)

    # Remove namespace for easier querying
    doc = h.remove_namespace(doc)

    # Process each person entry
    for node in doc.findall(".//Person"):
        crawl_person(context, node)

    context.log.info(
        "Crawl completed",
        entities=context.entity_count()
    )
```

### Step 4: Add Lookups (if needed)

In the YAML file, add lookup mappings:

```yaml
lookups:
  type.country:
    normalize: true
    lowercase: true
    options:
      - match: "UNITED STATES OF AMERICA"
        value: US
      - match: "RUSSIAN FEDERATION"
        value: RU
      - match: "PEOPLE'S REPUBLIC OF CHINA"
        value: CN
```

### Step 5: Test the Crawler

```bash
# Run the crawler
zavod crawl datasets/us/example/us_example_sanctions.yml

# Check output
ls data/datasets/us_example_sanctions/
cat data/datasets/us_example_sanctions/issues.log

# Inspect entities
head -n 20 data/datasets/us_example_sanctions/entities.ftm.json
```

### Step 6: Add Tests

Create `datasets/us/example/test_crawler.py`:

```python
from zavod.tests.helpers import run_crawler


def test_us_example_sanctions():
    """Test the example sanctions crawler."""
    result = run_crawler("us_example_sanctions")

    # Verify entities were created
    assert result.entity_count > 0

    # Verify no errors
    assert result.error_count == 0

    # Check for specific entity types
    entities = list(result.entities)
    person_count = sum(1 for e in entities if e.schema.name == "Person")
    sanction_count = sum(1 for e in entities if e.schema.name == "Sanction")

    assert person_count > 0
    assert sanction_count > 0
```

## Testing

### Running Tests

```bash
# Run all tests
cd zavod
pytest

# Run specific test file
pytest zavod/tests/test_context.py

# Run with coverage
pytest --cov=zavod --cov-report=html

# Run with verbose output
pytest -v

# Run type checking
mypy --strict --exclude zavod/tests zavod/
```

### Writing Good Tests

```python
from zavod import Context
from zavod.tests.helpers import get_test_context


def test_entity_creation():
    """Test creating and emitting entities."""
    context = get_test_context()

    # Create entity
    person = context.make("Person")
    person.id = context.make_id("test-person")
    person.add("name", "John Doe")

    # Validate
    assert person.schema.name == "Person"
    assert person.id == context.make_id("test-person")

    # Emit
    context.emit(person)
    assert context.entity_count() == 1


def test_date_parsing():
    """Test date parsing helper."""
    from zavod.helpers.dates import parse_date

    # Test various formats
    assert parse_date("2024-01-15", ["%Y-%m-%d"]) == "2024-01-15"
    assert parse_date("15/01/2024", ["%d/%m/%Y"]) == "2024-01-15"
    assert parse_date("invalid", ["%Y-%m-%d"]) is None


def test_lookup_resolution():
    """Test lookup system."""
    context = get_test_context()

    # Add lookup configuration
    context.dataset.lookups = {
        "type.country": {
            "normalize": True,
            "options": [
                {"match": "USA", "value": "US"}
            ]
        }
    }

    # Test lookup
    result = context.lookup_value("type.country", "USA")
    assert result == "US"
```

## Code Style and Standards

### Type Annotations

**All code must be fully typed**:

```python
# Good
def make_sanction(
    context: Context,
    entity: Entity,
    key: str,
    program: Optional[str] = None
) -> Entity:
    """Create sanction entity."""
    sanction: Entity = context.make("Sanction")
    return sanction


# Bad - missing types
def make_sanction(context, entity, key, program=None):
    sanction = context.make("Sanction")
    return sanction
```

### Error Handling

**Fail fast on unexpected data**:

```python
# Good - explicit validation
if status not in ["active", "inactive"]:
    raise ValueError(f"Unexpected status: {status}")

# Good - specific checks
if value is None:
    context.log.warning("Missing value", field="name")
    return

# Bad - silent failures
if value:  # Too broad, accepts "", [], {}, etc.
    entity.add("property", value)
```

### Logging

```python
# Use structured logging
context.log.info("Processing entry", entry_id=entry_id, count=count)
context.log.warning("Invalid date", value=date_str, field="birthDate")
context.log.error("Failed to parse", error=str(e))

# Use inspect() for debugging
context.inspect(complex_data_structure)
```

### Documentation

```python
def crawl_entry(context: Context, data: Dict[str, str]) -> None:
    """
    Parse a single entry from the source data.

    Args:
        context: The crawler execution context
        data: Dictionary containing entry fields

    Returns:
        None. Entities are emitted via context.emit()

    Raises:
        ValueError: If required fields are missing
    """
    pass
```

## Common Patterns

### Pattern 1: Parsing XML with Namespaces

```python
from zavod import helpers as h

def crawl(context: Context) -> None:
    path = context.fetch_resource("source.xml", url)
    doc = context.parse_resource_xml(path)

    # Remove namespace
    doc = h.remove_namespace(doc)

    # Now can query without namespace prefixes
    for node in doc.findall(".//Entry"):
        process_entry(context, node)
```

### Pattern 2: Handling Multiple Name Formats

```python
from zavod import helpers as h

# Method 1: Separate first/last name
full_name = h.make_name(
    first_name="John",
    last_name="Smith",
    middle_name="Robert"
)

# Method 2: Full name parsing
name_parts = h.split_name("John Robert Smith")
entity.add("firstName", name_parts.get("first"))
entity.add("lastName", name_parts.get("last"))

# Method 3: Multiple name formats
entity.add("name", "John Smith")
entity.add("name", "Smith, John")
entity.add("alias", "Johnny Smith")
```

### Pattern 3: Address Handling

```python
from zavod import helpers as h

# Create address entity
address = h.make_address(
    context,
    full="123 Main St, New York, NY 10001, USA",
    country_code="US"
)
entity.add("address", address)

# Or apply address to entity
h.apply_address(
    context,
    entity,
    street="123 Main St",
    city="New York",
    region="NY",
    postal_code="10001",
    country="US"
)
```

### Pattern 4: Relationships

```python
# Create entities
person = context.make("Person")
person.id = context.make_id("person-1")

company = context.make("Company")
company.id = context.make_id("company-1")

# Create relationship
ownership = context.make("Ownership")
ownership.id = context.make_id(person.id, company.id)
ownership.add("owner", person.id)
ownership.add("asset", company.id)
ownership.add("percentage", "51")
ownership.add("startDate", "2020-01-01")

context.emit(person)
context.emit(company)
context.emit(ownership)
```

### Pattern 5: Identifier Validation

```python
from zavod import helpers as h

# IBAN
iban = "DE89370400440532013000"
if h.is_iban(iban):
    entity.add("iban", iban)

# BIC/SWIFT
bic = "DEUTDEFF"
if h.is_bic(bic):
    entity.add("bic", bic)

# LEI (Legal Entity Identifier)
lei = "549300VWBHQZK9UBQ528"
if h.is_lei(lei):
    entity.add("leiCode", lei)
```

## Debugging

### Debug Mode

```bash
# Enable debug logging
export ZAVOD_DEBUG=true
zavod crawl datasets/us/example/us_example_sanctions.yml
```

### Using inspect()

```python
# Pretty-print complex data
context.inspect(data_structure)

# Inspect entities before emitting
context.inspect(person.to_dict())
context.emit(person)
```

### Checking Issues

```bash
# View issues log
cat data/datasets/<dataset_name>/issues.log

# Filter for errors
cat data/datasets/<dataset_name>/issues.log | jq 'select(.level=="error")'

# Filter for specific warnings
cat data/datasets/<dataset_name>/issues.log | jq 'select(.message | contains("Missing"))'
```

### Interactive Debugging

```python
# Add breakpoint
import pdb; pdb.set_trace()

# Or use ipdb for better experience
import ipdb; ipdb.set_trace()
```

## Performance Optimization

### Caching

```python
# Fetch resource with caching (default: cache forever)
path = context.fetch_resource("data.xml", url)

# Fetch HTML with time-based cache
doc = context.fetch_html(url, cache_days=1)

# Fetch JSON with cache
data = context.fetch_json(url, cache_days=7)
```

### Batch Processing

```python
# Process in batches
batch_size = 1000
entities = []

for item in items:
    entity = create_entity(context, item)
    entities.append(entity)

    if len(entities) >= batch_size:
        for e in entities:
            context.emit(e)
        entities = []

# Emit remaining
for e in entities:
    context.emit(e)
```

### Memory Management

```python
# For large datasets, process incrementally
def crawl(context: Context) -> None:
    path = context.fetch_resource("large_file.csv", url)

    # Stream CSV instead of loading all into memory
    with open(path, "r") as fh:
        for row in csv.DictReader(fh):
            process_row(context, row)
            # Entities emitted immediately, not stored
```

## Contributing

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/new-crawler

# Make changes
# ... edit files ...

# Run tests
cd zavod && pytest && mypy --strict --exclude zavod/tests zavod/

# Commit
git add datasets/us/example/
git commit -m "Add US Example Sanctions crawler"

# Push
git push origin feature/new-crawler

# Create pull request on GitHub
```

### Code Review Checklist

- [ ] All tests pass (`pytest`)
- [ ] Type checking passes (`mypy --strict`)
- [ ] Linting passes (`ruff check`)
- [ ] New crawler has tests
- [ ] YAML configuration is complete
- [ ] Documentation is updated
- [ ] No hardcoded credentials or secrets
- [ ] Error handling is appropriate
- [ ] Logging is structured and informative

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New crawler
- [ ] Bug fix
- [ ] Enhancement
- [ ] Documentation

## Testing
- [ ] Crawler runs successfully
- [ ] Tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Type checking passes
- [ ] Tests pass
- [ ] Documentation updated
```

## Common Issues and Solutions

### Issue: "Entity has no ID"

```python
# Problem
person = context.make("Person")
context.emit(person)  # Error: No ID

# Solution
person.id = context.make_id("unique", "identifier")
context.emit(person)
```

### Issue: "Country code not recognized"

```python
# Problem
entity.add("country", "USA")  # Not ISO 3166-1

# Solution
entity.add("country", "US")  # Use ISO 3166-1 alpha-2
```

### Issue: "Date parsing fails"

```python
# Problem
date = "15/03/2024"
entity.add("birthDate", date)  # Not ISO format

# Solution
from zavod import helpers as h
parsed = h.parse_date("15/03/2024", ["%d/%m/%Y"])
entity.add("birthDate", parsed)  # "2024-03-15"
```

## Resources

- **FollowTheMoney Docs**: https://followthemoney.tech/
- **Rigour Library**: https://rigour.followthemoney.tech/
- **OpenSanctions**: https://opensanctions.org/
- **Zavod Source**: `zavod/zavod/` directory
- **Example Crawlers**: `datasets/` directory

---

**Document Version**: 1.0
**Last Updated**: 2024-11-17
**Maintainer**: OpenSanctions Team
