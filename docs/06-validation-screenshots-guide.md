# 06 Validation and Screenshots Guide

## Goal

Provide reproducible command-driven evidence for proposal review, including:

1. PRPT extraction evidence
2. Generated BIRT template evidence
3. Runtime execution evidence
4. Environment details evidence

## Primary Command

Run from plugin root directory:

PowerShell:

Set-Location "d:\mifos-birt reporting\mifos-x-reporting-plugin-birt"
.\mvnw.cmd -Dtest=MigrationScreenshotTest test | Tee-Object .\target\full-terminal-run.log

## Generated Evidence Files

1. target/full-terminal-run.log
   - Full Maven + test execution output.
2. target/figure1-final.txt
   - Clean extraction block.
3. target/figure2-final-clean.txt
   - Clean generated XML block.
4. target/figure3-final-clean.txt
   - Clean runtime summary block.
5. target/environment-details-clean.txt
   - Environment details and command trace.
6. target/section15-proof.txt
   - Combined environment + runtime proof block.

## Screenshot Guidance

### Figure 1

Capture:

- Input PRPT line
- Driver line
- Query count
- Two query SQL summaries
- Parameter count and key parameters

### Figure 2

Capture:

- Generated file path
- XML lines 01-20

### Figure 3

Capture:

- Execution time
- Response size
- Output preview

### Environment Screenshot

Capture:

- OS
- Java version
- Maven wrapper version
- Commands used

## Suggested Proposal Captions

1. Figure 1: Raw SQL and parameter metadata extracted from legacy Pentaho PRPT input.
2. Figure 2: BIRT rptdesign generated from migration intermediate representation.
3. Figure 3: Runtime execution proof of generated report with timing and CSV preview.
4. Environment: Local execution context used for reproducibility (OS, Java, Maven wrapper).

## Reproducibility Note

All screenshots and evidence artifacts are command-generated and reproducible from repository state using the command sequence above.
