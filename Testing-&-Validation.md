
## Purpose

REALINR uses automated testing and empirical validation to improve calculation reliability and analytical transparency.

## Python Regression Tests

Run the test suite:

\`\`\`bash
python -m unittest discover -s tests -v
\`\`\`

The tests cover selected calculation behaviours, including:

- Input validation.
- Amount and rate validation.
- Provider assumption structure.
- GST calculation boundaries.
- Payout ordering.
- Non-negative output.

## Frontend Validation

GitHub Actions performs frontend validation, including JavaScript syntax checks and application asset-link checks.

## Provider Evidence Validation

The provider evidence register records the status of provider assumptions.

Current defaults remain marked as unverified.

The evidence governance checks help ensure that assumptions and their stated verification status remain consistent.

## Empirical FX Validation

The empirical evaluation compares a historical-drift baseline with a zero-return random-walk benchmark.

The workflow retains:

- Input data snapshots.
- Dataset checksums.
- Source information.
- Forecast outputs.
- Evaluation metrics.
- JSON reports.

## Reproducibility

A reproducible experiment should preserve:

1. Input dataset.
2. Data source.
3. Retrieval timestamp.
4. Dataset checksum.
5. Model configuration.
6. Training and testing boundaries.
7. Software revision.
8. Evaluation metrics.

## Interpretation

Passing software tests does not establish:

- Accuracy of provider tariffs.
- Correctness of tax treatment.
- Predictive superiority.
- Guaranteed financial outcomes.

Testing and empirical validation are separate evidence streams.
