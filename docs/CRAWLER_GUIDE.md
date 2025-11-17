# Crawler Development Guide

## Introduction

This guide provides detailed instructions for developing high-quality crawlers for the OpenSanctions platform. Crawlers extract data from sanctions lists, PEP databases, and other KYC/AML screening sources.

## Table of Contents

1. [Crawler Anatomy](#crawler-anatomy)
2. [Data Source Analysis](#data-source-analysis)
3. [Entity Modeling](#entity-modeling)
4. [Data Cleaning](#data-cleaning)
5. [Handling Edge Cases](#handling-edge-cases)
6. [Best Practices](#best-practices)
7. [Common Patterns](#common-patterns)
8. [Troubleshooting](#troubleshooting)

## Crawler Anatomy

### Minimal Crawler

```python
from zavod import Context


def crawl(context: Context) -> None:
    """Main crawler entry point."""
    # 1. Fetch data
    path = context.fetch_resource("source.xml", context.dataset.data.url)
    context.export_resource(path, "text/xml", title=context.SOURCE_TITLE)

    # 2. Parse data
    doc = context.parse_resource_xml(path)

    # 3. Process data
    for node in doc.findall(".//Entry"):
        entity = process_entry(context, node)
        if entity:
            context.emit(entity)


def process_entry(context: Context, node):
    """Process a single entry."""
    # Create entity, add properties, return
    pass
```

### Complete Crawler Template

```python
from typing import Dict, Optional, Any
from lxml import etree
from normality import collapse_spaces

from zavod import Context
from zavod import helpers as h


def crawl_person(
    context: Context,
    node: etree._Element,
    program_name: str
) -> None:
    """
    Parse a person entry from the source data.

    Args:
        context: Crawler execution context
        node: XML element containing person data
        program_name: Sanctions program name
    """
    # Extract and validate basic data
    external_id = node.get("id")
    if not external_id:
        context.log.warning("Missing ID", node=etree.tostring(node)[:200])
        return

    first_name = node.findtext("./FirstName")
    last_name = node.findtext("./LastName")

    if not first_name or not last_name:
        context.log.warning(
            "Missing name components",
            id=external_id,
            first=first_name,
            last=last_name
        )
        return

    # Create entity with deterministic ID
    person = context.make("Person")
    person.id = context.make_id(external_id, first_name, last_name)

    # Add names
    full_name = h.make_name(
        first_name=first_name,
        last_name=last_name,
        middle_name=node.findtext("./MiddleName")
    )
    person.add("name", full_name)
    person.add("firstName", first_name)
    person.add("lastName", last_name)

    # Add aliases
    for alias_node in node.findall("./Alias"):
        alias_name = collapse_spaces(alias_node.text)
        if alias_name:
            person.add("alias", alias_name)

    # Add birth date
    dob = node.findtext("./DateOfBirth")
    if dob:
        parsed_dob = h.parse_date(dob, ["%Y-%m-%d", "%d/%m/%Y", "%Y"])
        person.add("birthDate", parsed_dob)

    # Add nationality with lookup
    for nat_node in node.findall("./Nationality"):
        nat_text = collapse_spaces(nat_node.text)
        if nat_text:
            country_code = context.lookup_value("type.country", nat_text)
            if country_code:
                person.add("nationality", country_code)
            else:
                context.log.warning(
                    "Unknown country",
                    value=nat_text,
                    entity_id=person.id
                )

    # Add identifiers
    for id_node in node.findall("./Identifier"):
        id_type = id_node.get("type")
        id_value = collapse_spaces(id_node.text)

        if id_value:
            if id_type == "passport":
                person.add("passportNumber", id_value)
            elif id_type == "national_id":
                person.add("nationalIdNumber", id_value)
            else:
                context.log.warning(
                    "Unknown identifier type",
                    type=id_type,
                    value=id_value
                )

    # Add addresses
    for addr_node in node.findall("./Address"):
        h.apply_address(
            context,
            person,
            full=addr_node.findtext("./Full"),
            street=addr_node.findtext("./Street"),
            city=addr_node.findtext("./City"),
            postal_code=addr_node.findtext("./PostalCode"),
            country=addr_node.findtext("./Country")
        )

    # Add topic
    person.add("topics", "sanction")

    # Create sanction
    sanction = h.make_sanction(context, person, key=external_id)
    sanction.add("program", program_name)

    listing_date = node.findtext("./ListingDate")
    if listing_date:
        parsed_date = h.parse_date(listing_date, ["%Y-%m-%d"])
        sanction.add("startDate", parsed_date)

    sanction.add("authority", context.dataset.publisher.name)
    sanction.add("sourceUrl", context.dataset.url)

    # Emit entities
    context.emit(person)
    context.emit(sanction)


def crawl_organization(
    context: Context,
    node: etree._Element,
    program_name: str
) -> None:
    """Parse an organization entry."""
    # Similar structure to crawl_person
    pass


def crawl(context: Context) -> None:
    """Main crawler entry point."""
    # Fetch source data
    path = context.fetch_resource("source.xml", context.dataset.data.url)
    context.export_resource(path, "text/xml", title=context.SOURCE_TITLE)

    # Parse XML
    doc = context.parse_resource_xml(path)
    doc = h.remove_namespace(doc)

    # Extract program name if available
    program_name = doc.findtext(".//ProgramName", "Unknown Program")

    # Process persons
    person_count = 0
    for node in doc.findall(".//Person"):
        crawl_person(context, node, program_name)
        person_count += 1

    # Process organizations
    org_count = 0
    for node in doc.findall(".//Organization"):
        crawl_organization(context, node, program_name)
        org_count += 1

    context.log.info(
        "Crawl completed",
        persons=person_count,
        organizations=org_count,
        total_entities=context.entity_count()
    )
```

## Data Source Analysis

### Step 1: Document the Source

Before coding, thoroughly analyze the data source:

1. **Source Authority**
   - Official government agency?
   - International organization?
   - Commercial provider?
   - Credibility assessment?

2. **Data Format**
   - XML, JSON, CSV, PDF, HTML?
   - Encoding (UTF-8, Latin-1)?
   - Structure (flat, nested, hybrid)?

3. **Update Frequency**
   - Real-time, daily, weekly, monthly?
   - How to detect updates?
   - Historical data available?

4. **Data Quality**
   - Consistency of field names?
   - Missing data patterns?
   - Error rates?
   - Data entry conventions?

### Step 2: Sample Data Analysis

```python
# Quick exploration script
from zavod import Context
from zavod.tests.helpers import get_test_context

context = get_test_context()

# Download sample
path = context.fetch_resource("sample.xml", "https://example.gov/data.xml")

# Parse and explore
doc = context.parse_resource_xml(path)

# Inspect structure
context.inspect(etree.tostring(doc, pretty_print=True)[:5000])

# Count elements
print(f"Total entries: {len(doc.findall('.//Entry'))}")
print(f"With IDs: {len(doc.findall('.//Entry[@id]'))}")
print(f"With names: {len(doc.findall('.//Entry/Name'))}")
```

### Step 3: Map to FtM Schema

| Source Field | FtM Schema | FtM Property | Notes |
|--------------|------------|--------------|-------|
| `FirstName` | Person | firstName | Direct mapping |
| `LastName` | Person | lastName | Direct mapping |
| `DOB` | Person | birthDate | Parse date, multiple formats |
| `Nationality` | Person | nationality | Use lookup for country codes |
| `Passport` | Person | passportNumber | May have multiple |
| `Program` | Sanction | program | Sanction program name |
| `ListDate` | Sanction | startDate | Date added to list |

## Entity Modeling

### Choosing the Right Schema

**Person** - Natural persons:
```python
person = context.make("Person")
person.add("name", "John Smith")
person.add("birthDate", "1970-01-01")
person.add("nationality", "US")
person.add("topics", "sanction")
```

**Organization** - Non-commercial entities:
```python
org = context.make("Organization")
org.add("name", "Humanitarian Organization")
org.add("country", "CH")
org.add("topics", "sanction")
```

**Company** - Commercial entities:
```python
company = context.make("Company")
company.add("name", "Acme Corporation")
company.add("jurisdiction", "US")
company.add("registrationNumber", "123456789")
company.add("topics", "sanction")
```

**LegalEntity** - When type is unclear:
```python
entity = context.make("LegalEntity")
entity.add("name", "Entity Name")
entity.add("topics", "sanction")
```

### Entity Relationships

**Sanctions**:
```python
# Create person
person = context.make("Person")
person.id = context.make_id("john-smith")
person.add("name", "John Smith")

# Link sanction
sanction = h.make_sanction(context, person, key="sanction-123")
sanction.add("program", "SDGT")
sanction.add("authority", "OFAC")
sanction.add("startDate", "2023-01-15")

context.emit(person)
context.emit(sanction)
```

**Ownership**:
```python
# Owner and asset
owner = context.make("Person")
owner.id = context.make_id("owner-1")

company = context.make("Company")
company.id = context.make_id("company-1")

# Relationship
ownership = context.make("Ownership")
ownership.id = context.make_id(owner.id, company.id)
ownership.add("owner", owner.id)
ownership.add("asset", company.id)
ownership.add("percentage", "51")
ownership.add("startDate", "2020-01-01")

context.emit(owner)
context.emit(company)
context.emit(ownership)
```

**Family Relationships**:
```python
person = context.make("Person")
person.id = context.make_id("person-1")

relative = context.make("Person")
relative.id = context.make_id("person-2")

family = context.make("Family")
family.id = context.make_id(person.id, relative.id)
family.add("person", person.id)
family.add("relative", relative.id)
family.add("relationship", "spouse")

context.emit(person)
context.emit(relative)
context.emit(family)
```

## Data Cleaning

### Name Normalization

```python
from normality import collapse_spaces, slugify
from zavod import helpers as h

# Clean whitespace
raw_name = "  John   Smith  "
clean_name = collapse_spaces(raw_name)  # "John Smith"

# Build full name from parts
full_name = h.make_name(
    first_name="John",
    last_name="Smith",
    middle_name="Robert"
)  # "John Robert Smith"

# Handle multiple formats
entity.add("name", "John Smith")
entity.add("name", "Smith, John")
entity.add("name", "SMITH John")
```

### Date Parsing

```python
from zavod import helpers as h

# Multiple date formats
date_str = "15/03/2024"
parsed = h.parse_date(date_str, [
    "%Y-%m-%d",      # 2024-03-15
    "%d/%m/%Y",      # 15/03/2024
    "%m/%d/%Y",      # 03/15/2024
    "%Y",            # 2024
    "%b %d, %Y",     # Mar 15, 2024
])

# Check for partial dates
if parsed and not h.check_no_year(parsed):
    entity.add("birthDate", parsed)

# Handle date ranges
birth_range = "1970-1975"
if "-" in birth_range:
    start, end = birth_range.split("-")
    entity.add("birthDate", start, quiet=True)  # Best guess
```

### Country Normalization

```python
# Use lookups for country mapping
country_name = "RUSSIAN FEDERATION"
country_code = context.lookup_value("type.country", country_name)
if country_code:
    entity.add("nationality", country_code)  # "RU"

# In YAML:
# lookups:
#   type.country:
#     normalize: true
#     lowercase: true
#     options:
#       - match: "RUSSIAN FEDERATION"
#         value: RU
#       - match: "russia"
#         value: RU
```

### Address Cleaning

```python
from zavod import helpers as h

# Parse full address
full_address = "123 Main Street, New York, NY 10001, United States"
address = h.make_address(context, full=full_address, country_code="US")
entity.add("address", address)

# Or build from parts
h.apply_address(
    context,
    entity,
    street="123 Main Street",
    city="New York",
    region="NY",
    postal_code="10001",
    country="US"
)
```

### Identifier Validation

```python
from zavod import helpers as h

# IBAN validation
iban = "DE89370400440532013000"
if h.is_iban(iban):
    entity.add("iban", iban)
else:
    context.log.warning("Invalid IBAN", value=iban)

# BIC validation
bic = "DEUTDEFF"
if h.is_bic(bic):
    entity.add("bic", bic)

# LEI validation
lei = "549300VWBHQZK9UBQ528"
if h.is_lei(lei):
    entity.add("leiCode", lei)

# Custom validation
if len(passport_number) >= 6:
    entity.add("passportNumber", passport_number)
```

## Handling Edge Cases

### Missing Required Fields

```python
def crawl_entry(context: Context, node: etree._Element) -> None:
    """Process entry with validation."""
    # Extract critical fields
    entry_id = node.get("id")
    name = node.findtext("./Name")

    # Validate
    if not entry_id:
        context.log.error("Missing ID", node=etree.tostring(node)[:200])
        return  # Skip this entry

    if not name:
        context.log.warning("Missing name", id=entry_id)
        # Decide: skip or use placeholder?
        return

    # Continue processing
    entity = context.make("LegalEntity")
    entity.id = context.make_id(entry_id)
    entity.add("name", name)
    context.emit(entity)
```

### Ambiguous Entity Types

```python
def create_entity(context: Context, entry_type: str, name: str):
    """Create entity with type detection."""
    # Use lookup for entity type mapping
    entity_schema = context.lookup_value("type.entity", entry_type)

    if entity_schema:
        entity = context.make(entity_schema)
    elif "individual" in entry_type.lower():
        entity = context.make("Person")
    elif "company" in entry_type.lower():
        entity = context.make("Company")
    else:
        # Fallback to generic type
        entity = context.make("LegalEntity")
        context.log.warning("Unknown entity type", type=entry_type)

    entity.add("name", name)
    return entity
```

### Multiple Values

```python
# Multiple nationalities
for nationality in nationalities:
    country_code = context.lookup_value("type.country", nationality)
    if country_code:
        entity.add("nationality", country_code)

# Multiple aliases
for alias in aliases:
    clean_alias = collapse_spaces(alias)
    if clean_alias and clean_alias != entity.first("name"):
        entity.add("alias", clean_alias)

# Multiple addresses
for address_data in addresses:
    h.apply_address(context, entity, **address_data)
```

### Data Quality Issues

```python
# Handle encoding issues
text = node.text
if text:
    # Fix common encoding problems
    text = text.encode('latin1').decode('utf8', errors='ignore')
    text = collapse_spaces(text)

# Handle malformed dates
try:
    date = h.parse_date(date_str, ["%Y-%m-%d", "%d/%m/%Y"])
    if date:
        entity.add("birthDate", date)
except Exception as e:
    context.log.warning("Date parse error", value=date_str, error=str(e))

# Handle numeric fields
try:
    percentage = float(percentage_str.replace("%", "").strip())
    if 0 <= percentage <= 100:
        ownership.add("percentage", str(percentage))
except ValueError:
    context.log.warning("Invalid percentage", value=percentage_str)
```

## Best Practices

### 1. Deterministic IDs

```python
# Good - Same ID across runs
entity.id = context.make_id("external-id", "john-smith", "1970-01-01")

# Good - Slug for readability
entity.id = context.make_slug("us", "ofac", "sdn", "12345")

# Bad - Random ID changes every run
entity.id = str(uuid.uuid4())
```

### 2. Comprehensive Logging

```python
# Good - Structured logging with context
context.log.info(
    "Processing entry",
    entry_id=entry_id,
    entry_type=entry_type,
    has_name=bool(name)
)

# Good - Warning for unexpected data
context.log.warning(
    "Unexpected status value",
    value=status,
    entry_id=entry_id,
    expected=["active", "inactive"]
)

# Bad - Print statements
print(f"Processing {entry_id}")
```

### 3. Entity Validation

```python
# Good - Validate before emitting
if not entity.id:
    raise ValueError(f"Entity missing ID: {entity}")

if not entity.has("name"):
    context.log.warning("Entity missing name", id=entity.id)

context.emit(entity)
```

### 4. Error Recovery

```python
# Good - Continue on non-critical errors
for entry in entries:
    try:
        process_entry(context, entry)
    except ValueError as e:
        context.log.error(
            "Entry processing failed",
            entry=entry.get("id"),
            error=str(e)
        )
        continue  # Process remaining entries

# Bad - Crash on first error
for entry in entries:
    process_entry(context, entry)  # May crash entire crawl
```

### 5. Resource Management

```python
# Good - Use context.fetch_resource for caching
path = context.fetch_resource("data.xml", url)

# Good - Export source for provenance
context.export_resource(path, "text/xml", title=context.SOURCE_TITLE)

# Good - Stream large files
with open(path, "r") as fh:
    for row in csv.DictReader(fh):
        process_row(context, row)
```

## Common Patterns

### Pattern: XML Parsing

```python
from lxml import etree
from zavod import helpers as h

def crawl(context: Context) -> None:
    path = context.fetch_resource("source.xml", url)
    doc = context.parse_resource_xml(path)

    # Remove namespace for easier querying
    doc = h.remove_namespace(doc)

    # XPath queries
    for entry in doc.findall(".//Entry"):
        # Get attributes
        entry_id = entry.get("id")

        # Get text content
        name = entry.findtext("./Name")

        # Get nested elements
        for alias in entry.findall("./Aliases/Alias"):
            alias_text = alias.text
```

### Pattern: JSON Parsing

```python
import json

def crawl(context: Context) -> None:
    path = context.fetch_resource("source.json", url)

    with open(path, "r") as fh:
        data = json.load(fh)

    for entry in data.get("entries", []):
        process_entry(context, entry)
```

### Pattern: CSV Parsing

```python
import csv

def crawl(context: Context) -> None:
    path = context.fetch_resource("source.csv", url)

    with open(path, "r", encoding="utf-8") as fh:
        for row in csv.DictReader(fh):
            entity = context.make("Person")
            entity.id = context.make_id(row["id"])
            entity.add("name", row["name"])
            context.emit(entity)
```

### Pattern: HTML Scraping

```python
from lxml import html

def crawl(context: Context) -> None:
    doc = context.fetch_html(url, cache_days=1)

    # XPath queries
    for row in doc.findall('.//table[@class="data"]/tbody/tr'):
        cells = row.findall("./td")
        if len(cells) >= 3:
            name = cells[0].text_content().strip()
            dob = cells[1].text_content().strip()
            nationality = cells[2].text_content().strip()

            entity = create_entity(context, name, dob, nationality)
            context.emit(entity)
```

### Pattern: Paginated APIs

```python
def crawl(context: Context) -> None:
    page = 1
    total_count = 0

    while True:
        url = f"https://api.example.gov/sanctions?page={page}"
        data = context.fetch_json(url, cache_days=1)

        entries = data.get("results", [])
        if not entries:
            break  # No more pages

        for entry in entries:
            process_entry(context, entry)
            total_count += 1

        page += 1

    context.log.info("Pagination complete", pages=page, entries=total_count)
```

## Troubleshooting

### Issue: No entities emitted

**Diagnosis:**
```python
# Add debug logging
context.log.info("Starting crawl")
context.log.info("Entries found", count=len(entries))

for entry in entries:
    context.log.info("Processing entry", entry_id=entry.get("id"))
    # ...
```

**Common causes:**
- Wrong XPath/selector
- Missing entity.id assignment
- Validation failing silently
- Empty source data

### Issue: Duplicate entities

**Diagnosis:**
```python
# Check ID generation
entity.id = context.make_id(external_id, name, dob)
context.log.info("Generated ID", id=entity.id)
```

**Common causes:**
- Non-deterministic ID generation
- Missing key in make_id()
- Processing same entry multiple times

### Issue: Date parsing fails

**Diagnosis:**
```python
# Test date formats
from zavod import helpers as h

test_dates = ["15/03/2024", "2024-03-15", "Mar 15, 2024"]
for date_str in test_dates:
    result = h.parse_date(date_str, ["%d/%m/%Y", "%Y-%m-%d", "%b %d, %Y"])
    print(f"{date_str} -> {result}")
```

**Common causes:**
- Wrong date format string
- Locale-specific month names
- Timezone issues

### Issue: Type errors

**Diagnosis:**
```bash
# Run type checker
cd zavod
mypy --strict --exclude zavod/tests zavod/
```

**Common causes:**
- Missing type annotations
- Using `None` without `Optional`
- Incorrect return types

## Resources

- **FtM Schema Explorer**: https://followthemoney.tech/explorer/schemata/
- **Property Types**: https://followthemoney.tech/explorer/types/
- **Rigour Docs**: https://rigour.followthemoney.tech/
- **Example Crawlers**: `datasets/` directory
- **Helper Functions**: `zavod/zavod/helpers/`

---

**Document Version**: 1.0
**Last Updated**: 2024-11-17
**Maintainer**: OpenSanctions Team
