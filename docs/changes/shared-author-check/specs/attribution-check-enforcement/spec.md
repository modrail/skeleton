## MODIFIED Requirements

### Requirement: Trusted Attribution Inputs

CI MUST take the checker and the shared author list from one seer revision.
It MUST add the `authors.yaml` of the pull request base when that file exists.
It MUST fetch the head only as commit metadata.
An identity MUST pass when either list accepts it.
Both paths MUST use the same parser and identity validator.

#### Scenario: Head attempts to approve itself

- **WHEN** a pull request adds an author to its own `authors.yaml` or modifies the validator
- **THEN** CI judges its commits with the seer checker, the shared list, and the base list

#### Scenario: Local and CI parity

- **WHEN** both entrypoints receive the same commit range and trusted lists
- **THEN** both report the same attribution result

#### Scenario: Repository adds a person

- **WHEN** the base `authors.yaml` lists a person whom the shared list does not name
- **THEN** commits by that person pass in that repository only

#### Scenario: Lists disagree about an author

- **WHEN** one list accepts an author and the other names that identity only under `trailers:`
- **THEN** commits by that author pass

## ADDED Requirements

### Requirement: Local Attribution Lists

A local check MUST read `origin/main:authors.yaml` and the shared list, unless the caller supplies trusted policy files.
When `origin/main` resolves and carries no `authors.yaml`, the check MUST read the target commit's file instead and MUST print which policy judged the range.
When the shared list cannot be reached or read, the check MUST say so and use the other list alone.
When only the shared list exists, the check MUST use it alone. Without any list, the check MUST fail.

#### Scenario: Push without a network

- **WHEN** the local check cannot reach the shared list
- **THEN** it prints that and judges the range by the list of the repository

#### Scenario: First adoption with a shared list

- **WHEN** `origin/main` carries no `authors.yaml` and the target commit does
- **THEN** the local check uses the target's list with the shared list and prints that it did
