name: CI Pipeline

on:
push:
branches:
\- main
\- master
pull_request:
branches:
\- main
\- master
workflow_dispatch:

jobs:
lint-and-test:
name: Lint and Unit Test
runs-on: ubuntu-latest

```
steps:
  - name: Checkout repository
    uses: actions/checkout@v4
    with:
      fetch-depth: 0

  - name: Set up Python
    uses: actions/setup-python@v5
    with:
      python-version: "3.11"
      cache: "pip"

  - name: Install dependencies
    run: |
      python -m pip install --upgrade pip
      if [ -f requirements.txt ]; then
        pip install -r requirements.txt
      fi
      pip install flake8 nose coverage

  - name: Lint with flake8
    run: |
      flake8 --count --select=E9,F63,F7,F82 --show-source --statistics
      flake8 --max-line-length=120 --exclude=.git,__pycache__,build,dist,venv,.venv

  - name: Run unit tests with nose
    run: |
      nosetests -v --with-coverage --cover-erase --cover-package=service

```