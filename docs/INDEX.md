# OpenSanctions Documentation Index

Welcome to the OpenSanctions documentation! This index provides quick access to all available documentation resources.

## Core Documentation

### 📐 [Architecture Documentation](ARCHITECTURE.md)
**Comprehensive guide to the OpenSanctions architecture**

- Overview of the project scale and components
- Statement-based data model explanation
- Three-layer architecture breakdown
- Zavod framework components (Context, Entity, Helpers, Storage)
- Data processing pipeline
- Dataset configuration (YAML)
- Export formats and testing infrastructure
- Deployment architecture
- Design principles and performance characteristics

**Audience:** Architects, technical leads, and developers wanting to understand the overall system design.

---

### 👨‍💻 [Developer Guide](DEVELOPER_GUIDE.md)
**Complete guide for developers contributing to OpenSanctions**

- Getting started and development environment setup
- Project structure walkthrough
- Step-by-step guide to creating a new crawler
- Testing infrastructure and best practices
- Code style and standards (type annotations, error handling)
- Common patterns and debugging techniques
- Performance optimization strategies
- Contributing workflow and code review checklist

**Audience:** Developers who want to contribute crawlers, fix bugs, or enhance the platform.

---

### 🕷️ [Crawler Development Guide](CRAWLER_GUIDE.md)
**Focused guide for building high-quality data crawlers**

- Crawler anatomy and templates
- Data source analysis methodology
- Entity modeling (choosing the right schema)
- Data cleaning techniques
- Handling edge cases
- Best practices for crawler development
- Common patterns (XML, JSON, CSV, HTML parsing)
- Troubleshooting guide

**Audience:** Crawler developers working with sanctions lists, PEP data, and other screening sources.

---

### 📊 [Data Model Documentation](DATA_MODEL.md)
**Comprehensive reference for the FollowTheMoney data model**

- Core concepts (Entities, Statements, Properties)
- Entity schemas (Person, Organization, Company, LegalEntity)
- Relationship schemas (Sanction, Ownership, Family, Membership)
- Property types (Name, Date, Country, Address, Identifier)
- Topics and classification system
- Entity ID generation strategies
- Data validation approach
- Complete usage examples

**Audience:** Data engineers, crawler developers, and anyone working with the FtM schema.

---

## Quick Start

### For New Developers

1. Start with [Developer Guide](DEVELOPER_GUIDE.md) - Get your environment set up
2. Read [Architecture Documentation](ARCHITECTURE.md) - Understand the system
3. Review [Data Model Documentation](DATA_MODEL.md) - Learn the schema
4. Follow [Crawler Development Guide](CRAWLER_GUIDE.md) - Build your first crawler

### For Data Engineers

1. Begin with [Data Model Documentation](DATA_MODEL.md) - Understand entities and properties
2. Review [Architecture Documentation](ARCHITECTURE.md) - Learn the statement-based model
3. Explore [Crawler Development Guide](CRAWLER_GUIDE.md) - See how data flows through the system

### For Architects

1. Read [Architecture Documentation](ARCHITECTURE.md) - System design and components
2. Review [Developer Guide](DEVELOPER_GUIDE.md) - Development practices and standards
3. Check [Data Model Documentation](DATA_MODEL.md) - Data modeling approach

## Project Resources

### Documentation Files

- **ARCHITECTURE.md** - System architecture and design principles
- **DEVELOPER_GUIDE.md** - Developer onboarding and contribution guide
- **CRAWLER_GUIDE.md** - Crawler development best practices
- **DATA_MODEL.md** - FollowTheMoney schema reference
- **INDEX.md** - This file (documentation index)

### External Resources

- **FollowTheMoney Schema**: https://followthemoney.tech/explorer/schemata/
- **Rigour Data Cleaning**: https://rigour.followthemoney.tech/
- **OpenSanctions Website**: https://opensanctions.org/
- **GitHub Repository**: https://github.com/opensanctions/opensanctions
- **Project Instructions**: [CLAUDE.md](../CLAUDE.md) (in project root)

### Code Locations

- **Zavod Framework**: `zavod/zavod/` - Core ETL framework
- **Helper Functions**: `zavod/zavod/helpers/` - Reusable utilities
- **Dataset Crawlers**: `datasets/` - Crawler implementations (89 country directories)
- **UI Components**: `ui/` - Next.js admin interface
- **Tests**: `zavod/zavod/tests/` - Unit and integration tests
- **Documentation**: `docs/` - This directory

## Topics by Use Case

### Working with Entities

| Topic | Document | Section |
|-------|----------|---------|
| Create a Person entity | [Data Model](DATA_MODEL.md) | Person Schema |
| Create a Company entity | [Data Model](DATA_MODEL.md) | Company Schema |
| Link entities with Sanction | [Data Model](DATA_MODEL.md) | Sanction Schema |
| Create ownership relationships | [Data Model](DATA_MODEL.md) | Ownership Schema |
| Add family relationships | [Data Model](DATA_MODEL.md) | Family Schema |
| Generate deterministic IDs | [Data Model](DATA_MODEL.md) | Entity ID Generation |

### Building Crawlers

| Topic | Document | Section |
|-------|----------|---------|
| Crawler structure | [Crawler Guide](CRAWLER_GUIDE.md) | Crawler Anatomy |
| Parse XML data | [Crawler Guide](CRAWLER_GUIDE.md) | Pattern: XML Parsing |
| Parse JSON data | [Crawler Guide](CRAWLER_GUIDE.md) | Pattern: JSON Parsing |
| Parse CSV data | [Crawler Guide](CRAWLER_GUIDE.md) | Pattern: CSV Parsing |
| Scrape HTML | [Crawler Guide](CRAWLER_GUIDE.md) | Pattern: HTML Scraping |
| Clean messy data | [Crawler Guide](CRAWLER_GUIDE.md) | Data Cleaning |
| Handle edge cases | [Crawler Guide](CRAWLER_GUIDE.md) | Handling Edge Cases |

### Data Processing

| Topic | Document | Section |
|-------|----------|---------|
| Parse dates | [Crawler Guide](CRAWLER_GUIDE.md) | Date Parsing |
| Normalize country names | [Crawler Guide](CRAWLER_GUIDE.md) | Country Normalization |
| Clean addresses | [Crawler Guide](CRAWLER_GUIDE.md) | Address Cleaning |
| Validate identifiers | [Crawler Guide](CRAWLER_GUIDE.md) | Identifier Validation |
| Use lookups | [Developer Guide](DEVELOPER_GUIDE.md) | Pattern 5 |

### Development Workflow

| Topic | Document | Section |
|-------|----------|---------|
| Set up environment | [Developer Guide](DEVELOPER_GUIDE.md) | Development Environment Setup |
| Create new crawler | [Developer Guide](DEVELOPER_GUIDE.md) | Creating a New Crawler |
| Write tests | [Developer Guide](DEVELOPER_GUIDE.md) | Testing |
| Debug crawlers | [Crawler Guide](CRAWLER_GUIDE.md) | Troubleshooting |
| Submit pull request | [Developer Guide](DEVELOPER_GUIDE.md) | Contributing |

### Architecture & Design

| Topic | Document | Section |
|-------|----------|---------|
| Statement-based model | [Architecture](ARCHITECTURE.md) | Statement-Based Data Model |
| Context pattern | [Architecture](ARCHITECTURE.md) | Context |
| Entity model | [Architecture](ARCHITECTURE.md) | Entity Model |
| Helper library | [Architecture](ARCHITECTURE.md) | Helper Library |
| Storage backends | [Architecture](ARCHITECTURE.md) | Storage Backends |
| Data pipeline | [Architecture](ARCHITECTURE.md) | Data Processing Pipeline |
| Export formats | [Architecture](ARCHITECTURE.md) | Export Formats |

## Document Versions

| Document | Version | Last Updated |
|----------|---------|--------------|
| ARCHITECTURE.md | 1.0 | 2024-11-17 |
| DEVELOPER_GUIDE.md | 1.0 | 2024-11-17 |
| CRAWLER_GUIDE.md | 1.0 | 2024-11-17 |
| DATA_MODEL.md | 1.0 | 2024-11-17 |
| INDEX.md | 1.0 | 2024-11-17 |

## Contributing to Documentation

Found an error or want to improve the documentation? Here's how:

1. **For typos/small fixes**: Submit a PR with the correction
2. **For new sections**: Open an issue first to discuss
3. **For new documents**: Propose in an issue, get consensus, then create
4. **Keep updated**: When changing code, update relevant documentation

### Documentation Standards

- Use clear, concise language
- Include code examples for all concepts
- Link to external resources where helpful
- Keep examples up-to-date with current API
- Follow Markdown best practices
- Update the version table when making changes

## Feedback

Have questions or suggestions about the documentation?

- **GitHub Issues**: https://github.com/opensanctions/opensanctions/issues
- **Discussions**: Engage with the community on GitHub Discussions
- **Email**: Contact the maintainers for specific questions

---

**Index Version**: 1.0
**Last Updated**: 2024-11-17
**Maintainer**: OpenSanctions Team

*This documentation is maintained by the OpenSanctions community. Contributions welcome!*
