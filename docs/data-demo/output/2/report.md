# Conversion Report

- Source: Jenkinsfile
- Status: APPROVED
- Iterations: 1/3
- Confidence: HIGH
- Generated: 2026-03-09T00:10:07.321143Z

## Iteration History

| Iteration | Action | Result | Comment |
|---|---|---|---|
| 1 | convert | Generated YAML |  |
| 1 | review | APPROVED |  |

## Generated Workflow

```yaml
name: CI-CD Workflow

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

env:
  APP_ENV: ci

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Java
      uses: actions/setup-java@v2
      with:
        distribution: 'adopt'
        java-version: '11'

    - name: Build project
      run: ./gradlew --no-daemon clean build

    - name: Run tests
      run: ./gradlew --no-daemon test

    - name: Archive artifacts
      if: always()
      uses: actions/upload-artifact@v2
      with:
        name: build-libs
        path: 'build/libs/*.jar'
        fingerprint: true

    - name: Publish test results
      if: always()
      uses: EnricoMi/chrome-junit-xml-action@v1.0.3
      with:
        junitFiles: 'build/test-results/test/*.xml'
```

## Manual Verification Checklist
- [ ] Validate secrets/credentials mappings
- [ ] Validate Jenkins plugins and shared library substitutions
- [ ] Validate triggers, artifacts, and parallel job behavior
- [ ] Run yaml lint or actionlint