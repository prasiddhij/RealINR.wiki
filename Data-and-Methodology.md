## Exchange-Rate Data

REALINR uses the Frankfurter API for latest and historical reference exchange-rate observations.

These rates represent reference-market data and should not be interpreted as guaranteed transaction rates.

## Fallback Mechanism

When live reference-rate retrieval is unavailable, the application may use static fallback estimates.

Fallback values are demonstration estimates and must remain clearly distinguishable from retrieved market observations.

## Provider Fee Modelling

The platform models hypothetical provider costs using configurable assumptions.

The model considers:

- Percentage markup.
- Flat transaction fees.
- Additional INR deductions.
- Indicative GST arithmetic.

Provider assumptions are not verified current tariffs.

Actual pricing may vary by currency, account type, transaction corridor, transaction size and date.

## Calculation Sequence

The documented payout calculation follows this sequence:

1. Subtract the illustrative flat fee from the source-currency amount.
2. Apply the assumed percentage markup to the reference rate.
3. Calculate gross INR.
4. Apply the prototype's indicative GST calculation.
5. Subtract additional INR deductions.
6. Calculate the estimated net payout.

The result depends on the accuracy of the supplied exchange rate and assumptions.

## GST Methodology

The GST component is a configurable mathematical model.

It does not establish the legally correct tax treatment of an individual transaction.

## Data Integrity

REALINR distinguishes between:

- Retrieved reference-rate observations.
- Static fallback estimates.
- User-configured assumptions.
- Simulated model outputs.
- Empirical validation results.

This distinction is important when interpreting analytical results.

## Limitations

The platform does not guarantee provider pricing, transaction execution rates, tax compliance or future currency movements.

