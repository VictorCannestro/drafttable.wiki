# Competitor Analysis
To answer why someone would choose DraftTable, **we first have to examine the philosophy and implementation style of each competing library.**

## 1. Tablesaw — Established, Full‑Featured, but Heavy
Tablesaw is a comprehensive Java DataFrame + visualization framework that supports CSV, JSON, Excel, DB imports/exports, statistics, joins, grouping, and integrates with ML stacks.

### Tablesaw Implementation Style
- Large, feature-rich, and opinionated
- “Python Pandas in Java” aesthetic but with many APIs branching across data types
- Implementation favors heavily typed column classes and a wide surface area
- Prone to nested class hierarchies and a non‑trivial learning curve
- Designed for breadth, sometimes at the cost of simplicity

### Compared to DraftTable
DraftTable favors:
- Minimalism → fewer conceptual primitives
- Fluent pipelines → chainable transformations reminiscent of Stream API
- Declarative feel → DSL-like operations (where, transform, melt)
- Uniform API surface### Compared to DraftTable
DraftTable favors: rather than many column subclasses 
DraftTable’s style is much cleaner and more pipeline‑oriented , whereas Tablesaw’s style is more “toolbox - heavy” and sometimes cumbersome for newcomers.

## DFLib — Ambitious, Feature‑Dense, and Multifunctional
DFLib positions itself as an entire data engineering + analysis platform: DataFrames, ETL tools, Jupyter kernel, charting, dashboarding, and multi-format import/export (CSV, Excel, JSON, Avro, Parquet).

### DFLib Implementation Style
- Extremely broad scope
- Emphasis on composable transformations across many data sources
- Infrastructure for notebooks, dashboards, HTML embedding
- A “data platform,” not just a DataFrame library
- Abstracts operations into SQL‑like semantics (joins, windows, unions)

### Compared to DraftTable
DraftTable is:
- **Purpose-built and focused**
- Much easier to understand
- Lightweight and code‑centric 
- Does not attempt to replace a BI pipeline, notebook environment, or dashboard builder

**Users who want a library should use DraftTable; users who want a full data environment should consider DFLib.**

## Fahmatrix — Lightweight, Pandas‑Inspired, Minimalist
Fahmatrix is a smaller, dependency‑free Java 17+ data library intended to mimic Pandas but with simplicity and performance. It offers Series/DataFrame, CSV import, slicing, statistics, and parallel numeric ops.

### Fahmatrix Implementation Style
- Simple and compact
- Leans toward numeric workflows
- Offers Series + DataFrame distinction (Pandas - inspired)
- Focuses on performance of numeric operations
- Smaller API set, fewer transformational verbs

### Compared to DraftTable
DraftTable is:
- More expressive and declarative (with a real pipeline DSL)
- Handles many data types, not only numeric
- Provides melt, chaining, in-place transforms, row/column editing
- More ergonomically aligned with Java Streams & Lambdas
- Reads more like a “table manipulation language” than a direct Pandas port

**DraftTable feels more Java‑native; Fahmatrix feels more like a “minimal Pandas subset ported to Java.”**

