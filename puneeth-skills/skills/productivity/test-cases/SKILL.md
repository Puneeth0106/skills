---
name: test-cases
description: Generate test cases for a function or module — covering normal, edge, and failure scenarios. Use when the user wants to test their code, needs to verify a function works correctly, or wants to learn how to think about testing.
---

# Test Cases

Share a function or module. I'll generate test cases that actually catch bugs.

## What to give me

- The function or module (paste the code)
- What it's supposed to do (one line is enough)

## What I generate

For each function, three categories:

**Happy path** — normal inputs that should work
**Edge cases** — boundary inputs (empty, zero, None, max size)
**Failure cases** — inputs that should raise errors or return defaults

## Output format (pytest)

```python
import pytest
from your_module import your_function

def test_normal_case():
    assert your_function(input) == expected

def test_edge_empty():
    assert your_function([]) == expected

def test_raises_on_invalid():
    with pytest.raises(ValueError):
        your_function(bad_input)
```

## After the tests

I'll point out one thing the tests revealed about your code — a missing check, an assumption you made, or a pattern worth knowing.

## Rule

Tests verify behavior, not implementation. If a test breaks when you rename a variable but behavior didn't change, it's a bad test. I won't write those.
