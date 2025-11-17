# Data Model Documentation

## Overview

OpenSanctions uses the **FollowTheMoney (FtM)** data model, a graph-based schema language designed for representing entities and relationships in financial crime and compliance data. This document provides a comprehensive guide to the data model used in OpenSanctions.

## Core Concepts

### 1. Entities

An **entity** represents a real-world object (person, company, asset, etc.) with:
- **Schema**: Type definition (Person, Company, Sanction, etc.)
- **Properties**: Key-value pairs describing attributes
- **ID**: Unique identifier (deterministic and stable)

### 2. Statements

A **statement** is the atomic unit of data in OpenSanctions:

```
Statement = (Entity ID, Property, Value, Dataset, First Seen, Last Seen)
```

**Example:**
```json
{
  "entity_id": "NK-abc123def456",
  "prop": "name",
  "value": "John Smith",
  "dataset": "us_ofac_sdn",
  "first_seen": "2024-01-15",
  "last_seen": "2024-11-17"
}
```

**Benefits:**
- Complete data lineage
- Temporal tracking
- Multi-source reconciliation
- Audit compliance

### 3. Properties

Properties define attributes of entities:

| Property | Type | Description | Example |
|----------|------|-------------|---------|
| `name` | name | Full name | "John Smith" |
| `birthDate` | date | Date of birth | "1970-01-01" |
| `nationality` | country | Citizenship | "US" |
| `address` | address | Physical address | "123 Main St, New York" |
| `passportNumber` | identifier | Passport ID | "AB1234567" |
| `topics` | topic | Classification | "sanction" |

## Entity Schemas

### Person Schema

Represents natural persons (individuals).

**Key Properties:**
```python
person = context.make("Person")
person.id = context.make_id("unique-identifier")

# Names
person.add("name", "John Robert Smith")      # Full name
person.add("firstName", "John")               # Given name
person.add("lastName", "Smith")               # Family name
person.add("middleName", "Robert")            # Middle name
person.add("alias", "Johnny Smith")           # Alternative name

# Biographical
person.add("birthDate", "1970-01-01")         # Date of birth
person.add("birthPlace", "New York")          # Place of birth
person.add("deathDate", "2024-01-01")         # Date of death
person.add("gender", "male")                  # Gender (male/female)

# Nationality & Residence
person.add("nationality", "US")               # Country code (ISO 3166-1)
person.add("country", "US")                   # Country of residence

# Identifiers
person.add("passportNumber", "AB1234567")     # Passport
person.add("nationalIdNumber", "123-45-6789") # National ID
person.add("taxNumber", "12-3456789")         # Tax ID
person.add("innCode", "1234567890")           # Russian INN

# Contact
person.add("phone", "+1-202-555-0123")        # Phone number
person.add("email", "john@example.com")       # Email address
person.add("website", "https://example.com")  # Website

# Address
person.add("address", "123 Main St, NY")      # Full address

# Classification
person.add("topics", "sanction")              # Topic tag
person.add("position", "CEO")                 # Job title
person.add("political", "true")               # PEP indicator

# Other
person.add("notes", "Additional information")
```

**Full Property List:** https://followthemoney.tech/explorer/schemata/Person/

### Organization Schema

Represents non-commercial entities (NGOs, government bodies, etc.).

**Key Properties:**
```python
org = context.make("Organization")
org.id = context.make_id("unique-identifier")

# Basic
org.add("name", "Humanitarian Organization")
org.add("alias", "HumOrg")
org.add("country", "CH")                      # Jurisdiction

# Contact & Location
org.add("phone", "+41-22-555-0123")
org.add("email", "info@humorg.org")
org.add("website", "https://humorg.org")
org.add("address", "Geneva, Switzerland")

# Classification
org.add("topics", "sanction")
org.add("sector", "humanitarian")

# Identifiers
org.add("registrationNumber", "CHE-123.456.789")

# Dates
org.add("incorporationDate", "2010-01-01")
org.add("dissolutionDate", "2024-01-01")
```

**Full Property List:** https://followthemoney.tech/explorer/schemata/Organization/

### Company Schema

Represents commercial entities (corporations, LLCs, etc.).

**Key Properties:**
```python
company = context.make("Company")
company.id = context.make_id("unique-identifier")

# Basic
company.add("name", "Acme Corporation")
company.add("alias", "Acme Corp")
company.add("jurisdiction", "US")             # Country of registration

# Identifiers
company.add("registrationNumber", "123456789")
company.add("leiCode", "549300VWBHQZK9UBQ528")  # LEI
company.add("taxNumber", "12-3456789")
company.add("isin", "US0378331005")           # Security ISIN

# Contact & Location
company.add("phone", "+1-212-555-0123")
company.add("email", "contact@acme.com")
company.add("website", "https://acme.com")
company.add("address", "123 Corporate Blvd")

# Financial
company.add("vatCode", "DE123456789")         # VAT number
company.add("bic", "DEUTDEFF")                # BIC/SWIFT code
company.add("iban", "DE89370400440532013000") # IBAN

# Classification
company.add("topics", "sanction")
company.add("sector", "technology")

# Dates
company.add("incorporationDate", "2000-01-01")
company.add("dissolutionDate", "2024-01-01")

# Other
company.add("publicListing", "true")
company.add("status", "active")
```

**Full Property List:** https://followthemoney.tech/explorer/schemata/Company/

### LegalEntity Schema

Generic schema for entities when specific type is unclear.

**Usage:**
```python
# Use when entity could be person, organization, or company
entity = context.make("LegalEntity")
entity.id = context.make_id("unique-identifier")
entity.add("name", "Unknown Entity Type")
entity.add("country", "US")
entity.add("topics", "sanction")
```

**Inheritance:**
- Person, Organization, and Company all extend LegalEntity
- Properties common to all three are defined in LegalEntity

## Relationship Schemas

### Sanction Schema

Links an entity to a sanctions designation.

**Structure:**
```python
# Create sanctioned entity
person = context.make("Person")
person.id = context.make_id("person-1")
person.add("name", "John Smith")
person.add("topics", "sanction")

# Create sanction
sanction = context.make("Sanction")
sanction.id = context.make_id("sanction-1")

# Link to entity
sanction.add("entity", person.id)

# Sanction details
sanction.add("program", "SDGT")                     # Program name
sanction.add("authority", "OFAC")                   # Issuing authority
sanction.add("provisions", "E.O. 13224")           # Legal basis
sanction.add("reason", "Terrorism support")         # Designation reason
sanction.add("startDate", "2023-01-15")            # Listing date
sanction.add("endDate", "2024-01-15")              # Delisting date
sanction.add("status", "active")                    # Status
sanction.add("sourceUrl", "https://...")            # Source URL
sanction.add("country", "US")                       # Authority country

# Emit both
context.emit(person)
context.emit(sanction)
```

**Helper Function:**
```python
from zavod import helpers as h

sanction = h.make_sanction(context, person, key="unique-key")
sanction.add("program", "SDGT")
context.emit(sanction)
```

### Ownership Schema

Represents ownership or control relationships.

**Structure:**
```python
# Owner
owner = context.make("Person")
owner.id = context.make_id("owner-1")
owner.add("name", "Jane Doe")

# Asset
company = context.make("Company")
company.id = context.make_id("company-1")
company.add("name", "Acme Corp")

# Ownership
ownership = context.make("Ownership")
ownership.id = context.make_id(owner.id, company.id)
ownership.add("owner", owner.id)              # Link to owner
ownership.add("asset", company.id)            # Link to asset
ownership.add("percentage", "51.5")           # Ownership %
ownership.add("sharesCount", "1000000")       # Number of shares
ownership.add("sharesValue", "10000000")      # Value in currency
ownership.add("startDate", "2020-01-01")      # Acquisition date
ownership.add("endDate", "2024-01-01")        # Disposition date
ownership.add("status", "active")             # Status
ownership.add("role", "shareholder")          # Role type

# Emit all three
context.emit(owner)
context.emit(company)
context.emit(ownership)
```

### Family Schema

Represents family relationships.

**Structure:**
```python
person1 = context.make("Person")
person1.id = context.make_id("person-1")
person1.add("name", "John Smith")

person2 = context.make("Person")
person2.id = context.make_id("person-2")
person2.add("name", "Jane Smith")

family = context.make("Family")
family.id = context.make_id(person1.id, person2.id)
family.add("person", person1.id)
family.add("relative", person2.id)
family.add("relationship", "spouse")          # Type of relationship

context.emit(person1)
context.emit(person2)
context.emit(family)
```

**Relationship Types:**
- `spouse` - Married partner
- `child` - Parent-child
- `sibling` - Brother/sister
- `parent` - Child-parent
- `other` - Other family relation

### Membership Schema

Represents membership in organizations.

**Structure:**
```python
person = context.make("Person")
person.id = context.make_id("person-1")

organization = context.make("Organization")
organization.id = context.make_id("org-1")

membership = context.make("Membership")
membership.id = context.make_id(person.id, organization.id)
membership.add("member", person.id)
membership.add("organization", organization.id)
membership.add("role", "board member")
membership.add("status", "active")
membership.add("startDate", "2020-01-01")

context.emit(person)
context.emit(organization)
context.emit(membership)
```

### Directorship Schema

Represents board positions and directorships.

**Structure:**
```python
person = context.make("Person")
person.id = context.make_id("person-1")

company = context.make("Company")
company.id = context.make_id("company-1")

directorship = context.make("Directorship")
directorship.id = context.make_id(person.id, company.id)
directorship.add("director", person.id)
directorship.add("organization", company.id)
directorship.add("role", "CEO")
directorship.add("status", "active")
directorship.add("startDate", "2020-01-01")

context.emit(person)
context.emit(company)
context.emit(directorship)
```

## Property Types

### Name Type

**Format:** UTF-8 string, normalized whitespace

**Usage:**
```python
entity.add("name", "John Smith")
entity.add("firstName", "John")
entity.add("lastName", "Smith")
entity.add("alias", "Johnny")
```

**Cleaning:**
```python
from normality import collapse_spaces

raw = "  John   Smith  "
clean = collapse_spaces(raw)  # "John Smith"
```

### Date Type

**Format:** ISO 8601 (YYYY-MM-DD, YYYY-MM, or YYYY)

**Usage:**
```python
entity.add("birthDate", "1970-01-01")  # Full date
entity.add("birthDate", "1970-01")     # Year-month
entity.add("birthDate", "1970")        # Year only
```

**Parsing:**
```python
from zavod import helpers as h

# Parse from various formats
date = h.parse_date("15/03/2024", ["%d/%m/%Y"])
# Returns: "2024-03-15"

# Handle partial dates
date = h.parse_date("March 2024", ["%B %Y"])
# Returns: "2024-03"
```

### Country Type

**Format:** ISO 3166-1 alpha-2 country code

**Usage:**
```python
entity.add("nationality", "US")  # United States
entity.add("country", "GB")      # United Kingdom
entity.add("country", "RU")      # Russia
```

**Validation:**
```python
# Use lookups for country name normalization
country_name = "RUSSIAN FEDERATION"
country_code = context.lookup_value("type.country", country_name)
entity.add("nationality", country_code)  # "RU"
```

### Address Type

**Format:** Full address string or structured components

**Usage:**
```python
# Method 1: Full address
entity.add("address", "123 Main St, New York, NY 10001, USA")

# Method 2: Structured via helper
from zavod import helpers as h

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

### Identifier Type

**Format:** Alphanumeric string

**Common Identifiers:**
```python
# Passport
entity.add("passportNumber", "AB1234567")

# National ID
entity.add("nationalIdNumber", "123-45-6789")

# Tax ID
entity.add("taxNumber", "12-3456789")

# LEI (Legal Entity Identifier)
entity.add("leiCode", "549300VWBHQZK9UBQ528")

# IBAN
entity.add("iban", "DE89370400440532013000")

# BIC/SWIFT
entity.add("bic", "DEUTDEFF")
```

**Validation:**
```python
from zavod import helpers as h

if h.is_iban(iban):
    entity.add("iban", iban)

if h.is_bic(bic):
    entity.add("bic", bic)

if h.is_lei(lei):
    entity.add("leiCode", lei)
```

### Topic Type

**Format:** Predefined topic tags

**Common Topics:**
```python
entity.add("topics", "sanction")      # Sanctioned entity
entity.add("topics", "crime")         # Criminal activity
entity.add("topics", "pol")           # Politically exposed
entity.add("topics", "role.pep")      # PEP classification
entity.add("topics", "gov.national")  # Government official
entity.add("topics", "gov.igo")       # International org
```

**Full Topic List:** https://followthemoney.tech/explorer/types/topic/

### URL Type

**Format:** Valid HTTP/HTTPS URL

**Usage:**
```python
entity.add("website", "https://example.com")
entity.add("sourceUrl", "https://source.gov/data")
entity.add("wikipediaUrl", "https://en.wikipedia.org/wiki/...")
```

### Phone Type

**Format:** International format preferred

**Usage:**
```python
entity.add("phone", "+1-202-555-0123")  # US
entity.add("phone", "+44-20-7123-4567") # UK
entity.add("phone", "+7-495-123-4567")  # Russia
```

### Email Type

**Format:** Valid email address

**Usage:**
```python
entity.add("email", "contact@example.com")
entity.add("email", "info@company.org")
```

## Topics and Classification

### Sanction Topics

```python
entity.add("topics", "sanction")           # Generic sanction
entity.add("topics", "sanction.linked")    # Linked to sanctioned
entity.add("topics", "crime.fin")          # Financial crime
entity.add("topics", "crime.terror")       # Terrorism
entity.add("topics", "crime.traffick")     # Human trafficking
entity.add("topics", "crime.cyber")        # Cybercrime
```

### PEP Topics

```python
entity.add("topics", "role.pep")           # Politically exposed
entity.add("topics", "gov.national")       # National government
entity.add("topics", "gov.state")          # State government
entity.add("topics", "gov.igo")            # Intl. organization
entity.add("topics", "gov.judicial")       # Judiciary
entity.add("topics", "gov.legislative")    # Legislature
entity.add("topics", "gov.executive")      # Executive
```

### Other Topics

```python
entity.add("topics", "corp.public")        # Public company
entity.add("topics", "corp.state")         # State-owned
entity.add("topics", "asset.frozen")       # Frozen assets
entity.add("topics", "debarment")          # Debarred
```

## Entity ID Generation

### Deterministic IDs

**Method 1: make_id() - Hash-based**
```python
# Generate deterministic hash
entity.id = context.make_id("john", "smith", "1970-01-01")
# Result: "NK-abc123def456..."

# With dataset prefix
entity.id = context.make_id("external-id-12345")
# Result: "us-ofac-sdn-abc123def456..."
```

**Method 2: make_slug() - Readable**
```python
# Generate readable slug
entity.id = context.make_slug("ofac", "sdn", "12345")
# Result: "us-ofac-sdn-12345"

# More complex
entity.id = context.make_slug("person", first_name, last_name, dob)
# Result: "us-ofac-person-john-smith-1970-01-01"
```

**Best Practices:**
- Use stable, unchanging values
- Include enough information to avoid collisions
- Prefer make_id() for complex combinations
- Use make_slug() for externally referenced IDs

## Data Validation

### Schema Validation

Entities are automatically validated against their schema:

```python
person = context.make("Person")
person.add("birthDate", "2024-13-45")  # Invalid date
# Validation error logged

person.add("nationality", "USA")       # Invalid country code
# Validation error logged (expects ISO 3166-1)

person.add("topics", "invalid-topic")  # Invalid topic
# Validation error logged
```

### Custom Validation

Add custom validation in crawler code:

```python
# Validate required fields
if not name:
    context.log.error("Missing name", id=entity_id)
    return

# Validate format
if not re.match(r"^\d{4}-\d{2}-\d{2}$", date_str):
    context.log.warning("Invalid date format", value=date_str)

# Validate ranges
percentage = float(percentage_str)
if not (0 <= percentage <= 100):
    context.log.warning("Invalid percentage", value=percentage)
```

## Complete Example

```python
from zavod import Context
from zavod import helpers as h


def create_sanctioned_person(context: Context) -> None:
    """Complete example of creating a sanctioned person."""

    # Create person
    person = context.make("Person")
    person.id = context.make_id("john-smith-1970-01-01")

    # Names
    person.add("name", "John Robert Smith")
    person.add("firstName", "John")
    person.add("lastName", "Smith")
    person.add("middleName", "Robert")
    person.add("alias", "Johnny Smith")

    # Biographical
    person.add("birthDate", "1970-01-01")
    person.add("birthPlace", "New York, USA")
    person.add("nationality", "US")
    person.add("gender", "male")

    # Identifiers
    person.add("passportNumber", "AB1234567")
    person.add("nationalIdNumber", "123-45-6789")

    # Contact
    person.add("phone", "+1-202-555-0123")
    person.add("email", "john@example.com")

    # Address
    h.apply_address(
        context,
        person,
        street="123 Main Street",
        city="New York",
        region="NY",
        postal_code="10001",
        country="US"
    )

    # Topics
    person.add("topics", "sanction")
    person.add("topics", "role.pep")

    # Create sanction
    sanction = h.make_sanction(context, person, key="sdn-12345")
    sanction.add("program", "SDGT")
    sanction.add("authority", "Office of Foreign Assets Control")
    sanction.add("provisions", "E.O. 13224")
    sanction.add("reason", "Terrorism support")
    sanction.add("startDate", "2023-01-15")
    sanction.add("status", "active")
    sanction.add("country", "US")
    sanction.add("sourceUrl", "https://ofac.treasury.gov/...")

    # Create company owned by person
    company = context.make("Company")
    company.id = context.make_id("acme-corp")
    company.add("name", "Acme Corporation")
    company.add("jurisdiction", "US")
    company.add("registrationNumber", "123456789")
    company.add("topics", "sanction.linked")

    # Create ownership relationship
    ownership = context.make("Ownership")
    ownership.id = context.make_id(person.id, company.id)
    ownership.add("owner", person.id)
    ownership.add("asset", company.id)
    ownership.add("percentage", "100")
    ownership.add("startDate", "2020-01-01")
    ownership.add("status", "active")

    # Emit all entities
    context.emit(person)
    context.emit(sanction)
    context.emit(company)
    context.emit(ownership)
```

## Resources

- **FtM Schema Explorer**: https://followthemoney.tech/explorer/schemata/
- **Property Types**: https://followthemoney.tech/explorer/types/
- **Topic Taxonomy**: https://followthemoney.tech/explorer/types/topic/
- **Country Codes**: https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2
- **Rigour Library**: https://rigour.followthemoney.tech/

---

**Document Version**: 1.0
**Last Updated**: 2024-11-17
**Maintainer**: OpenSanctions Team
