# 01 Executive Summary

## Problem Context

The current reporting plugin executes BIRT reports successfully but has architectural constraints:

1. Report templates are opened per request without explicit application-level caching.
2. Report output is fully buffered in memory using ByteArrayOutputStream before response emission.
3. Report execution is synchronous on request threads.
4. Tenant wiring uses a hybrid approach (design datasource mutation plus task parameter injection), which increases complexity.

In parallel, many organizations still maintain legacy Pentaho PRPT assets. Manual migration from PRPT to BIRT is expensive, error-prone, and difficult to scale.

## Strategic Goal

Introduce a production-grade automated migration pipeline that converts Pentaho PRPT reports into executable BIRT rptdesign templates while preserving query and parameter semantics, then integrate operational controls for reliability at scale.

## Current-State Findings (High-Level)

1. Engine lifecycle: singleton BIRT engine is created at startup and shutdown gracefully.
2. Design loading: openReportDesign is called per request.
3. Concurrency: no explicit synchronization in processRequest path.
4. Memory: output payload is buffered in-memory and returned as byte array.
5. Execution model: run-and-render path is synchronous and blocking.

## Migration PoC Findings (High-Level)

1. PRPT parser successfully extracts SQL datasource/query and parameter metadata from zipped bundles.
2. Intermediate Representation (IR) can map extracted content into a normalized model.
3. Generator can produce minimal executable BIRT rptdesign output for tabular reports.
4. Named SQL placeholders can be converted into positional dataset parameters.

## Key Risks to Address

1. Heap pressure for large exports due to full buffering.
2. Potential shared-state side effects if mutable design handles are reused by internals.
3. Throughput degradation for long-running report generation due to synchronous execution.
4. Migration fidelity gaps for charts, crosstabs, subreports, and advanced layout semantics.

## Recommended Direction

1. Keep current PoC architecture but evolve it into a staged production pipeline.
2. Add template caching and invalidation strategy.
3. Add asynchronous execution path and queueing for heavy exports.
4. Expand migration fidelity support incrementally by report complexity classes.
5. Add stronger observability and policy limits (timeout, size, and failure taxonomy).

## Outcome Expectation

By implementing the proposed roadmap, the reporting subsystem can move from manual migration and operational fragility toward:

- Repeatable report migration
- Better runtime resilience
- Better scalability and maintainability
- Better contributor onboarding and proposal evaluability
