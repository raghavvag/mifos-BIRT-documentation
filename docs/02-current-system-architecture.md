# 02 Current System Architecture

## Module Positioning

The BIRT plugin module provides the report execution service implementation and BIRT engine wiring. It integrates with broader Fineract runtime concerns such as tenant context, security context, and datasource configuration.

## Core Components

### BirtConfiguration

Responsibilities:

1. Startup initialization of Eclipse BIRT platform.
2. Engine creation and bean exposure.
3. Graceful engine and platform shutdown.

Key behaviors:

- EngineConfig is prepared and platform is started once.
- IReportEngine is created and exposed as a Spring bean.
- reportEngine.destroy and Platform.shutdown are called on teardown.

### BirtReportingProcessServiceImpl

Responsibilities:

1. Resolve report path by locale and configured reports directory.
2. Open report design and create run-and-render task.
3. Inject report parameters including user and tenant context.
4. Update data source connection details on main and nested libraries.
5. Render response in requested output type (PDF/HTML/XLS/XLSX/CSV).

Execution flow:

1. Validate output type.
2. Build report path.
3. Verify file existence.
4. openReportDesign.
5. Mutate design datasources with tenant connection details.
6. Create task, bind locale and parameters.
7. Render to ByteArrayOutputStream.
8. Verify task status/errors.
9. Return HTTP response.

## Tenant Integration Model

Two parallel strategies are used:

1. Design-level mutation:
   - Update odaURL, odaUser, odaPassword on datasource handles.
   - Applied to report design and recursively to nested libraries.
2. Task parameter injection:
   - tenantUrl, username, password, userhierarchy, userid injected as report parameters.

This provides broad compatibility with template styles but introduces duplicated context propagation logic.

## Export Type Handling

Supported output types:

- PDF
- HTML
- XLS
- XLSX
- CSV

Each branch configures render options and writes to an in-memory stream.

## Configuration Inputs

Notable runtime properties:

- FINERACT_BIRT_REPORTS_PATH
- FINERACT_BIRT_REPORTS_LOCALE
- Tenant read-only schema properties (via tenant connection and environment fallback)

## Current Architecture Strengths

1. Clear startup and shutdown ownership for BIRT runtime.
2. Tenant-aware connection override support.
3. Broad legacy report compatibility assumptions.
4. Existing unit tests for service behavior and output branches.

## Current Architecture Constraints

1. Per-request design load overhead.
2. Synchronous rendering in request thread.
3. Full output buffering.
4. Complexity of mixed tenant context strategy.
