# 08 Project Runbook

## Prerequisites

1. Windows, Linux, or macOS environment
2. Java 21 installed and available in PATH
3. Git client
4. Network access for Maven dependency resolution

## Local Setup

1. Clone reporting plugin repository:

   git clone https://github.com/openMF/mifos-x-reporting-plugin-birt.git

2. Enter repository:

   cd mifos-x-reporting-plugin-birt

3. Verify Maven wrapper and Java:

   .\mvnw.cmd -v

## Build and Test

1. Build package:

   .\mvnw.cmd clean test

2. Run migration screenshot validation test:

   .\mvnw.cmd -Dtest=MigrationScreenshotTest test | Tee-Object .\target\full-terminal-run.log

## Useful Outputs

1. Full test console log:

   target/full-terminal-run.log

2. Figure-specific clean files:

   - target/figure1-final.txt
   - target/figure2-final-clean.txt
   - target/figure3-final-clean.txt

3. Environment and section proof files:

   - target/environment-details-clean.txt
   - target/section15-proof.txt

## Troubleshooting

### Dependency Download Noise

First run may download many dependencies. Re-run command after warm cache for cleaner output.

### Mockito Agent Warning

You may see a warning about dynamic agent loading for Mockito on newer JDKs. This does not invalidate the test result in this context.

### Missing Test Output Files

Re-run MigrationScreenshotTest command and ensure Maven completes with BUILD SUCCESS.

## Proposal-Ready Checklist

1. Capture environment screenshot from environment-details-clean.txt
2. Capture Figure 1 from figure1-final.txt
3. Capture Figure 2 from figure2-final-clean.txt
4. Capture Figure 3 from figure3-final-clean.txt
5. Attach a short caption per screenshot in proposal text
