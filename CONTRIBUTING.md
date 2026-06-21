# Contributing Guide

Thank you for your interest in contributing to the **GitHub Agent** project! This guide outlines how to set up the development environment, our coding standards, how to run tests, and the process for submitting pull requests.

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards](#coding-standards)
- [Running Tests](#running-tests)
- [Submitting Pull Requests](#submitting-pull-requests)

## Development Environment Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/github-agent.git
   cd github-agent
   ```

2. **Install the required tools**
   - **Python 3.9+** (or the version specified in `pyproject.toml`/`requirements.txt`)
   - **Poetry** (or `pip`/`pipenv` if the project uses those). Install Poetry with:
     ```bash
     curl -sSL https://install.python-poetry.org | python3 -
     ```

3. **Create a virtual environment and install dependencies**
   ```bash
   poetry install
   # or, if using pip:
   # python -m venv .venv
   # source .venv/bin/activate
   # pip install -r requirements.txt
   ```

4. **Set up pre‑commit hooks** (optional but recommended)
   ```bash
   poetry run pre-commit install
   ```
   This ensures code is automatically formatted and linted before each commit.

## Coding Standards

- **Formatting**: Follow **Black** formatting. Run `black .` before committing.
- **Linting**: Use **Flake8** for linting. Run `flake8 .` to check for style issues.
- **Type Checking**: All new code should include type hints and pass `mypy` checks.
- **Docstrings**: Use Google style docstrings for all public functions and classes.
- **Commit Messages**: Follow the Conventional Commits specification:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code restructuring without functional changes
  - Include a short description and, if necessary, a reference to the issue number.

## Running Tests

The project uses **pytest** for testing.

```bash
# Run all tests
poetry run pytest

# Run a specific test file
poetry run pytest tests/test_example.py

# Generate a coverage report
poetry run pytest --cov=github_agent
```

Make sure all tests pass and coverage stays above the project's threshold (e.g., 80%).

## Submitting Pull Requests

1. **Fork the repository** and create a new branch for your work:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**, ensuring they adhere to the coding standards above.

3. **Run tests** and ensure they pass.

4. **Commit your changes** with a clear, Conventional Commit message.

5. **Push the branch** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request** on the original repository:
   - Provide a concise description of what the PR does.
   - Link any related issues (e.g., `Closes #123`).
   - Ensure the PR passes all CI checks.

7. **Address review feedback** promptly. Once approved, a maintainer will merge the PR.

---

Thank you for helping improve the GitHub Agent! If you have any questions, feel free to open an issue or ask in the discussion forum.
