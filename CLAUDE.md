# OpenSanctions Project Instructions

## Overview

This project contains crawlers that import source data, such as sanctions lists and other KYC/AML screening data, into the FollowTheMoney entities. It puts an emphasis on data cleaning. Much of the input data is semi-structured information published by government bodies - often rife with inconsistencies, manual data entry errors, etc. Our goal is to bring strict interpretation to these source datasets.

**Project Scale:**
* ~75,000 lines of code across all components
* 293 crawler implementations across 89 country directories
* 175 Python modules in the Zavod framework (~16,896 LOC)
* Statement-based architecture with complete data lineage tracking
* 11 export formats supporting various downstream use cases

## Repository Layout

### `zavod/` - Core ETL Framework

The Zavod framework provides the infrastructure for all crawlers:

* **`zavod.context.Context`** - Main execution context providing:
  * Resource fetching with caching (`context.fetch_resource`, `fetch_html`, `fetch_json`)
  * Entity creation and emission (`context.make`, `context.emit`)
  * Lookup system for data normalization (`context.lookup`, `context.lookup_value`)
  * Structured logging (`context.log.info`, `log.warning`, `log.error`)
  * Debug utilities (`context.inspect`)

* **`zavod.entity.Entity`** - FollowTheMoney entity model:
  * Documentation: https://followthemoney.tech/explorer/schemata/
  * Common schemas: Person, Organization, Company, Sanction, Ownership
  * Property types: https://followthemoney.tech/explorer/types/
  * Deterministic ID generation (`context.make_id`, `context.make_slug`)

* **`zavod.helpers`** - 17 reusable utility modules with 60+ functions:
  * `addresses` - Address parsing and normalization
  * `dates` - Date parsing and validation (`h.parse_date`, `h.check_no_year`)
  * `identifiers` - ID validation (`h.is_iban`, `h.is_bic`, `h.is_lei`)
  * `sanctions` - Sanction entity helpers (`h.make_sanction`)
  * `persons` - Person entity helpers (`h.apply_name`, `h.make_person`)
  * `organizations` - Organization helpers
  * `xml` - XML utilities (`h.remove_namespace`)
  * `names` - Name parsing and normalization
  * And more in `zavod/zavod/helpers/`

* **`zavod.meta`** - Dataset metadata management
* **`zavod.store`** - Multi-backend storage (FileSystem, Cloud Storage, S3)

**Testing:**
* Write tests in `zavod/zavod/tests/`
* Run tests: `cd zavod && pytest zavod/tests/`
* Type checking: `cd zavod && mypy --strict --exclude zavod/tests zavod/`
* All code must be fully typed, tested, and documented

**Data Cleaning:**
* Functions from `rigour` library: https://rigour.followthemoney.tech/

### `datasets/` - Crawler Implementations

Contains 293 crawlers organized by country/jurisdiction (89 directories):

**Structure:**
* Each crawler has a `.yml` configuration file (e.g., `datasets/us/ofac/us_ofac_sdn.yml`)
* Python code file (often `crawler.py`, defined by `entry_point` in YAML)
* Dataset `name` based on YAML filename stem (e.g., `us_ofac_sdn`)

**YAML Configuration includes:**
* Metadata (name, title, publisher)
* Coverage (frequency, start date)
* Deployment config (memory, disk, schedule)
* Data source information (URL, format)
* Lookup tables for data normalization

**Running Crawlers:**
* Execute: `zavod crawl <file_path>` from project root
* Resource caching: Re-running uses cached data from `context.fetch_resource`
* Output location: `data/datasets/<dataset_name>/`
* Issues log: `data/datasets/<dataset_name>/issues.log` (line-based JSON)

**Crawler Best Practices:**
* **Fail-fast philosophy**: Crash or error on uncertain/ambiguous data
* Use lookups to resolve ambiguous values without code changes
* Import helpers: `from zavod import helpers as h` (preferred pattern)
* Emit only validated, clean data
* Log warnings for data quality issues
* Export source files for provenance tracking

### `ui/` - Admin Interface

Next.js 15 + React 18 application for:
* Reviewing crawler output
* Verifying entity data
* Managing datasets

**Important:** Table structures must match `zavod.stateful` definitions.

### `docs/` - Documentation

Comprehensive documentation including:
* **`ARCHITECTURE.md`** - System architecture and design principles
* **`DEVELOPER_GUIDE.md`** - Developer onboarding and workflows
* **`CRAWLER_GUIDE.md`** - Crawler development best practices
* **`DATA_MODEL.md`** - FollowTheMoney schema reference
* **`INDEX.md`** - Documentation index
* Best practices for semantic issues (PEPs, etc.)

## Coding Standards

### Type Safety

* **All code must be fully typed** - Use type annotations for all functions and variables
* Run `mypy --strict` on all Zavod code (excluding tests)
* Example:
  ```python
  def crawl_person(context: Context, node: etree._Element) -> None:
      person: Entity = context.make("Person")
      person.id = context.make_id(external_id)
  ```

### Code Quality

* **Specific validation**: Use `if var is None:` not `if var:`
* **Fail-fast philosophy**: Crash or error on unexpected conditions
* **Distrust all input**: Validate data from source files thoroughly
* **Comprehensive testing**: Unit test all functionality
* **Documentation**: Document all public functions with docstrings
* Example:
  ```python
  # Good
  if status not in ["active", "inactive"]:
      raise ValueError(f"Unexpected status: {status}")

  # Bad
  if status:  # Too broad, unclear intent
      entity.add("status", status)
  ```

### Dependencies

* **Minimal dependencies**: Be extremely conservative adding new libraries
* **Standard tools**:
  * `lxml` for HTML/XML parsing
  * `context.fetch_*` methods for HTTP requests (built-in caching)
  * See `zavod/pyproject.toml` for approved dependencies
* Justify any new dependency with clear use case

### Crawler Development

* **Import pattern**: `from zavod import helpers as h` (preferred over direct imports)
* **Deterministic IDs**: Use `context.make_id()` or `context.make_slug()` for stable entity IDs
* **Entity validation**: Ensure entities have required properties before emitting
* **Structured logging**: Use `context.log.*` with structured data
* **Source attribution**: Always export source files with `context.export_resource()`
* Example:
  ```python
  from zavod import Context
  from zavod import helpers as h

  def crawl(context: Context) -> None:
      path = context.fetch_resource("data.xml", url)
      context.export_resource(path, "text/xml", title=context.SOURCE_TITLE)

      doc = context.parse_resource_xml(path)
      doc = h.remove_namespace(doc)

      for node in doc.findall(".//Entry"):
          process_entry(context, node)
  ```

### Data Cleaning Patterns

* **Use helper functions**: Leverage `zavod.helpers` for common tasks
* **Normalize dates**: `h.parse_date(value, [formats])`
* **Normalize countries**: Use lookups for country code mapping
* **Validate identifiers**: `h.is_iban()`, `h.is_bic()`, `h.is_lei()`
* **Clean text**: Use `normality.collapse_spaces()` for whitespace
* Example:
  ```python
  from normality import collapse_spaces
  from zavod import helpers as h

  # Clean name
  name = collapse_spaces(raw_name)

  # Parse date with multiple formats
  date = h.parse_date(date_str, ["%Y-%m-%d", "%d/%m/%Y"])

  # Normalize country
  country_code = context.lookup_value("type.country", country_name)
  ```

### Entity Modeling

* **Choose correct schema**:
  * `Person` - Natural persons
  * `Company` - Commercial entities
  * `Organization` - Non-commercial entities (NGOs, government bodies)
  * `LegalEntity` - When type is unclear
* **Add topics**: Always classify entities (e.g., `entity.add("topics", "sanction")`)
* **Use relationships**: Create Sanction, Ownership, Family entities to link data
* Example:
  ```python
  person = context.make("Person")
  person.id = context.make_id(external_id)
  person.add("name", full_name)
  person.add("birthDate", dob)
  person.add("nationality", country_code)
  person.add("topics", "sanction")

  sanction = h.make_sanction(context, person, key=sanction_id)
  sanction.add("program", "SDGT")
  sanction.add("authority", "OFAC")

  context.emit(person)
  context.emit(sanction)
  ```

## Quick Reference

### Common Commands

```bash
# Run a crawler
zavod crawl datasets/us/ofac/us_ofac_sdn.yml

# Run tests
cd zavod && pytest zavod/tests/

# Type checking
cd zavod && mypy --strict --exclude zavod/tests zavod/

# View crawler output
ls data/datasets/<dataset_name>/
cat data/datasets/<dataset_name>/issues.log
```

### Common Helpers

```python
from zavod import helpers as h

# Dates
h.parse_date(value, ["%Y-%m-%d", "%d/%m/%Y"])
h.check_no_year(date)

# Identifiers
h.is_iban(value)
h.is_bic(value)
h.is_lei(value)

# Sanctions
h.make_sanction(context, entity, key=unique_key)

# XML
h.remove_namespace(doc)

# Addresses
h.make_address(context, full=address_text, country_code="US")
h.apply_address(context, entity, street=..., city=..., country=...)
```

## Resources

* **Documentation**: Start with `docs/INDEX.md` for comprehensive guides
* **FollowTheMoney Schema**: https://followthemoney.tech/explorer/schemata/
* **Rigour Data Cleaning**: https://rigour.followthemoney.tech/
* **OpenSanctions Website**: https://opensanctions.org/
* **GitHub**: https://github.com/opensanctions/opensanctions