python-cli-starter/
├─ pyproject.toml
├─ README.md
├─ src/cli_starter/__init__.py
├─ src/cli_starter/main.py
├─ tests/test_main.py
└─ .github/workflows/ci.yml
[project]
name = "cli-starter"
version = "0.1.0"
description = "Petit CLI exemple"
authors = [{name="TonNom"}]
readme = "README.md"
requires-python = ">=3.8"

[project.scripts]
cli-starter = "cli_starter.main:main"

[build-system]
requires = ["setuptools>=61", "wheel"]
build-backend = "setuptools.build_meta"
__all__ = ["main"]
import argparse
import sys

def greet(name: str, excited: bool = False) -> str:
    msg = f"Bonjour, {name}"
    if excited:
        msg += " !!!"
    return msg

def parse_args(argv):
    p = argparse.ArgumentParser(prog="cli-starter")
    p.add_argument("name", help="Nom à saluer")
    p.add_argument("-e","--excited", action="store_true", help="Ajoute de l'enthousiasme")
    return p.parse_args(argv)

def main(argv=None):
    args = parse_args(argv or sys.argv[1:])
    print(greet(args.name, args.excited))

if __name__ == "__main__":
    main()
from cli_starter.main import greet

def test_greet_simple():
    assert greet("Alice") == "Bonjour, Alice"

def test_greet_excited():
    assert greet("Bob", excited=True) == "Bonjour, Bob !!!"
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.8, 3.10, 3.11]
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest
      - name: Run tests
        run: pytest -q
