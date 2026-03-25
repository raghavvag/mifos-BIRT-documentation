# 05 Implementation Plan

## Delivery Principles

1. Incremental milestones with demonstrable outputs.
2. Keep runtime path stable while introducing migration capabilities.
3. Prefer measurable acceptance criteria over vague completion status.
4. Maintain backward compatibility for existing BIRT templates.

## Milestone Plan

### M1: Parser and Metadata Extraction

Deliverables:

1. PRPT zip parser for SQL datasource and parameter metadata.
2. Unit tests against representative PRPT sample files.
3. Error messages for missing required PRPT entries.

Acceptance:

- Extraction succeeds on selected MariaDB and PostgreSQL sample reports.
- Queries and parameters are visible in parser output model.

### M2: Intermediate Representation Mapper

Deliverables:

1. Deterministic query selection logic.
2. Parameter mapping and field extraction heuristics.
3. Test coverage for field alias and fallback logic.

Acceptance:

- IR model generated from parser output with expected fields and params.

### M3: BIRT Generator

Deliverables:

1. Minimal rptdesign generator from IR.
2. Named placeholder to positional parameter conversion.
3. Test assertions for required BIRT XML sections.

Acceptance:

- Generated rptdesign is syntactically valid and executable in smoke tests.

### M4: Pipeline Orchestration

Deliverables:

1. Migration runner service.
2. Output naming and directory handling.
3. End-to-end migration test.

Acceptance:

- One command invocation creates rptdesign output from PRPT input.

### M5: Runtime and Operational Hardening

Deliverables:

1. Metrics and structured logging improvements.
2. Size/time safeguards.
3. Optional async execution path for large reports.

Acceptance:

- Performance and reliability KPIs defined and measured.

## Rollout Plan

1. Internal dry-run on legacy report inventory.
2. Categorize outputs into auto-accepted, auto-generated-with-warnings, and manual-review-required.
3. Execute phased adoption by report criticality.
4. Maintain rollback route to legacy templates while confidence ramps up.

## Definition of Done (Project Level)

1. Migration automation generates executable outputs for target baseline report class.
2. Runtime behaviors are documented and instrumented.
3. Risk mitigations are implemented for top severity items.
4. Reproducible validation artifacts are available for reviewers.
