## MODIFIED Requirements

### Requirement: Model Identity Format

A formatted identity outside a machine account MUST use `Display Name (model-id) <model-id@domain>`.
Both model IDs MUST match after context normalization.
A model ID MUST use lowercase ASCII alphanumeric segments separated by dots or hyphens.
A model domain MUST use `<harness>.noreply.nexus.local`, where the harness is a lowercase ASCII slug.
The identity MUST contain printable text with no surrounding whitespace.
Listed identities under internal model domains MUST also satisfy the model format and ID-matching rules.

#### Scenario: Model IDs differ

- **WHEN** the display name and a `nexus.local` address contain different normalized model IDs
- **THEN** the check fails and identifies the commit

#### Scenario: Missing model ID

- **WHEN** an unlisted model identity omits the parenthesized model ID
- **THEN** the check fails and states the required format

#### Scenario: Malformed listed model

- **WHEN** an explicit internal model entry contains mismatched model IDs
- **THEN** policy validation fails before the commit range is examined

## ADDED Requirements

### Requirement: Machine Account Identities

The policy MUST accept every valid model ID on a GitHub machine account that an `Any Model (*)` author entry names. The entry MUST use a numbered GitHub noreply address and MUST appear only under `authors:`. The display name MUST end with the model ID in parentheses. The check MUST compare two identities on that account by model ID, not by display name.

#### Scenario: New model on the machine account

- **WHEN** a commit names an unlisted model with the address of the machine account
- **THEN** the check accepts it without a policy edit

#### Scenario: Machine account without a model

- **WHEN** a commit uses the address of the machine account and its name has no valid model ID
- **THEN** the check fails

#### Scenario: Another GitHub address

- **WHEN** a commit names a model with a GitHub address that the policy does not name
- **THEN** the check fails
