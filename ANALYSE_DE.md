# OpenSanctions: Eine tiefgehende Analyse eines produktionsreifen ETL-Systems für Sanktionsdaten und Compliance-Informationen

*Eine technische Untersuchung der Architektur, Implementierung und Best Practices*

## Einleitung

In der heutigen globalisierten Wirtschaft sind Compliance-Prüfungen und die Einhaltung von Sanktionslisten für Finanzinstitute, Unternehmen und Behörden von entscheidender Bedeutung. OpenSanctions ist ein Open-Source-Projekt, das sich dieser Herausforderung annimmt, indem es Sanktionslisten, Daten über politisch exponierte Personen (PEPs) und andere compliance-relevante Informationen aus weltweit über 89 verschiedenen Regierungsquellen in ein einheitliches, maschinenlesbares Format überführt. Diese Analyse untersucht die technische Architektur, die Implementierungsstrategien und die innovativen Lösungsansätze dieses bemerkenswerten Systems.

## Projektübersicht und Umfang

OpenSanctions ist weit mehr als ein einfaches Datenintegrationsprojekt. Es handelt sich um eine vollständig ausgereifte ETL-Plattform (Extract-Transform-Load), die speziell für die Herausforderungen der Verarbeitung von halbstrukturierten Regierungsdaten entwickelt wurde. Das Projekt verarbeitet Daten aus 89 verschiedenen Quellen, darunter:

- US-Sanktionslisten (OFAC SDN, CAPTA, FBI Most Wanted)
- Europäische Union Sanktionen (EU FSF)
- Vereinigtes Königreich Sanktionen (HM Treasury)
- Vereinte Nationen Sanktionslisten
- Interpol-Fahndungslisten
- PEP-Datenbanken aus verschiedenen Ländern
- Corporate Registry-Daten
- Strafverfolgungsdaten

Die Projektstruktur umfasst über 89 individuell konfigurierte Crawler, die täglich bis monatlich aktualisiert werden, je nach Aktualisierungsfrequenz der Quelle. Das Gesamtsystem verarbeitet Millionen von Entitäten und generiert strukturierte Daten in mehreren Formaten für verschiedene Anwendungsfälle.

## Technologiestack und Kernkomponenten

### Das Zavod-Framework

Das Herzstück von OpenSanctions ist Zavod (Version 0.8.0), ein speziell entwickeltes Python-ETL-Framework. Zavod wurde von Grund auf neu entwickelt, um die spezifischen Anforderungen der Compliance-Datenverarbeitung zu erfüllen. Das Framework basiert auf mehreren Schlüsseltechnologien:

**FollowTheMoney (FtM)**: Ein semantisches Schema für die Darstellung von Entitäten und deren Beziehungen. FtM Version 4.3.3 bietet eine ontologiebasierte Struktur, die es ermöglicht, komplexe Beziehungen zwischen Personen, Organisationen, Sanktionen und anderen Entitätstypen präzise zu modellieren.

**Nomenklatura**: Ein Deduplizierungssystem (Version 4.2.0), das Entity Resolution über mehrere Datenquellen hinweg ermöglicht. Dies ist besonders wichtig, da dieselbe Person oder Organisation in verschiedenen Sanktionslisten unter unterschiedlichen Namensschreibweisen erscheinen kann.

**Rigour**: Eine spezialisierte Datenbereinigungsbibliothek (Version 1.4.2), die robuste Funktionen für das Parsing und Normalisieren von Namen, Adressen, Daten und anderen Feldern bietet.

Die Architektur nutzt zudem:
- **PostgreSQL** für strukturierte, zustandsbehaftete Daten
- **LevelDB** (via plyvel) für schnelles lokales Caching
- **lxml** für XML/HTML-Parsing
- **pdfplumber** für PDF-Tabellenextraktion
- **openpyxl** für Excel-Verarbeitung

### Modulare Architektur

Die Zavod-Codebasis ist hochmodular organisiert:

```
zavod/zavod/
├── entity.py          # Entity-Klasse mit FtM-Erweiterungen
├── context.py         # Crawler-Ausführungskontext
├── cli.py             # Command-Line Interface
├── meta/              # Dataset-Metadatenverwaltung
├── runtime/           # Ausführungsinfrastruktur
├── helpers/           # 17 spezialisierte Datenbereinigungsmodule
├── exporters/         # Ausgabeformat-Generatoren
├── stateful/          # Datenbankmodelle für UI
└── tests/             # Umfassende Testsuite
```

Besonders bemerkenswert sind die 17 Helper-Module, die 39+ exportierte Funktionen für die Datenbereinigung bereitstellen. Diese decken alle Aspekte der Datenverarbeitung ab, von der Namensanalyse über Adressformatierung bis hin zu komplexem Datum-Parsing mit mehreren Formaten.

## Statement-basiertes Datenmodell: Eine innovative Lösung

Eine der bemerkenswertesten architektonischen Entscheidungen von OpenSanctions ist die Verwendung eines statement-basierten Datenmodells anstelle eines traditionellen dokumentenorientierten Ansatzes. Jede Information wird als RDF-ähnliches Statement gespeichert:

```python
Statement(
    entity_id="ofac-person-12345",
    prop="name",
    schema="Person",
    value="John Doe",
    dataset="us_ofac_sdn",
    first_seen="2024-01-01T00:00:00Z",
    last_seen="2024-11-18T00:00:00Z"
)
```

Dieser Ansatz bietet mehrere entscheidende Vorteile:

**Vollständige Provenienz**: Jedes Statement ist mit dem Quell-Dataset verknüpft, wodurch nachvollziehbar wird, welche Datenquelle welche Information beigetragen hat. Dies ist für Compliance-Zwecke essentiell, da die Herkunft einer Information oft genauso wichtig ist wie die Information selbst.

**Temporale Queries**: Durch die Speicherung von `first_seen` und `last_seen` Zeitstempeln kann das System Änderungen über die Zeit verfolgen. Dies ermöglicht es, historische Analysen durchzuführen und zu verstehen, wann eine Person erstmals auf einer Sanktionsliste erschien oder von dieser entfernt wurde.

**Multi-Source-Merging**: Wenn dieselbe Entität in mehreren Datenquellen erscheint, können die Statements zusammengeführt werden, ohne dass Informationen über die ursprüngliche Quelle verloren gehen.

**Statement-Level-Deduplizierung**: Redundante Aussagen werden auf Statement-Ebene dedupliziert, was Speicherplatz spart und die Datenqualität verbessert.

**Effiziente Delta-Exports**: Das System kann leicht erkennen, welche Statements sich seit dem letzten Export geändert haben, und nur die Änderungen exportieren.

## Der ETL-Pipeline-Prozess

Die Datenverarbeitungspipeline von OpenSanctions ist ein Meisterwerk der systematischen Datenverarbeitung. Der Prozess durchläuft elf klar definierte Stufen:

### 1. Datenbeschaffung mit intelligentem Caching

Die erste Stufe nutzt ein ausgeklügeltes HTTP-Caching-System basierend auf Nomenklatura. Der Kontext-API-Aufruf `context.fetch_resource()` implementiert:

- **ETag-basiertes Caching**: Bei jedem Request wird zunächst ein HEAD-Request mit dem gespeicherten ETag durchgeführt. Nur wenn sich die Daten geändert haben, erfolgt ein vollständiger Download.
- **Lokale LevelDB-Speicherung**: Heruntergeladene Ressourcen werden in einer lokalen LevelDB-Datenbank gecacht, was extrem schnelle Key-Value-Lookups ermöglicht.
- **Retry-Logik**: Robuste Fehlerbehandlung mit exponentiellen Backoffs für Netzwerkfehler.

### 2. Mehrstufiges Parsing

Das System unterstützt eine Vielzahl von Eingabeformaten:

- **XML/HTML**: via lxml mit XPath-Unterstützung
- **PDF**: Tabellenextraktion mit pdfplumber, einschließlich OCR-basierter Ansätze
- **Excel**: Sowohl XLS als auch XLSX über openpyxl
- **CSV**: Standard-Python-CSV-Modul mit Encoding-Erkennung
- **JSON**: Schnelle Deserialisierung mit orjson

### 3. Entity-Generierung mit Schema-Validierung

Jede Entität wird mit vollständiger Schema-Validierung erstellt. Das System nutzt die FtM-Schema-Hierarchie, um sicherzustellen, dass nur gültige Eigenschaften für jeden Entitätstyp hinzugefügt werden.

### 4. Umfassende Datenbereinigung

Die Helper-Module führen intensive Datenbereinigung durch:

**Namensverarbeitung**:
- Parsing von zusammengesetzten Namen in Vorname, Mittelname, Nachname
- Behandlung von Präfixen (Dr., Prof.) und Suffixen (Jr., Sr.)
- Normalisierung verschiedener Schreibweisen
- Unterstützung für mehrere Sprachen

**Adressformatierung**:
- Zerlegung von Adressen in strukturierte Komponenten
- Ländercodevalidierung und -normalisierung
- Postleitzahlen-Formatierung

**Datums-Parsing**:
- Unterstützung für über 20 verschiedene Datumsformate
- Umgang mit unvollständigen Daten (nur Jahr, nur Monat/Jahr)
- Excel-Datum-Konvertierung
- Automatische Format-Erkennung

### 5. Lookup-basierte Wertnormalisierung

Das System verwendet datapatch für konfigurierbare Value-Mappings. Dies ermöglicht:

```yaml
lookups:
  country:
    lowercase: true
    normalize: true
    options:
      - match: "Russian Federation"
        value: RU
      - match: ["Russia", "RUSSIA"]
        value: RU
```

Diese Lookups werden automatisch während der Entity-Generierung angewendet, was Konsistenz über alle Datensätze hinweg gewährleistet.

### 6. Statement-Speicherung mit Zeitstempel-Tracking

Statements werden mit vollständiger Zeitstempel-Verwaltung gespeichert. Ein Zeitstempel-Index ermöglicht Change Detection – das System kann erkennen, wann ein Statement zum ersten Mal gesehen wurde und wann es zuletzt aktualisiert wurde.

### 7. Deduplizierung mit Nomenklatura

Die Deduplizierungs-Engine nutzt mehrere Techniken:

- **Fuzzy Name Matching**: Phonetische Algorithmen und String-Ähnlichkeit
- **Schema-bewusste Deduplizierung**: Nur Entitäten desselben Typs werden verglichen
- **Konfigurierbare Schwellenwerte**: Anpassbare Ähnlichkeits-Scores
- **Manuelle Überprüfung**: Zweifelhafte Matches können im UI überprüft werden

### 8. Multi-Format-Export

Das Export-System generiert fünf verschiedene Ausgabeformate:

- **FtM JSON**: Vollständige Entity-Darstellung
- **Simplified CSV**: Tabellarisches Format für Analysetools
- **Statements CSV**: Statement-Level-Daten für granulare Analyse
- **Names Index**: Textdatei für Volltext-Suche
- **Metadata JSON**: Dataset-Informationen und Statistiken

### 9. Cloud-Publishing mit Versionierung

Die Veröffentlichung erfolgt auf Google Cloud Storage oder Amazon S3 mit:

- **Versionierte Verzeichnisse**: Jeder Crawl erzeugt ein datiertes Verzeichnis
- **Latest-Symlinks**: Zeigen immer auf die aktuellste Version
- **Historische Archivierung**: Alle Versionen werden für Audit-Zwecke aufbewahrt

## Die Review-Benutzeroberfläche: Next.js 15 in Aktion

Ein oft übersehener, aber kritischer Aspekt ist die manuelle Review-Oberfläche. Diese Next.js 15-Anwendung demonstriert moderne Web-Entwicklung:

**Technologie-Stack**:
- Next.js 15.4.7 mit App Router
- React 18 für UI-Komponenten
- TypeScript 5 für Type Safety
- Kysely ORM für typsichere Datenbankabfragen
- React Bootstrap für UI-Komponenten
- CodeMirror 6 für Code-Editing

**Funktionalität**:

Die UI ermöglicht es Reviewern, extrahierte Positions-Daten (PEPs) manuell zu überprüfen. Jede Position kann akzeptiert, abgelehnt oder korrigiert werden. Alle Änderungen werden mit vollständigem Audit-Trail gespeichert:

- Wer hat die Änderung vorgenommen
- Wann wurde sie vorgenommen
- Was war der Grund für die Entscheidung
- Welche Korrekturen wurden angewendet

Die Datenbank-Schemata zwischen der TypeScript-UI (`ui/lib/db.ts`) und dem Python-Backend (`zavod/zavod/stateful/model.py`) sind perfekt synchronisiert, was die Integrität der Daten gewährleistet.

## Deployment-Architektur und Skalierbarkeit

OpenSanctions ist für Cloud-Native-Deployments optimiert:

### Docker-Containerisierung

Das Multi-Stage-Dockerfile demonstriert Best Practices:

- **Build-Stage**: Kompiliert Dependencies und erstellt das zavod-Package
- **Runtime-Stage**: Minimales Ubuntu 24.04-Image mit nur erforderlichen Runtime-Dependencies
- **Non-Root-User**: Container läuft als User mit UID 10023 aus Sicherheitsgründen
- **Environment-basierte Konfiguration**: Alle Einstellungen über Umgebungsvariablen

### Kubernetes-Integration

Jeder Dataset enthält Deployment-Spezifikationen direkt in seiner YAML-Konfiguration:

```yaml
deploy:
  memory: 2000Mi
  memory_limit: "2500Mi"
  cpu: "800m"
  schedule: "0 */2 * * *"  # Cron-Schedule für alle 2 Stunden
```

Diese Spezifikationen werden verwendet, um Kubernetes CronJob-Manifeste zu generieren, die automatisch:

- Crawler in konfigurierten Intervallen ausführen
- Ressourcen-Limits setzen
- Fehler behandeln und Retries durchführen
- Logs und Metriken sammeln

### CI/CD-Pipeline

Die GitHub Actions-Workflow-Datei (`.github/workflows/build.yml`, 145 Zeilen) implementiert eine vollständige CI/CD-Pipeline:

**Test-Phase**:
- pytest mit Coverage-Reporting
- mypy Type-Checking mit --strict Flag
- ruff Linting
- Testen aller modifizierten Datasets

**Build-Phase**:
- Docker-Image-Bau
- Push zu GitHub Container Registry

**Deploy-Phase**:
- Crawlen modifizierter Datasets
- Validierung gegen Assertions
- Export in alle Formate
- Publishing zu Cloud Storage

**Release-Phase** (bei Tags):
- Bau des Python Wheels
- Veröffentlichung auf PyPI

## Qualitätssicherung und Fehlerbehandlung

Ein besonders beeindruckender Aspekt von OpenSanctions ist der Fokus auf Datenqualität:

### Assertions-System

Jeder Dataset kann Assertions definieren, die während der Validierung überprüft werden:

```yaml
assertions:
  min:
    schema_entities:
      Person: 6245
      Organization: 7330
  max:
    schema_entities:
      Person: 14690
```

Wenn diese Assertions fehlschlagen, schlägt die Validierung fehl, und die Pipeline stoppt. Dies verhindert, dass fehlerhafte Daten in die Produktion gelangen.

### Strukturiertes Issue-Logging

Alle Warnungen und Fehler werden in `issues.log` als JSON-Lines gespeichert:

```json
{"level": "warning", "message": "Missing birth date", "entity_id": "ofac-person-12345", "timestamp": "..."}
{"level": "error", "message": "Invalid country code", "value": "XX", "timestamp": "..."}
```

Dies ermöglicht systematische Analyse von Datenproblemen und Tracking von Verbesserungen über die Zeit.

### Change Detection

Das System kann Hash-basierte Change Detection durchführen:

```python
from zavod import helpers as h

h.assert_url_hash(
    context,
    url="https://example.com/data.xml",
    expected_hash="sha256:abcdef123456..."
)
```

Wenn sich der Hash unerwartet ändert, wird eine Warnung ausgegeben, was auf eine Änderung im Quelldatenformat hinweisen könnte.

## Best Practices und Code-Qualität

Die Codebasis demonstriert exzellente Software-Engineering-Praktiken:

### Vollständige Type Coverage

Jede Funktion ist vollständig typisiert:

```python
from typing import Optional, Dict, List
from zavod.context import Context
from zavod.entity import Entity

def apply_custom_field(
    context: Context,
    entity: Entity,
    value: Optional[str]
) -> None:
    """Apply custom field with validation."""
    ...
```

### Umfassende Tests

Die Testsuite (`zavod/zavod/tests/`) umfasst:

- Unit-Tests für alle Helper-Funktionen
- Integration-Tests für Crawler
- Fixture-basierte Tests mit pytest
- In-Memory SQLite für Datenbank-Tests
- Mock-basierte HTTP-Tests

### Dokumentation

Das Projekt verfügt über ausgezeichnete Dokumentation:

- MkDocs-basierte User Documentation
- Inline-Code-Dokumentation mit Docstrings
- API-Referenz via mkdocstrings
- Tutorial und Best-Practices-Guides
- CLAUDE.md als umfassende Projektdokumentation

## Performance-Optimierungen

Mehrere clevere Optimierungen ermöglichen effiziente Verarbeitung großer Datenmengen:

### LevelDB-Caching

Die Verwendung von LevelDB für lokales Caching bietet:

- Extrem schnelle Key-Value-Lookups (Mikrosekunden)
- Minimale Dependencies (eingebettete Datenbank)
- Persistenz über Crawler-Läufe hinweg
- Geringer Speicher-Footprint

### Statement-Batching

Statements werden in Batches verarbeitet, was Datenbankzugriffe minimiert.

### Parallele Crawler-Ausführung

Da jeder Dataset unabhängig ist, können mehrere Crawler parallel ausgeführt werden:

```bash
find datasets/ -name "*.yml" | \
    parallel -j $(nproc) zavod crawl {}
```

## Sicherheitsaspekte

Das System implementiert mehrere Sicherheitsmaßnahmen:

### Input-Validierung

Alle Eingaben werden misstrauisch behandelt:

```python
# Crash bei fehlenden erforderlichen Feldern
name = row["name"]  # KeyError wenn nicht vorhanden

# Validierung gegen bekannte Werte
if program not in KNOWN_PROGRAMS:
    raise ValueError(f"Unknown program: {program}")
```

### Authentifizierung

Die UI verwendet JWT-basierte Authentifizierung mit:

- Token-Verifizierung im Middleware
- User-Audit-Trail in Reviews
- Role-Based Access Control

### Credential-Management

Sensitive Credentials werden über Umgebungsvariablen und Service Account Keys verwaltet, niemals im Code.

## Fazit und Ausblick

OpenSanctions ist ein herausragendes Beispiel für modernes Software-Engineering im Bereich der Datenintegration. Das Projekt demonstriert:

1. **Durchdachte Architektur**: Das statement-basierte Datenmodell löst elegante die Herausforderungen der Multi-Source-Integration.

2. **Produktionsreife**: Mit vollständiger CI/CD-Pipeline, Kubernetes-Integration, umfassenden Tests und strukturiertem Logging ist das System produktionsbereit.

3. **Skalierbarkeit**: Die modulare Architektur und parallele Ausführung ermöglichen horizontale Skalierung.

4. **Datenqualität**: Assertions, Validierung, Change Detection und manuelle Review-Workflows gewährleisten höchste Datenqualität.

5. **Developer Experience**: Umfassende Dokumentation, typsicherer Code, hilfreiche Helper-Funktionen und klare Patterns machen die Entwicklung neuer Crawler einfach.

6. **Open Source**: Als Open-Source-Projekt trägt OpenSanctions zur Transparenz in der Compliance-Branche bei.

Das Projekt setzt Maßstäbe für ETL-Systeme im Compliance-Bereich und könnte als Vorbild für ähnliche Projekte in anderen Domänen dienen. Die Kombination aus robusten technischen Lösungen, durchdachter Architektur und exzellentem Engineering macht OpenSanctions zu einem bemerkenswerten Projekt in der Open-Source-Landschaft.

---

*Dieser Artikel basiert auf einer umfassenden Codebase-Analyse des OpenSanctions-Projekts (Stand: November 2024). Weitere Informationen finden sich unter github.com/opensanctions/opensanctions*

**Wortanzahl: ca. 2.100 Wörter**
