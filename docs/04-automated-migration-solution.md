# 04 Automated Migration Solution

## Objective

Build an automated pipeline to migrate Pentaho PRPT assets into executable BIRT rptdesign templates with minimal manual intervention and clear fidelity boundaries.

## Proposed Pipeline

1. Parse PRPT bundle.
2. Build Intermediate Representation (IR).
3. Generate BIRT rptdesign XML.
4. Validate execution and semantics.
5. Emit migration report and manual-action checklist.

## Component Design

### PrptParserService

Responsibilities:

1. Read zipped PRPT entries (datasources/sql-ds.xml, datadefinition.xml, optional layout.xml).
2. Parse datasource details and query definitions.
3. Parse parameter metadata.
4. Extract basic layout root metadata.

Output:

- PrptParseResult containing report name, driver, jdbc URL, query map, parameters, layout root element.

### ReportModelMapper

Responsibilities:

1. Choose primary query (preferred name or best fallback).
2. Normalize report naming.
3. Map parameters into migration-level parameter model.
4. Heuristically extract projected fields from SQL select list.

Output:

- ReportModel with query, parameters, fields.

### BirtTemplateGenerator

Responsibilities:

1. Generate minimal BIRT report XML structure.
2. Emit scalar parameters and JDBC datasource definitions.
3. Convert named query placeholders to positional placeholders where applicable.
4. Emit dataset parameter ordering and minimal tabular body.

Output:

- Runnable baseline rptdesign text and output file.

### MigrationRunner

Responsibilities:

1. Orchestrate parse -> map -> generate.
2. Resolve output directory and output naming.
3. Return output file path plus model metadata.

## Fidelity Levels

### Level 1 (current PoC baseline)

- Query + parameter semantics
- Basic dataset wiring
- Minimal tabular body

### Level 2

- Grouping and labels
- Styling basics
- Better field typing and formatting

### Level 3

- Subreports
- Crosstabs/charts
- Complex expressions and advanced layout semantics

## Validation Strategy

1. Syntax validation of generated XML.
2. Runtime smoke execution for representative templates.
3. Query and parameter parity checks against source metadata.
4. Snapshot-based golden tests for selected report families.
5. Human review checklist for unsupported constructs.

## Non-Functional Requirements

1. Deterministic output for same input.
2. Transparent migration logs with warnings and unsupported features.
3. Batch-safe operation across large report inventories.
4. Fail-fast with actionable diagnostics.

## Suggested Enhancements Beyond PoC

1. Pluggable SQL dialect normalization.
2. Unsupported feature detector and confidence score.
3. Structured migration manifest (json) per run.
4. Idempotent output mode and overwrite policy controls.
5. CI pipeline integration for repeatable migration checks.
