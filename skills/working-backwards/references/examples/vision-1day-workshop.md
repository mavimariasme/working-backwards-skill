<!--
AI-DLC input example — 1-day AI-DLC workshop (greenfield).
Adapted from the AWS source of truth, scoped down to a single-day build:
https://github.com/awslabs/aidlc-workflows/blob/v1/docs/writing-inputs/example-minimal-vision-scientific-calculator-api.md
A one-day workshop must finish a working slice in a day, so this MVP is one thin slice of the
2-day example (basic arithmetic only). Everything else is deferred.
-->

# Vision: CalcEngine Scientific Calculator API (1-day workshop slice)

**Engagement:** 1-day workshop   **Type:** Greenfield

## Executive Summary

CalcEngine is a REST API that evaluates math expressions sent as strings and returns accurate results, so teams don't build their own math parser. The one-day workshop proves the core idea end to end with basic arithmetic only: a deployed API that takes an expression and returns the right number.

## Features In Scope (MVP — one day)

- Expression evaluation: accept a string like `"2 * (3 + 4) / 2"` and return the numeric result
- Basic arithmetic only: add, subtract, multiply, divide, parentheses
- Error handling: clear error codes for division by zero and malformed expressions
- A single API key check (one hard-coded tier) to show auth wiring end to end

## Features Explicitly Out of Scope (MVP)

| Excluded feature | Reason deferred | Target |
|---|---|---|
| Trigonometry, logarithms, statistics, combinatorics | Too much to build and test in one day | 2-day / later |
| Math constants, arbitrary precision, matrices, calculus | Not needed to prove the core | Later phase |
| Free/paid tiers, usage metering, billing | Business layer, not the day-1 proof | Later phase |
| API docs portal with interactive sandbox | Not needed to prove the core | Later phase |

## Target Users

- Application developers who need basic math in their products without building and maintaining it

## Success Metrics (workshop)

- A deployed endpoint that evaluates at least 10 sample expressions correctly
- Division by zero and malformed input return a clear, structured error (not a 500)
- Response time p50 under 50 ms for a single expression

## Open Questions

- Should results be returned as JSON numbers or as strings (to preserve precision)?
- Is a character allowlist plus AST evaluation enough for the workshop, or do we need a fuller parser?
