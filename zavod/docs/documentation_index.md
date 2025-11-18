# OpenSanctions Documentation Index

Complete guide to OpenSanctions documentation and resources.

## Getting Started

### New Users

1. **[README](../../README.md)** - Project overview and quickstart
2. **[Installation Guide](install.md)** - Set up your development environment
3. **[Tutorial](tutorial.md)** - Build your first crawler step-by-step
4. **[Basic Usage](usage.md)** - Essential command-line operations

### Quick Links

- **Source Code**: [github.com/opensanctions/opensanctions](https://github.com/opensanctions/opensanctions)
- **Issue Tracker**: [GitHub Issues](https://github.com/opensanctions/opensanctions/issues)
- **Discussions**: [GitHub Discussions](https://github.com/opensanctions/opensanctions/discussions)
- **Website**: [opensanctions.org](https://opensanctions.org)

---

## Core Documentation

### Architecture & Design

#### [Architecture Guide](architecture.md)
**Comprehensive system architecture documentation**

- Component overview (Zavod, Datasets, UI)
- Complete data flow pipeline
- Statement-based data model
- Storage architecture (LevelDB, PostgreSQL, Cloud)
- Caching strategy
- Deployment architecture (Docker, Kubernetes)
- Scalability and performance
- Security considerations
- Monitoring and observability

**Audience**: Developers, DevOps engineers, architects
**Prerequisites**: Basic understanding of ETL systems
**Read Time**: 45 minutes

---

#### [CLAUDE.md](../../CLAUDE.md)
**Comprehensive project documentation**

- Project overview and mission
- Repository layout with file locations
- Zavod framework deep dive
- Dataset and crawler structure
- User interface architecture
- Development workflow
- Testing strategies
- Deployment procedures
- Data model reference
- Command reference with examples
- Coding best practices

**Audience**: All developers working with OpenSanctions
**Prerequisites**: None
**Read Time**: 60 minutes

---

### API & Reference

#### [Command Reference](command_reference.md)
**Complete CLI command documentation**

**Core Commands:**
- `zavod crawl` - Extract and emit entities
- `zavod validate` - Validate against assertions
- `zavod export` - Generate output formats
- `zavod publish` - Upload to cloud storage
- `zavod run` - Complete pipeline

**Integration Commands:**
- `zavod dedupe` - Entity deduplication
- `zavod xref` - Cross-reference generation
- `zavod enrich` - Entity enrichment

**Development Commands:**
- `zavod test-crawler` - Test crawler logic
- `zavod stats` - Generate statistics
- `zavod summarize` - Human-readable summary

**Advanced Topics:**
- Batch processing
- Environment configuration
- Docker usage
- Error handling
- Performance tuning
- Debugging techniques

**Audience**: All users
**Prerequisites**: Basic command-line knowledge
**Read Time**: 30 minutes (reference material)

---

#### [Context API Reference](context.md)
**Crawler context API documentation**

- Context class overview
- Entity creation methods
- Resource fetching
- Logging and error handling
- Metadata access

**Audience**: Crawler developers
**Prerequisites**: Python knowledge
**Read Time**: 15 minutes

---

#### [Helper Functions](helpers.md)
**Data cleaning helper reference**

- Name parsing and normalization
- Address formatting
- Date parsing with multiple formats
- Sanctions creation
- Position/PEP handling
- HTML/XML parsing
- Excel/PDF processing
- Text cleaning utilities

**Audience**: Crawler developers
**Prerequisites**: Python knowledge
**Read Time**: 20 minutes

---

### Configuration

#### [Metadata Configuration](metadata.md)
**Dataset YAML configuration reference**

- Dataset metadata structure
- Entry point specification
- Coverage and scheduling
- Publisher information
- Data source configuration
- Deployment specifications (Kubernetes)
- Quality assertions
- Lookup configuration (datapatch)
- HTTP settings
- Advanced options

**Audience**: Crawler developers
**Prerequisites**: YAML knowledge
**Read Time**: 25 minutes

---

### Concepts & Theory

#### [Core Concepts](concepts.md)
**Fundamental OpenSanctions concepts**

- Statement-based data model
- Entity ID generation
- FollowTheMoney schema
- Data lineage and provenance
- Temporal queries
- Deduplication strategy

**Audience**: All developers
**Prerequisites**: None
**Read Time**: 15 minutes

---

### Domain-Specific Guides

#### [Politically Exposed Persons (PEPs)](peps.md)
**PEP data handling guidelines**

- PEP definition and categories
- Position extraction
- Temporal information (start/end dates)
- Relationship modeling
- Family connections
- Quality standards
- Common pitfalls

**Audience**: Crawler developers working with PEP data
**Prerequisites**: Understanding of FtM schema
**Read Time**: 20 minutes

---

#### [Enforcement Actions](enforcements.md)
**Enforcement data modeling**

- Enforcement entity structure
- Penalties and fines
- Court cases and proceedings
- Regulatory actions

**Audience**: Crawler developers
**Prerequisites**: Basic FtM knowledge
**Read Time**: 10 minutes

---

#### [Wikidata Integration](wikidata.md)
**Wikidata enrichment and matching**

- Entity matching to Wikidata
- Property mapping
- Data enhancement
- Quality control

**Audience**: Advanced crawler developers
**Prerequisites**: Understanding of Wikidata
**Read Time**: 15 minutes

---

### User Interface

#### [Data Reviews](data_reviews.md)
**Manual review interface guide**

- Position review workflow
- Accept/reject decisions
- Correction procedures
- Audit trail
- User authentication
- Database schema

**Audience**: UI developers, data reviewers
**Prerequisites**: Basic web development
**Read Time**: 15 minutes

---

## Best Practices

### Development Patterns

#### [Best Practices Overview](best_practices/)
**Collection of advanced development guides**

Specific topics include:

- **Caching Strategies** - Optimal cache usage
- **Date Handling** - Complex date parsing
- **HTTP Patterns** - Robust web scraping
- **Error Handling** - Crash vs. warn decisions
- **Testing Patterns** - Comprehensive test coverage
- **Performance** - Optimization techniques

**Audience**: Experienced developers
**Prerequisites**: Completion of tutorial
**Read Time**: Varies by topic

---

## External Resources

### FollowTheMoney

Official FtM schema documentation:

- **Schema Explorer**: [followthemoney.tech/explorer/schemata](https://followthemoney.tech/explorer/schemata/)
- **Property Types**: [followthemoney.tech/explorer/types](https://followthemoney.tech/explorer/types/)
- **Documentation**: [followthemoney.tech](https://followthemoney.tech)

**Key Schemas for OpenSanctions:**

- [Person](https://followthemoney.tech/explorer/schemata/Person/) - Individual humans
- [Organization](https://followthemoney.tech/explorer/schemata/Organization/) - Companies, institutions
- [Sanction](https://followthemoney.tech/explorer/schemata/Sanction/) - Sanctions relationships
- [Position](https://followthemoney.tech/explorer/schemata/Position/) - Political roles
- [Ownership](https://followthemoney.tech/explorer/schemata/Ownership/) - Ownership stakes
- [Family](https://followthemoney.tech/explorer/schemata/Family/) - Family relationships

---

### Rigour

Data cleaning library documentation:

- **Documentation**: [rigour.followthemoney.tech](https://rigour.followthemoney.tech)

**Key Functions:**

- `parse.name()` - Name parsing
- `parse.address()` - Address parsing
- `parse.date()` - Date parsing
- `compose.name()` - Name composition
- `clean.text()` - Text normalization

---

### Nomenklatura

Entity resolution and deduplication:

- **Repository**: [github.com/opensanctions/nomenklatura](https://github.com/opensanctions/nomenklatura)

**Features:**

- Entity matching algorithms
- Resolver configuration
- Cross-dataset deduplication
- Canonical entity management

---

## Documentation by Role

### Crawler Developer

**Essential Reading:**

1. [Installation Guide](install.md)
2. [Tutorial](tutorial.md)
3. [Context API Reference](context.md)
4. [Helper Functions](helpers.md)
5. [Metadata Configuration](metadata.md)
6. [Command Reference](command_reference.md)

**Advanced Topics:**

- [Architecture Guide](architecture.md)
- [Core Concepts](concepts.md)
- [PEPs Guide](peps.md)
- [Best Practices](best_practices/)

---

### DevOps Engineer

**Essential Reading:**

1. [Installation Guide](install.md)
2. [Architecture Guide](architecture.md)
3. [Command Reference](command_reference.md)
4. [CLAUDE.md](../../CLAUDE.md) - Deployment section

**Focus Areas:**

- Docker containerization
- Kubernetes deployment
- Cloud storage configuration
- CI/CD pipeline
- Monitoring and logging

---

### UI Developer

**Essential Reading:**

1. [Data Reviews](data_reviews.md)
2. [Core Concepts](concepts.md)
3. [Architecture Guide](architecture.md) - UI section

**Technical Stack:**

- Next.js 15 with React 18
- TypeScript 5
- Kysely ORM
- PostgreSQL
- FtM integration

---

### Data Reviewer

**Essential Reading:**

1. [Data Reviews](data_reviews.md)
2. [Core Concepts](concepts.md)
3. [PEPs Guide](peps.md)

**Focus Areas:**

- Position verification
- Data quality checks
- Correction workflow
- Audit trail

---

### Architect/Technical Lead

**Essential Reading:**

1. [Architecture Guide](architecture.md)
2. [CLAUDE.md](../../CLAUDE.md)
3. [Core Concepts](concepts.md)
4. [Command Reference](command_reference.md)

**Focus Areas:**

- System design
- Data model
- Scalability
- Integration patterns
- Performance optimization

---

## Learning Paths

### Beginner Path

**Goal**: Build your first crawler

1. Read [Installation Guide](install.md) (30 min)
2. Follow [Tutorial](tutorial.md) (2 hours)
3. Read [Basic Usage](usage.md) (15 min)
4. Review [Helper Functions](helpers.md) (20 min)
5. Practice: Build a simple CSV crawler

**Total Time**: ~3 hours
**Output**: Working crawler for CSV data source

---

### Intermediate Path

**Goal**: Build production-ready crawlers

1. Complete Beginner Path
2. Read [Metadata Configuration](metadata.md) (25 min)
3. Read [Core Concepts](concepts.md) (15 min)
4. Read [PEPs Guide](peps.md) (20 min)
5. Review [Best Practices](best_practices/) (1 hour)
6. Practice: Build crawler with assertions, lookups, relationships

**Total Time**: ~5 hours total
**Output**: Production-ready crawler with quality checks

---

### Advanced Path

**Goal**: Contribute to framework and integrate systems

1. Complete Intermediate Path
2. Read [Architecture Guide](architecture.md) (45 min)
3. Read [Command Reference](command_reference.md) (30 min)
4. Study [CLAUDE.md](../../CLAUDE.md) (1 hour)
5. Review zavod source code
6. Practice: Contribute helper function or exporter

**Total Time**: ~8 hours total
**Output**: Framework contribution or complex integration

---

## Documentation Standards

### Writing Guidelines

When contributing documentation:

1. **Clarity**: Write for your target audience's knowledge level
2. **Examples**: Include code examples for all concepts
3. **Structure**: Use consistent headings and formatting
4. **Links**: Cross-reference related documentation
5. **Updates**: Keep documentation synchronized with code

### Markdown Conventions

```markdown
# Main Heading (H1)

## Section Heading (H2)

### Subsection Heading (H3)

**Bold** for emphasis
*Italic* for technical terms
`code` for inline code
```python
# Code blocks with language
```

- Lists for items
1. Numbered lists for procedures
```

### Code Examples

All code examples should be:

- **Runnable**: Copy-paste should work
- **Typed**: Include type hints (Python)
- **Documented**: Include comments for clarity
- **Realistic**: Based on real-world usage

---

## Contributing to Documentation

### How to Contribute

1. **Identify gaps**: What's missing or unclear?
2. **Create issue**: Discuss proposed changes
3. **Write docs**: Follow standards above
4. **Submit PR**: Include docs in pull request

### Documentation Structure

```
zavod/docs/
├── index.md                    # Documentation home
├── documentation_index.md      # This file
├── architecture.md             # System architecture
├── command_reference.md        # CLI reference
├── install.md                  # Installation guide
├── tutorial.md                 # Beginner tutorial
├── usage.md                    # Basic usage
├── context.md                  # Context API
├── helpers.md                  # Helper functions
├── metadata.md                 # Dataset configuration
├── concepts.md                 # Core concepts
├── peps.md                     # PEP guidelines
├── enforcements.md             # Enforcement data
├── wikidata.md                 # Wikidata integration
├── data_reviews.md             # Review interface
└── best_practices/             # Advanced guides
    ├── caching.md
    ├── dates.md
    ├── http.md
    └── ...
```

---

## FAQ

### General Questions

**Q: Where do I start?**
A: Begin with the [Installation Guide](install.md) and [Tutorial](tutorial.md).

**Q: How do I get help?**
A: Use [GitHub Issues](https://github.com/opensanctions/opensanctions/issues) for bugs, [Discussions](https://github.com/opensanctions/opensanctions/discussions) for questions.

**Q: Can I contribute?**
A: Yes! See [CONTRIBUTING.md](../../CONTRIBUTING.md) for guidelines.

### Technical Questions

**Q: What Python version is required?**
A: Python 3.11 or 3.12

**Q: How do I debug a crawler?**
A: Use `zavod --debug crawl <dataset.yml>` and check `data/datasets/<name>/issues.log`

**Q: How do I clear the cache?**
A: Use `zavod crawl --clear <dataset.yml>`

**Q: Where are entities stored?**
A: `data/datasets/<name>/entities.ftm.json`

### Deployment Questions

**Q: Can I run in Docker?**
A: Yes, see [Architecture Guide - Deployment](architecture.md#containerization)

**Q: How do I deploy to Kubernetes?**
A: See deployment specs in dataset YAML files

**Q: Where is data published?**
A: GCS/S3 buckets configured in environment variables

---

## Glossary

**Context** - Crawler execution environment providing entity creation, resource fetching, logging

**Crawler** - Python script that extracts data from a source and emits entities

**Dataset** - Collection of configuration (YAML) and implementation (Python) for a data source

**Entity** - FollowTheMoney object representing a person, organization, relationship, etc.

**FtM** - FollowTheMoney, the schema used for entity representation

**Helper** - Utility function for data cleaning (names, addresses, dates, etc.)

**Lookup** - Value mapping configuration using datapatch (country codes, program names, etc.)

**PEP** - Politically Exposed Person, individual holding prominent public position

**Sanction** - Relationship entity linking a person/organization to a sanctions program

**Statement** - RDF-style triple representing a single fact about an entity

**Zavod** - The ETL framework powering OpenSanctions

---

## Version History

- **2024-11-18**: Added comprehensive architecture guide and command reference
- **2024-11**: Updated for zavod 0.8.0
- **2024-10**: Added PEPs and enforcement guides
- **2024-09**: Initial documentation structure

---

## Contact & Support

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Questions and community support
- **Email**: contact@opensanctions.org
- **Twitter**: @opensanctions

---

*Last updated: 2024-11-18*
