# PR: Validate payment amounts and types

## Readiness

This draft describes the current untracked worktree files, not a branch diff. `feature/add-payment-validation` and `main` both point to `456aeb8`, so the committed diff against `main` is empty. `src/__init__.py` and `src/payment_rules.py` are untracked and will not be included in a pull request until they are added to a commit. The existing `.gitignore` change is already in the base commit and is not part of this proposal.

## Summary and business context

The worktree adds a payment validation helper that rejects non-`Decimal` amounts, non-positive amounts, and payment types outside the supported `domestic` and `international` values. No issue, product requirement, or other business context is present in the repository, so this description is limited to the implemented behavior.

## Detailed changes

- Add `src/payment_rules.py` with `SUPPORTED_TYPES` and `validate_payment(amount: Decimal, payment_type: str) -> None`.
- Add an empty `src/__init__.py` to mark `src` as a Python package.

## API and configuration impact

- Adds a Python import surface at `src.payment_rules.validate_payment`.
- Raises `TypeError` when `amount` is not a `Decimal`, and `ValueError` for amounts less than or equal to zero or unsupported payment types.
- No configuration, dependency, or environment-variable changes were found.

## Tests

No tests or test configuration are present in the checkout. No tests were run. A syntax check was not run.

## Security and privacy

The helper performs local input validation; the checked code contains no network, storage, authentication, or personal-data handling. It does not provide fraud, authorization, or payment-processing controls.

## Compatibility and breaking changes

The proposed module is additive. There is no existing package API or caller in the checkout to assess for compatibility. Callers must supply a `Decimal` and handle the documented `TypeError` and `ValueError` cases.

## Deployment and migration

No deployment, migration, or configuration steps are indicated by the checked files. The source files must be committed before they can be reviewed or included in a release.

## Known limitations

- Supported payment types are hard-coded to `domestic` and `international`.
- No currency, scale, upper-bound, or finite-number policy is defined; non-finite `Decimal` values are not explicitly rejected.
- No automated tests are included, and validation has not been exercised by a test run.

## Reviewer focus areas

- Confirm the supported payment type values and amount rules against the intended product requirements.
- Decide whether non-finite values and currency/precision limits need explicit handling.
- Request focused tests for valid inputs, wrong amount types, zero and negative values, unsupported types, and non-finite decimals.
- Confirm the validation helper is located in the intended package before merging.