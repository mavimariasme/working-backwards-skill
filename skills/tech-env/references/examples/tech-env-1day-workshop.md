<!--
AI-DLC input example — 1-day AI-DLC workshop (greenfield).
Adapted from the AWS source of truth, trimmed to match a single-day build:
https://github.com/awslabs/aidlc-workflows/blob/v1/docs/writing-inputs/example-minimal-tech-env-scientific-calculator-api.md
Same stack as the 2-day example, with a leaner prohibited list and one code example, to fit one day.
-->

# Technical Environment: CalcEngine (1-day workshop slice)

**Engagement:** 1-day workshop   **Type:** Greenfield

## Language and Package Manager

- **Python 3.12+**
- **uv** for all package management (no pip or poetry)

## Web Framework

- **FastAPI** with Pydantic v2 for request/response validation
- **Mangum** to run FastAPI on AWS Lambda

## Cloud and Deployment

- **AWS**, single account, `us-east-1`
- **Serverless**: Lambda behind API Gateway (HTTP API type)
- **AWS CDK (Python)** for infrastructure

## Testing

- **pytest** for unit tests (a working slice, no hard coverage gate for the workshop)
- **ruff** for linting and formatting

## Do NOT Use

| Prohibited                      | Reason                               | Use Instead                 |
| ------------------------------- | ------------------------------------ | --------------------------- |
| `eval()`, `exec()`, `compile()` | Security — arbitrary code execution  | AST-based expression parser |
| Flask, Django                   | Project uses FastAPI                 | FastAPI                     |
| pip, poetry                     | Project uses uv                      | uv                          |

## Security Basics

- Single API key via `Authorization: Bearer {key}` header (one tier for the workshop)
- Expression parser uses a character allowlist and AST evaluation — no dynamic code execution
- Expression length capped (e.g., 1,024 characters) to bound parsing

## Example Code Pattern

An endpoint should follow this structure:

```python
from fastapi import APIRouter, Depends
from pydantic import BaseModel

from calcengine.api.auth import get_api_key_id
from calcengine.api.errors import error_response
from calcengine.engine.errors import CalcEngineError
from calcengine.engine.evaluate import evaluate_expression

router = APIRouter()


class EvaluateRequest(BaseModel):
    expression: str


@router.post("/v1/evaluate")
async def evaluate(
    request: EvaluateRequest,
    api_key_id: str = Depends(get_api_key_id),
) -> dict:
    try:
        result = evaluate_expression(request.expression)
        return {"expression": request.expression, "result": result}
    except CalcEngineError as e:
        return error_response(e)
```

A test should follow this structure:

```python
import pytest

from calcengine.engine.errors import DivisionByZeroError
from calcengine.engine.evaluate import evaluate_expression


def test_basic_arithmetic() -> None:
    assert evaluate_expression("2 * (3 + 4) / 2") == 7.0


def test_division_by_zero_raises() -> None:
    with pytest.raises(DivisionByZeroError):
        evaluate_expression("1 / 0")
```
