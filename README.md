# Validation Testing Example

This repository contains a small Python project used to demonstrate **unit testing with pytest**.

The goal of this example is to show how automated tests verify the behaviour of simple validation functions.

The project focuses on two validation rules:

* Values must not be negative
* Negative numbers raise a ValueException

The repository is intentionally small so that the relationship between **source code** and **tests** is easy to understand.

## Project Structure

```
validation-project
│
├─ src/
│   └─ validation.py
│
├─ tests/
│   └─ test_validation.py
│
└─ pytest.ini
```

### `src/`

Contains the **application code**.

For this example, the `validation.py` module contains small helper functions that enforce simple rules.

These functions represent small units of logic that are easy to test.

### `tests/`

Contains the **unit tests**.

Each test verifies that the validation functions behave correctly.

Tests check both:

* **valid inputs** (expected results)
* **invalid inputs** (expected errors)

The test files follow pytest naming conventions so they can be discovered automatically.

### `pytest.ini`

This file contains configuration for pytest.

```
[pytest]
pythonpath = src
```

This configuration allows test files to import modules from the `src` directory.

Without this setting, Python may not know where to find the application code when running tests.

## Installing Dependencies

Install pytest using pip:

```
pip install pytest
```

You can verify the installation with:

```
python -m pytest --version
```

---

## Running the Tests

From the project root directory, run:

```
python -m pytest
```

Pytest will automatically:

* discover test files
* execute the tests
* report the results

Example output:

```
tests/test_validation.py .                               [100%]

2 passed in 0.02s
```

## What This Project Demonstrates

This example illustrates several key ideas:

* Tests act as **clients of your code**
* Tests verify **behaviour**, not implementation details
* Tests can verify both **successful outcomes** and **exceptions**
* Automated tests allow behaviour to be checked repeatedly as code evolves

These ideas form the foundation of automated testing in modern development workflows.

## Why This Matters

Automated tests allow software teams to verify behaviour quickly whenever code changes.

In many development environments, tests run automatically as part of a **continuous integration pipeline**.

If a change breaks existing behaviour, the tests fail and the change can be investigated before it reaches production.

For this reason, automated testing plays a central role in modern DevOps practices.
