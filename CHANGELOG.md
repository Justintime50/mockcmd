# CHANGELOG

## v0.5.0 (2026-12-29)

- BREAKING: Drops support for Go versions below 1.24. The go directive is now 1.24 and CI tests Go 1.24, 1.25, 1.26 and 1.27
- Runs the mocked commands in the unit tests and checks the arguments passed through to them
- Fixes the TestMockExecFailure type assertion message, which named MockExecSuccess
- Fixes the README usage examples, which omitted required imports
- Updates CI actions and golangci-lint

## v0.4.0 (2024-08-23)

- Adds support for Go 1.22 and 1.23

## v0.3.0 (2021-12-09)

- Bumps minimum Go version from 1.15 to 1.16, tests against 1.16 and 1.17

## v0.2.0 (2021-01-18)

- Removed `example.go` and `example_test.go` and replace that proxy testing with a real suite of unit tests for `mockcmd` with full coverage
- Added missing return values for functions

## v0.1.0 (2021-01-16)

- Initial commit
- Mock a success state of `exec.Command`
- Mock a failure state of `exec.Command`
