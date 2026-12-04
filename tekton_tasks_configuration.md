apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: cleanup
spec:
  params:
    - name: source-dir
      type: string
      default: "."
  workspaces:
    - name: source
  steps:
    - name: remove
      image: python:3.11-slim
      workingDir: $(workspaces.source.path)/$(params.source-dir)
      script: |
        #!/usr/bin/env bash
        set -euo pipefail
        echo "Cleaning workspace directory: $(pwd)"
        rm -rf ./* .[^.]* 2>/dev/null || true
        echo "Workspace cleanup completed."
---
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: nose
spec:
  params:
    - name: args
      type: string
      default: "-v --with-coverage --cover-erase --cover-package=service"
  workspaces:
    - name: source
  steps:
    - name: Run unit tests with nose
      image: python:3.11-slim
      workingDir: $(workspaces.source.path)
      script: |
        #!/usr/bin/env bash
        set -euo pipefail
        python -m pip install --upgrade pip
        if [ -f requirements.txt ]; then
          pip install -r requirements.txt
        fi
        pip install nose coverage
        nosetests $(params.args)