# AGENTS.md - Developer Guide for histr

## Project Overview

`histr` is a Python library for Devanagari (Hindi/Nepali) text manipulation, specifically for tokenizing and validating grapheme clusters (shabdansh).

- **Language**: Python 3.5+
- **Source**: `src/` directory
- **Tests**: `tests/` directory
- **Package**: Single module `histr` with class `Shabdansh`
- **Build system**: `pyproject.toml` (via setuptools)

---

## Build, Test, and Development Commands

### Running Tests

```bash
# Run all tests via uv
uv run pytest

# Run a single test file
uv run pytest tests/test_hi_str.py

# Run a single test function
uv run pytest tests/test_hi_str.py::test_cluster_splitting

# Run a single test case by id (parametrized)
uv run pytest tests/test_hi_str.py::test_cluster_splitting -k "1"

# Run with verbose output
uv run pytest -v

# Run with coverage (if needed)
uv run pytest --cov=src --cov-report=term-missing
```

### Installing for Development

```bash
# Install in editable mode with dev dependencies
uv sync --dev

# Add a new dependency
uv add <package>

# Add a new dev dependency
uv add --dev <package>
```

### Building the Package

```bash
# Build package
python -m build

# Or use uv to build
uv build

---

## Code Style Guidelines

### General Principles

- Write clean, readable code with clear intent
- Keep functions focused on a single responsibility
- Use descriptive names for all identifiers

### Formatting

- **Indentation**: 4 spaces (no tabs)
- **Line length**: Soft limit at 100 characters
- **Blank lines**: Two blank lines between top-level definitions (classes/functions)
- **No trailing whitespace**
- Use Black-compatible formatting if auto-formatting

### Imports

- Standard library imports first
- Third-party imports second
- Local imports last
- Group imports by type with blank lines between groups
- Use absolute imports: `from src.histr import Shabdansh`

```python
# Correct
import unicodedata
from typing import List

from src.histr import Shabdansh
import pytest
```

### Naming Conventions

- **Classes**: PascalCase (e.g., `Shabdansh`)
- **Functions/methods**: snake_case (e.g., `splitclusters`, `is_valid_cluster`)
- **Constants**: SCREAMING_SNAKE_CASE (e.g., `VIRAMA`, `HALANT_THRESHOLD_VALUE`)
- **Instance variables**: snake_case (e.g., `self.str`, `self.str_ls`)
- **Type variables**: PascalCase (e.g., `T`)

### Type Hints

- Use type hints for all function parameters and return values
- Use `typing` module for complex types (List, Dict, Optional, Union)

```python
def splitclusters(devnagari_text: str) -> List[str]:
    ...

def is_valid_cluster(cluster: str) -> bool:
    ...
```

### Docstrings

- Use NumPy-style docstrings for all public functions
- Include:
  - Brief description
  - Detailed explanation (if needed)
  - Parameters section with types
  - Returns section with types
  - Examples (optional, but helpful)

```python
@staticmethod
def is_valid_cluster(cluster: str) -> bool:
    """Identify if a grapheme cluster is valid or not

    Following are the rules:
        1. Cluster cannot contain both left and right matra
        ...

    Parameters
    ----------
    cluster : str
        grapheme cluster for evaluation

    Returns
    -------
    bool
        whether the grapheme cluster is valid or not
    """
```

### Error Handling

- Use explicit exceptions for expected error conditions
- Prefer validation at function entry points
- Return `False` or empty collections for invalid inputs rather than raising exceptions (see existing pattern in `is_valid_cluster`)

### Class Design

- Keep related constants as class attributes (see `Shabdansh` class)
- Use `@staticmethod` for pure functions that don't need instance state
- Use `@property` for computed attributes if needed

### Testing Conventions

- Use `pytest.mark.parametrize` for testing multiple cases
- Include test ID as first parameter for debugging
- Group related test cases with comments
- Use descriptive test names: `test_<function_name>_<behavior>`

```python
@pytest.mark.parametrize(
    "id, text, splits",
    [
        (1, "बिक्रम मेरो नाम हो", ["बि", "क्र", "म", " ", ...]),
        ...
    ],
)
def test_cluster_splitting(id: int, text: str, splits: List[str]):
    ...
```

### Git Conventions

- Write concise commit messages (imperative mood)
- Reference issues in commit messages when applicable
- Create feature branches for new functionality

---

## Project-Specific Notes

### Shabdansh Class

The core class `Shabdansh` extends `str` and provides:
- `splitclusters()`: Static method to split Devanagari text into grapheme clusters
- `is_valid_cluster()`: Static method to validate if a cluster follows Devanagari rules
- Unicode constants for Devanagari-specific characters (VIRAMA, HALANT, MATRA variants)

### Key Unicode Categories Used

- `M`: Mark (combining characters)
- `L`: Letter (consonants/vowels)

### References

- Unicode Devanagari: https://www.unicode.org/versions/Unicode11.0.0/ch12.pdf
- Microsoft Devanagari Script Development: https://learn.microsoft.com/en-us/typography/script-development/devanagari
